# Paquetes futuros de perímetro
| ID | Dependencias | Trabajo y ruta propuesta | Evidencia |
|---|---|---|---|
| F2P01-01 | F2-G0 | inventario real de rutas/config/egress de clon; verification/confinement | mapa SHA y regression |
| F2P01-02 | 01 | deployment/gov/confinement: zonas, firewall, admission, identidades | N18/22/25/31 |
| F2P01-03 | 02 | mirrors y cuarentena; deployment/gov/import | N19/27/28 |
| F2P01-04 | 02 | sesiones y vistas; adaptación apps/gov-web y API real por verificar | N01–07/24/29 |
| F2P01-05 | 02 | sandbox CodeBridgePort/worker/Computer, apps generadas | N08–13/20/26 |
| F2P01-06 | 02 | proveedor/RAG/logs/backup y custodia, reutilizar MT05–07 | N14–17/30/32 |
| F2P01-07 | 03–06 | harness y revisión independiente | suite completa, no regresión |
Rutas son propuestas, validar baseline real y dependencias. Rollback de cambios mediante versión aprobada que conserve deny-by-default; si no posible, suspender perfil beta, no abrir perímetro. MT02 define autorización granular; MT03 broker; MT04 Observer; MT05 aceptación. F2-G1 READY_FOR_REVIEW documental parcial, gate efectivo OPEN; F2-G0 OPEN. No implementación autorizada.