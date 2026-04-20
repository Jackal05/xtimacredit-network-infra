# Diagramas de Topología — XtimaCredit

Este directorio es para almacenar los diagramas de topología del proyecto.

## Diagramas Recomendados

### Topología Física
- Muestra la distribución física de equipos por sede
- Cables y conexiones entre dispositivos
- Interfaces utilizadas en cada enlace

### Topología Lógica
- VLANs y subredes asignadas
- Áreas OSPF
- Túneles VPN entre sedes
- Flujo de tráfico inter-sede

## Herramientas Sugeridas

| Herramienta | Tipo | Descripción |
|-------------|------|-------------|
| **draw.io** (diagrams.net) | Gratuito online | Exporta PNG/SVG/PDF |
| **Cisco Packet Tracer** | Cisco (educativo) | Simulación + diagrama |
| **PNetLab** | Entorno del proyecto | Captura de pantalla del lab |
| **Lucidchart** | Online | Diagramas colaborativos |

## Instrucciones para Contribuir

1. Exporta el diagrama en formato **PNG** (alta resolución) y **PDF**
2. Nombra el archivo con el formato: `topologia-[tipo]-[fecha].png`
   - Ejemplo: `topologia-fisica-2026-04.png`
   - Ejemplo: `topologia-logica-2026-04.pdf`
3. Agrega el diagrama a este directorio y referencia en el README principal

## Topología ASCII (Referencia Rápida)

```
                     ┌─────────────────────────────────┐
                     │          INTERNET / WAN           │
                     │          (Nodo PNetLab)           │
                     └──────────┬──────────┬────────────┘
                                │          │
               ┌────────────────┘          └──────────────┐
               │                                          │
        ┌──────┴──────┐                           ┌──────┴──────┐
        │   R1-Core   │                           │   RO-STGO   │
        │ 192.168.3.x │◄────── Area 0 OSPF ──────►│ 192.168.3.8 │
        │  Area 0+1   │                           │   Area 2    │
        └──────┬──────┘                           └──────┬──────┘
               │                                         │
       ┌───────┴────────┐                        ┌───────┴────────┐
       │                │                        │  SW-STGO-CORE  │
    ┌──┴───┐        ┌───┴──┐                     │    (L3)        │
    │ SWM1 │        │ SWM2 │                     └───────┬────────┘
    │ (L3) │        │ (L3) │                             │
    └──┬───┘        └───┬──┘                    ┌────────┴───────┐
       │                │                       │  SW-STGO-AC1   │
  ┌────┴──┐         ┌───┴──┐                    │  VEN14,DAT15   │
  │ SWAC1 │         │SWAC3 │                    │  ADM16         │
  │ RRHH  │         │SOP/  │                    └────────────────┘
  │ VLAN10│         │DEV   │
  └───────┘         │12,13 │
       │            └──────┘       ┌────────────────────────────┐
  ┌────┴──┐                        │        R2-ROMANA           │
  │ SWAC2 │                        │      192.168.2.x           │
  │MARKET │                        │        Area 3              │
  │ VLAN11│                        └──────────┬─────────────────┘
  └───────┘                                   │
                                     ┌────────┴────────┐
                                     │     SWA13        │
                                     │  (L3 Distribuc.) │
                                     └────────┬─────────┘
                                              │ (EtherChannel LACP)
                                     ┌────────┴─────────┐
                                     │  SW-ROMANA-AC1    │
                                     │  CALL20,EST19     │
                                     │  ADM21            │
                                     └──────────────────-┘
```
