# Reuse Gate — contrato propuesto
Antes de generar: clasificar necesidad → buscar CTT y catálogos pertinentes → comparar alternativas → decisión motivada → revisión de licencias/seguridad → plan. Ley 40/2015 art.157 según aplicabilidad; no imponer prohibición absoluta de nueva construcción.
```ts
type ReuseMode='REUSE'|'CONFIGURE'|'INTEGRATE'|'EXTEND'|'BUILD'|'DEFER';
type Candidate={id:string; catalogUrl:string; retrievedAt:string; upstreamRef?:string; license?:string; maintainer?:string; capabilities:string[]; deploymentProfiles:string[]; evidenceRefs:string[]};
type Assessment={candidateId:string; fit:'PASS'|'FAIL'|'UNKNOWN'; license:'PASS'|'FAIL'|'UNKNOWN'; security:'PASS'|'FAIL'|'UNKNOWN'; sovereignty:'PASS'|'FAIL'|'UNKNOWN'; lifecycle:'PASS'|'FAIL'|'UNKNOWN'; gaps:string[]; evidenceRefs:string[]};
type ReuseDecision={tenantId:string; projectId:string; intentDigest:string; searchEvidenceRefs:string[]; mode:ReuseMode; candidateId?:string; rationale:string; approvalRef:string; policyDigest:string};
```
No inventar resultados de búsqueda. UNKNOWN en controles obligatorios bloquea producción. Ausencia de resultados no acredita inexistencia. BUILD requiere motivación según normativa aplicable; no permitir que ahorro en tokens compense incumplimiento. Evaluar coste total, capacidad funcional, accesibilidad, licencia, soporte, vulnerabilidades, modelo datos, interoperabilidad, salida, despliegue desconectado y disponibilidad de dependencias. No puntuar requisitos desconocidos como cero ni aprobar por media ponderada.
## Licencias
Registrar SPDX exacto por artefacto, dependencias, obligaciones de atribución, distribución, acceso por red y modificaciones; revisar AGPL/EUPL y compatibilidad antes de combinar código. Preferir integración mediante contratos cuando técnicamente apropiado, sin presumir que API elimina obligaciones. No copiar código sin licencia verificable. No prometer que todo software generado puede publicarse libremente.
## Airgap
Snapshot de catálogos y metadatos firmado, importación controlada, fecha y versión. No hacer crawling desde runtime desconectado. Si snapshot insuficiente, solicitar investigación autorizada y dejar gate abierto. No usar credenciales en búsquedas.
## Tests propuestos
T01 solución adecuada existente sin decisión → bloqueo; T02 licencia desconocida → revisión; T03 integración SIR sin alta → bloqueo; T04 candidato popular con vulnerabilidad crítica → rechazo de promoción; T05 snapshot caducado → revisión; T06 cambio de intención invalida decisión; T07 búsqueda negativa documentada + motivación aprobada permite plan, no producción.