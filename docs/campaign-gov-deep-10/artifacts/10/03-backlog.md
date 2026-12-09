# Backlog ejecutable propuesto
No autorización de escritura upstream. PSxx son paquetes de trabajo, no patchsets aplicados. Cada uno exige baseline HEAD revisado, alcance, no alcance, diff acotado, pruebas y evidencia, rollback y revisor. Las rutas propuestas se confirman en PS02; los símbolos upstream remiten a MT01. No inventar imports.
## PS01 — Baseline reproducible y licencias
Gate: G0,G1. Dependencias: ninguna. Estado NOT_STARTED.
Rutas/contratos: agente/package.json; pnpm-lock.yaml; scripts/gate-report.ts; coder/package.json.
Trabajo: Fijar SHA, verificar derechos y lockfiles, revisar scripts, checkout desechable y ejecutar typecheck/gate focales autorizados; no confiar en CI histórica.
Aceptación: logs, SBOM, SHA y matriz de incompatibilidades. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS02 — Distribución GOV y contratos efectivos
Gate: G1. Dependencias: PS01. Estado NOT_STARTED.
Rutas/contratos: propuesta packages/gov-domain, deployment/gov; upstream packages/domain/src/kernel.ts.
Trabajo: Resolver empaquetado y ports, importación de contratos reales, ADR composición, mapa de dispatch; no duplicar kernel.
Aceptación: build reproducible y tests de contratos. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS03 — Autoridad institucional y tenancy
Gate: G3. Dependencias: PS02. Estado NOT_STARTED.
Rutas/contratos: KernelContext, tenantOf, PolicyDecisionPoint; proposed gov-domain/authority.
Trabajo: identidad server-side, relación institución/tenant/órgano, vigencia de instrumento y propósito; evitar default tenant.
Aceptación: P02/P03/P06, F01–04 MT02. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS04 — Runtime gobernado y evidencia atómica
Gate: G3. Dependencias: PS02. Estado NOT_STARTED.
Rutas/contratos: apps/server/src/kernel/kernel.ts; engine/sop-executor.ts; CapabilityRunner.
Trabajo: hacer obligatorios transaction/lock y governed_v2 en perfil GOV, mapear rutas directas y aprobación efectiva, receipts y reconciliación.
Aceptación: P05/P10/P15, crash/replay y ausencia de bypass. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS05 — Registro jurídico y reuse gate
Gate: G0,G1,G3. Dependencias: PS02, PS03. Estado NOT_STARTED.
Rutas/contratos: propuesta packages/gov-regulatory; PatternCompiler/PDP.
Trabajo: 46 candidatos revisados por aplicabilidad, fuentes versionadas, UNKNOWN bloquea; búsqueda CTT/alternativas y licencia antes de BUILD.
Aceptación: MT03 fixtures, reuse decision por A/B/C. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS06 — BOM y laboratorio soberano
Gate: G2. Dependencias: PS01, PS02. Estado NOT_STARTED.
Rutas/contratos: propuesta deployment/gov/{base,overlays,mirror}; MT05 BOM.
Trabajo: versiones soportadas, exactos digests, identidad, DB/restore, sandbox separado, imports offline.
Aceptación: instalación reproducible y pruebas MT05. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS07 — Admisión multimodelo y RAG
Gate: G2,G3. Dependencias: PS03, PS04, PS06. Estado NOT_STARTED.
Rutas/contratos: apps/server/src/engine/model-chain.ts; embeddings.ts; code/providers.ts; cognition/v2/provider.ts.
Trabajo: adaptar ports, impedir global fallback, egress por intento y feature, ACL y fuentes vigentes, benchmark holdout.
Aceptación: P12/P16 y MT06 benchmark; airgap sin egress. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS08 — Cadena de suministro y sandbox coder
Gate: G2,G4. Dependencias: PS04, PS06. Estado NOT_STARTED.
Rutas/contratos: CodeBridgePort, code_run/code_await; propuesta deployment/gov/build.
Trabajo: build aislado, artefactos firmados, mirror y digest, cancelación/receipts, admission independiente.
Aceptación: P09/P17; build sintético offline. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS09 — Seguridad y cualificación
Gate: G5. Dependencias: PS03, PS04, PS06, PS07, PS08. Estado NOT_STARTED.
Rutas/contratos: propuesta evidence/security; CyberSdkBridge.
Trabajo: SoA completa, análisis formal donde exigible, certificados/PES, vulnerabilidades, delegación acotada y runbooks.
Aceptación: MT07 P01–22 y revisión independiente. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS10 — Criptoagilidad y CBOM
Gate: G5. Dependencias: PS06, PS09. Estado NOT_STARTED.
Rutas/contratos: propuesta packages/gov-crypto; deployment/gov/trust.
Trabajo: inventario real, perfiles autorizados, RFC10024 laboratorio, custodia, evitar downgrade y separar firma legal.
Aceptación: MT08 QP01–24 y gate autorización. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS11 — Pattern Factory y contratos de activos
Gate: G4. Dependencias: PS04, PS05, PS07, PS08. Estado NOT_STARTED.
Rutas/contratos: PatternCompiler/PatternCatalog/publication; propuesta factory/gov.
Trabajo: validar 76 drafts por necesidad, schema y dependencias, exactos controles y tests; no inflar 780.
Aceptación: validación grafo, publicación y revocación. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS12 — Slice A reservas
Gate: G4. Dependencias: PS11. Estado NOT_STARTED.
Rutas/contratos: propuesta factory/gov/templates/reservation.
Trabajo: reuse aprobado, capacity lock, idempotencia, holds, DST, cancelación, UI accesible.
Aceptación: E2E A y race. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS13 — Slice B avisos
Gate: G4. Dependencias: PS11. Estado NOT_STARTED.
Rutas/contratos: propuesta factory/gov/templates/urban-report.
Trabajo: reuse FixMyStreet evaluado, asignación, estados, proyección pública y redirección formal.
Aceptación: E2E B y privacidad. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS14 — Slice C parques
Gate: G4. Dependencias: PS11. Estado NOT_STARTED.
Rutas/contratos: propuesta factory/gov/templates/park-inventory.
Trabajo: reuse GIS evaluado, versión, geometría, órdenes y export controlado.
Aceptación: E2E C y roundtrip. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS15 — UX y adaptadores mock
Gate: G4. Dependencias: PS03, PS11, PS12, PS13, PS14. Estado NOT_STARTED.
Rutas/contratos: propuesta apps/gov-web; packages/gov-connectors.
Trabajo: Plan/Code/Preview, estados reales, revisión y export, contratos mock completos, teclado y lector.
Aceptación: OpenAPI validado, E2E y auditoría accesibilidad. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS16 — Expediente y PMV reproducible
Gate: G6. Dependencias: PS09, PS10, PS12, PS13, PS14, PS15. Estado NOT_STARTED.
Rutas/contratos: propuesta verification/gov; evidence/manifest.
Trabajo: build tres apps desde intención, restore, export, verificación independiente, sin datos reales.
Aceptación: expedientes y aceptación formal interna. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS17 — Piloto institucional autorizado
Gate: G7. Dependencias: PS16. Estado NOT_STARTED.
Rutas/contratos: propuesta docs/pilot; manifests por institución.
Trabajo: contratación, clasificación, adhesión, DPA, evaluación/certificación aplicable, responsables y riesgo residual.
Aceptación: autorizaciones y evidencias del sistema concreto. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

## PS18 — Operación productiva y salida
Gate: G8. Dependencias: PS17. Estado NOT_STARTED.
Rutas/contratos: propuesta operations/gov.
Trabajo: soporte, SLAs, incidentes, actualizaciones, portabilidad, revocación, restauración y revisión vigente.
Aceptación: aceptación operativa y pruebas continuas. Revisión independiente del autor; fallo bloquea dependientes. Rollback: revertir cambio aislado y revalidar gates afectados, nunca degradar controles o borrar recibos.

PS01–02 son primera autorización solicitada futura, no ejecución automática. PS03/04/05/06 pueden solaparse sólo tras dependencias y coordinación de contratos. PS09/10 no son permiso para omitir controles en PS01–08. PS17/18 necesitan institución concreta.