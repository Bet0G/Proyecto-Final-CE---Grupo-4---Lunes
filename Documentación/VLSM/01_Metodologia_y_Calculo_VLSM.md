# Metodología de Dimensionamiento y Cálculo VLSM — Kora

**Empresa:** Kora (`kora.com.do`)  
**Proyecto:** Infraestructura de Red Empresarial Multisede (TI-203 · Grupo 4)  
**Bloque Privado Asignado:** `172.16.0.0/16` (65,536 direcciones totales)  

---

## 1. Criterio Matemático de Escalabilidad (+40 % a 5 Años)
Para garantizar que la infraestructura de **Kora** soporte el crecimiento proyectado de **3,400 a 4,760 colaboradores** en un horizonte de cinco años sin requerir reconfiguraciones de direccionamiento, cada subred se dimensionó aplicando la siguiente fórmula:

$$\text{Demanda Proyectada} = \lceil 1.4 \times N_{\text{actual}} \rceil + \text{Reserva de Infraestructura}$$

* **Selección de Máscara:** Se determina el menor exponente $h$ tal que $2^h - 2 \ge \text{Demanda Proyectada}$, estableciendo el prefijo de red como $\text{Prefijo} = 32 - h$.
* **Ordenamiento Descendente:** Las subredes se asignan estrictamente de mayor a menor capacidad respetando fronteras binarias exactas para eliminar la fragmentación de espacio y permitir sumarización de rutas en **OSPFv2**.
* **Reservas por Subred:**
  * **Sedes con Redundancia L3 (Santo Domingo y Santiago):** Se reservan las primeras 3 direcciones útiles de cada VLAN: `.1` para la IP Virtual (**VIP** de HSRPv2), `.2` para `DSW1` y `.3` para `DSW2`, además de las primeras direcciones (`1–10`) excluidas de DHCP.
  * **Sucursal Compacta (La Romana):** Se reserva `.1` (o primera IP útil del bloque) para la subinterfaz correspondiente en `R-ROM`.

---

## 2. Bloques Sumarizados por Sede (Jerarquía de Enrutamiento)

| Sede / Propósito | Bloque Sumarizado | Máscara | Rango Total Cubierto | Área OSPF / Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Santo Domingo (HQ)** | `172.16.0.0/19` | `255.255.224.0` | `172.16.0.0` – `172.16.31.255` | Área 2 (Sede Central, DC y enlaces L3) |
| **Santiago (STI)** | `172.16.32.0/20` | `255.255.240.0` | `172.16.32.0` – `172.16.47.255` | Área 1 (Sucursal Norte y enlaces L3) |
| **La Romana (ROM)** | `172.16.48.0/23` | `255.255.254.0` | `172.16.48.0` – `172.16.49.255` | Área 2 (`area 2 range 172.16.48.0 255.255.254.0`) |
| **Túneles VPN (Overlay)** | `172.16.255.0/29` | `255.255.255.248` | `172.16.255.0` – `172.16.255.7` | Área 0 Backbone (`Tunnel0` y `Tunnel1`) |
| **WAN Pública (Underlay)** | `131.0.0.0/27` | `255.255.255.224` | `131.0.0.0` – `131.0.0.31` | Enlaces seriales con `R-ISP` y NAT Web |
