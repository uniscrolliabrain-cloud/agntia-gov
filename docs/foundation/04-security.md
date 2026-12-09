# Seguridad extrema por diseño
Objetivo soportar perfiles exigentes, incluyendo ENS Alta como horizonte de ingeniería, no certificación declarada. Evaluar por sistema y entorno; medidas organizativas no se automatizan completamente.
## Dominios
Identidad: MFA, OIDC/SAML, RBAC/ABAC, mínimo privilegio, separación de funciones, cuentas de servicio efímeras.
Aislamiento: tenant obligatorio en consultas, colas, objetos, caches, RAG, logs y backups; pruebas cruzadas; sandbox sin privilegios, red denegada por defecto, cuotas.
Cadena de suministro: lockfiles, versiones fijadas, SBOM SPDX/CycloneDX, SCA, procedencia, artefactos firmados, revisión licencias, dependencias permitidas, compilación reproducible cuando viable.
Aplicación: SAST, DAST, fuzzing, validación entradas/salidas, CSP, CSRF, SSRF, XSS, SQLi, rate limits, seguridad API, accesibilidad.
Agentes: prompt injection desde documentos y repos, herramientas no confiables, output tratado como datos, secretos fuera del contexto, egress allowlist, confirmación de efectos, límites coste/tiempo, tests de abuso.
Datos: minimización, cifrado, clasificación, retención, borrado, backups restaurables, segregación, logs sin PII, DLP, acceso controlado.
Operación: hardening, vulnerabilidades, SIEM, alertas, respuesta a incidentes, RTO/RPO, continuidad, revocación, rollback, pentest autorizado y revisión independiente.
## Threat model
Actores externos, insiders, proveedor LLM, dependencia comprometida, agente manipulado, tenant malicioso. Activos: código, PII, claves, expedientes, identidad, políticas, artefactos. Fronteras: navegador/API, modelo/herramientas, sandbox/red, tenant/DB, build/deploy.
## Gates de seguridad
No secretos detectados; no vulnerabilidad crítica sin resolución; política de riesgos aprobada para restantes; pruebas de aislamiento, autorización y restauración; manifiesto y SBOM; aprobación independiente para producción. Un resultado scanner vacío no prueba ausencia de vulnerabilidades. No ejecutar pentest fuera de activos autorizados.