# Contrato de eventos y proyecciones
24 tipos candidatos namespace gov.beta.*, a mapear a schema registry real (reusar tipos existentes cuando equivalentes, no emitir hecho duplicado). Envelope requiere tenantRef, eventId, sourceRef, causalId/correlationRef, actorRef restringido cuando imprescindible, schemaVersion, policyDigest, releaseDigest, purposeRef, classificationRef, occurredAt, evidenceRef opcional. No actor identificable en proyección de producto. Identidad de servicio autenticada; ningún campo de autoridad viene del LLM. Payload allowlist:
| ID | Tipo candidato | Campos mínimos | Familia |
|---|---|---|---|
|01|intent.recorded|intention category, workflowRef, version|functional|
|02|capability.requested|capabilityRef, purposeRef|functional|
|03|policy.denied|reasonCode, policyRevision|security|
|04|review.requested|reviewKind, objectDigest|governance|
|05|review.decided|decisionRef, result|governance|
|06|execution.started|runRef, capabilityVersion|operational|
|07|execution.completed|runRef, outcome, durationBucket|operational|
|08|execution.failed|runRef, errorClass, retryState|operational|
|09|execution.reconciled|receiptRef, outcome|security|
|10|sandbox.build|artifactRef, buildResult|functional|
|11|test.completed|testRef, result, releaseDigest|verification|
|12|preview.accepted|caseRef, acceptanceRef|functional|
|13|feedback.submitted|feedbackRef, taxonomy|feedback|
|14|need.identified|needRef, evidenceRefs|product|
|15|hypothesis.proposed|hypothesisRef, scopeRef|product|
|16|experiment.reviewed|experimentRef, reviewRef|governance|
|17|experiment.completed|experimentRef, outcomeRef|verification|
|18|rollout.approved|changeDigest, approvalRef|governance|
|19|rollout.revoked|changeDigest, reasonCode|security|
|20|release.requested|releaseRef, digest|security|
|21|release.decided|releaseRef, outcome|security|
|22|telemetry.suppressed|reasonCode, policyRevision|privacy|
|23|retention.reviewed|policyRef, category|privacy|
|24|incident.opened|incidentRef, severityClass|security|
Schema ilustrativo:
```ts
type BetaObservation = {eventRef:string; tenantRef:string; schemaVersion:string; kind:string; correlationRef:string; sourceRef:string; releaseDigest:string; policyDigest:string; purposeRef:string; classificationRef:string; payloadRef:string};
type AggregateView = {tenantScopeRef:string; metricId:string; cohortRef:string; windowRef:string; numerator:number|null; denominator:number|null; completeness:'COMPLETE'|'PARTIAL'|'UNKNOWN'; suppressed:boolean; revision:string; evidenceRefs:string[]};
```
No exportar IDs o payloadRef resolubles fuera del perímetro. Proyecciones idempotentes por eventId y versión; replay no duplica métricas; dedupe de hechos no usa ventanas arbitrarias. Separar evento de resultado de intento. Retención por clase y finalidad: security/evidence según obligaciones y conservación aprobadas; métricas mínimas; feedback con ciclo de revisión y retirada según base jurídica. No copiar defaults históricos de O06. Registrar policyRef, legalHold, responsable, fecha/revisión y eliminación autorizada; backup y restore respetan reglas.