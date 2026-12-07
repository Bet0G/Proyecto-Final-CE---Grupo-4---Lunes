# Diseño Lógico de Enrutamiento OSPFv2, Túneles VPN y NAT/PAT — Kora

**Empresa:** Kora (`kora.com.do`)  
**Protocolos Activos:** OSPFv2 Multiárea, GRE, IPsec (IKEv1/ESP) y NAT/PAT Estático y Dinámico  

---

## 1. Arquitectura de Enrutamiento Dinámico (`OSPFv2` Multiárea)

### Distribución de Áreas y Roles
* **Área 0 (Backbone):** Abarca los túneles cifrados intersede (`Tunnel0` y `Tunnel1`) y las interfaces WAN de borde de `R-HQ-SDO` y `R-STI`, garantizando el intercambio centralizado de prefijos entre sedes.
* **Área 1 (Santiago):** Agrupa los enlaces punto a punto y todas las SVIs departamentales de `DSW1-STI` y `DSW2-STI`, actuando `R-STI` como Router de Borde de Área (**ABR**).
* **Área 2 (Santo Domingo y La Romana):** Contiene las subredes internas de HQ (`DSW1-HQ` y `DSW2-HQ`) y la sucursal de La Romana (`R-ROM`). En `R-ROM` se aplica sumarización interárea mediante `area 2 range 172.16.48.0 255.255.254.0` para anunciar un único prefijo consolidado hacia el backbone.

### Parámetros de Optimización y Seguridad OSPF
* **Tipo de Red `point-to-point`:** Configurado en todos los enlaces L3 y túneles con `ip ospf cost 10`, eliminando la elección innecesaria de DR/BDR y acelerando la convergencia.
* **Autenticación Criptográfica MD5:** Todas las adyacencias OSPF validan integridad mediante `ip ospf authentication message-digest` (`key 1 md5`).
* **Control de Interfaces Pasivas:** Se habilita `passive-interface default` en todos los routers y switches multicapa, activando el envío de paquetes *Hello* únicamente hacia los vecinos OSPF legítimos.
* **Propagación de Ruta por Defecto:** `R-HQ-SDO` inyecta la salida predeterminada hacia el dominio OSPF mediante `default-information originate always` (actuando como **ASBR**).

---

## 2. Flujo de Paquetes y Cifrado Intersede (`GRE` + `IPsec`)
Para transportar tráfico interno y actualizaciones multicast de OSPF de manera confidencial sobre Internet:

1. **Encapsulación GRE:** El paquete IP interno (por ejemplo, de `172.16.32.15` en Santiago hacia `172.16.25.12` en HQ) recibe una cabecera GRE (`Protocolo IP 47`).
2. **Protección IPsec (Modo Transporte):** El perfil criptográfico cifra la carga útil GRE mediante **ESP-AES-256** e integridad **ESP-SHA-HMAC**, tras negociar la Asociación de Seguridad (SA) con **IKEv1** (`AES-256`, `pre-share`, **Diffie-Hellman Grupo 14**).
3. **Ajuste de MTU y MSS:** Cada interfaz de túnel aplica `ip mtu 1400` e `ip tcp adjust-mss 1360` para evitar fragmentación de paquetes TCP al sumar las cabeceras GRE/ESP.
4. **Enrutamiento Underlay:** Rutas estáticas de host (`/32`) hacia las direcciones públicas de los extremos remotos (`131.0.0.2`, `131.0.0.10`, `131.0.0.14`) aseguran que el tráfico cifrado viaje siempre por los enlaces seriales del ISP sin generar bucles recursivos.

---

## 3. Traducción de Direcciones (`NAT` Estática y `PAT`)
* **Navegación Saliente (`PAT Overload`):** Los routers de borde traducen las subredes internas (`172.16.0.0/16`) hacia sus respectivas interfaces públicas `Serial1/0` (`overload`), excluyendo en `R-ROM` (`NAT-ROM`) el tráfico destinado a redes internas de Kora para que cruce sin alterar por `Tunnel1`.
* **Publicación del Servidor Web (`NAT Estática 1:1`):** En `R-HQ-SDO` se configura `ip nat inside source static 172.16.25.12 131.0.0.3`, respaldada por una ruta de host en `R-ISP` (`ip route 131.0.0.3 255.255.255.255 131.0.0.2`) para permitir el acceso externo al portal `www.kora.com.do`.
