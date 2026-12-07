# Catálogo Corporativo y Matriz de Asignación de VLANs — Kora

**Empresa:** Kora (`kora.com.do`)  
**Proyecto:** Infraestructura de Red Empresarial Multisede (TI-203 · Grupo 4)  
**Estándar de Etiquetado:** IEEE 802.1Q (VLAN Nativa `999` en toda la infraestructura)  

---

## 1. Catálogo Maestro de VLANs Corporativas

| ID VLAN | Nombre Estándar | Función / Departamento | Sedes Activas | Subred Asociada | Gateway (VIP / Router) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `CALL_CENTER` / `OFICINA` | Agentes de Call Center (HQ/STI) y Oficina General (ROM) | HQ, STI, ROM | HQ: `172.16.0.0/21`<br>STI: `172.16.32.0/22`<br>ROM: `172.16.48.0/24` | HQ: `172.16.0.1`<br>STI: `172.16.32.1`<br>ROM: `172.16.48.1` |
| **15** | `VOZ` | Telefonía IP corporativa (tráfico RTP prioritario) | HQ, STI | HQ: `172.16.8.0/21`<br>STI: `172.16.36.0/22` | HQ: `172.16.8.1`<br>STI: `172.16.36.1` |
| **20** | `VENTAS` | Ejecutivos comerciales y fuerza de ventas | HQ, STI, ROM | HQ: `172.16.16.0/22`<br>STI: `172.16.40.0/22`<br>ROM: `172.16.49.0/25` | HQ: `172.16.16.1`<br>STI: `172.16.40.1`<br>ROM: `172.16.49.1` |
| **30** | `ADMINISTRACION` / `TI` | Administración (HQ/STI) y Departamento de TI (ROM) | HQ, STI, ROM | HQ: `172.16.20.0/23`<br>STI: `172.16.44.0/23`<br>ROM: `172.16.49.128/27` | HQ: `172.16.20.1`<br>STI: `172.16.44.1`<br>ROM: `172.16.49.129` |
| **40** | `GERENCIA_RRHH` / `TI` | Gerencia y RR. HH. (HQ) y Departamento de TI (STI) | HQ, STI | HQ: `172.16.22.0/23`<br>STI: `172.16.46.0/24` | HQ: `172.16.22.1`<br>STI: `172.16.46.1` |
| **50** | `TI` | Departamento de Tecnología e Ingeniería (HQ) | HQ | `172.16.24.0/24` | `172.16.24.1` |
| **60** | `SERVIDORES` | Granja de servidores centralizados (Data Center) | HQ | `172.16.25.0/27` | `172.16.25.1` |
| **99** | `GESTION` | Interfaces SVI de administración remota (SSH/SNMP/Syslog) | HQ, STI, ROM | HQ: `172.16.25.64/26`<br>STI: `172.16.47.0/27`<br>ROM: `172.16.49.160/28` | HQ: `172.16.25.65`<br>STI: `172.16.47.1`<br>ROM: `172.16.49.161` |
| **666** | `ESTACIONAMIENTO` | Aislamiento de puertos físicos inactivos (`shutdown`) | HQ, STI, ROM | Sin direccionamiento IP | — |
| **999** | `NATIVA` | Tráfico sin etiquetar en enlaces troncales `802.1Q` | HQ, STI, ROM | Sin direccionamiento IP | — |

---

## 2. Mapa de Puertos de Acceso y Troncales por Sede

