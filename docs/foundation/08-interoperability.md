# Interoperabilidad y soberanía
No asumir acceso a servicios públicos. Diseñar adaptadores con mocks, contratos, sandbox oficial si disponible, autorización institucional y credenciales fuera del LLM.
## Familias
Identidad Cl@ve y eIDAS; firma/validación @firma; intermediación de datos; registros y SIR; DIR3 y SIA; notificaciones y DEHú; archivo y expediente ENI; FACe y pagos si proceden; datos.gob.es; catastro y servicios geográficos; calendarios, correo, GIS y sistemas locales. Verificar disponibilidad, requisitos de adhesión, competencia y base jurídica.
## Contratos
ConnectorManifest, schemas, capabilities, authRef, tenantScope, purpose, rateLimit, retention, auditPolicy, health, mock, integrationTests. Idempotencia y reconciliación; no reintentar efectos no idempotentes a ciegas. Adaptadores no deciden legalidad.
## Soberanía
Opciones on-prem, nube bajo control institucional o servicio gestionado autorizado. Evaluar residencia, transferencias, subencargados, acceso remoto, control claves, portabilidad, dependencia modelo y continuidad. UE no equivale automáticamente a soberanía. Exportar código, datos, configuración, SBOM, evidencias, migraciones y documentación. Contratos y formatos abiertos cuando proceda.
## Modelo de IA
Gateway con allowlist por clasificación, filtros, minimización y políticas de retención; opción local o proveedor aprobado. Nunca enviar datos reales del ciudadano a modelos no autorizados. No prometer que un modelo europeo garantiza cumplimiento.