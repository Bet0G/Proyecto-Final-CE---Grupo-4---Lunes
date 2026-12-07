# Inventario de Dispositivos y Roles de Red — Kora

**Empresa:** Kora (`kora.com.do`)  
**Proyecto:** Infraestructura de Red Empresarial Multisede (TI-203 · Grupo 4)  
**Entorno de Emulación:** PNETLab (Cisco IOS / IOL L2 y L3 + Servidores Linux)  

---

## 1. Resumen de Nodos por Ubicación

| Dispositivo | Sede | Capa / Tipo | Función Principal en la Red | Router ID OSPF |
| :--- | :--- | :--- | :--- | :--- |
| **`R-ISP`** | Nube WAN | Proveedor Externo | Simulación de Internet, tránsito público entre sedes y NAT de salida. | — |
| **`R-HQ-SDO`** | Santo Domingo (HQ) | Borde / WAN | Router de borde principal, concentrador (*Hub*) VPN IPsec, ABR/ASBR y NAT/PAT. | `1.1.1.1` |
| **`DSW1-HQ`** | Santo Domingo (HQ) | Núcleo Colapsado | Switch multicapa principal/respaldo, enrutamiento inter-VLAN, HSRPv2 y LACP. | `1.1.1.2` |
| **`DSW2-HQ`** | Santo Domingo (HQ) | Núcleo Colapsado | Switch multicapa redundante, enrutamiento inter-VLAN, HSRPv2 y LACP. | `1.1.1.3` |
| **`ASW1-A` – `ASW6-A`** | Santo Domingo (HQ) | Acceso (Edificio A) | Conectividad de estaciones de trabajo (Call Center, Ventas, Admin, Gerencia, TI). | — |
| **`SW-DC1` / `SW-DC2`** | Santo Domingo (HQ) | Acceso (Data Center) | Interconexión redundante de la granja de servidores (`VLAN 60`). | — |
| **`R-STI`** | Santiago (STI) | Borde / WAN | Router de borde regional, extremo (*Spoke*) VPN IPsec, ABR Área 1 y PAT. | `2.2.2.0` |
| **`DSW1-STI`** | Santiago (STI) | Núcleo Colapsado | Switch multicapa regional, HSRPv2, DHCP local y LACP. | `2.2.2.1` |
| **`DSW2-STI`** | Santiago (STI) | Núcleo Colapsado | Switch multicapa regional redundante, HSRPv2, DHCP local y LACP. | `2.2.2.2` |
| **`ASW1-STI` – `ASW4-STI`** | Santiago (STI) | Acceso | Conectividad de usuarios departamentales con doble enlace ascendente. | — |
| **`R-ROM`** | La Romana (ROM) | Borde / *Router-on-a-Stick* | Router de borde regional, enrutamiento inter-VLAN (`802.1Q`), extremo VPN y ABR Área 2. | `3.3.3.1` |
| **`SW1-ROM`** | La Romana (ROM) | Distribución L2 | Agregación de troncales entre `R-ROM` y los switches de acceso locales. | — |
| **`ASW1-ROM` / `ASW2-ROM`** | La Romana (ROM) | Acceso | Conectividad de estaciones de trabajo de Oficina General, Ventas y TI. | — |

---

## 2. Granja de Servidores Centralizados (Data Center HQ — VLAN 60)

| Servidor | Dirección IP | Switch / Puerto de Conexión | Servicios Alojados |
| :--- | :--- | :--- | :--- |
| **DNS Server** | `172.16.25.10/27` | `SW-DC1` (`Ethernet0/1`) | Resolución de nombres interna y corporativa (`kora.com.do`). |
| **DHCP Server** | `172.16.25.11/27` | `SW-DC1` (`Ethernet0/0`) | Asignación dinámica centralizada para todas las VLANs de HQ (`ip helper-address`). |
| **Web Server** | `172.16.25.12/27` | `SW-DC1` (`Ethernet0/2`) | Portal web corporativo (`www.kora.com.do`), publicado vía NAT estática (`131.0.0.3`). |
| **Mail Server** | `172.16.25.13/27` | `SW-DC2` (`Ethernet0/0`) | Servicio de mensajería electrónica corporativa (`@kora.com.do`). |
| **RADIUS / NFS Server** | `172.16.25.14/27` | `SW-DC2` (`Ethernet0/1`) | Autenticación AAA centralizada (FreeRADIUS UDP 1812/1813) y almacenamiento compartido. |
| **Admin / Monitoreo** | `172.16.25.15/27` | `SW-DC2` (`Ethernet0/2`) | Sincronización horaria NTP (UDP 123), Syslog (UDP 514), SNMP (UDP 161) y TFTP (UDP 69). |
