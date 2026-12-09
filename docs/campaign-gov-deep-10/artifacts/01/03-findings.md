# Hallazgos y acciones
| ID | Severidad | Evidencia | Impacto | Acción / propietario propuesto | Gate y cierre |
|---|---|---|---|---|---|
| F01 | Crítica | registry L5–21; runner L1–28 | modo legacy conserva lecturas sin controles completos | arquitectura: fijar published/governed_v2, startup fail-closed y cobertura | G3; pruebas legacy rechazado y rol vigente |
| F02 | Crítica | kernel L25–40,77–93; evidence-atomicity L120–127 | transacción opcional conserva comportamiento secuencial | runtime: composición GOV exige transaction y lock adecuados | G3; rollback comprobado y configuración incompleta rechazada |
| F03 | Alta | KernelContext L16–32; tenantOf L87–93 | scope opcional y roles genéricos no prueban autoridad municipal | identidad: derivar contexto autenticado; no inferir autoridad de owner/persona | G3; E2E tenant/actor/session |
| F04 | Alta | coder README L3–21; manifest L8–13 | biblioteca vacía, no segundo motor | factory: poblar activos sobre contratos reales; revisar host y licencia | G4; paquete reproducible y capacidades publicadas |
| F05 | Alta | code-run L1–43; Dockerfile.coder L1–20 | bridge existente pero VM experimental y build conectado | infra: adaptador CodeBridgePort hacia sandbox GOV, sin duplicar claim | G2/G4; ejecución desconectada y receipt |
| F06 | Alta | sop-executor L16–18,747–748,1293–1304 | coexistencia de rutas tools y fallback requiere trazabilidad | runtime: mapa de dispatch y modelo, demostrar ausencia de bypass | G3; tests por ruta y fallback |
| F07 | Alta | ObserverAdmission L8–20; provider L8–19 | admisión Observer no demuestra control universal de egress | cognición: política transversal en proveedor/router y bridge | G2/G5; test features y regiones prohibidas |
| F08 | Alta | CyberSdkBridge L1–28; cyber README L1–16 | sólo lectura acotada comprobada; no GO cyber productivo | seguridad: extender por contrato autorizado, no proxy libre | G5; alcance, pruebas y revisión |
| F09 | Alta | adversarial README L52–58; Authorizer L23–56 | laboratorio mock no verifica modelos/OCI reales | seguridad: ejecutar fixtures en lab autorizado, registrar BLOCKED | G5; resultados reproducibles, no extrapolar |
| F10 | Alta | fly.toml L4–28 | configuración actual dependiente de servicios externos | infra: overlays GOV y mirrors; no importar config/secrets | G2; zero egress en airgap |
| F11 | Alta | pattern-compiler L7–20; publication L18–57 | duplicar compilador destruiría integridad de publicación | factory: extender metadatos, preservar digest, approval y semantic identity | G4; composición y activación verificadas |
| F12 | Alta | package.json licencia MIT, coder private | derechos transitivos y licencia de distribución sin verificar | jurídico/engineering: SBOM/licencias por artefacto | G1/G5; revisión de derechos |
| F13 | Alta | baseline GOV 46 docs; tipos ilustrativos | contratos huérfanos y dos registros de gates | arquitectura: mapa canónico, crosswalk, resolver versiones | G1; sin tipos autoridad duplicados |
| F14 | Media | apps/server/package.json 404 | empaquetado server no demostrado independiente | engineering: verificar build root y artefactos | G1; build reproducible en copia desechable |
| F15 | Alta | tests leídos, no ejecución | código y pruebas existentes no prueban integración | QA: ejecutar gate y suites focales en SHA exacto | G1/G3; logs y revisión |
Todas acciones propuestas, sin cambios de código. Referencias completas en 01-baselines. Dependencias: MT03 políticas; MT05 infraestructura; MT06 modelos; MT07 seguridad; MT08 crypto; MT09 factory; MT10 cierre.