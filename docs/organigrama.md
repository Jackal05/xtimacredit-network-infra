# Estructura Organizativa — Equipo TI-203

> Proyecto Final | ITLA 2026 | Prof. Onel Luis Pelegrino

---

## Organigrama

```
                        ┌────────────────┐
                        │   LIDERAZGO    │
                        └───────┬────────┘
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
    ┌─────────┴──────────┐             ┌──────────┴─────────┐
    │  Enmanuel Soto     │             │   Jordy Rosario    │
    │  2025-1402         │             │   2025-0737        │
    │  Líder / Arquitecto│             │   Co-Líder / WAN   │
    │  de Red            │             │   Engineering      │
    └────────────────────┘             └────────────────────┘
                                │
              ┌─────────────────┴────────────────────────┐
              │         INGENIEROS DE IMPLEMENTACIÓN      │
              └───────────────────────────────────────────┘
                    │           │           │           │
          ┌─────────┴──┐  ┌─────┴──┐  ┌────┴───┐  ┌───┴──────┐
          │ CONF.BÁSICA│  │ REDES  │  │SEGURIDAD│  │ DOCUMENT │
          │  Estructura│  │ L3     │  │Protección│  │Entregables│
          │    L2      │  │        │  │         │  │          │
          └─────┬──────┘  └────┬───┘  └────┬────┘  └────┬─────┘
                │              │            │             │
          Sael German    Bryan Lama    Enmanuel Feliz  Scarlet T.
          Geison Rivas   Michael M.   Jordy Rosario   Francisco G.
```

---

## 2.1 Nivel de Liderazgo

| Rol | Nombre | Matrícula | Responsabilidad |
|-----|--------|-----------|----------------|
| **Líder** | Enmanuel Soto Feliz | 2025-1402 | Visión técnica general y diseño de alto nivel de la infraestructura |
| **Co-Líder** | Jordy Rosario | 2025-0737 | Conectividad WAN e interconexión entre sedes |

---

## 2.2 Nivel de Ejecución — Ingenieros de Implementación

### A. Equipo de Configuración Básica — Estructura L2
| Nombre | Matrícula |
|--------|-----------|
| Sael German García | 2025-0725 |
| Geison Antonio Rivas Santana | 2025-0740 |

**Responsabilidades:**
- Configuración de VLANs y puertos de acceso
- Implementación de VTP (Server/Client)
- Redundancia de Capa 2 (STP, EtherChannel)
- Port Security y DHCP Snooping

---

### B. Equipo de Redes — Conectividad L3
| Nombre | Matrícula |
|--------|-----------|
| Bryan Raphael Lama Polanco | 2025-0044 |
| Michael Arturo Martínez Diaz | 2025-1410 |

**Responsabilidades:**
- Protocolo OSPF multi-área (Áreas 0, 1, 2, 3)
- Esquema de direccionamiento VLSM
- ACLs para NAT y filtrado inter-VLAN
- HSRP (redundancia de primer salto)
- Inter-VLAN routing (router-on-a-stick y SVIs)

---

### C. Equipo de Seguridad — Protección
| Nombre | Matrícula |
|--------|-----------|
| Enmanuel Soto Feliz | 2025-1402 (rol dual) |
| Jordy Rosario | 2025-0737 (rol dual) |

**Responsabilidades:**
- VPN IPsec inter-sedes (túneles GRE/IPsec)
- Port Security y control de acceso físico
- ACLs extendidas para proteger el Centro de Datos
- AAA + RADIUS para autenticación centralizada
- SSH v2 en todos los dispositivos

---

### D. Equipo de Documentación — Entregables
| Nombre | Matrícula |
|--------|-----------|
| Scarlet Terrero Montero | 2025-0673 |
| Francisco Gabriel González Hernández | 2024-1500 |

**Responsabilidades:**
- Tabla completa de direccionamiento IP (VLSM)
- Diagramas de topología física y lógica
- Documentación de configuraciones
- Registro de comunicación entre sistemas
- Cotización de equipos

---

## 2.3 Nivel de Soporte Operativo

| Técnico | Enfoque |
|---------|---------|
| Sael German García | Soporte de red local — Sede La Romana |
| Francisco González | Documentación y cotización continua |

---

## Empresa — Misión y Visión

**XtimaCredit / Élite Inmobiliario**  
Santo Domingo, República Dominicana

**Misión:** Facilitar el acceso a préstamos inmobiliarios y personales con rapidez, transparencia y respaldo tecnológico, a través de una red de sucursales tipo Call Center que garantizan atención inmediata y soluciones financieras a la medida de los clientes.

**Visión:** Ser la empresa de préstamos con mayor eficiencia operativa del país, reconocida por su capacidad de respuesta inmediata y por integrar tecnologías de red robustas que aseguren comunicación continua, segura y escalable.

**Valores:** Agilidad · Transparencia · Compromiso con el cliente · Innovación tecnológica · Ética y confianza
