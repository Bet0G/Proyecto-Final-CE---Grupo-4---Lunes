<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:023E8A,100:0096C7&height=180&section=header&text=Kora&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Proyecto%20final%20TI-203%20-%20Grupo%204&descFontSize=18&descAlignY=60)

![Simulador](https://img.shields.io/badge/Simulador-PNETLab-0284C7?style=for-the-badge)
![Enrutamiento](https://img.shields.io/badge/OSPFv2-Multi%C3%A1rea-0D9488?style=for-the-badge)
![Redundancia](https://img.shields.io/badge/HSRP%20v2_%7C_LACP-Rapid%20PVST+-2563EB?style=for-the-badge)
![Seguridad](https://img.shields.io/badge/VPN-GRE%20sobre%20IPsec-4F46E5?style=for-the-badge)
![Servicios](https://img.shields.io/badge/Servicios-AAA%20%7C%20NAT%2FPAT%20%7C%20QoS-0369A1?style=for-the-badge)

</div>

---

## 🏢 Sobre el Proyecto y la Empresa Modelo (`Kora`)

Este repositorio reúne la documentación técnica, topología, estructura y toda configuración del proyecto final de **Conmutación y Enrutamiento (TI-203)** del **Grupo-4** (`Lunes 2-6 | Prof: Onel Pelegrino`).

Para el escenario de red se toma como modelo a **Kora** (`kora.com.do`), una empresa dominicana ficticia dedicada a las ventas multicanal y atención al cliente. El diseño interconecta de forma segura y redundante su sede central en **Santo Domingo (HQ)** con las sucursales de **Santiago** y **La Romana**.

---

## 👥 Equipo de Trabajo

| Integrante | Matrícula | Área Técnica Principal |
| :--- | :---: | :--- |
| Anel Mejia | 2025-2378 | ---------- |
| Sergio E. Cabral | 2025-2343 | --------- |
| Alberto Lorenzo Martinez | 2024-1253 | --- |
| Oscar E. Valois | 2025-2266 | ------ |
| Ian Daliel Ventura | 2025-0672 | ----- |
| Robert A. Reyes Maldonado | 2025-0807 | ---- |



## 🗺️ Topología de Referencia (Estructura)

![Topología de Referencia](./assets/topologia_final.png)

* **Perímetro / ISP:** `R-ISP` con enlaces seriales hacia `R-HQ`, `R-STI` y `R-ROM`.
* **Enlaces WAN:** `Tunnel0` (`R-HQ` ↔ `R-STI`) y `Tunnel1` (`R-HQ` ↔ `R-ROM`) sobre GRE/IPsec.
* **Santo Domingo (HQ):** `R-HQ` → `DSW1-HQ` y `DSW2-HQ` (`Po1` LACP + HSRP) → `ASW1-A` a `ASW6-A` y Centro de Datos (`SW-DC1` / `SW-DC2` con `Po2` LACP).
* **Santiago:** `R-STI` → `DSW1-STI` y `DSW2-STI` (`Po1` LACP + HSRP) → `ASW1-STI` a `ASW4-STI`.
* **La Romana:** `R-ROM` → `SW1-ROM` (Trunk 802.1Q) → `ASW1-ROM` y `ASW2-ROM`.
