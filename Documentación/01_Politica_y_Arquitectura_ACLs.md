# Arquitectura y Estrategia de Listas de Control de Acceso (ACLs) — Kora

**Empresa:** Kora (`kora.com.do`)  
**Proyecto:** Infraestructura de Red Empresarial Multisede (TI-203 · Grupo 4)  
**Dominio Técnico:** Seguridad Perimetral, Plano de Control y Segmentación Inter-VLAN  

---

## 1. Principios de Diseño y Ubicación Estratégica
En la red corporativa de **Kora**, las Listas de Control de Acceso (ACLs) nombradas cumplen dos objetivos críticos: blindar el acceso administrativo hacia los dispositivos de red (plano de control) y aislar la subred de gestión frente al tráfico de usuarios finales (plano de datos), sin interferir con los servicios esenciales como DHCP, DNS, navegación web o tráfico cifrado intersede.

Para optimizar el rendimiento de los procesadores de los routers y switches multicapa, se aplican las siguientes reglas de ubicación de Cisco:

1. **ACLs Estándar (Cerca del Destino):**  
   Se utilizan para controlar el acceso remoto a las líneas virtuales (`VTY`) y al agente de monitoreo (`SNMP`). Dado que evalúan únicamente la dirección IP de origen, se aplican directamente en el destino (`access-class` en `line vty` y parámetro en `snmp-server community`).
2. **ACLs Extendidas (Cerca del Origen):**  
   Se utilizan para filtrar tráfico inter-VLAN y controlar la traducción NAT. Al evaluar origen, destino, protocolo y puertos, se aplican en dirección entrante (`ip access-group ... in`) sobre las interfaces virtuales (`SVI`) y subinterfaces `802.1Q` más próximas a los usuarios finales, descartando paquetes no autorizados antes de que consuman ancho de banda en el núcleo o en los enlaces WAN.

---

## 2. Matriz Resumen de ACLs Implementadas

| Nombre de ACL | Tipo | Dispositivos donde se aplica | Interfaz / Línea y Dirección | Propósito Técnico |
| :--- | :--- | :--- | :--- | :--- |
| **`ACL-VTY`** | Estándar | `R-HQ-SDO`, `DSW1/2-HQ`, `ASW1-6-A`, `SW-DC1/2`, `R-STI`, `DSW1/2-STI`, `ASW1-4-STI` | `line vty 0 4` (`in`) | Restringe el acceso administrativo SSHv2 únicamente a las subredes de TI y Gestión de HQ y Santiago. |
| **`ACL-VTY` (ROM)** | Estándar | `R-ROM`, `SW1-ROM`, `ASW1-ROM`, `ASW2-ROM` | `line vty 0 4` (`in`) | Restringe el acceso SSHv2 a las subredes de TI/Gestión de La Romana, además de HQ y Santiago. |
| **`ACL-VTY-ISP`** | Estándar | `R-ISP` | `line vty 0 4` (`in`) | Permite gestión remota únicamente desde las interfaces WAN públicas de los routers de borde de Kora. |
| **`ACL-SNMP`** | Estándar | Todos los routers y switches de Kora | `snmp-server community ... RO ACL-SNMP` | Autoriza consultas SNMP exclusivamente desde el servidor de administración central (`172.16.25.15`). |
| **`ACL-HQ-USUARIOS`** | Extendida | `DSW1-HQ`, `DSW2-HQ` | `Vlan10`, `Vlan15`, `Vlan20`, `Vlan30`, `Vlan40` (`in`) | Permite DHCP y navegación general, pero bloquea y registra intentos de acceso hacia Gestión HQ y Gestión STI. |
| **`ACL-STI-USUARIOS`** | Extendida | `DSW1-STI`, `DSW2-STI` | `Vlan10`, `Vlan15`, `Vlan20`, `Vlan30` (`in`) | Permite DHCP y tráfico corporativo, bloqueando el acceso de usuarios hacia Gestión STI y Gestión HQ. |
| **`ACL-ROM-OFICINA`** | Extendida | `R-ROM` | `Ethernet0/0.10` (`in`) | Protege las subredes de Gestión y TI de La Romana frente a equipos de Oficina (`172.16.48.0/24`). |
| **`ACL-ROM-VENTAS`** | Extendida | `R-ROM` | `Ethernet0/0.20` (`in`) | Protege las subredes de Gestión y TI de La Romana frente a equipos de Ventas (`172.16.49.0/25`). |
| **`NAT-ROM`** | Extendida | `R-ROM` | `ip nat inside source list NAT-ROM ...` | Excluye el tráfico intersede privado (`172.16.0.0/16`) de la traducción PAT hacia Internet. |
