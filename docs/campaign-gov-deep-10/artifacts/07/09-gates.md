# Auditoría independiente y cierre
| Gate | Condición | Evidencia / estado |
|---|---|---|
| G0-S1 | alcance y fuentes | READY_FOR_REVIEW documental parcial |
| G1-S1 | clasificación y SoA completa, análisis formal donde exigible | OPEN |
| G1-S2 | componentes aprobados y condiciones empleo | OPEN; Q01/02 sólo fichas verificadas |
| G2-S1 | instalación aislada y hardening probado | OPEN |
| G3-S1 | identidad/PDP/dispatch/atomicidad | OPEN; P02/03/05/10/15 |
| G4-S1 | factory y apps con suites negativas | OPEN |
| G5-S1 | threat model y riesgos residuales aprobados | OPEN; T01–20 |
| G5-S2 | continuidad e incidentes ensayados | OPEN; P19/20 |
| G7-S1 | conformidad sistema concreto y autorización piloto | OPEN |
Plan de evaluación: fijar alcance y versión generador/infra/apps; designar responsables; clasificación y SoA; recoger evidencia de proveedor y componentes; evaluación interna y retest independiente; contratar entidad acreditada/reconocida cuando corresponda según régimen vigente (ver portal ENS y guías 802/808/809); confirmar acreditación y alcance; auditoría organizativa, técnica y operacional; registrar no conformidades y cierre; declaración/certificación según categoría y procedimiento aplicable; vigilar cambios, renovación y revocación. No autoemitir certificado ni confundir informe de laboratorio con conformidad. Consultar vigencia y auditorías exigibles antes de fijar calendario legal.
Hallazgos: H01 alcance no clasificado (G1); H02 SoA parcial (G1); H03 cualificación BOM pendiente (G1); H04 PES no leído (G1); H05 OCP certificación no ENS (G1); H06 legacy (G3); H07 atomicidad (G3); H08 egress (G2/G5); H09 sandbox (G2); H10 auditoría/restore no ejecutados (G5); H11 responsabilidad proveedor no contractual (G7); H12 perfil SSG por evaluar (G0). Dueños respectivos seguridad, seguridad, contratación, infra, seguridad, runtime, runtime, cognición, infra, operación, contratación, jurídica. Evidencias y cierre en 02–08. A12/A06 parcialmente atendidos; no gate productivo cerrado.
Handoff MT08: CBOM, perfiles híbridos autorizados vs experimentales, PES de crypto, claves, firma legal y prohibición downgrade. MT10 consolidará pruebas y requisitos sin duplicar registros.