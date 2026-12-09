# Backlog F2 MT02
| ID | Dependencia | Trabajo / ruta candidata | Aceptación |
|---|---|---|---|
| F2P02-01 | F2-G0 | inventario real de sinks y contratos; verification/confinement | D01–12 trazados |
| F2P02-02 | 01 | overlay de restricciones dentro del PDP; ruta propuesta packages/gov-domain/confinement | K01–07,K23–26 |
| F2P02-03 | 02 | composición fail-closed y published/governed_v2; registry/kernel wiring | K06/07/15/16 |
| F2P02-04 | 02,03 | authority y approval binding; CodeBridgePort/runner | K08/09/17/18/26 |
| F2P02-05 | 03,04 | claims, fences, revocación y reconciliación; SOPExecutor/worker | K10–12/27/30 |
| F2P02-06 | 02,03 | proyección y admisión transversal; model-chain/RAG/Observer/HTTP | K02/03/13/14/21 |
| F2P02-07 | 03,04 | administración, break-glass, configuración y audit | K18/19/25/28 |
| F2P02-08 | 05,06,07; F2-G1 | harness independiente y no regresión; verification/confinement | K01–30 y MT01 negativos |
Rutas nuevas son propuestas; fijar contrato exacto tras fase01. Responsables propuestos arquitectura/runtime/seguridad/QA. Cada patchset pequeño, revisión independiente, pruebas y rollback que no reduzca confinamiento. Si rollback seguro no posible, suspender perfil beta.
## Hallazgos
H01 crítica U01 permiso explícito opcional; exigir composición gobernada (02/03). H02 crítica U02 legacy/cache; bloquear modos y revalidar (03). H03 alta U03 roles genéricos; autoridad server-side (02/04). H04 crítica U04 transaction/lock opcionales; startup gate y evidence atomicity (03). H05 crítica U05 read puede transferir y defaults no bastan; clasificación efectiva (02/06). H06 crítica U06 aprobación textual y bridge; no liberar por texto (04). H07 alta U06 progreso limitado no implica redacción; proyección (06). H08 crítica dispatch futuro UNKNOWN; inventario (01). H09 alta revocación/efecto incierto; fences y reconciliación (05). H10 alta admin/licencia no autoridad; separación (07). H11 alta pruebas NOT_RUN; QA (08). H12 alta release broker pendiente MT03; bloquear salida hasta F2-G3.
Todos OPEN; cierre por pruebas asociadas y revisión. F2-G2 READY_FOR_REVIEW documental parcial, gate efectivo OPEN. MT03 recibe DecisionBinding, estado REVIEW_REQUIRED y ALLOW_BROKER_ONLY, define custodia y grant exacto. No modificar agente.