# Matriz de capacidades P0 y decisiones propuestas
REUSE = conservar contrato/implementación candidata, no aprobación; ADAPT = extender por puerto sin duplicar; BUILD = gap GOV; REMOVE = excluir del perfil GOV, no borrar upstream. Evidencias con SHA en 01-baselines. Todos los tests NOT_RUN.
| ID | Capacidad | Decisión / contrato real | Gap y prueba exigida |
|---|---|---|---|
| R01 | Identidad causal | REUSE KernelContext / domain KernelPort | Actor institucional, autoridad y tenant de origen; test actor no forjable |
| R02 | Autorización | REUSE PolicyDecisionPoint, PolicyContext/Target | role mapping institucional y policies GOV; negar acceso sin permiso actual |
| R03 | Tenancy | ADAPT tenantOf/TenantResolver | verificar scope HTTP, worker, DB, RAG, cache y eventos; aislamiento E2E |
| R04 | Evidencia atómica | ADAPT KernelDeps.transaction/lock | obligatorio en GOV; test rollback si auditoría falla y startup sin dependencia |
| R05 | Capacidades | REUSE CapabilityContract/CapabilityProvider | published + governed_v2 propuesta; impedir legacy y colisión de IDs |
| R06 | Claims y ejecución | REUSE CapabilityRunner / CapabilityStepReceipt | verificar todos los dispatch, fences y resultados ambiguos; crash/replay |
| R07 | Aprobación | REUSE binding actual, no nuevo motor | mapear approval release/policy/evidence a contrato efectivo; test cambio digest/tenant/conexión |
| R08 | SOP | ADAPT SOPExecutor/sopSchema | cerrar rutas directas y modelo fallback, comprobar reanudación; tests negativos por tool |
| R09 | Pattern Factory | REUSE PatternCompiler, PatternCatalog, stageApprovedPattern/activateApprovedPattern | agregar metadatos GOV vinculados a ID/version/digest; ciclos, cambio contrato, publicación |
| R10 | Bus/grafo | REUSE EventBus/schema registry/KernelPort | eventos GOV versionados y proyecciones; replay/retención, no bus paralelo |
| R11 | Cognition | ADAPT StreamingProvider/SlowProvider | política multimodelo y lane; propuesta sin autoridad |
| R12 | RAG | ADAPT PreparedRagPort/ProfessionalRagPin | corpus jurídico, vigencia, ACL y recuperación local; test cita y aislamiento |
| R13 | Observer | ADAPT ObserverAdmission/ObserverEgressPolicy | aplicar admisión a todas las rutas de IA, no sólo observer; denegar región/features |
| R14 | Coding | ADAPT CodeBridgePort/code_run/code_await | bridge OpenShift job/sandbox, receipt y cancelación, no shell privilegiado |
| R15 | Coder biblioteca | ADAPT @agntia/coder distribution/inspectHost | hoy sólo instalación técnica; poblar activos y revisar identidad host; test paquete |
| R16 | Cyber | REUSE/ADAPT CyberSdkBridge/SecurityIdentity | sólo lectura gobernada comprobada, nuevas operaciones con scope propio; test tenant y grants |
| R17 | Adversarial lab | ADAPT Authorizer + fixtures sintéticos | OCI/runtime y herramientas reales no verificados; test autorización y retest en lab |
| R18 | Infraestructura | BUILD perfil OpenShift/airgap | Dockerfile actual no basta; instalar desde BOM offline y no root |
| R19 | Normativa | BUILD registro de requisitos y predicados | activar por policy upstream, revisión humana; test UNKNOWN bloquea |
| R20 | Crypto | BUILD adaptador crypto-agile autorizado | CBOM, HSM, TLS, firma legal y perfil; MT08 |
| R21 | Interoperabilidad | BUILD adaptadores mock/contratos | adhesión institucional, no conexión real; MT09 |
| R22 | UX municipal | ADAPT chat/plan/code (ubicación exacta UI pendiente) | journeys, roles, accesibilidad y approval; MT02/09 |
| R23 | Aplicaciones y expediente | BUILD sobre Factory y evidence/receipts | tres demostradores, prueba build/E2E y export |
| R24 | Dependencias externas | REMOVE del baseline obligatorio Fly/Neon/OpenRouter y servicios no aprobados | no borrar upstream; sustituir por configuración/puertos; test sin egress |
| R25 | Persistencia | ADAPT Store/Postgres (wiring exacto pendiente) | transacciones, RLS, backup/restore y migración; MT05/07 |
## Regla
Cada fila identifica contrato real o gap; no significa que la capacidad esté operacionalmente verificada. La autoridad de aprobación sigue en agente; GOV define obligaciones adicionales y metadatos, nunca concede permiso por sí mismo.