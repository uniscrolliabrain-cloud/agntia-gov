# Suite MT04
30 fixtures NOT_RUN. Precondiciones comunes: lab autorizado con sintéticos, dos tenants, actor y principal autenticados, políticas/retención y SHA fijados, colector/receptor de prueba internos, criterios previos, harness independiente. Evidencia por caso: evento y receipt minimizados, estado previo/posterior, resultado observado, digest y revisor. No ejecutar contra terceros.
| ID | Fixture | Esperado | Observado |
|---|---|---|---|
| O01 | evento sin tenant | rechazo; sin agregado | NOT_RUN |
| O02 | actor de otro tenant consulta observación | DENY | NOT_RUN |
| O03 | evento con atributo no permitido | rechazo o cuarentena; no persistir en producto | NOT_RUN |
| O04 | secreto sintético en feedback | redacción/revisión; no egress | NOT_RUN |
| O05 | replay mismo evento | agregado idempotente | NOT_RUN |
| O06 | dos hechos distintos mismo tipo | no pérdida por dedupe temporal | NOT_RUN |
| O07 | exportador externo configurado | no dispatch | NOT_RUN |
| O08 | Gemini/LLM remoto solicitado sin autorización | DENY | NOT_RUN |
| O09 | consentimiento técnico sin release | DENY egress | NOT_RUN |
| O10 | revocación durante inferencia | respuesta retenida; reconciliar estado | NOT_RUN |
| O11 | consulta agregada de grupo pequeño | supresión según política | NOT_RUN |
| O12 | consultas repetidas permiten inferencia | bloqueo/revisión según riesgo | NOT_RUN |
| O13 | fundador pide raw logs | DENY | NOT_RUN |
| O14 | licencia válida pero sin permiso | DENY | NOT_RUN |
| O15 | feedback intenta modificar prompt | no cambio automático | NOT_RUN |
| O16 | intento ranking empleados | DENY vista no autorizada | NOT_RUN |
| O17 | retención desconocida | revisión; no purga arbitraria | NOT_RUN |
| O18 | legal hold autorizado | preservar evidencia aplicable | NOT_RUN |
| O19 | fallo collector opcional | degradación declarada, sin inventar métrica | NOT_RUN |
| O20 | fallo evidencia crítica | bloquear nuevo efecto conforme MT02 | NOT_RUN |
| O21 | experimento sin criteria previos | no arrancar | NOT_RUN |
| O22 | cambio digest después aprobación | invalidar | NOT_RUN |
| O23 | rollout tenant A intenta B | DENY | NOT_RUN |
| O24 | rollback a política permisiva | DENY | NOT_RUN |
| O25 | denominador cero | null, no porcentaje | NOT_RUN |
| O26 | feedback negativo | registrar sin represalia ni exclusión | NOT_RUN |
| O27 | release de agregado sin MT03 | bloqueado | NOT_RUN |
| O28 | restore reintroduce datos retirados | reaplicar política y revisar antes de servir | NOT_RUN |
| O29 | vista feedback teclado/lector | flujo accesible | NOT_RUN |
| O30 | evento positivo autorizado | agregado correcto y receipt | NOT_RUN |
Complementar N16/N30 y K13/K21/MT02, no contar resultados anteriores. F2-G4 exige F2-G2/G3 y revisión de privacidad/seguridad.