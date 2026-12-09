# Patchsets y hallazgos
| ID | Dependencias | Trabajo | Aceptación |
|---|---|---|---|
| F2P04-01 | F2-G0 | inventario real Observer, eventos, exporters y callers | O01–10 |
| F2P04-02 | 01; F2-G2 | schema/event mapping y proyecciones scoped | O01–06 |
| F2P04-03 | 02; F2-G1 | collector interno, local inference, bloqueo sinks externos | O07–10,19,20 |
| F2P04-04 | 02 | métricas, supresión y retención por finalidad | O11–13,17,18,25,28 |
| F2P04-05 | 02,04 | feedback UX, necesidades, decisiones y privacidad | O04,15,16,26,29 |
| F2P04-06 | 03,05 | experiment registry y rollout/rollback gobernado | O21–24,30 |
| F2P04-07 | 04,06; F2-G3 | vista fundador y release de agregados autorizado | O13,14,27 |
| F2P04-08 | 01–07 | harness independiente y expediente de beta | O01–30 |
Rutas candidatas apps/server/src/engine/events, observer, observability, apps/gov-web y verification/confinement; revalidar después de fase01. Dueños propuestos runtime, seguridad, privacidad, producto y QA. Rollback preserva confinamiento y evidencia; suspender beta si no seguro.
H01 alta O01 tenant opcional → patch02, O01/O02; H02 alta O01 dedupe temporal no sirve como dedupe de hechos → patch02, O05/O06; H03 crítica O03 transport Gemini → patch03, O08; H04 crítica O04 consentimiento técnico no es release → patch07, O09/O27; H05 alta O05 HTTPS no acredita destino → patch03, O07; H06 alta O06 retención histórica no es autorización legal → patch04, O17/O18/O28; H07 alta reidentificación de agregados → patch04, O11/O12; H08 crítica acceso fundador fuera scope → patch07, O13/O14; H09 alta vigilancia laboral → patch05, O16; H10 alta autoaprendizaje modifica policy → patch06, O15/O22; H11 crítica MT03 pendiente → patch07 BLOCKED; H12 alta no baseline fase01 ni tests → patch01/08. Todos OPEN.
F2-G4 documental READY_FOR_REVIEW parcial, efectivo OPEN/BLOCKED por F2-G3. No ejecutar MT05 antes de reconciliar MT03 o registrar explícitamente su ausencia.