# Crosswalk seguridad real
Base agente 0643edc9e33653ae78be727fde6eafa4c5b5e4e6, cyber 5b89e624051d04f7416b4b1b4c8d673ea5bff402. Evidencias heredadas de MT01 artifacts/01/01-baselines.md, 02-reuse-matrix.md, 03-findings.md y MT06 artifacts/06/03-upstream.md; no nueva auditoría de código en este turno. No afirmar HEAD actual. 
| Acción | Evidencia anterior | Cambio propuesto / test |
|---|---|---|
| S-A01 | kernel/kernel.ts L25–40,77–93; F02 | transacción y lock exigibles en composición GOV; P10 |
| S-A02 | registry y runner F01, R05–06 | impedir modo legacy, published/governed_v2 en todas rutas; P15 |
| S-A03 | SOPExecutor F06 | enumerar rutas directas, comprobar fence y receipt; P15 |
| S-A04 | KernelContext y tenantOf F03 | identidad servidor, tenant obligatorio y autoridad MT02; P02/P03 |
| S-A05 | model-chain.ts L39–46,79–88,104–113,155–176 | prohibir fallback OpenRouter y cadena no elegible; P12 |
| S-A06 | embeddings.ts L5,27–40; providers.ts L1–7,25–36 | egress de embeddings/CLI y secretos fuera contexto; P12/P17 |
| S-A07 | observer admission F07 | extender frontera común sin PDP paralelo; P12 |
| S-A08 | CodeBridgePort R14, Dockerfile F05 | sandbox GOV separado, no shell privilegiado; P17 |
| S-A09 | CyberSdkBridge R16, F08 | sólo lecturas gobernadas; no ampliar sin contrato; P21 |
| S-A10 | adversarial lab F09 | utilizar fixtures sintéticos y autorización de alcance; P16/P21 |
| S-A11 | PatternCompiler/publication F11 | mantener digest/approval, revalidar release; P05/P09 |
| S-A12 | Store wiring R25 | verificar DB transacciones, RLS o aislamiento equivalente, backup; P03/P19 |
Pruebas existentes se referencian en MT01 baseline; no se ejecutaron. Gaps: inventario de dispatch, configuración efectiva, middleware, rutas web, worker, subprocess, red, DB y CI. Antes de implementar revalidar SHAs y rutas. No modificar upstream.