### A. Sede Central Santo Domingo (HQ)
| Switch | Puertos de Acceso (`mode access`) | Enlaces Troncales (`802.1Q` · Nativa `999`) |
| :--- | :--- | :--- |
| **`ASW1-A`** | `Et0/0` (VLAN 10), `Et0/1` (VLAN 10) | `Et1/0` → `DSW1-HQ` \| `Et0/2` → `DSW2-HQ` (Permitidas: `10,15,99,999`) |
| **`ASW2-A`** | `Et0/0` (VLAN 10), `Et0/1` (VLAN 10) | `Et1/1` → `DSW1-HQ` \| `Et0/2` → `DSW2-HQ` (Permitidas: `10,15,99,999`) |
| **`ASW3-A`** | `Et0/0` (VLAN 20), `Et0/1` (VLAN 20) | `Et1/2` → `DSW1-HQ` \| `Et0/2` → `DSW2-HQ` (Permitidas: `20,99,999`) |
| **`ASW4-A`** | `Et0/0` (VLAN 30), `Et0/1` (VLAN 30) | `Et2/2` → `DSW1-HQ` \| `Et0/2` → `DSW2-HQ` (Permitidas: `30,99,999`) |
| **`ASW5-A`** | `Et0/0` (VLAN 40), `Et0/1` (VLAN 40) | `Et2/1` → `DSW1-HQ` \| `Et0/2` → `DSW2-HQ` (Permitidas: `40,99,999`) |
| **`ASW6-A`** | `Et0/0` (VLAN 50), `Et0/1` (VLAN 50) | `Et2/0` → `DSW1-HQ` \| `Et0/2` → `DSW2-HQ` (Permitidas: `50,99,999`) |
| **`SW-DC1`** | `Et0/0` (DHCP), `Et0/1` (DNS), `Et0/2` (WEB) — VLAN 60 | `Po2` (`Et3/1-3`) ↔ `SW-DC2` \| `Et1/3` → `DSW1-HQ` (Permitidas: `60,99,999`) |
| **`SW-DC2`** | `Et0/0` (MAIL), `Et0/1` (RADIUS), `Et0/2` (ADMIN) — VLAN 60 | `Po2` (`Et3/1-3`) ↔ `SW-DC1` \| `Et2/3` → `DSW2-HQ` (Permitidas: `60,99,999`) |

### B. Sucursal Santiago (STI)
| Switch | Puertos de Acceso (`mode access`) | Enlaces Troncales (`802.1Q` · Nativa `999`) |
| :--- | :--- | :--- |
| **`ASW1-STI`** | `Et0/0` (VLAN 10), `Et0/1` (VLAN 10) | `Et1/0` → `DSW1-STI` \| `Et0/2` → `DSW2-STI` (Permitidas: `10,99,999`) |
| **`ASW2-STI`** | `Et0/0` (VLAN 20), `Et0/1` (VLAN 20) | `Et1/1` → `DSW1-STI` \| `Et0/2` → `DSW2-STI` (Permitidas: `20,99,999`) |
| **`ASW3-STI`** | `Et0/0` (VLAN 30), `Et0/1` (VLAN 30) | `Et0/2` → `DSW1-STI` \| `Et1/2` → `DSW2-STI` (Permitidas: `30,99,999`) |
| **`ASW4-STI`** | `Et0/0` (VLAN 40), `Et0/1` (VLAN 40) | `Et0/2` → `DSW1-STI` \| `Et1/3` → `DSW2-STI` (Permitidas: `40,99,999`) |

### C. Sucursal La Romana (ROM)
| Switch / Router | Puertos de Acceso / Subinterfaces | Enlaces Troncales (`802.1Q` · Nativa `999`) |
| :--- | :--- | :--- |
| **`R-ROM`** | Subinterfaces `Et0/0.10`, `Et0/0.20`, `Et0/0.30`, `Et0/0.99`, `Et0/0.999` | `Et0/0` ↔ `SW1-ROM (Et0/0)` (Encapsulación `dot1Q`) |
| **`SW1-ROM`** | Agregación Capa 2 (sin puertos de usuario) | `Et0/0` (hacia `R-ROM`), `Et0/1` (hacia `ASW1-ROM`), `Et0/2` (hacia `ASW2-ROM`): `10,20,30,99,999` |
| **`ASW1-ROM`** | `Et0/0` (VLAN 10), `Et0/2` (VLAN 20) | `Et0/1` ↔ `SW1-ROM (Et0/1)` (Permitidas: `10,20,30,99,999`) |
| **`ASW2-ROM`** | `Et0/0` (VLAN 30), `Et0/1` (VLAN 10) | `Et0/2` ↔ `SW1-ROM (Et0/2)` (Permitidas: `10,20,30,99,999`) |
