# Contratos del motor normativo — propuesta
Integrar con tipos reales upstream antes de implementar. Política determinista consume hechos aprobados, no texto libre producido por LLM.
```ts
type Applicability = 'APPLIES'|'NOT_APPLICABLE'|'UNKNOWN';
type EvidenceStatus = 'PASS'|'FAIL'|'NOT_RUN'|'NEEDS_REVIEW';
type Source = {eli:string; article:string; revision:string; retrievedAt:string; digest:string};
type Requirement = {id:string; source:Source; jurisdiction:string; effectiveFrom?:string; effectiveTo?:string; status:'DRAFT'|'REVIEWED'|'ACTIVE'|'SUPERSEDED'; predicateId:string; controlIds:string[]; reviewerRef?:string};
type Decision = {requirementId:string; applicability:Applicability; rationale:string; factRefs:string[]; policyRevision:string; reviewRef?:string};
type GateResult = {gateId:string; projectId:string; tenantId:string; releaseDigest:string; policyDigest:string; verdict:'PASS'|'BLOCKED'|'NEEDS_REVIEW'; evidenceRefs:string[]};
```
## Invariantes
No activar DRAFT; no aceptar UNKNOWN como no aplicable; no equiparar NOT_RUN con PASS; aprobación vinculada a release, tenant, hechos y versión de políticas; revocación por cambio de datos/finalidad/infraestructura; excepción sólo con autoridad, fundamento y caducidad; obligación indisponible no admite excepción. No ejecución lateral fuera del kernel.
## Ingestión
Fuente oficial → snapshot con hash → diff artículos → análisis de vigencia → propuesta de controles → doble revisión jurídica/técnica → tests positivos/negativos → firma de paquete → promoción autorizada. En airgap importar paquete firmado, con revocaciones y trazabilidad. Si vigencia no puede verificarse según política, bloquear nuevas promociones afectadas; no apagar automáticamente servicios esenciales.
## Grafo
Instrumento → versión → artículo → obligación → predicado de aplicabilidad → control → skill/SOP → test → evidencia → release. Relación de conflicto, dependencia, sustitución y excepción. Cada requisito puede ser organizativo, técnico o mixto; no simular mediante test lo que exige intervención humana.