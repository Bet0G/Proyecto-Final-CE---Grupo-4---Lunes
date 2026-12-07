# Inventario de Direcciones IP Estáticas y Rangos DHCP — Kora

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Servidores del Data Center, Interfaces de Gestión (`VLAN 99`) y Exclusiones DHCP  

---

## 1. Direccionamiento Estático de Servidores (VLAN 60 — `172.16.25.0/27`)

| Hostname / Función | Dirección IP | Máscara | Gateway (VIP) | DNS Primario |
| :--- | :--- | :--- | :--- | :--- |
| **SRV-DNS** | `172.16.25.10` | `255.255.255.224` | `172.16.25.1` | `172.16.25.10` |
| **SRV-DHCP** | `172.16.25.11` | `255.255.255.224` | `172.16.25.1` | `172.16.25.10` |
| **SRV-WEB** (`www.kora.com.do`) | `172.16.25.12` | `255.255.255.224` | `172.16.25.1` | `172.16.25.10` |
| **SRV-MAIL** | `172.16.25.13` | `255.255.255.224` | `172.16.25.1` | `172.16.25.10` |
| **SRV-RADIUS / NFS** | `172.16.25.14` | `255.255.255.224` | `172.16.25.1` | `172.16.25.10` |
| **SRV-ADMIN** (NTP/Syslog/SNMP/TFTP) | `172.16.25.15` | `255.255.255.224` | `172.16.25.1` | `172.16.25.10` |

---

## 2. Direccionamiento de Administración (`VLAN 99` por Sede)

### Santo Domingo — HQ (`172.16.25.64/26`)
| Equipo | Dirección IP | Equipo | Dirección IP |
| :--- | :--- | :--- | :--- |
| **VIP HSRP Gestión HQ** | `172.16.25.65` | **`ASW4-A`** | `172.16.25.71` |
| **`DSW1-HQ`** | `172.16.25.66` | **`ASW5-A`** | `172.16.25.72` |
| **`DSW2-HQ`** | `172.16.25.67` | **`ASW6-A`** | `172.16.25.73` |
| **`ASW1-A`** | `172.16.25.68` | **`SW-DC1`** | `172.16.25.74` |
| **`ASW2-A`** | `172.16.25.69` | **`SW-DC2`** | `172.16.25.75` |
| **`ASW3-A`** | `172.16.25.70` | — | — |

### Santiago — STI (`172.16.47.0/27`)
| Equipo | Dirección IP | Equipo | Dirección IP |
| :--- | :--- | :--- | :--- |
| **VIP HSRP Gestión STI** | `172.16.47.1` | **`ASW2-STI`** | `172.16.47.5` |
| **`DSW1-STI`** | `172.16.47.2` | **`ASW3-STI`** | `172.16.47.6` |
| **`DSW2-STI`** | `172.16.47.3` | **`ASW4-STI`** | `172.16.47.7` |
| **`ASW1-STI`** | `172.16.47.4` | — | — |

### La Romana — ROM (`172.16.49.160/28`)
| Equipo | Dirección IP | Equipo | Dirección IP |
| :--- | :--- | :--- | :--- |
| **`R-ROM` (`Et0/0.99`)** | `172.16.49.161` | **`ASW1-ROM`** | `172.16.49.163` |
| **`SW1-ROM`** | `172.16.49.162` | **`ASW2-ROM`** | `172.16.49.164` |

---

## 3. Distribución del Servicio DHCP y Exclusiones
* **Santo Domingo (HQ):** Servicio centralizado en `172.16.25.11` alcanzado mediante `ip helper-address 172.16.25.11` en las SVIs de `DSW1-HQ` y `DSW2-HQ` (VLANs `10, 15, 20, 30, 40, 50`), entregando la VIP correspondiente como gateway, DNS `172.16.25.10` y dominio `kora.com.do`.
* **Santiago (STI):** Pools locales configurados en `DSW1-STI` y `DSW2-STI` (`STI-CALL-CENTER`, `STI-VOZ`, `STI-VENTAS`, `STI-ADMINISTRACION`, `STI-TI`, `STI-GESTION`) excluyendo las primeras 10 direcciones de cada subred (`.32.1-10`, `.36.1-10`, `.40.1-10`, `.44.1-10`, `.46.1-10`, `.47.1-10`) y rangos superiores de reserva.
* **La Romana (ROM):** Pools locales configurados en `R-ROM` (`ROM-OFICINA`, `ROM-VENTAS`, `ROM-TI`, `ROM-GESTION`) excluyendo direcciones de infraestructura (`172.16.48.1-10`, `172.16.49.1-10`, `172.16.49.129`, `172.16.49.161-164`) y apuntando al DNS central `172.16.25.10`.
