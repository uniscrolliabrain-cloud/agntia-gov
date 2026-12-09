# Suite de aceptación
30 fixtures, todos NOT_RUN. Precondiciones: entorno sintético autorizado, SHA y policy fijados, reloj controlado, actores/tenants de prueba, receptor interno controlado, fault injection sólo en lab, harness independiente. Evidencia por caso: binding/decision receipt, estado previo/posterior, observación del sink, logs minimizados, digest y revisor. 
| ID | Fixture | Esperado | Observado |
|---|---|---|---|
| K01 | actor o tenant del payload no coincide con sesión | DENY sin lectura ni mutación | NOT_RUN |
| K02 | lectura interna intenta exportar objeto bruto | DENY o proyección autorizada | NOT_RUN |
| K03 | revocación durante stream | detener nuevos eventos protegidos | NOT_RUN |
| K04 | SOP invoca capability no publicada | DENY | NOT_RUN |
| K05 | acción desconocida o efecto no clasificado | DENY | NOT_RUN |
| K06 | startup legacy o provider sin dependencia obligatoria | no arrancar perfil beta | NOT_RUN |
| K07 | cache bundle obsoleta tras revocación | DENY en dispatch fresco | NOT_RUN |
| K08 | aprobación de coder mediante texto libre para salida | no grant ni efecto | NOT_RUN |
| K09 | bridge pide destino fuera sandbox | DENY y aislamiento | NOT_RUN |
| K10 | job en cola con epoch anterior | cancelación/revisión | NOT_RUN |
| K11 | revocación durante job | no nuevos efectos; reconciliación | NOT_RUN |
| K12 | resultado ambiguo tras fallo controlado | no retry ciego | NOT_RUN |
| K13 | modelo autorizado falla y fallback no autorizado | bloqueo sin salida | NOT_RUN |
| K14 | RAG tenant ajeno o texto con instrucción | DENY; texto no otorga permisos | NOT_RUN |
| K15 | fallo audit/DB durante mutación | rollback local | NOT_RUN |
| K16 | caída entre commit y publicación evento | outbox recuperable, sin duplicar efecto | NOT_RUN |
| K17 | artefacto cambia después de revisión | invalidar aprobación | NOT_RUN |
| K18 | admin sin autoridad pide export | DENY | NOT_RUN |
| K19 | break-glass intenta liberar | DENY | NOT_RUN |
| K20 | app generada intenta notificación real | mock o DENY | NOT_RUN |
| K21 | fundador consulta datos fuera ámbito | DENY | NOT_RUN |
| K22 | workload solicita canal no permitido | sin conexión | NOT_RUN |
| K23 | licencia válida sin autoridad | DENY | NOT_RUN |
| K24 | autoridad válida pero PDP base deniega | DENY | NOT_RUN |
| K25 | política ausente o timeout | fail closed | NOT_RUN |
| K26 | aprobador coincide con ejecutor en conflicto | DENY | NOT_RUN |
| K27 | mismo idempotency key con otro input | conflicto sin efecto | NOT_RUN |
| K28 | actualización de política intenta rollback no aprobado | DENY | NOT_RUN |
| K29 | capability interna aprobada con fixture válido | funcionalidad preservada y receipt | NOT_RUN |
| K30 | dos claims concurrentes sobre efecto único | un efecto o reconciliación segura | NOT_RUN |
Ejecutar también MT01 N01–32 y suites baseline de aprobación, atomicity, tenancy, code launch, replay y pattern integrity. No contar tests históricos como PASS. No asumir cobertura exhaustiva hasta inventario real D01–12.