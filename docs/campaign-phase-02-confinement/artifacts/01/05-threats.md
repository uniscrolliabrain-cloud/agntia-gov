# Riesgos y hallazgos
| ID | Severidad | Evidencia/escenario | Acción/propietario | Cierre |
|---|---|---|---|---|
| H01 | crítica | S03/S04 acceso Git permite copia | infra: Git interno y sesión gestionada | N09/N10 |
| H02 | crítica | S01 host network no cubierto | infra: admission y perímetro separado | N31 |
| H03 | crítica | S02 red no controla contenido HTTP | runtime: proyección y broker | N01–07 |
| H04 | crítica | MT05/06 salida por proveedor y herramientas | cognición: admisión por intento, no fallback | N13–15 |
| H05 | crítica | admin con privilegio amplio | seguridad: plano separado, MFA y revisión | N22/N25 |
| H06 | alta | dependencia externa build | infra: mirror, cuarentena y digest | N19/N27 |
| H07 | alta | logs/backups como salida | SOC/custodia: almacenamiento interno | N16/N17 |
| H08 | alta | aplicaciones generadas pueden abrir canales | factory: misma política y admission | N26 |
| H09 | alta | datos visibles capturables | endpoint: minimizar vista, aceptar riesgo residual | N29 |
| H10 | alta | observación del fundador puede transferir datos | Observer: ámbito y agregación | N30 |
| H11 | crítica | baseline fase01 aún no fijado | arquitectura: inventario real y regression | F2-G0 |
| H12 | alta | autorización de salida aún no implementada | custodia: broker MT03, bloqueo inicial | F2-G3 |
Todos abiertos. No puntuación formal ni riesgo aceptado. Amenazas por agente manipulado, usuario interno, dependencia, proveedor, administrador, endpoint y app generada; no diseñar técnicas de evasión, probar sólo fixtures autorizados. No prometer detección de todos canales encubiertos.