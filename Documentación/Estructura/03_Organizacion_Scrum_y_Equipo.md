# Organización del Equipo y Marco de Trabajo Ágil (Scrum)

**Asignatura:** Conmutación y Enrutamiento (ENSA / TI-203) — Instituto Tecnológico de las Américas (ITLA)  
**Product Owner:** Profesor Onel Luis Pelegrino  
**Equipo de Ingeniería:** Grupo 4 — Integradora de Redes Kora  

---

## 1. Estructura de Roles del Equipo Scrum

| Integrante | Matrícula | Rol Scrum / Técnico | Dominio Principal | Dominio Cruzado de Respaldo |
| :--- | :--- | :--- | :--- | :--- |
| **Anel Mejia** | `2025-2378` | Scrum Master e Ingeniero de Integración | Gestión ágil, tablero, integración y documentación | Resolución de problemas por capas |
| **Sergio E. Cabral** | `2025-2343` | Arquitecto de Red | Plan VLSM (+40 %), diseño jerárquico y diagramas L2/L3 | Conmutación y direccionamiento |
| **Alberto Lorenzo Martinez** | `2024-1253` | Ingeniero de Enrutamiento y WAN | OSPFv2 multiárea, WAN, NAT/PAT y túneles GRE/IPsec | Infraestructura de borde y seguridad |
| **Oscar E. Valois** | `2025-2266` | Ingeniero de Servicios y Monitoreo | DNS, DHCP, Web, Correo, RADIUS/NFS, NTP, Syslog, SNMP, TFTP, QoS y Python | Enrutamiento y conectividad intersede |
| **Ian Daliel Ventura** | `2025-0672` | Ingeniero de Conmutación y Redundancia | VLANs, troncales 802.1Q, EtherChannel LACP, Rapid PVST+ y HSRPv2 | Enrutamiento inter-VLAN y OSPF |
| **Robert A. Reyes Maldonado** | `2025-0807` | Ingeniero de Ciberseguridad | Endurecimiento SSHv2, AAA/RADIUS, Port-Security, DHCP Snooping, DAI y ACLs | Servicios de red y monitoreo |

---

## 2. Planificación de Sprints e Incrementos Entregados

| Sprint | Enfoque del Sprint | Incrementos Técnicos Completados |
| :--- | :--- | :--- |
| **Sprint 0** | Arranque y Definición | Identidad corporativa de Kora (`kora.com.do`), asignación de roles, tablero Kanban y Product Backlog. |
| **Sprint 1** | Diseño y Capa 2 | Cálculo VLSM con 40 % de crecimiento, topología física en PNETLab, VLANs departamentales, troncales `802.1Q`, EtherChannel LACP y Rapid PVST+. |
| **Sprint 2** | Capa 3 y Salida a Internet | Enrutamiento inter-VLAN, HSRPv2 con balanceo por VLAN, OSPFv2 multiárea, router ISP simulado y NAT/PAT en bordes. |
| **Sprint 3** | WAN Segura y Servicios | Túneles GRE sobre IPsec (AES-256 / DH14), despliegue de servidores DNS, DHCP (`ip helper-address`), Web, Correo, RADIUS/NFS y autenticación AAA. |
| **Sprint 4** | Seguridad, Operación y Cierre | Controles L2 (Port-Security, Snooping, DAI), ACLs nombradas, diseño QoS, NTP/Syslog/SNMP/TFTP, script Python, informe APA 7 y cotización. |

---

## 3. Ceremonias y Definición de Hecho (*Definition of Done*)
* **Ceremonias ejecutadas:** *Sprint Planning* (desglose de historias de usuario en tareas), *Daily Scrum* (seguimiento de avances y bloqueos), *Sprint Review* (revisión de incrementos funcionales) y *Sprint Retrospective* (mejora continua de configuraciones).
* **Criterio de terminado:** Toda historia de usuario se considera completada únicamente cuando su configuración está operativa en PNETLab, guardada en memoria no volátil (`write memory`), validada con comandos `show` / `ping` / `traceroute` y auditada por un segundo integrante del equipo[cite: 37, 38, 46, 47].
