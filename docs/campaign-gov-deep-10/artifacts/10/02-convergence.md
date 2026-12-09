# Auditoría de convergencia
Inventario de entrada 151 blobs, árbol no truncado; 80 artefactos MT01–09 (incluye JSON). Releídos directamente los nueve informes, protocolo, decisiones, auditoría baseline, bitácora, índice, gates fundacionales y focales, business. Otros artefactos consultados en turnos anteriores; no relectura íntegra de 151 archivos ni cada hallazgo individual ni revalidación de URLs. Esta matriz cubre los 17 hallazgos iniciales y agrupa riesgos de campaña; no prueba ausencia de huérfanos a nivel fino.
| Hallazgo | Estado | Evidencia | Patchsets | Cierre |
|---|---|---|---|---|
|A01|PARCIAL|MT01 matriz R01–25|01,02|baseline y contratos ejecutados|
|A02|PARCIAL|MT03 46 DRAFT|05|revisión competente por caso|
|A03|RESUELTO_DOCUMENTAL|D01 y gates|02|sin calendario como criterio|
|A04|RESUELTO_DOCUMENTAL|índice campaña y blueprint|02|README enlaza ruta vigente|
|A05|PARCIAL|MT09 76 DRAFT/704 sin definir|11|activos verificados por necesidad|
|A06|PARCIAL|MT05 BOM/MT07 cualificación|06,09|digests, soporte, PES|
|A07|OPEN|todos fixtures NOT_RUN|01,06,16|logs reales y revisión|
|A08|PARCIAL|D03/MT06|07|admisión y rutas elegibles|
|A09|PARCIAL|MT08 CBOM/ADR|10|inventario real y autorización|
|A10|PARCIAL|MT02/09 journeys|12,13,14,15|E2E y requisitos exactos|
|A11|PARCIAL|MT04 alternativas DEFER|05|búsqueda y licencias por release|
|A12|PARCIAL|MT07 48 candidatos|09|SoA y análisis formal|
|A13|PARCIAL|MT01 crosswalk/MT09 schemas|02,04,11|imports y pruebas|
|A14|PARCIAL|MT09 mocks|15,17|contratos oficiales y adhesión|
|A15|PARCIAL|MT10 registro canónico|16|validación dependencias y responsables|
|A16|PARCIAL|registros de fuentes sin snapshots|05,09,10|versiones y hashes revisados|
|A17|PARCIAL|MT10 modelo variables|18|mediciones y contratos|
## Resoluciones
C01 calendario histórico: superseded por D01. C02 soberanía: local autónomo y remoto institucional europeo autorizado, no exclusión por nacionalidad. C03 arquitectura: motor coding en agente; coder no motor separado. C04 780 objetivos vs 76 drafts: cartera, no entrega. C05 casos PMV vs reuse: mantener fixtures, BUILD DEFER hasta decisión. C06 ENS Alta objetivo, no categoría universal ni certificación de componente heredada. C07 PQ: RFC10024 según investigación MT08; perfil productivo bloqueado hasta autorización; no firma legal PQ unilateral. C08 Gate G5 después de G4 no permite posponer seguridad, controles obligatorios por patchset. C09 evidencias y aprobaciones: no otro bus/ledger/PDP. C10 numeraciones locales repetidas: usar namespace MTxx:ID; no renumerar fuente. C11 coste y fechas de normas: no estimación temporal de proyecto. C12 8 operaciones mock no API completa.
Pendientes explícitos: revisión normativa y fuentes originales, licencias, inventario CTT/EU, BOM exacta, runtime/DB/dispatch/CI real, adhesiones, lab, benchmarks y auditoría. Los informes READY_FOR_REVIEW parcial no equivalen a cierre G0.