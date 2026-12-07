# Política de Seguridad de Capa 2 y Control de Acceso Físico — Kora

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Todos los switches de acceso y distribución (Santo Domingo, Santiago y La Romana)  
**Dominio:** Mitigación de Amenazas L2, Estabilidad STP y Protección de Puertos  

---

## 1. Control de Acceso en Puertos de Usuario (`Port-Security`)
Todo puerto asignado a estaciones de trabajo, agentes de call center o servidores debe protegerse contra conexiones no autorizadas y ataques de inundación de tabla CAM (*MAC Flooding*):

* **Modo fijo de acceso:** Todos los puertos finales se configuran explícitamente en `switchport mode access` con negociación dinámica desactivada (`switchport nonegotiate`).
* **Aprendizaje dinámico persistente:** Se habilita `switchport port-security mac-address sticky` con un límite máximo de **2 direcciones MAC** por puerto (`maximum 2`) para soportar la conexión simultánea de teléfono IP y estación de trabajo.
* **Acción ante violación:** Se establece `violation restrict` para descartar tramas provenientes de direcciones MAC no autorizadas, mantener el puerto operativo para el equipo legítimo e incrementar los contadores de auditoría.

## 2. Prevención de Ataques de VLAN (*VLAN Hopping*)
Para evitar el salto no autorizado entre segmentos departamentales mediante etiquetas dobles o negociación DTP:

* **VLAN Nativa Dedicada:** La **VLAN 999** se define como VLAN nativa (`switchport trunk native vlan 999`) en todos los enlaces troncales `802.1Q`, sin puertos de usuario asignados a ella.
* **Listas Explícitas en Troncales:** Ningún enlace troncal permite el paso indiscriminado de todas las VLANs; se configura `switchport trunk allowed vlan` únicamente con los identificadores requeridos en cada enlace.
* **Aislamiento de Puertos Inactivos:** Todo puerto físico sin utilizar se asigna a la **VLAN 666 (`ESTACIONAMIENTO`)**, en modo acceso, con `nonegotiate` y administrativamente apagado (`shutdown`).

## 3. Mitigación de Suplantación DHCP y Envenenamiento ARP
Para neutralizar servidores DHCP falsos (*DHCP Rogue*), agotamiento de direcciones (*DHCP Starvation*) y ataques *Man-in-the-Middle* por ARP (*ARP Spoofing*):

* **DHCP Snooping:** Se activa por VLAN de usuarios (`ip dhcp snooping vlan ...`) deshabilitando la inserción de opción 82 (`no ip dhcp snooping information option`). Únicamente los enlaces ascendentes hacia switches de distribución o routers se marcan como confiables (`ip dhcp snooping trust`), aplicando límite de tasa (`limit rate 15`) en puertos de acceso.
* **Inspección Dinámica de ARP (DAI):** Se habilita `ip arp inspection vlan ...` validando las tramas ARP contra la tabla de enlaces (*binding table*) generada por DHCP Snooping en puertos no confiables, manteniendo `ip arp inspection trust` solo en troncales ascendentes.

## 4. Protección de Topología Spanning Tree (`Rapid PVST+`)
* **PortFast en Borde:** Los puertos de acceso emplean `spanning-tree portfast edge` para evitar retrasos de convergencia al conectar terminales.
* **BPDU Guard:** Todo puerto de acceso incorpora `spanning-tree bpduguard enable` para deshabilitar automáticamente (`err-disabled`) cualquier puerto donde se conecte un switch no autorizado que emita tramas BPDU.
* **Root Guard:** Se aplica `spanning-tree guard root` en los puertos descendentes de los switches de distribución hacia acceso para impedir que un equipo externo asuma el rol de puente raíz (*Root Bridge*).
