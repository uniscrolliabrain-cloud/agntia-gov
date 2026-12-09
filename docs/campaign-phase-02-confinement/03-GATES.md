# Gates de confinamiento (propuestos)
| Gate | Condición de entrada/salida | Evidencia | Estado |
|---|---|---|---|
| F2-G0 | fase01 completa, SHA y comportamiento funcional fijados y revisados | baseline, contratos y suite regresión | OPEN |
| F2-G1 | perímetro y todos flujos conocidos, default deny efectivo | inventario, DFD, pruebas de red/ingreso | OPEN |
| F2-G2 | gobierno de capacidades sin bypass | decisiones PDP, pruebas actor/tenant/revocación | OPEN |
| F2-G3 | custodia y salida únicamente autorizada | hashes, aprobaciones, broker, receipts y negativos | OPEN |
| F2-G4 | Observer y colaboración institucional gobernados | telemetría minimizada, feedback, revisiones y rollback | OPEN |
| F2-G5 | verificación integral y aceptación para beta | no regresión, pruebas confinamiento, riesgos, expediente y autorización | OPEN |
F2-G0 requiere salida funcional de fase01, no implica producción. F2-G1–4 dependen de F2-G0; F2-G3 depende de F2-G1/2; F2-G4 depende de F2-G2/3; F2-G5 depende de todos. Gates técnicos G0–G8 de deep-10 siguen aplicables, en particular G5 seguridad y G7 para piloto real; no sustituir conformidad legal. Beta inicial requiere aceptación de alcance y autorización de participantes; cualquier uso real con datos/servicios requiere evaluación específica. Reabrir gates por cambios de código, políticas, permisos, destinos, modelo, licencia, infraestructura, datos o evidencia. 
