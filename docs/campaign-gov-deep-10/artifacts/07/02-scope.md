# Alcance y responsabilidades
Separar S-GEN plataforma generadora (código, prompts, plantillas, build, credenciales), S-APP cada aplicación municipal (datos, servicio y autoridad), S-INF infraestructura (cluster, red, almacenamiento, identidad), S-EXT proveedor contratado, S-OPS operación. Clasificar dimensiones disponibilidad, autenticidad, integridad, confidencialidad, trazabilidad por información/servicio y dependencia, conforme anexo I y revisión competente. No asignar Alta por marketing o tamaño. ENS Alta objetivo de diseño, información clasificada excluida. Segregación de subsistemas sólo si delimitación y dependencias demostradas; no bajar categoría mediante etiqueta.
| Función | Responsable propuesto | Evidencia |
|---|---|---|
| Información y servicio | institución designada | inventario, valoración y aceptación |
| Seguridad | responsable designado independiente | riesgos, SoA, criterios, incidentes |
| Sistema | operador designado | configuración, operación, restauración |
| Privacidad | responsable tratamiento con DPD | finalidad, contratos, EIPD si aplica |
| Desarrollo | ingeniería GOV | SBOM, build, pruebas, remediación |
| Proveedor | titular contrato y proveedor | alcance contractual, certificados, evidencia de controles |
| Auditoría | evaluador independiente competente | informe, no conformidades, revisión |
SoA por sistema: controlId, sourceRevision, dimension, category, applicability, reinforcementIds, rationale, implementationRefs, inheritedEvidenceRefs, owner, testRefs, review, expiry. UNKNOWN no equivale a NA; controles heredados requieren prueba de alcance, configuración, vigencia y responsabilidad residual. Alta requiere análisis formal de riesgos op.pl.1 R2; tabla de amenazas propuesta no sustituye análisis formal. Perfiles LAB sintético, CONNECTED allowlist institucional, RESTRICTED sin egress runtime, AIRGAP sin conexión externa; clasificación distinta de conectividad.