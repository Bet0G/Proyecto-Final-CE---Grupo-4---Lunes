# Redundancia de Conmutación y Puerta de Enlace (LACP, Rapid PVST+ y HSRPv2) — Kora

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Switches Multicapa (`DSW1/2-HQ`, `DSW1/2-STI`) y Data Center (`SW-DC1/2`)  

---

## 1. Agregación de Enlaces (`EtherChannel LACP` — IEEE 802.1AX)
Para eliminar cuellos de botella entre los switches de distribución y evitar que Spanning Tree bloquee enlaces redundantes, se agruparon tres enlaces físicos en canales lógicos mediante **LACP en modo activo (`mode active`)**:

* **`Port-channel1` (HQ — `DSW1-HQ` ↔ `DSW2-HQ`):** Agrupa `Ethernet3/1`, `Ethernet3/2` y `Ethernet3/3`. Transporta las VLANs `10,15,20,30,40,50,60,99,999` con nativa `999`.
* **`Port-channel2` (Data Center — `SW-DC1` ↔ `SW-DC2`):** Agrupa `Ethernet3/1`, `Ethernet3/2` y `Ethernet3/3`. Transporta las VLANs `60,99,999` con nativa `999`.
* **`Port-channel1` (STI — `DSW1-STI` ↔ `DSW2-STI`):** Agrupa `Ethernet2/1`, `Ethernet2/2` y `Ethernet2/3`. Transporta las VLANs `10,15,20,30,40,99,999` con nativa `999`.

---

## 2. Balanceo y Redundancia de Gateway (`HSRPv2`) y Spanning Tree (`Rapid PVST+`)
Kora implementa **HSRPv2** con apropiación (`preempt`) para respaldar cada dirección IP virtual (`.1`) y distribuye la carga administrativa entre `DSW1` (`.2`) y `DSW2` (`.3`).

### Tabla de Prioridades en Santo Domingo (HQ)
| VLAN | VIP HSRP | Prioridad HSRP (`DSW1` / `DSW2`) | Gateway Activo HSRP | Prioridad STP (`DSW1` / `DSW2`) | Puente Raíz STP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `172.16.0.1` | `100` / `90` | `DSW1-HQ` | `8192` / `4096` | `DSW2-HQ` |
| **15** | `172.16.8.1` | `100` / `90` | `DSW1-HQ` | `8192` / `4096` | `DSW2-HQ` |
| **20** | `172.16.16.1` | `110` / `90` | `DSW1-HQ` | `8192` / `4096` | `DSW2-HQ` |
| **30** | `172.16.20.1` | `110` / `120` | `DSW2-HQ` | `4096` / `8192` | `DSW1-HQ` |
| **40** | `172.16.22.1` | `100` / `110` | `DSW2-HQ` | `4096` / `8192` | `DSW1-HQ` |
| **50** | `172.16.24.1` | `100` / `110` | `DSW2-HQ` | `4096` / `8192` | `DSW1-HQ` |
| **60** | `172.16.25.1` | `120` / `110` | `DSW1-HQ` | `8192` / `4096` | `DSW2-HQ` |
| **99** | `172.16.25.65` | `100` / `110` | `DSW2-HQ` | `4096` / `8192` | `DSW1-HQ` |

### Tabla de Prioridades en Santiago (STI)
| VLAN | VIP HSRP | Prioridad HSRP (`DSW1` / `DSW2`) | Gateway Activo HSRP | Prioridad STP (`DSW1` / `DSW2`) |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `172.16.32.1` | `100` / `110` | `DSW2-STI` | `24576` / `20480` |
| **15** | `172.16.36.1` | `100` / `110` | `DSW2-STI` | `24576` / `24576` |
| **20** | `172.16.40.1` | `110` / `100` | `DSW1-STI` | `28672` / `28672` |
| **30** | `172.16.44.1` | `110` / `100` | `DSW1-STI` | `28672` / `28672` |
| **40** | `172.16.46.1` | `100` / `110` | `DSW2-STI` | `24576` / `20480` |
| **99** | `172.16.47.1` | `100` / `110` | `DSW2-STI` | `24576` / `20480` |
