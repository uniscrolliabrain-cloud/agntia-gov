# Verificación, evidencia y expedientes
Cada release genera un expediente verificable, no un certificado legal emitido por IA.
## Evidencias
Intención y alcance; clasificación de sistema; análisis de riesgos; matriz obligaciones/controles/tests; búsqueda de reutilización; arquitectura y flujos de datos; roles y permisos; threat model; inventario software y criptográfico; pruebas funcionales y seguridad; accesibilidad automática y manual; privacidad/EIPD cuando proceda; licencias; versiones de políticas; aprobaciones; hashes de código/artefactos; configuración sin secretos; manual operación, backup, rollback e incidentes.
## EvidenceRecord
id, tenant, project, release, controlId, testId, result, artifactHash, toolVersion, timestamp, actor, causalId, sourceRevision, retention, reviewStatus. Diferenciar PASS, FAIL, NOT_RUN, NOT_APPLICABLE con justificación, NEEDS_REVIEW. No convertir falta de resultado en PASS. Logs resistentes a manipulación, acceso limitado, minimización y conservación.
## Tests
Unitarios, integración, contratos, E2E, autorización negativa, aislamiento, replay, idempotencia, concurrencia, carga, accesibilidad, recuperación, seguridad cadena suministro, interoperabilidad y crypto. Fixtures sintéticos; pruebas manuales y externas según exigencia. Verificar aplicación generada además de plataforma generadora.
## Gate de PMV
Tres apps reproducibles desde intención; compilación y tests ejecutados; preview sin datos reales; sin efectos externos no autorizados; evidencia exportable; revisión humana; restauración/rollback probado. Fallo bloquea release. Producción requiere evaluación y autorizaciones adicionales específicas. No confundir CI verde con conformidad ENS.