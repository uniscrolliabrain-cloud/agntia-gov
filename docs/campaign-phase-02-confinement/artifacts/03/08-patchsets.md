# Backlog y riesgos
| ID | Dependencias | Trabajo | Cierre |
|---|---|---|---|
| F2P03-01 | F2-G0 | inventario real de artefactos/sinks/approval contracts | R01–09 |
| F2P03-02 | 01;F2-G1 | custodia interna, versiones, manifest y ACL | R02–04/28/29 |
| F2P03-03 | 01;F2-G2 | release intent y autoridad exacta en PDP/approval existente | R05–15 |
| F2P03-04 | 02,03 | broker y claims durable, fence/reconciliación | R16–23/32 |
| F2P03-05 | 04 | adaptadores de canales y bloqueo directo | R24–27/31 |
| F2P03-06 | 03,04 | derechos, revisión, retención y salida institucional | R09/29/30 |
| F2P03-07 | 05,06 | integración Observer, agregados y modelos | R24–26 |
| F2P03-08 | 01–07 | harness independiente y expediente de aceptación | R01–32 |
Rutas propuestas packages/gov-domain/confinement, deployment/gov/custody, verification/confinement y adaptadores runner/approval/observer reales tras SHA fase01. Dueños: arquitectura, custodia, runtime, seguridad, jurídica, QA. Rollback no puede reabrir salida; suspender beta si no seguro.
H01 crítica U01 binding no equivale release (03); H02 crítica U02 efecto remoto incierto (04); H03 alta U03/U04 staging/activación sin autoridad (03/05); H04 crítica bytes/manifest mutables (02); H05 crítica salida por lectura/proveedor (05); H06 alta licencia/PI desconocida (06); H07 crítica grant duplicado/revocado (04); H08 alta retención y restore (02/06); H09 alta agregados reidentificables (07); H10 crítica MT04 consentimiento no autorización (07); H11 alta derechos legales sin procedimiento (06); H12 crítica baseline y tests pendientes (01/08). Todos OPEN, cierre por fixtures y revisión competente.
F2-G3 documental READY_FOR_REVIEW parcial, efectivo OPEN. MT04 dependencia documental reconciliada, no desbloqueada. MT05 consolida.