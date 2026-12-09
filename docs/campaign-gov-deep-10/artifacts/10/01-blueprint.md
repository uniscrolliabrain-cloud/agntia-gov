# Arquitectura canónica propuesta
Agntia GOV es distribución vertical de AgntiaPro, no segundo runtime, ni fork permanente aprobado. Baselines MT01: agente 0643edc9e33653ae78be727fde6eafa4c5b5e4e6; coder ac22151b359c26cc9f7bf812ea9831ea870bca71 (instalación técnica); cyber 5b89e624051d04f7416b4b1b4c8d673ea5bff402 (lectura gobernada). Revalidar HEAD y contratos antes de patchsets. No afirmar que esos SHAs son actuales.
```mermaid
flowchart TD
I[Institución y autoridad] --> K[Kernel/PDP único]
U[Chat Plan Code Preview] --> S[Slow propuesta y RAG]
S --> L[Clasificación normativa y Reuse Gate]
L --> K
K --> R[Runtime y capabilities publicadas]
R --> F[PatternCompiler y CodeBridgePort]
F --> B[Build sandbox separado]
B --> E[Receipts SBOM CBOM tests]
E --> H[Revisión independiente]
H --> D[GitOps institucional autorizado]
R --> O[EventBus Observer]
O --> E
```
Fast comunica resultados respaldados por receipts, no ejecuta. Modelo remoto institucional europeo autorizado o local, airgap exclusivamente local; admisión por finalidad, clasificación y feature, sin fallback global. RAG con fuentes oficiales versionadas y ACL; texto no otorga permisos. Identidad institucional por referencia en KernelContext, no roles ficticios. Reuse Gate y requisitos jurídicos son predicados revisados del PDP, no motor de autoridad paralelo. Crypto en infraestructura/ports aprobados, firma legal separada.
## Distribución propuesta
apps/gov-web (superficie); packages/gov-domain (ontología y referencias); packages/gov-regulatory (registro/predicados); packages/gov-connectors (mocks/ports); packages/gov-crypto (adaptadores); factory/gov (activos versionados); deployment/gov (overlays, mirror, sandbox, trust); verification/gov (harness); evidence (manifiestos, no secretos). Rutas nuevas candidatas, no existentes; confirmar packaging en PS02. Núcleo, claims, SOPExecutor, PatternCompiler, CodeBridgePort, EventBus, Observer y RAG upstream permanecen únicos. Cyber SDK lectura acotada; ampliar sólo con autorización.
## Fronteras
Z0 cuarentena, Z1 confianza, Z2 control, Z3 builds no confiables, Z4 inferencia local, Z5 producción GitOps, Z6 evidencia/recuperación. Cuatro perfiles LAB/CONNECTED/RESTRICTED/AIRGAP; no confundir categoría ENS con conectividad. Plataforma generadora, cada app, infra, proveedores y operación son alcances distintos. Seguridad mínima desde primer patchset; G5 formaliza evidencia, no pospone controles.
## Autoridad
Roles institucionales y responsables designados; el técnico no adquiere potestad por administrar software. Release approval ligado a artefacto/plan/política/tenant, invalidado por cambios. Ningún agente se autoaprueba. PMV sintético; actos vinculantes, datos reales, firma/registro oficial excluidos.