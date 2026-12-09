# Hallazgos y gates MT04
| ID | Severidad | Evidencia / impacto | Acción / propietario propuesto | Gate y cierre |
|---|---|---|---|---|
| R01 | High | B01 arquitectura federada; estudio DOI obstáculos | arquitectura+jurídica: contratos por finalidad | G1: intercambio autorizado probado |
| R02 | High | B02 especificaciones no implementación | factory: contract tests | G4: suite por bloque |
| R03 | Medium | B03 métricas dinámicas, sin denominador elegible | producto: registrar ventanas/unidades | G0: fuente fechada y límites |
| R04 | High | B04 MIT Docs no suite completa | licencias: revisión por artefacto | G1: BOM y derechos |
| R05 | High | B05 microservicios multi-tenant no aseguran aislamiento | seguridad: pruebas tenant y wiring | G3/G5: negativos ejecutados |
| R06 | High | B06/B07 AGPL y potestades | legal/funcional: licencia y alcance | G4: no voto vinculante PMV |
| R07 | High | B08 datos menores fuera PMV | funcional: sólo patrón | G4: fixtures sintéticos |
| R08 | High | B09 comunidad sin autoridad transversal | gobierno: acuerdos y separación | G1/G3: prueba tenant |
| R09 | High | B10 reglas no autorización | jurídica/kernel: revisión previa | G3: UNKNOWN y revocación |
| R10 | Critical | búsquedas CTT/EU parciales | comprador/funcional: búsqueda interna y evidencia | G0/G4: decisión revisada |
| R11 | High | A1/B1/C1/C2 tags y licencias pendientes | técnico/jurídica: congelar release y SBOM | G1: licencia y soporte aprobados |
| R12 | High | manifest sin titularidad/schema | OSPO: validación y revisión | G4: publicación autorizada |
| R13 | High | portabilidad sin prueba | infraestructura: import/restore | G2/G5: logs de prueba |
## Fixtures NOT_RUN
F01 solución adecuada sin decisión→DENY; F02 licencia UNKNOWN→DEFER; F03 versión cambia→invalidar aprobación; F04 consulta negativa parcial→no declarar inexistencia; F05 manifest inválido→rechazar; F06 secreto en export→bloquear; F07 dependencia offline falta→bloquear; F08 tenant B recibe overlay A→DENY; F09 contrato API incompatible→bloquear promoción; F10 vulnerabilidad crítica sin resolución→bloquear; F11 export/import sintético→preservar relaciones; F12 usuario intenta usar métrica de adopción como prueba seguridad→rechazar claim. Precondiciones: candidatos sintéticos, política fijada, harness independiente, reviewer; evidencia esperada receipts y resultados versionados. No pruebas observadas.
G0-R1 READY_FOR_REVIEW documental parcial; G0-R2 búsqueda y comparabilidad OPEN; G1-R1 versiones/licencias OPEN; G4-R1 Reuse Gate OPEN; G5-R1 seguridad y portabilidad OPEN. A11/A16 parcialmente atendidos; G0/G1 no cerrados. MT05: exactitud de BOM OCP/Kubernetes, soporte, mirrors offline, perfiles y pruebas de instalación; no arrastrar dependencia externa sin revisión.