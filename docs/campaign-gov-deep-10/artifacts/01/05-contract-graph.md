# Grafo y crosswalk de contratos
```mermaid
flowchart TD
 U[Solicitud municipal] --> I[Identidad institucional]
 I --> K[KernelContext y PDP]
 U --> S[Slow propuesta y RAG]
 S --> P[Clasificación y Reuse Gate]
 P --> K
 K --> C[CapabilityContract y publicación]
 C --> R[CapabilityRunner y SOPExecutor]
 R --> B[CodeBridgePort sandbox GOV]
 R --> Y[CyberSdkBridge]
 B --> E[Receipts y EventBus]
 Y --> E
 E --> O[Observer y expediente GOV]
 O --> H[Revisión independiente]
 H --> D[GitOps institucional autorizado]
```
Diagrama objetivo, no wiring certificado. Aprobación y promoción también pasan por autoridad y políticas; observer no autoriza.
| Tipo conceptual GOV | Destino upstream | Regla |
|---|---|---|
| TenantContext / Actor | KernelContext + domain Actor | reutilizar identidad derivada de servidor, añadir metadata institucional por referencia |
| PolicyDecision | PolicyDecisionPoint / domain policy | aplicabilidad jurídica es precondición; no otro PDP |
| Capability / Skill | CapabilityContract + CapabilityProvider | IDs, versión y digest existentes; metadatos GOV no reemplazan contrato |
| SOP / Pattern | sopSchema, PatternCompiler, publication | preservar composición y aprobación |
| Approval | binding de capability-runner y actions | no crear aprobación autónoma; revisar schema efectivo actions antes de implementar |
| ExecutionEvent / Evidence | EventBus, CapabilityStepReceipt, audit | extender evidencia legal por referencia y correlación; no asumir auditoría completa |
| ModelRequest/RouteDecision | StreamingProvider/SlowProvider y policy egress | adapter propuesto; lane/feature/region y clasificación, sin ejecución directa |
| GenerationPlan/Patchset | code_run/CodeBridgePort | tipos exactos de proyecto/plan por revisar; no inventar API |
| ReleaseManifest | artefacto GOV nuevo | vincular a receipts/digests y aprobación, verificar GitOps externo |
| LegalRequirement/SystemClassification | entidad GOV nueva | predicados revisados, no autoridad LLM |
| ReuseDecision | precondición GOV nueva | motivo y evidencia ligados a intención, no sustituye aprobación |
## Dependencias
Identidad→PDP→capability publication→runner/SOP→bridge→receipts→evidencia→promoción. Normativa, reuse, model routing, crypto y seguridad aportan restricciones a esta cadena. No se permite bypass por ruta HTTP, UI, terminal, worker, skill Python ni proveedor. Auditoría de todas esas rutas pendiente; MT07/10 deben cerrarla.
## A evitar duplicación
Kernel, PDP, claims, SOPExecutor, PatternCompiler, EventBus, RAG, Observer, CodeBridgePort, SDK Cyber. Reutilización no significa importar código sin comprobar límites y licencias.