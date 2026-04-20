# Descripción de Equipos — XtimaCredit Network

> Todos los equipos son emulados en **PNetLab**. La arquitectura sigue el modelo jerárquico de 3 capas: Núcleo → Distribución → Acceso.

---

## Sede Santo Domingo (Sede Central)

### 1. Router R1-Core
| Campo | Detalle |
|-------|---------|
| **Tipo** | Router de núcleo (Core Router) |
| **Modelo** | Cisco 7200 (emulado en PNetLab) |
| **Cantidad** | 1 |
| **Función** | Punto central de enrutamiento. Conecta SD con Internet y distribuye tráfico a SWM1/SWM2. Maneja rutas OSPF, NAT y VPN. |
| **Interfaces** | e0/0 → SWM1 \| e0/1 → SWM2 \| e0/2 → Internet (ISP) |
| **OSPF** | Area 0 (backbone) + Area 1 (Santo Domingo) |
| **Justificación** | Alta capacidad para múltiples protocolos. Hub central que requiere HA y redundancia de rutas. |

---

### 2. Switch SWM1 (Distribución L3 — VTP Server Primario)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch multicapa de distribución (Layer 3) |
| **Modelo** | Cisco Catalyst 3560 (emulado) |
| **Cantidad** | 1 |
| **Función** | Distribución en SD. Interconecta R1-Core con SWAC1, SWAC2 mediante trunks 802.1Q. Realiza inter-VLAN routing para VLANs 10, 11, 12, 13. |
| **Interfaces** | e0/0-e0/3 → R1-Core (port-channel) \| e1/0, e1/1 → SWAC1/SWAC2 |
| **VTP** | Modo Server — Dominio `XTIMACREDIT-SD` |
| **HSRP** | Gateway redundante para cada VLAN |
| **Justificación** | Arquitectura 3 capas permite escalar sin rediseño. Reduce carga de enrutamiento en R1-Core. |

---

### 3. Switch SWM2 (Distribución L3 — VTP Server Secundario)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch multicapa de distribución (Layer 3) |
| **Modelo** | Cisco Catalyst 3560 (emulado) |
| **Cantidad** | 1 |
| **Función** | Distribución redundante en SD. Enlace backup de SWM1. Conecta SWAC3. |
| **Interfaces** | e0/0-e0/3 → R1-Core (port-channel) \| e1/2 → SWAC3 |
| **VTP** | Modo Server — Dominio `XTIMACREDIT-SD` |
| **HSRP** | Standby (backup de SWM1) |

---

### 4-6. Switches SWAC1, SWAC2, SWAC3 (Acceso L2)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch de acceso (Layer 2) |
| **Modelo** | Cisco Catalyst 2960 (emulado) |
| **Cantidad** | 3 |
| **SWAC1** | Departamento RR.HH (VLAN 10) |
| **SWAC2** | Departamento Marketing (VLAN 11) |
| **SWAC3** | Departamento Soporte/Desarrollo (VLANs 12, 13) |
| **VTP** | Modo Client — Dominio `XTIMACREDIT-SD` |
| **Seguridad** | Port Security (MAC sticky, max 3, restrict), BPDU Guard, PortFast, DHCP Snooping |
| **Justificación** | Segmentación de tráfico por departamento. Reduce dominio broadcast. Crítico en empresa financiera. |

---

## Sede Santiago

### 7. Router RO-STGO
| Campo | Detalle |
|-------|---------|
| **Tipo** | Router de sucursal (Branch Router) |
| **Modelo** | Cisco 7200 (emulado) |
| **Cantidad** | 1 |
| **Función** | Punto de salida WAN para Santiago. Conecta con Internet y alimenta SW-STGO-CORE. Gestiona NAT, NTP y VPN. |
| **Interfaces** | e0/0 → SW-STGO-CORE \| e0/1 → Internet (ISP) |
| **OSPF** | Area 2 (Santiago) |
| **NAT** | Overload + port forwarding HTTP al servidor |
| **NTP** | Servidor maestro para switches de la sede |
| **Justificación** | Sede Santiago opera autónomamente ante fallos WAN en otras sedes. |

