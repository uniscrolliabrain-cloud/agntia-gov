# Gateway multimodelo y autoridad
Roles FAST, SLOW, CODER, LEGAL, OBSERVER, REVIEWER, EMBED, RERANK. Pueden compartir modelos. Modelos proponen; Kernel valida; Runtime ejecuta; Fast comunica. Reviewer LLM no sustituye pruebas ni revisión humana.
```ts
type DeploymentMode='LOCAL'|'INSTITUTIONAL_EU_REMOTE';
type ModelRequest={tenantId:string;actorId:string;projectId:string;role:string;dataClass:string;policyDigest:string;inputRefs:string[];capabilityRefs:string[];correlationId:string;maxTokens:number};
type RouteDecision={modelRevision:string;providerId:string;deploymentMode:DeploymentMode;regionSet:string[];approvalRef:string;allowedFeatures:string[];reason:string;policyDigest:string};
type ModelResult={outputRef:string;proposedCalls:unknown[];sourceRefs:string[];status:'OK'|'ABSTAIN'|'FAILED';correlationId:string};
```
Router determinista filtra por tenant, clasificación, perfil, finalidad, contrato, región, capacidades, evaluación y vigencia; después optimiza calidad/latencia/coste entre elegibles. Nunca el LLM selecciona su propio perímetro. Plan de fallback explícito entre modelos autorizados con igual clasificación y finalidad; no degradar privacidad ni salir de región. Airgap sólo local. Sin modelo elegible → abstención/cola durable. Cambiar modelo exige reevaluar gates afectados y registrar versión y plantilla. Tool calls validadas por schema y kernel, sin credenciales ni ejecución directa desde inferencia. Cache segregada o desactivada; logs minimizados. Temperatura cero no garantiza determinismo: replay de decisiones persistidas. Integrar tipos upstream en MT10.