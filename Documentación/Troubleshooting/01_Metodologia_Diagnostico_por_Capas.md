# Metodología de Resolución de Problemas por Capas — Kora

**Empresa:** Kora (`kora.com.do`)  
**Proyecto:** Infraestructura de Red Empresarial Multisede (TI-203 · Grupo 4)  
**Estándar Operativo:** Enfoque Estructurado Ascendente (*Bottom-Up* / Modelo OSI)  

---

## 1. Protocolo de Atención de Incidentes
Para garantizar diagnósticos rápidos sin interrumpir los servicios activos del Call Center ni de las sucursales, el equipo de ingeniería de **Kora** aplica un procedimiento estandarizado de cinco fases ante cualquier incidencia:

1. **Delimitación del Alcance:** Determinar si la falla afecta a una estación individual, a un departamento (VLAN), a una sucursal completa o a la conectividad intersede/Internet.
2. **Inspección Ascendente por Capas (Capas 1 a 7):**
   * **Capa 1 (Física):** Verificar estado operativo de interfaces (`up/up`), cableado y puertos deshabilitados por seguridad (`err-disabled`).
   * **Capa 2 (Enlace de Datos):** Validar pertenencia de VLAN, enlaces troncales `802.1Q` (nativa `999`), agregación LACP (`Port-channel`), convergencia `Rapid PVST+` y tablas de DHCP Snooping / DAI.
   * **Capa 3 (Red):** Comprobar puertas de enlace virtuales `HSRPv2`, tablas de enrutamiento `OSPFv2` multiárea, adyacencias de vecinos y rutas hacia los extremos públicos.
   * **Capa 4 / Transporte y Seguridad:** Auditar asociaciones de seguridad `IKEv1/IPsec`, contadores de `ACL` nombradas y tablas de traducción `NAT/PAT`.
   * **Capa 7 (Aplicación):** Verificar ciclos `DORA` de DHCP, resolución `DNS` (`kora.com.do`), disponibilidad HTTP/SMTP y autenticación `RADIUS`.
3. **Aislamiento de Causa Raíz:** Identificar la causa puntual mediante comandos no intrusivos (`show`) antes de modificar cualquier parámetro.
4. **Corrección Controlada:** Aplicar una única modificación específica sobre el componente afectado.
5. **Validación Cruzada y Persistencia:** Ejecutar pruebas positivas y negativas (`ping`, `traceroute`, `ip dhcp`, `ssh`) y guardar la configuración validada con `write memory`.