---

### 8. Switch SW-STGO-CORE (Core L3)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch núcleo Santiago (Layer 3) |
| **Modelo** | Cisco Catalyst 3560 (emulado) |
| **Cantidad** | 1 |
| **Función** | Núcleo de Santiago. Recibe tráfico de RO-STGO y lo distribuye a SW-STGO-AC1. Gestiona VLANs 14, 15, 16. |
| **Interfaces** | e0/0 → RO-STGO \| e0/1, e0/2 → SW-STGO-AC1 |
| **VTP** | Modo Server — Dominio `XTIMACREDIT-STG` |
| **Justificación** | Centralizar el núcleo permite administrar VLANs eficientemente y aplicar ACLs para proteger el Centro de Datos. |

---

### 9. Switch SW-STGO-AC1 (Acceso)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch de acceso Santiago (Layer 2) |
| **Modelo** | Cisco Catalyst 2960 (emulado) |
| **Cantidad** | 1 |
| **Función** | Acceso para VEN1 (Ventas/VLAN14), ADM1 (Admin/VLAN16) y servidor Linux de la sede. |
| **VTP** | Modo Client — Dominio `XTIMACREDIT-STG` |
| **Seguridad** | Port Security, BPDU Guard, PortFast |

---

## Sede La Romana

### 10. Router R2-ROMANA
| Campo | Detalle |
|-------|---------|
| **Tipo** | Router de sucursal (Branch Router) |
| **Modelo** | Cisco 7200 (emulado) |
| **Cantidad** | 1 |
| **Función** | Conecta La Romana con Internet. Enruta tráfico de VLANs 19, 20, 21. Gestiona NAT y VPN. Router-on-a-stick con subinterfaces. |
| **Interfaces** | e0/0 → SWA13 (subinterfaces) \| e0/1 → Internet (ISP) |
| **OSPF** | Area 3 (La Romana) |
| **Justificación** | La Romana aloja el Call Center que requiere QoS diferenciada y alta disponibilidad. |

---

### 11. Switch SWA13 (Distribución L3)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch de distribución La Romana (Layer 3) |
| **Modelo** | Cisco Catalyst 3560 (emulado) |
| **Cantidad** | 1 |
| **Función** | Distribución en Romana. Conecta R2-ROMANA con SW-ROMANA-AC1. EtherChannel LACP hacia switch de acceso. |
| **Interfaces** | e0/0 → R2-ROMANA \| e0/1-e0/3 → SW-ROMANA-AC1 (LACP Port-channel 1) |
| **VTP** | Modo Server — Dominio `XTIMACREDIT-ROM` |

---

### 12. Switch SW-ROMANA-AC1 (Acceso)
| Campo | Detalle |
|-------|---------|
| **Tipo** | Switch de acceso La Romana (Layer 2) |
| **Modelo** | Cisco Catalyst 2960 (emulado) |
| **Cantidad** | 1 |
| **Función** | Acceso para CALL1 (VLAN 20), EST1 (VLAN 19), ADM1 (VLAN 21). EtherChannel LACP hacia SWA13. |
| **VTP** | Modo Client — Dominio `XTIMACREDIT-ROM` |
| **Seguridad** | Port Security MAC sticky (MACs pre-configuradas por puerto), BPDU Guard, DHCP Snooping |

---

## Servidores Linux

| Campo | Detalle |
|-------|---------|
| **Tipo** | Servidor de servicios de red |
| **Plataforma** | Ubuntu Server / CentOS (emulado en PNetLab) |
| **Cantidad** | 3 (uno por sede) |
| **Servicios** | DHCP (asignación dinámica por VLAN), DNS interno, RADIUS (AAA centralizado), NTP |
| **Servidor Zabbix** | IP: 192.168.2.35 — Monitoreo SNMP v3 de todos los dispositivos |
| **Justificación** | Empresa financiera requiere control total de datos. Servidores propios garantizan seguridad, cumplimiento normativo y disponibilidad. |
