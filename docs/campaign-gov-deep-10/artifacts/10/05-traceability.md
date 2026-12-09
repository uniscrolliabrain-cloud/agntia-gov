# Matriz transversal de requisitos críticos (agrupados)
Cada fila enlaza evidencia previa, patchsets y aceptación. No afirmar cobertura fila a fila de 46 obligaciones, 48 controles o todos los fixtures; esa reconciliación es bloqueante PS05/09/11. IDs locales namespace MTxx:ID.
| Req | Necesidad | Origen | PS | Prueba/aceptación | Gate |
|---|---|---|---|---|---|
| CR01 | autoridad única y actor causal | MT01:R01–07; MT02:O01 | 03/04 | MT07:P02/05/15 | G3 |
| CR02 | tenant y ámbito | MT01:R03; MT02:O02 | 03/04 | MT07:P03/06 | G3 |
| CR03 | atomicidad y replay | MT01:F02 | 04 | MT07:P10 | G3 |
| CR04 | normativa y vigencia | MT03 matriz | 05 | MT07:P22 | G0/G3 |
| CR05 | reuse y licencia | MT04 assessment | 01/05 | MT02:F15 | G1/G4 |
| CR06 | airgap reproducible | MT05 BOM/topology | 06/08 | MT05 suite | G2 |
| CR07 | multimodelo autorizado | MT06 admission | 07 | MT07:P12 | G2/G3 |
| CR08 | RAG con ACL y fuentes | MT06 rag | 07 | MT07:P03/16 | G3 |
| CR09 | sandbox/supply chain | MT07:T08–10 | 08/09 | MT07:P09/17 | G2/G5 |
| CR10 | SoA y riesgos | MT07 controls | 09 | MT07:P01/04 | G5 |
| CR11 | continuidad y revocación | MT07 operations | 09/18 | MT07:P19/20 | G5/G8 |
| CR12 | crypto y CBOM | MT08 matrix | 10 | MT08:QP01–24 | G5 |
| CR13 | factory versionada | MT09 registry | 11 | grafo/publication/approval | G4 |
| CR14 | reservas sintéticas | MT09 slice A | 12 | MT09 reservation fixtures | G4 |
| CR15 | avisos sintéticos | MT09 slice B | 13 | MT09 report fixtures | G4 |
| CR16 | parques sintéticos | MT09 slice C | 14 | MT09 asset fixtures | G4 |
| CR17 | UX accesible | MT09 UX | 15 | keyboard/manual/reader | G4 |
| CR18 | interoperabilidad y no registro falso | MT09 connectors | 15/17 | mock contract and adhesion | G4/G7 |
| CR19 | evidencia y export | foundation10; MT07 | 16 | manifest integrity + restore | G6 |
| CR20 | piloto legal y operación | foundation12; MT03 | 17/18 | aceptación institucional | G7/G8 |
Todas pruebas NOT_RUN. Ninguno de estos 20 grupos carece de PS, pero no se ha demostrado ausencia de requisitos críticos huérfanos a granularidad completa. PS05/09/11 deben expandir mapping por obligación/control/asset/test y validar refs antes de cierre.