# Hallazgos y gates
| ID | Riesgo | Acción/propietario | Cierre |
|---|---|---|---|
| F09-01 | cartera 780 no implementada | factory: ampliar por necesidad, no cuota | G4 activos verificados |
| F09-02 | dependencias y schemas parciales | arquitectura: validar grafo y contratos efectivos | G1/G4 |
| F09-03 | reuse DEFER | responsable funcional/jurídica: evaluar releases/licencias | G0/G4 aprobación |
| F09-04 | API mock incompleta | QA: validar OpenAPI y ampliar lecturas, asignación, inspecciones, órdenes y exports | G4 contract tests |
| F09-05 | bypass HTTP/legacy | runtime: mapa dispatch, PDP y receipts | G3 negativos |
| F09-06 | integración oficial no autorizada | contratación: adhesión, WSDL y finalidad | G7 |
| F09-07 | accesibilidad no medida | UX: pruebas manuales y automáticas | G4 |
| F09-08 | crypto y egress pendientes | seguridad: perfiles MT06–08 | G5 |
| F09-09 | schemas ilustrativos | ingeniería: imports reales y DB migrations | G1 |
| F09-10 | evidencia no ejecutada | QA: harness y revisión independiente | G4/G6 |
G0-F1 READY_FOR_REVIEW parcial; G1/G3/G4/G5/G6/G7 OPEN. No promoción, contratos no compilados, OpenAPI no validado con herramienta. No afirmar catálogo P0 totalmente trazable: refs iniciales genéricas, requisitos exactos pendientes. Handoff MT10: consolidar backlog por dependencia y riesgo, cerrar duplicidades de IDs/gates, fijar requisitos y criterios antes de implementación.