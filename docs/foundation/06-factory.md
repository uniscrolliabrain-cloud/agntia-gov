# Pattern Factory: industrialización del conocimiento
Inventario objetivo inicial: 30 plantillas SaaS, 20 boilerplates, 100 skills tipadas, 50 SOPs, 200 few-shots, 100 patrones de seguridad, 50 contratos normativos, 30 conectores y 200 tests reutilizables. No son entregables ya realizados; priorizar pocos activos maduros antes de ampliar.
## Taxonomías
Plantillas por dominio municipal, riesgo, tipo de usuario, proceso, datos, canal y modo despliegue. Boilerplates: CRUD, agenda, inventario, portal público, dashboard, workflow, formularios, GIS, datos abiertos, integración, jobs, gestión documental. Skills: análisis, modelado, UX, backend, frontend, datos, seguridad, crypto, accesibilidad, interoperabilidad, testing, operación, documentación. SOPs: descubrir, reutilizar, diseñar, generar, validar, aprobar, desplegar, mantener, retirar.
## Contrato de activo
id, kind, version, status, owner, inputSchema, outputSchema, preconditions, requiredCapabilities, legalControlIds, threatIds, dependencies, supportedProfiles, tests, evidence, approvalPolicy, source, license, checksum. Grafo de composición; detectar ciclos e incompatibilidades. Estados draft/reviewed/verified/deprecated.
## Ejemplo skill
id gov.skill.reservation.capacity; input recurso, intervalo, aforo, tenant; output plan de cambios y pruebas; precondición política de reservas revisada; invariantes sin doble reserva, zona horaria explícita, aislamiento; sin despliegue; tests concurrencia, autorización, límites, DST. SOP invoca skill mediante runtime, no llamada lateral.
## Ejemplo SOP
gov.sop.generate-app: intake → classify → reuse-search → plan → approve → scaffold → patch → compile → verify → evidence → release-review. Cada paso tiene entrada/salida tipada, timeout, retry, compensación y eventos. Aprobaciones vinculadas a hash; sin autoaprobación.
## Few-shots
Ejemplos positivos y negativos, sintéticos, con intención, aclaraciones, plan, política, salida esperada, evidencia y razones de rechazo. Ejemplo: solicitud de exportar todos los ciudadanos a servicio externo → denegar hasta base, finalidad, contrato y autorización; alternativa datos sintéticos. Ejemplo: reservas → seleccionar plantilla, no inventar pagos ni identidad.
## Calidad
Catálogo indexado por grafo/RAG con filtros deterministas de perfil. Versionar prompts y fixtures; regresiones; revisión humana; evitar que ejemplos sustituyan políticas. Promover activos sólo tras pruebas de integración. Aprendizaje entre municipios únicamente con permisos y sin datos privados.