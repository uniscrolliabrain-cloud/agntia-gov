# Soberanía de modelos y persistencia — ADR propuesto GOV-002
## Fuentes
ALIA: https://alia.gob.es/ (infraestructura pública abierta multilingüe).
Mistral Devstral: https://mistral.ai/news/devstral-2-vibe-cli/ ; ejecución offline: https://docs.mistral.ai/vibe/code/cli/offline-models
CloudNativePG: https://cloudnative-pg.io/ (operador PostgreSQL con replicación nativa; compatibilidad y cualificación concretas pendientes).
## Modelos candidatos
ALIA/BSC para idioma y tareas documentales previa evaluación; Devstral Small y Devstral de Mistral para coding previa licencia y pruebas; embeddings/reranker locales evaluados por corpus. No fijar un modelo universal. Pesos abiertos no implican licencia de producción, ausencia de telemetría, seguridad ni soberanía. Devstral 2 grande tiene requisitos GPU elevados según fabricante; no dimensionar sin benchmark de concurrencia, contexto, cuantización y latencia. Modelos remotos europeos sólo en perfil autorizado tras análisis de subencargados, jurisdicción, retención y transferencias; no fallback silencioso.
## Gateway
ModelManifest: modelId, revision, digest, license, origin, runtime, hardware, tokenizer, supportedTasks, allowedDataClasses, residency, networkPolicy, benchmarkRef, approvalRef, expiry. Modelos y código de inferencia importados y analizados; deshabilitar ejecución remota de código arbitrario. Separar planning, coding, embedding y verificación; kernel determina permisos, no LLM. Registrar referencias y hashes sin almacenar prompts sensibles por defecto.
## Evaluación
Corpus sintético municipal ES y cooficiales; exactitud de citas, abstención, vigencia de fuentes, SQL/TS correcto, tests ejecutados, vulnerabilidades, tool calling, resistencia prompt injection, alucinación normativa, coste energético y latencia p95. Comparar modelos con tareas idénticas y fixtures versionados; revisión humana. Rechazar si no alcanza umbrales definidos antes del ensayo. Ningún benchmark propio ejecutado aún.
## Datos
PostgreSQL institucional con operador soportado o servicio gestionado cualificado; pgvector candidato; separar bases/roles de control, tenants, RAG y auditoría según riesgo. RLS con pruebas y sin roles bypass para workloads. Cifrado según perfil, backup/PITR, replicación, restauración probada, claves externas, retención y exportación. PGlite sólo desarrollo si conviene, no baseline de producción. Datos reales excluidos de PMV. No indexar automáticamente documentos privados en corpus compartido.
## Soberanía verificable
Inventario de origen del software, control de administración, ubicación física, acceso de soporte, claves, contratos, derechos de uso y salida. Nacionalidad europea no es certificación. Aplicar mismos criterios al modelo, GPU/firmware, almacenamiento, backups, logs, DNS y actualizaciones.