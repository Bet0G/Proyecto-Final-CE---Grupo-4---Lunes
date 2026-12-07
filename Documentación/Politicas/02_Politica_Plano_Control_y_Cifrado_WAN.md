# Política de Endurecimiento del Plano de Control y Cifrado WAN — Kora

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Routers de borde (`R-HQ-SDO`, `R-STI`, `R-ROM`, `R-ISP`) y switches multicapa/acceso  
**Dominio:** Administración Segura, Autenticación AAA y Confidencialidad Intersede  

---

## 1. Endurecimiento de Acceso Administrativo (`SSHv2` y Consola)
* **Prohibición de Protocolos Inseguros:** El acceso remoto por Telnet queda estrictamente prohibido en toda la infraestructura (`transport input ssh` en `line vty 0 4`).
* **Cifrado Fuerte SSH:** Se exige **SSH versión 2** (`ip ssh version 2`) con algoritmos de cifrado `aes128-ctr`, `aes192-ctr` y `aes256-ctr`, originando las conexiones desde la interfaz de gestión `Vlan99`.
* **Protección de Credenciales y Sesiones:**
  * Uso obligatorio de contraseñas cifradas con hash MD5 (`enable secret`, `username ... secret`) y cifrado de claves de servicio (`service password-encryption`).
  * Tiempo de inactividad máximo de **5 minutos** (`exec-timeout 5 0`) en consola y líneas VTY, con sincronización de mensajes (`logging synchronous`) y aviso legal de acceso restringido (`banner motd`).
  * Filtrado de origen mediante `ACL-VTY` para aceptar conexiones administrativas exclusivamente desde las subredes de **TI** y **Gestión**.

## 2. Política de Autenticación Centralizada (`AAA` + `RADIUS`)
* **Control Centralizado:** Se habilita `aaa new-model` integrando todos los equipos de Kora con el servidor **FreeRADIUS** (`172.16.25.14`, puerto UDP `1812` para autenticación y `1813` para contabilidad) identificado como `RADIUS-KORA`.
* **Contingencia Local:** Se configura respaldo automático mediante base de datos local (`aaa authentication login VTY group radius local`) únicamente cuando el servidor RADIUS no responde, manteniendo acceso local de emergencia por puerto de consola (`CONSOLA local`).

## 3. Política de Confidencialidad e Integridad WAN (`GRE` sobre `IPsec`)
Todo el tráfico corporativo que transita entre Santo Domingo, Santiago y La Romana a través de enlaces públicos del proveedor debe viajar cifrado:

* **Fase 1 (IKEv1 ISAKMP):** Política corporativa con cifrado **AES-256** (`encr aes 256`), autenticación por clave precompartida (`pre-share`), intercambio de claves **Diffie-Hellman Grupo 14** (`group 14`) y hash SHA.
* **Fase 2 (IPsec ESP):** Conjunto de transformación (`transform-set`) con **ESP-AES-256** y autenticación **ESP-SHA-HMAC** en modo transporte (`mode transport`) protegiendo los túneles `Tunnel0` (HQ–STI) y `Tunnel1` (HQ–ROM).
* **Optimización de Fragmentación:** En todas las interfaces de túnel se fija `ip mtu 1400` e `ip tcp adjust-mss 1360` para absorber las cabeceras GRE/IPsec sin fragmentar paquetes TCP.
* **Autenticación de Enrutamiento:** Los mensajes de actualización de **OSPFv2** sobre los enlaces L3 y túneles emplean autenticación criptográfica **MD5** (`ip ospf authentication message-digest`).
