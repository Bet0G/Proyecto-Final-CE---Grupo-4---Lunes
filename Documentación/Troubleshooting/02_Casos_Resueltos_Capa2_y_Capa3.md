# Bitácora de Incidentes Resueltos: Conmutación y Enrutamiento (Capas 1–3)

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Switches de Acceso/Distribución y Routers de Borde (HQ, Santiago y La Romana)  

---

## Caso 01: Estación de Ventas en HQ sin asignación de dirección IP por DHCP
* **Equipo(s) involucrado(s):** `ASW3-A` (`Ethernet0/0`) y `DSW1-HQ` (`Vlan20`)
* **Síntoma:** La estación de trabajo de Ventas conectada en `ASW3-A` no recibía dirección IP dinámica al ejecutar `ip dhcp`, obteniendo una dirección APIPA (`169.254.x.x`), mientras que los usuarios de Call Center (`VLAN 10`) funcionaban correctamente.
* **Diagnóstico:** En `ASW3-A` se ejecutó `show vlan brief` y `show interfaces trunk`, confirmando que `Ethernet0/0` pertenecía a `VLAN 20` y los enlaces ascendentes (`Et0/2` y `Et1/2`) transportaban dicha VLAN. Al revisar `show running-config interface Vlan20` en `DSW1-HQ`, se detectó que la interfaz virtual carecía de la directiva de retransmisión hacia el servidor DHCP del Data Center.
* **Causa Raíz:** Ausencia del comando `ip helper-address 172.16.25.11` en la SVI `Vlan20` de `DSW1-HQ`, impidiendo reenviar en formato unicast los paquetes broadcast `DHCP Discover`.
* **Solución Aplicada:** Se configuró `ip helper-address 172.16.25.11` dentro de `interface Vlan20` en `DSW1-HQ`.
* **Verificación:** Al solicitar IP en la terminal de Ventas (`ip dhcp`), el host completó el ciclo DORA recibiendo `172.16.16.11/22`, puerta de enlace `172.16.16.1` y DNS `172.16.25.10`, validando conectividad con `ping 172.16.25.10`.

---

## Caso 02: Degradación de ancho de banda en el EtherChannel entre switches de distribución de HQ
* **Equipo(s) involucrado(s):** `DSW1-HQ` y `DSW2-HQ` (`Port-channel1` / `Ethernet3/1–3`)
* **Síntoma:** Durante pruebas de transferencia hacia el centro de datos, el enlace inter-switch entre `DSW1-HQ` y `DSW2-HQ` operaba con menor capacidad agregada de la esperada.
* **Diagnóstico:** Al ejecutar `show etherchannel summary` en `DSW1-HQ`, el grupo `Port-channel1` mostraba las interfaces `Ethernet3/1` y `Ethernet3/2` empaquetadas (`P`), pero `Ethernet3/3` aparecía en estado `I` (*stand-alone* / individual). Al comparar `show running-config interface Ethernet3/3` en ambos equipos, se observó una diferencia en las VLANs permitidas del troncal.
* **Causa Raíz:** Inconsistencia en la lista `switchport trunk allowed vlan` de la interfaz `Ethernet3/3` en `DSW2-HQ`, lo que impedía que el protocolo LACP la integrara al canal lógico.
* **Solución Aplicada:** Se homologó `switchport trunk allowed vlan 10,15,20,30,40,50,60,99,999` en `Ethernet3/3` de `DSW2-HQ` para igualarla con `Port-channel1`.
* **Verificación:** `show etherchannel summary` confirmó `Port-channel1` en estado `SU` con los tres puertos miembros (`Et3/1`, `Et3/2`, `Et3/3`) activos con bandera `P`.

---

## Caso 03: Puerto de acceso deshabilitado (`err-disabled`) en La Romana por conexión no autorizada
* **Equipo(s) involucrado(s):** `ASW1-ROM` (`Ethernet0/0`)
* **Síntoma:** Una estación de trabajo de Oficina General (`VLAN 10`) en La Romana perdió conectividad total y su interfaz en el switch aparecía caída.
* **Diagnóstico:** Al ejecutar `show interfaces Ethernet0/0 status` y `show logging` en `ASW1-ROM`, se constató que el puerto estaba en estado `err-disabled` tras dispararse la protección `BPDU Guard` al conectarse un pequeño switch no gestionado en el puesto del usuario.
* **Causa Raíz:** Recepción de tramas BPDU en un puerto configurado con `spanning-tree portfast edge` y `spanning-tree bpduguard enable`.
* **Solución Aplicada:** Se desconectó el switch no autorizado, se reconectó únicamente la estación corporativa y se reinició administrativamente el puerto (`shutdown` seguido de `no shutdown` en `Ethernet0/0`).
* **Verificación:** El puerto regresó a estado `connected` en `VLAN 10`, validando su dirección MAC mediante `show port-security interface Ethernet0/0` y restableciendo la comunicación con `172.16.48.1`.

---

## Caso 04: Pérdida de adyacencia OSPF y rutas intersede entre Santiago y Santo Domingo
* **Equipo(s) involucrado(s):** `R-STI` y `R-HQ-SDO` (`Tunnel0`)
* **Síntoma:** Las estaciones de Santiago (`172.16.32.0/22`) no lograban alcanzar los servidores internos de Santo Domingo (`172.16.25.0/27`), aunque sí navegaban hacia Internet.
* **Diagnóstico:** En `R-STI` se ejecutó `show ip route ospf` y `show ip ospf neighbor`, observando ausencia de vecindad con `1.1.1.1` (`R-HQ-SDO`) sobre `Tunnel0`. Al inspeccionar `show running-config interface Tunnel0` en ambos routers, se detectó una diferencia en el identificador/clave MD5 de OSPF.
* **Causa Raíz:** Discrepancia en la autenticación `ip ospf message-digest-key 1 md5` de `Tunnel0` en `R-STI`, impidiendo que los paquetes *Hello* formaran adyacencia `FULL`.
* **Solución Aplicada:** Se corrigió la clave MD5 en `interface Tunnel0` de `R-STI` para hacerla coincidir exactamente con `R-HQ-SDO`.
* **Verificación:** `show ip ospf neighbor` mostró el estado `FULL` sobre `Tunnel0`, `show ip route ospf` incorporó las rutas interárea de HQ y se restableció el `ping` hacia `172.16.25.10` y `172.16.25.12`.
