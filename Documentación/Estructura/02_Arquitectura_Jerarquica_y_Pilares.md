# Arquitectura Jerárquica de Red y Pilares de Diseño — Kora

**Proyecto:** Infraestructura de Red Empresarial Multisede (TI-203 · Grupo 4)  
**Enfoque de Diseño:** Metodología Descendente (*Top-Down Network Design*)  

---

## 1. Modelo Jerárquico Adaptado por Sede
La arquitectura de red de **Kora** abandona los diseños planos para adoptar un **modelo jerárquico modular**, dimensionado según la densidad de usuarios y el impacto financiero ante una posible falla en cada localidad:

1. **Sede Central Santo Domingo (HQ) — Núcleo Colapsado (*Collapsed Core*):**
   * **Capas Núcleo + Distribución (`DSW1-HQ` y `DSW2-HQ`):** Se unifican en dos switches multicapa de alto rendimiento interconectados mediante un **EtherChannel LACP de 3 enlaces (`Port-channel1`)**. Esto elimina el costo de una capa de núcleo independiente sin sacrificar redundancia ni velocidad de convergencia.
   * **Capa de Acceso (`ASW1-A` a `ASW6-A` y `SW-DC1`/`SW-DC2`):** Cada switch de acceso posee doble enlace ascendente (*dual-homed*) hacia ambos switches de distribución, mientras que el centro de datos (`SW-DC1` y `SW-DC2`) cuenta con su propio EtherChannel (`Port-channel2`) para respaldar los 6 servidores críticos.
   * **Borde WAN (`R-HQ-SDO`):** Actúa como concentrador (*Hub*) de los túneles cifrados IPsec hacia las sucursales, router de borde hacia el ISP y punto centralizado de salida a Internet mediante PAT.

2. **Sucursal Santiago (STI) — Núcleo Colapsado Redundante:**
   * Replica el esquema de alta disponibilidad de HQ con dos switches multicapa (`DSW1-STI` y `DSW2-STI` unidos por `Port-channel1`), cuatro switches de acceso (`ASW1-STI` a `ASW4-STI`) con doble uplink y un router de borde (`R-STI`) conectado al túnel VPN hacia HQ y salida directa a Internet.

3. **Sucursal La Romana (ROM) — Modelo Compacto (*Router-on-a-Stick*):**
   * Diseñada como **plantilla estándar de expansión** para futuras sedes medianas (Puerto Plata y Barahona). Utiliza un router de borde (`R-ROM`) con subinterfaces `802.1Q` para enrutar entre VLANs, un switch de distribución (`SW1-ROM`) y dos switches de acceso (`ASW1-ROM` y `ASW2-ROM`), optimizando la inversión inicial sin perder segmentación ni seguridad.

---

## 2. Los Cinco Pilares Arquitectónicos de Kora

| Pilar | Requerimiento de Negocio | Implementación Técnica en Kora |
| :--- | :--- | :--- |
| **1. Escalabilidad** | Crecer un 40 % en 5 años y sumar dos nuevas sucursales sin rediseñar la red. | Direccionamiento VLSM sobre `172.16.0.0/16`, bloques contiguos resumibles por sede en OSPF multiárea y plantilla modular en La Romana. |
| **2. Redundancia** | Garantizar continuidad operativa en call center y servicios centrales ante fallas de hardware o enlaces. | HSRP v2 con balanceo de carga por VLAN, EtherChannel LACP, Rapid PVST+, doble uplink en acceso y túneles GRE/IPsec de respaldo. |
| **3. Seguridad** | Proteger los datos corporativos, la gestión de equipos y mitigar ataques internos o externos. | SSHv2, AAA centralizado con RADIUS + fallback local, ACL nombradas, Port-Security sticky, DHCP Snooping, DAI, BPDU/Root Guard y VLAN 999/666. |
| **4. Calidad de Servicio (QoS)** | Asegurar llamadas claras y sin latencia ni jitter para los agentes del call center. | Clasificación de tráfico RTP de voz, marcado DSCP EF (46), confianza en puertos de acceso y colas de baja latencia (LLQ) con `qos pre-classify`. |
| **5. Administrabilidad** | Facilitar el monitoreo, la auditoría forense y la recuperación rápida ante incidentes. | Red aislada de gestión (`VLAN 99`), sincronización horaria NTP, Syslog centralizado, SNMP, respaldos TFTP y automatización con Python. |
