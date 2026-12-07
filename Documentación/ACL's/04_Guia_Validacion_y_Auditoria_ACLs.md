# Guía de Validación y Auditoría de ACLs — Kora

Este documento detalla el procedimiento técnico para comprobar que las reglas de filtrado operan según la política de seguridad de Kora sin afectar los servicios productivos.

---

## 1. Comandos de Verificación en IOS

```ios
! Verificar contadores de coincidencias (matches) en tiempo real
show access-lists ACL-VTY
show access-lists ACL-SNMP
show access-lists ACL-HQ-USUARIOS
show access-lists ACL-STI-USUARIOS
show access-lists ACL-ROM-OFICINA
show access-lists ACL-ROM-VENTAS

! Confirmar el enlace correcto en interfaces SVI, subinterfaces y lineas VTY
show ip interface Vlan10 | include access list
show ip interface Ethernet0/0.10 | include access list
show running-config | section line vty
