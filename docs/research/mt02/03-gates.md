# Política de avance por fases y gates
Decisión de producto: no trabajar por tiempo. Reemplaza estimaciones del README fundacional y docs/research/05-campaign.md como criterio de avance. Una fase termina sólo con evidencia revisada.
| Gate | Condición de salida | Evidencia | Estado actual |
|---|---|---|---|
| G0 Investigación | Referentes, normativa, requisitos, fuentes y lagunas inventariados | informes y cobertura revisada | OPEN |
| G1 Arquitectura | Contratos upstream auditados, ADR soberano y threat model aprobados | matriz reuse/adapt/build, BOM candidato | OPEN |
| G2 Sustrato | Instalación reproducible OpenShift offline, identidad, DB y LLM local | logs de instalación y pruebas sin egress | OPEN |
| G3 Kernel GOV | políticas revisadas, aislamiento, decisiones y approvals | tests negativos, replay, expediente | OPEN |
| G4 Factory | tres apps completas generadas con activos versionados | builds, E2E, SBOM, accesibilidad | OPEN |
| G5 Seguridad | medidas aplicables verificadas, crypto autorizado o laboratorio separado | análisis riesgos, CBOM, auditoría, restauración | OPEN |
| G6 PMV | demostración reproducible con sintéticos y expediente exportado | evaluación independiente interna, aceptación | OPEN |
| G7 Piloto | autorizaciones, conformidad y controles exigibles del sistema concreto | evidencias institucionales y certificados si proceden | OPEN |
| G8 Producción | operación, soporte, incidentes, mantenimiento y evaluación vigentes | aceptación formal y evidencias operativas | OPEN |
## Reglas
No porcentajes ficticios, ni fechas como criterio, ni pasar por CI verde solamente. Cada gate enumera tests, versión, responsables, dependencias, bloqueos y evidencia. Estado OPEN/BLOCKED/READY_FOR_REVIEW/PASSED/REVOKED. Sólo revisor autorizado cambia a PASSED. Una modificación relevante reabre gates dependientes. PMV no implica autorización de uso real. Los macroturnos son entregas de trabajo; no equivalen a gates superados.