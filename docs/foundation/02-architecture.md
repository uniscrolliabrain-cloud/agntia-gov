# Arquitectura y contratos de integración
Reutilizar agente (kernel, runtime, cognition, Observer), agntia-coder y agntia-ciberseguridad. Auditar SHA, licencias, dependencias, contratos y estado real antes de clonar. Evitar fork permanente: fijar versiones upstream, ADR de divergencias y pruebas de compatibilidad; separar vertical de núcleo. No duplicar kernel ni crear rutas de ejecución paralelas.
## Capas
1. UX GOV: chat, plan, code, preview, expedientes y control.
2. Cognición Slow: recuperación normativa con fuentes, diseño y propuesta.
3. Kernel: deny-by-default, fail-closed, autorización tenant/actor/capacidad/objeto, aprobación vinculada al hash del plan.
4. Runtime: SOPs durables, idempotencia, colas, timeouts, reintentos, cancelación y replay.
5. Factory: selección de patrones, generación de patchsets, compilación y pruebas.
6. Seguridad y criptografía: servicios comunes, políticas versionadas y perfiles.
7. Observer: causalidad, logs minimizados, trazas, evidencia y alertas.
8. Despliegue: sandbox, staging, producción autorizada, rollback.
## Árbol objetivo (propuesta, no código existente)
apps/gov-web; apps/gov-coder; packages/regulatory-engine; packages/legal-ontology; packages/compliance-policies; packages/crypto-agility; packages/public-interoperability; factory/{templates,boilerplates,patterns,skills,sops,few-shots}; knowledge/{europa,espana,autonomias,municipios}; verification; evidence; deployment; docs.
## Contratos
ProjectIntent, TenantContext, Actor, Capability, SystemClassification, LegalRequirement, PolicyDecision, GenerationPlan, Patchset, Approval, ExecutionEvent, Evidence, ReleaseManifest. IDs estables, Zod/Pydantic según frontera, schemaVersion, correlationId, causalParent, hashes, sourceRef. Las decisiones desconocidas bloquean operaciones sensibles. Reusar nomenclatura y tipos upstream tras auditoría. Separar plano control, ejecución y datos. El LLM nunca recibe credenciales ni decide permisos.
## Flujo
Intención → clasificación → búsqueda de reutilización → plan → aprobación → generación en sandbox → tests → evaluación de evidencias → autorización humana → despliegue → observación → mantenimiento. Cambios del plan invalidan aprobación. Todo efecto externo pasa por capacidades registradas.