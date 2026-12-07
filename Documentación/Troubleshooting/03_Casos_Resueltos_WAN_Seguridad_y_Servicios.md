# Bitácora de Incidentes Resueltos: VPN, NAT, Seguridad y Servicios

**Empresa:** Kora (`kora.com.do`)  
**Alcance:** Túneles IPsec, Traducción NAT/PAT, Control de Acceso (`ACLs` / `RADIUS`) y Servidores DC  

---

## Caso 05: Tráfico interno entre La Romana y HQ sometido por error a traducción NAT
* **Equipo(s) involucrado(s):** `R-ROM` (`Serial1/0` y `Tunnel1`)
* **Síntoma:** Los equipos de La Romana (`172.16.48.0/24`) tenían salida a Internet, pero las sesiones hacia los servidores de Santo Domingo llegaban traducidas con la IP pública `131.0.0.14` o fallaban al establecer sesión interna.
* **Diagnóstico:** Al ejecutar `show ip nat translations` en `R-ROM`, se observó que las conexiones dirigidas a `172.16.25.12` estaban siendo traducidas por PAT en `Serial1/0` en lugar de viajar sin traducción por `Tunnel1`.
* **Causa Raíz:** La lista de acceso `NAT-ROM` permitía traducir todo el tráfico saliente sin excluir previamente los destinos privados corporativos `172.16.0.0/16`.
* **Solución Aplicada:** Se añadió la sentencia `deny ip 172.16.48.0 0.0.1.255 172.16.0.0 0.0.255.255` al inicio de `ip access-list extended NAT-ROM` en `R-ROM` y se limpiaron las traducciones activas (`clear ip nat translation *`).
* **Verificación:** `show crypto ipsec sa` confirmó incremento en los paquetes encapsulados y descifrados (`encaps/decaps`) de `Tunnel1` hacia `131.0.0.2`, manteniendo las direcciones IP privadas de extremo a extremo.

---

## Caso 06: Rechazo de administración SSH desde estación de TI en La Romana
* **Equipo(s) involucrado(s):** `R-ROM` y `SW1-ROM` (`line vty 0 4` / `ACL-VTY`)
* **Síntoma:** Un administrador conectado en la `VLAN 30` de TI en La Romana (`172.16.49.135/27`) recibía rechazo inmediato (`Connection refused`) al intentar iniciar sesión SSH en `R-ROM` (`172.16.49.161`).
* **Diagnóstico:** Al revisar `show access-lists ACL-VTY` en `R-ROM`, se comprobó que la lista estándar permitía únicamente las subredes de TI y Gestión de HQ (`172.16.24.0/24`, `172.16.25.64/26`) y Santiago (`172.16.46.0/24`, `172.16.47.0/27`), cayendo el tráfico de La Romana en la regla implícita `deny any log`.
* **Causa Raíz:** Omisión de los bloques locales de TI (`172.16.49.128/27`) y Gestión (`172.16.49.160/28`) de La Romana dentro de `ACL-VTY`.
* **Solución Aplicada:** Se incorporaron las reglas `permit 172.16.49.128 0.0.0.31` y `permit 172.16.49.160 0.0.0.15` antes de `deny any log` en `ACL-VTY`.
* **Verificación:** Se estableció una conexión `SSHv2` exitosa desde `172.16.49.135` hacia `172.16.49.161`, validando autenticación contra el servidor RADIUS (`172.16.25.14`).

---

## Caso 07: Fallo de autenticación centralizada AAA/RADIUS en switch de acceso de HQ
* **Equipo(s) involucrado(s):** `ASW4-A` (`172.16.25.71`) y Servidor `RADIUS` (`172.16.25.14`)
* **Síntoma:** Al iniciar sesión por SSH en `ASW4-A` con credenciales corporativas de RADIUS, el acceso tardaba varios segundos y recurría al usuario local de respaldo.
* **Diagnóstico:** En `ASW4-A` se ejecutó `ping 172.16.25.14 source Vlan99` (exitoso) y `show running-config | section radius`, detectando que faltaba declarar la interfaz de origen de los paquetes RADIUS y la clave compartida no coincidía con el cliente registrado en FreeRADIUS.
* **Causa Raíz:** Ausencia de `ip radius source-interface Vlan99` y discrepancia en la clave compartida (`key`) del bloque `radius server RADIUS-KORA`.
* **Solución Aplicada:** Se configuró `ip radius source-interface Vlan99` y se homologó la clave compartida `KoraRadius2026` en `ASW4-A`.
* **Verificación:** Al iniciar una nueva sesión SSH hacia `172.16.25.71`, el servidor `172.16.25.14` respondió inmediatamente con `Access-Accept`, otorgando nivel de privilegio 15.

---

## Caso 08: Desfase horario en registros de auditoría Syslog entre sucursales y HQ
* **Equipo(s) involucrado(s):** `SW1-ROM` (`172.16.49.162`) y Servidor `ADMIN / Syslog / NTP` (`172.16.25.15`)
* **Síntoma:** Los mensajes de eventos enviados por `SW1-ROM` hacia el servidor Syslog central aparecían con marca de tiempo desfasada respecto a los registros generados por los equipos de Santo Domingo.
* **Diagnóstico:** Al ejecutar `show ntp status` y `show clock` en `SW1-ROM`, el reloj figuraba como `unsynchronized` debido a que el paquete NTP salía sin especificar la interfaz de gestión permitida en las rutas de retorno.
* **Causa Raíz:** Falta de sincronización activa contra el servidor NTP corporativo `172.16.25.15` y configuración de zona horaria local.
* **Solución Aplicada:** Se verificó la ruta hacia `172.16.25.15`, se configuró `clock timezone AST -4 0` y `ntp server 172.16.25.15` en `SW1-ROM`.
* **Verificación:** Tras unos segundos, `show ntp status` confirmó `Clock is synchronized` y los nuevos eventos en `/var/log/kora-syslog.log` mostraron marcas de tiempo exactas en hora local (`AST`).
