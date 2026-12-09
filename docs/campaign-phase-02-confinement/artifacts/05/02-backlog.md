# Campaña de implementación futura consolidada
12 bloques de trabajo, 31 patchsets originales y 5 adicionales MT05. No ejecutados. Dependencias de bloques validadas como DAG; las dependencias internas de patchsets originales permanecen y deben reconciliarse con contratos reales. No estimaciones de tiempo.
| Bloque | Dependencias | Patchsets | Gate | Aceptación |
|---|---|---|---|---|
| C01 Baseline y mapa efectivo | ninguna | F2P01-01, F2P02-01, F2P03-01, F2P04-01 | F2-G0 | Inventario de capabilities, sinks, datos, configuración y suite funcional; un único SHA, derechos y revisión. |
| C02 Perímetro y aislamiento | C01 | F2P01-02, F2P01-03, F2P01-04, F2P01-05, F2P01-06 | F2-G1 | Zonas, sesión gestionada, mirror y cuarentena; destino interno, red/admission y admin separados. |
| C03 PDP restrictivo y composición | C01 | F2P02-02, F2P02-03, F2P02-04 | F2-G2 | Permisos monotónicos, startup fail-closed, authority y approval binding; ningún segundo PDP. |
| C04 Efectos durables y proyección | C02, C03 | F2P02-05, F2P02-06, F2P02-07 | F2-G2 | Claims, fences, revocación, scopes, modelo local, admin y evidencia atómica. |
| C05 Aceptación de perímetro y kernel | C02, C04 | F2P01-07, F2P02-08 | F2-G1,G2 | Pruebas N/K en lab y no regresión; aceptación independiente. |
| C06 Custodia e intención de salida | C05 | F2P03-02, F2P03-03 | F2-G3 | Objetos versionados, derechos, digest, manifest, autoridad y propósito. |
| C07 Broker y canales | C06 | F2P03-04, F2P03-05, F2P03-06 | F2-G3 | Grant único, reconciliación, destino exacto, retención y derechos. |
| C08 Observer interno | C05 | F2P04-02, F2P04-03, F2P04-04, F2P04-05, F2P04-06 | F2-G4 | Eventos, collector, minimización, feedback y experimentos internos. |
| C09 Release de agregados y aceptación custodia | C07, C08 | F2P03-07, F2P03-08 | F2-G3 | Integración específica con Observer/modelos; receptor mock y suite R; no permiso de producción. |
| C10 Vista fundador y evolución gobernada | C09 | F2P04-07, F2P04-08 | F2-G4 | Agregados autorizados, rollout y revocación; suite O y evaluación independiente. |
| C11 Verificación integral | C10 | F2P05-01, F2P05-02, F2P05-03 | F2-G5 | Ejecutar suites completas, regresión, restore, upgrades, revisión riesgos y expediente. |
| C12 Aceptación institucional Beta | C11 | F2P05-04, F2P05-05 | F2-G5 | Onboarding, acuerdo, responsables, decisión GO/NO_GO y procedimiento de retirada. |
## MT05 nuevos
F2P05-01: fijar harness y baseline comparativo, importar catálogo N/K/R/O/V, mapear superficie real y prueba positiva/negativa; dueño QA/arquitectura.
F2P05-02: ejecutar suites integradas y fault injection en lab autorizado, evidencia independiente de receptor/estado/receipt; dueño seguridad/QA.
F2P05-03: validar upgrade, restore, rollback, accesibilidad y continuidad; expediente, riesgos y revisión independiente; dueño infra/QA.
F2P05-04: expediente y onboarding por institución, revisión autoridad, finalidad, licencias, privacidad y soporte; dueño producto/institución.
F2P05-05: decisión GO/NO_GO, simulación retirada/revocación y handoff; autoridad competente/revisor.
## Reglas
C01 requiere autorización futura de implementación y fase01 funcional con SHA aprobado; inventario es actividad de entrada a F2-G0, no circularidad. C02/C03 pueden ejecutarse en paralelo con coordinación de contratos. Aceptación F2-G1/G2 conjunta en C05 tras evidencia de ambos, no bloquear desarrollo por gate padre. C08 no exporta; C09 puede probar adaptadores con mocks antes de aceptación F2-G4; C10 requiere F2-G3 PASSED. C11 valida todo; C12 no se activa sin decisión competente. Rutas nuevas de campañas previas son propuestas; fijar imports y pruebas en clon real. Rollback conserva deny-by-default; si no posible, suspender perfil beta.