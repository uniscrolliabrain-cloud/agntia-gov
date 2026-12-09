# Registro canónico G0–G8
Estados OPEN/BLOCKED/READY_FOR_REVIEW/PASSED/REVOKED. Todos OPEN; G0 entrega documental READY_FOR_REVIEW parcial, no gate aprobado. Los subgates siguientes consolidan por ámbito los anteriores; referencias originales permanecen. Responsable y revisor son roles propuestos, no designación real.
| Gate | Subgates/criterio | Dependencias | Dueño/revisor | Evidencia de salida |
|---|---|---|---|---|
| G0 | G0.1 fuentes vigentes; G0.2 cobertura y reuse; G0.3 decisiones y gaps | ninguna | investigación/jurídica+producto | registro revisado, lagunas bloqueadas |
| G1 | G1.1 baseline ejecutable; G1.2 contratos; G1.3 ADR/BOM/rights | G0 para aceptación final | arquitectura/revisor técnico | PS01/02/05, licencia, threat model aprobado |
| G2 | G2.1 instalación; G2.2 aislamiento; G2.3 inferencia/DB/restore | G1 | infra/seguridad | PS06/07/08 logs, no egress |
| G3 | G3.1 identidad; G3.2 autoridad/policy; G3.3 runtime/receipt | G1 | runtime/revisor seguridad | PS03/04/05/07 negativos |
| G4 | G4.1 factory; G4.2 slices; G4.3 UX/mock y accesibilidad | G2,G3 | factory/QA independiente | PS08/11–15 builds/E2E |
| G5 | G5.1 SoA/riesgo; G5.2 cualificación; G5.3 crypto; G5.4 continuidad | G2,G3; evidencia apps G4 | seguridad/revisor competente | PS09/10 y pruebas por sistema |
| G6 | G6.1 tres demos; G6.2 expediente; G6.3 aceptación | G4,G5 | producto/QA independiente | PS16 reproducible sintético |
| G7 | G7.1 contrato/adhesión; G7.2 conformidad; G7.3 piloto | G6 | institución/autoridad competente | PS17 autorizaciones reales |
| G8 | G8.1 operación; G8.2 soporte/salida; G8.3 revisión continua | G7 | operación/institución | PS18 aceptación y evidencias |
No circularidad: G0 acepta inventario de gaps, no exige implementar PS05; G1 exige especificación revisada, no resultados G3. Actividades de investigación/implementación de subgates pueden avanzar bajo autorización sin declarar PASSED del gate padre; aceptación final respeta dependencias. G5 controles tempranos obligatorios, evaluación final posterior a evidencia apps.
## Invalidación
Cambio SHA, policy, authority, BOM, modelo, dato, perfil, certificado, contrato o configuración → identificar dependencias y reabrir gates afectados; revocar promoción y revisar evidencia. No cerrar por CI verde o número de documentos. Gate record: id, scope, revision, dependencies, owner, reviewer, expectedTests, evidenceRefs, blockers, status, decisionRef, invalidationTriggers. Sólo autoridad designada acepta. Mantener matriz de subgates históricos→canónico por dominio, no afirmar equivalencia exacta de cada ID sin revisión.