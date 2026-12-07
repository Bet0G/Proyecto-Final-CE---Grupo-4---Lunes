# Política de Calidad de Servicio (QoS), Monitoreo y Respaldos — Kora

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Infraestructura multisede y Centro de Datos de Santo Domingo (`172.16.25.0/27`)  
**Dominio:** Priorización de Voz, Supervisión Centralizada y Continuidad Operativa  

---

## 1. Política de Calidad de Servicio (QoS) para Telefonía IP
Dado que la operación del Call Center constituye el núcleo de negocio de Kora, el tráfico de voz (**VLAN 15**) recibe prioridad estricta sobre el tráfico de datos:

* **Clasificación y Marcado en el Borde:** Los puertos de acceso confían en el marcado **DSCP EF (46 — Expedited Forwarding)** generado por los teléfonos IP corporativos.
* **Cola de Baja Latencia (LLQ):** En los enlaces WAN de borde se asigna una cola de prioridad estricta (**LLQ**) para paquetes marcados con DSCP EF, garantizando latencia mínima, bajo *jitter* y cero pérdida de paquetes, mientras que los datos administrativos y de ventas se gestionan mediante **CBWFQ**.
* **Visibilidad sobre Túneles Cifrados:** En `R-HQ-SDO` se habilita `qos pre-classify` dentro de `Tunnel0` y `Tunnel1` para que el router clasifique el tráfico por sus cabeceras internas antes de aplicar el encapsulado IPsec.

## 2. Política de Sincronización Horaria y Auditoría (`NTP` y `Syslog`)
* **Sincronización Horaria (`NTP`):** Todos los routers y switches sincronizan su reloj interno contra el servidor central `172.16.25.15` (UDP `123`) bajo zona horaria `AST -4 0`, asegurando correlación exacta de eventos en auditorías forenses.
* **Registro Centralizado de Eventos (`Syslog`):** Todos los dispositivos envían notificaciones y alertas de seguridad (violaciones de ACL, cambios de estado de interfaz y eventos AAA) hacia `172.16.25.15` (UDP `514`) utilizando su interfaz de administración (`Vlan99`) como origen.

## 3. Política de Supervisión y Respaldos (`SNMP`, `TFTP` y Automatización)
* **Monitoreo Centralizado (`SNMP`):** Los dispositivos habilitan el agente SNMP en modo solo lectura (`RO`) protegido por `ACL-SNMP`, autorizando consultas únicamente desde `172.16.25.15` (UDP `161`) y documentando ubicación física (`snmp-server location`).
* **Respaldo de Configuraciones (`TFTP` y Python):**
  * Todo cambio validado en laboratorio o producción debe guardarse en memoria no volátil (`write memory`) y respaldarse en el servidor **TFTP** (`172.16.25.15`, UDP `69`).
  * Se emplean scripts de automatización en **Python (Netmiko)** ejecutados desde la red autorizada de TI para consultar estados operativos y extraer copias de respaldo periódicas de manera centralizada.
* **Virtualización del Centro de Datos:** Los servicios críticos (DNS, DHCP, Web, Correo, RADIUS/NFS y Monitoreo) se proyectan sobre máquinas virtuales aisladas en un entorno hipervisor redundante conectado a la **VLAN 60**, facilitando instantáneas (*snapshots*), recuperación ante desastres y escalabilidad.
