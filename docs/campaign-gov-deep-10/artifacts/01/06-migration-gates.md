# Migración por gates, no calendario
| Subgate | Dependencia | Criterio y evidencia | Estado |
|---|---|---|---|
| G0-A1 inventario | baseline | SHA y rutas críticas | READY_FOR_REVIEW |
| G1-A1 decisión composición | G0-A1 | ADR revisado, licencias y compatibilidad real | OPEN |
| G1-A2 baseline ejecutable | G1-A1 | checkout desechable, lockfile, pnpm typecheck/gate y suites focales | OPEN |
| G1-A3 contratos | G1-A2 | schemas exactos, crosswalk y ausencia de huérfanos | OPEN |
| G2-A1 distribución | G1-A3 | manifiestos soportados, instalación offline, DB y modelos | OPEN |
| G3-A1 autoridad | G1-A3 | perfil gobernado, transaction/lock obligatorios, tests negativos | OPEN |
| G4-A1 coding y factory | G2-A1/G3-A1 | bridge, assets y tres apps reproducibles | OPEN |
| G5-A1 cualificación | G2/G3 | alcance certificaciones, crypto y controles | OPEN |
| G6–G8 | anteriores | expedientes, aceptación, operación y conformidad específica | OPEN |
## Pruebas de entrada
En copia desechable autorizada, revisar package.json/lockfile y scripts antes de ejecutar; pnpm typecheck, pnpm gate, tests focales de approval binding, atomicity, pattern integrity, code launch, tenancy y snapshots. No instalar sin revisar dependencias ni ejecutar scripts externos automáticamente. Para cada prueba registrar SHA, entorno, resultado, salida y revisor. Todas NOT_RUN.
## Orden de patchsets futuro (no ejecutados)
P01 baseline reproducible y distribución; P02 perfil obligatorio gobernado y wiring; P03 identidad municipal y ontología; P04 política legal/reuse; P05 OpenShift adapters y build; P06 gateway IA/ACL; P07 cyber y crypto; P08 Factory y UI; P09 evidencia y aceptación. Cada cambio sujeto a auditoría previa de rutas y aprobación. No asignar fechas ni porcentajes.
## Handoff MT02
Usar identidad y capabilities reales como límites: no confundir persona conversacional con órgano competente; modelar actor/organización/competencia como referencias verificadas y mapear autoridad a PDP. Mantener tres casos sintéticos candidatos hasta contraste de reutilización. No diseñar un segundo sistema de roles ejecutables.