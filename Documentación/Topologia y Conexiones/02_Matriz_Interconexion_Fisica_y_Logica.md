# Matriz de Interconexión Física y Lógica — Kora

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Enlaces Seriales WAN, Túneles VPN, Enlaces Punto a Punto L3, EtherChannels y Troncales  

---

## 1. Enlaces WAN Públicos (Underlay hacia `R-ISP`)

| Enlace | Equipo Local (Interfaz / IP) | Equipo Remoto (Interfaz / IP) | Subred | Encapsulación / Medio |
| :--- | :--- | :--- | :--- | :--- |
| **WAN Santo Domingo** | `R-HQ-SDO` (`Serial1/0` · `131.0.0.2`) | `R-ISP` (`Serial1/0` · `131.0.0.1`) | `131.0.0.0/29` | Serial HDLC / PPP (DCE en ISP) |
| **WAN Santiago** | `R-STI` (`Serial1/0` · `131.0.0.10`) | `R-ISP` (`Serial2/0` · `131.0.0.9`) | `131.0.0.8/30` | Serial HDLC / PPP |
| **WAN La Romana** | `R-ROM` (`Serial1/0` · `131.0.0.14`) | `R-ISP` (`Serial3/0` · `131.0.0.13`) | `131.0.0.12/30` | Serial HDLC / PPP (DCE en ISP) |

---

## 2. Túneles Lógicos Cifrados (Overlay GRE sobre IPsec)

| Interfaz Túnel | Origen (Tunnel Source) | Destino (Tunnel Destination) | Direccionamiento Túnel | Perfil IPsec |
| :--- | :--- | :--- | :--- | :--- |
| **`Tunnel0` (HQ ↔ STI)** | `R-HQ-SDO` (`131.0.0.2`) ↔ `R-STI` (`131.0.0.10`) | `131.0.0.10` ↔ `131.0.0.2` | `172.16.255.1` ↔ `172.16.255.2` (`/30`) | `VPN-HQ` / `VPN-STI` |
| **`Tunnel1` (HQ ↔ ROM)** | `R-HQ-SDO` (`131.0.0.2`) ↔ `R-ROM` (`131.0.0.14`) | `131.0.0.14` ↔ `131.0.0.2` | `172.16.255.5` ↔ `172.16.255.6` (`/30`) | `VPN-HQ` / `VPN-ROM` |

---

## 3. Enlaces Enrutados Capa 3 (Borde ↔ Distribución)

| Sede | Equipo A (Interfaz / IP) | Equipo B (Interfaz / IP) | Subred | Área OSPF |
| :--- | :--- | :--- | :--- | :--- |
| **HQ** | `R-HQ-SDO` (`Ethernet0/0` · `172.16.31.249`) | `DSW1-HQ` (`Ethernet0/0` · `172.16.31.250`) | `172.16.31.248/30` | Área 2 (`point-to-point`) |
| **HQ** | `R-HQ-SDO` (`Ethernet0/1` · `172.16.31.253`) | `DSW2-HQ` (`Ethernet0/1` · `172.16.31.254`) | `172.16.31.252/30` | Área 2 (`point-to-point`) |
| **STI** | `R-STI` (`Ethernet0/0` · `172.16.47.249`) | `DSW1-STI` (`Ethernet0/0` · `172.16.47.250`) | `172.16.47.248/30` | Área 1 (`point-to-point`) |
| **STI** | `R-STI` (`Ethernet0/1` · `172.16.47.253`) | `DSW2-STI` (`Ethernet0/1` · `172.16.47.254`) | `172.16.47.252/30` | Área 1 (`point-to-point`) |

---

## 4. Agregación de Enlaces (EtherChannel LACP) y Troncales Principales

| Sede | Grupo Lógico | Equipos Interconectados | Puertos Miembros | Protocolo / Modo | VLANs Permitidas (`Nativa 999`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HQ** | `Port-channel1` | `DSW1-HQ` ↔ `DSW2-HQ` | `Et3/1`, `Et3/2`, `Et3/3` | LACP (`active`) | `10,15,20,30,40,50,60,99,999` |
| **HQ (DC)** | `Port-channel2` | `SW-DC1` ↔ `SW-DC2` | `Et3/1`, `Et3/2`, `Et3/3` | LACP (`active`) | `60,99,999` |
| **STI** | `Port-channel1` | `DSW1-STI` ↔ `DSW2-STI` | `Et2/1`, `Et2/2`, `Et2/3` | LACP (`active`) | `10,15,20,30,40,99,999` |

### Enlaces Troncales hacia Switches de Acceso (`802.1Q`, Nativa `999`)
* **Santo Domingo (HQ):**
  * `ASW1-A`: `Et1/0` ↔ `DSW1-HQ (Et1/0)` | `Et0/2` ↔ `DSW2-HQ (Et1/0)` (VLANs `10,15,99,999`).
  * `ASW2-A`: `Et1/1` ↔ `DSW1-HQ (Et1/1)` | `Et0/2` ↔ `DSW2-HQ (Et1/1)` (VLANs `10,15,99,999`).
  * `ASW3-A`: `Et1/2` ↔ `DSW1-HQ (Et1/2)` | `Et0/2` ↔ `DSW2-HQ (Et1/2)` (VLANs `20,99,999`).
  * `ASW4-A`: `Et2/2` ↔ `DSW1-HQ (Et2/2)` | `Et0/2` ↔ `DSW2-HQ (Et2/2)` (VLANs `30,99,999`).
  * `ASW5-A`: `Et2/1` ↔ `DSW1-HQ (Et2/1)` | `Et0/2` ↔ `DSW2-HQ (Et2/1)` (VLANs `40,99,999`).
  * `ASW6-A`: `Et2/0` ↔ `DSW1-HQ (Et2/0)` | `Et0/2` ↔ `DSW2-HQ (Et2/0)` (VLANs `50,99,999`).
  * `SW-DC1`: `Et1/3` ↔ `DSW1-HQ (Et1/3)` | `SW-DC2`: `Et2/3` ↔ `DSW2-HQ (Et2/3)` (VLANs `60,99,999`).
* **Santiago (STI):**
  * `ASW1-STI`: `Et1/0` ↔ `DSW1-STI (Et1/0)` | `Et0/2` ↔ `DSW2-STI (Et1/0)` (VLANs `10,99,999`).
  * `ASW2-STI`: `Et1/1` ↔ `DSW1-STI (Et1/1)` | `Et0/2` ↔ `DSW2-STI (Et1/1)` (VLANs `20,99,999`).
  * `ASW3-STI`: `Et0/2` ↔ `DSW1-STI (Et1/2)` | `Et1/2` ↔ `DSW2-STI (Et1/2)` (VLANs `30,99,999`).
  * `ASW4-STI`: `Et0/2` ↔ `DSW1-STI (Et1/3)` | `Et1/3` ↔ `DSW2-STI (Et1/3)` (VLANs `40,99,999`).
* **La Romana (ROM):**
  * `R-ROM (Et0/0)` ↔ `SW1-ROM (Et0/0)` (Subinterfaces `.10, .20, .30, .99, .999`).
  * `SW1-ROM (Et0/1)` ↔ `ASW1-ROM (Et0/1)` | `SW1-ROM (Et0/2)` ↔ `ASW2-ROM (Et0/2)` (VLANs `10,20,30,99,999`).
