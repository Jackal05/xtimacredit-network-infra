# Tabla de Direccionamiento IP — XtimaCredit

> **Técnica:** VLSM (Variable Length Subnet Masking)  
> **Espacio base:** `192.168.0.0/16` (RFC 1918)

## Principios del Esquema

- Las IPs públicas (WAN) son asignadas por el ISP dinámicamente vía DHCP
- Los enlaces punto a punto LAN usan /30 (solo 2 hosts utilizables)
- El gateway corresponde a la **primera IP utilizable** de cada subred
- VLAN 400 = VLAN Nativa (sin tag) | VLAN 500 = Management

---

## Sede Santo Domingo — Área OSPF 1

| VLAN | Nombre | Departamento | Red/Máscara | Gateway | Broadcast | Hosts útiles |
|------|--------|-------------|-------------|---------|-----------|-------------|
| 10 | RRHH | Recursos Humanos | 192.168.0.0 /25 | 192.168.0.1 | 192.168.0.127 | 126 |
| 11 | MARKETING | Marketing | 192.168.0.128 /25 | 192.168.0.129 | 192.168.0.255 | 126 |
| 12 | SOPORTE | Soporte TI | 192.168.1.0 /25 | 192.168.1.1 | 192.168.1.127 | 126 |
| 13 | DESARROLLO | Desarrollo | 192.168.1.128 /26 | 192.168.1.129 | 192.168.1.191 | 62 |
| 99 | QUARANTINE | Puerto apagado | — | — | — | — |
| 400 | NATIVA-SD | VLAN Nativa SD | — | — | — | — |
| 500 | MGMT-SD | Management SD | 192.168.2.0 /27 | 192.168.2.1 | 192.168.2.31 | 30 |

### Servidores SD

| Dispositivo | IP | Función |
|------------|-----|---------|
| Servidor Linux SD | 192.168.2.34 | DNS, RADIUS, NTP |
| Servidor Zabbix | 192.168.2.35 | Monitoreo SNMP |

### Interfaces P2P (R1-Core)

| Enlace | Red /30 | IP Router | IP Switch |
|--------|---------|-----------|-----------|
| R1-Core ↔ SWM1 | 192.168.3.0/30 | 192.168.3.1 | 192.168.3.2 |
| R1-Core ↔ SWM2 | 192.168.3.4/30 | 192.168.3.5 | 192.168.3.6 |

---

## Sede Santiago — Área OSPF 2

| VLAN | Nombre | Departamento | Red/Máscara | Gateway | Broadcast | Hosts útiles |
|------|--------|-------------|-------------|---------|-----------|-------------|
| 14 | VENTAS | Ventas | 192.168.3.16 /28 | 192.168.3.17 | 192.168.3.31 | 14 |
| 15 | DATOS | Centro de Datos | 192.168.3.32 /29 | 192.168.3.33 | 192.168.3.39 | 6 |
| 16 | ADMIN | Administración | 192.168.3.40 /29 | 192.168.3.41 | 192.168.3.47 | 6 |
| 400 | NATIVA-STG | VLAN Nativa STG | — | — | — | — |
| 500 | MGMT-STG | Management STG | 192.168.3.8 /30 | 192.168.3.9 | 192.168.3.11 | 2 |

### Interfaces P2P (RO-STGO)

| Enlace | Red /30 | IP Router | IP Switch Core |
|--------|---------|-----------|----------------|
| RO-STGO ↔ SW-STGO-CORE | 192.168.3.8/30 | 192.168.3.9 | 192.168.3.10 |

---

## Sede La Romana — Área OSPF 3

| VLAN | Nombre | Departamento | Red/Máscara | Gateway | Broadcast | Hosts útiles |
|------|--------|-------------|-------------|---------|-----------|-------------|
| 19 | DEPTO2 | Estadística | 192.168.2.96 /26 | 192.168.2.97 | 192.168.2.159 | 62 |
| 20 | DEPTO1 | Call Center | 192.168.2.160 /27 | 192.168.2.161 | 192.168.2.191 | 30 |
| 21 | DEPTO3 | Administración | 192.168.2.192 /28 | 192.168.2.193 | 192.168.2.207 | 14 |
| 22 | MANAGEMENT | Management L3 | — | — | — | — |
| 400 | NATIVA-ROM | VLAN Nativa Romana | — | — | — | — |
| 500 | MGMT-ROM | Management SWs | 192.168.2.208 /28 | 192.168.2.209 | 192.168.2.223 | 14 |

---

## Interfaces WAN (IPs Públicas — Asignadas por ISP)

| Router | Interfaz WAN | IP Pública | Función |
|--------|-------------|-----------|---------|
| R1-Core | Ethernet0/2 | DHCP (ISP) | Salida WAN Santo Domingo |
| RO-STGO | Ethernet0/1 | DHCP (ISP) | Salida WAN Santiago |
| R2-ROMANA | Ethernet0/1 | DHCP (ISP) | Salida WAN La Romana |

---

## VLANs por Sede — Resumen Rápido

| Sede | VLANs de usuario | VLAN Nativa | VLAN Mgmt |
|------|-----------------|-------------|-----------|
| Santo Domingo | 10, 11, 12, 13 | 400 | 500 |
| Santiago | 14, 15, 16 | 400 | 500 |
| La Romana | 19, 20, 21 | 400 | 500 |
