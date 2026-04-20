# Configuraciones de Seguridad — XtimaCredit

Este directorio contiene las configuraciones de seguridad transversales aplicadas a todos los dispositivos de la red XtimaCredit.

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `aaa-radius.txt` | Configuración AAA + RADIUS centralizado |
| `vpn-ipsec.txt` | Túneles VPN IPsec inter-sedes |
| `acl-inter-vlan.txt` | ACLs de filtrado de tráfico inter-VLAN |
| `snmp-lldp.txt` | Configuración SNMP v3 y LLDP para Zabbix |

## Políticas de Seguridad Globales

- **SSH v2** — Único protocolo de administración remota (Telnet deshabilitado)
- **Banner MOTD** — "UNAUTHORIZED ACCESS IS PROHIBITED!" en todos los equipos
- **Contraseña enable** — `XtimaCredit2026` (encriptada con `service password-encryption`)
- **Usuario de emergencia** — `soporte` privilege 15 (en caso de fallo RADIUS)
- **Timeout de sesión** — 10 minutos en consola y VTY
- **SSH timeout** — 60 segundos, máximo 3 reintentos de autenticación
