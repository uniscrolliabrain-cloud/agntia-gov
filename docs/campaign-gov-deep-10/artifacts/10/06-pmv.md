# PMV verificable — criterios integrados
A reservas (M01): comparar LibreBooking y existentes, decidir reuse/configure/integrate/extend/build con aprobación. Recurso/slot/reserva, hold atómico, idempotencia, confirmación/cancelación/expiración, zona IANA, no doble reserva. Roles ciudadano sintético y gestor. Sin pagos ni menores. Pruebas race, DST, revocación, accesibilidad, export.
B avisos (M07): comparar FixMyStreet/servicio existente. Recepción, clasificación, asignación, progreso, resolución y cierre, redirección de emergencia/formal sin asiento, visibilidad privada/pública, no datos reales. Mock Open311. Pruebas transición, autorización de equipo, privacidad, tenant.
C parques (M09): comparar QGIS/OpenTreeMap y soluciones institucionales. Activo/inspección/orden, versión, geometría ficticia, historial, revisión humana y CSV/GeoJSON export. Sin inventario patrimonial legal ni diagnóstico autónomo. Pruebas conflicto, roundtrip, permisos y recuperación.
Contrato funcional de referencia MT09/04-slices; OpenAPI mock 8 mutaciones es parcial. Completar lecturas, asignación, inspecciones, órdenes, export, error schema, auth y pruebas antes de implementación. Cada caso debe funcionar de extremo a extremo desde intención y ReuseDecision, pasando plan aprobado, generación/configuración aislada, build y tests, preview, expediente y export. El PMV no necesita que las tres sean construidas desde cero. Demostrar también actualización y rollback sin pérdida de evidencia. 
## Criterios de aceptación
1. Cada caso con alcance sintético, autoridad, clasificación y reuse revisados.
2. Generador y apps separados, build offline reproducible con versiones fijadas; perfil conectado sólo con proveedor institucional elegible.
3. Kernel/PDP/runtime único, negativos tenant/actor/approval y efectos, no fallback/egress no permitido.
4. App E2E funcional, accesibilidad manual y automática, SBOM/CBOM, licencias y riesgo.
5. Restore y export documentados, expediente verificable, revisión independiente y aceptación interna.
6. Cero fallos críticos observados en suites exigidas; no equivale ausencia universal de vulnerabilidades. No datos reales, no servicio oficial, no certificados ficticios.
No GO hasta G6; G7 exige autorización y conformidad específica.