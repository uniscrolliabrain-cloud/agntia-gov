# Perfiles criptográficos
P0 CLASSICAL_APPROVED: exclusivamente componentes, protocolos y configuración autorizados por institución según clasificación; aún ninguno aprobado en GOV. P1 HYBRID_LAB: sintéticos, red aislada, RFC10024 y biblioteca candidata; sin producción ni firma legal. P2 HYBRID_APPROVED: sólo tras autorización, interoperabilidad, PES y revisión; actualmente BLOCKED. P3 LEGACY_TRANSITION: excepción explícita cuando legalmente admisible, alcance y retirada aprobados, nunca fallback silencioso. No seleccionar perfil por LLM. Conectividad (MT05) y perfil criptográfico son dimensiones independientes. AIRGAP también requiere claves, certificados y renovación offline.
## Fronteras
- Transporte: TLS1.3 híbrido candidato para confidencialidad de canal; autenticación del peer clásica sigue clásica.
- Identidad: IdP, certificados y trust anchors vigentes, migración coordinada con autoridad emisora; no prometer PQ de identidad.
- Reposo/backup: cifrado simétrico autorizado, envelope encryption y claves segregadas; identificar envolturas asimétricas vulnerables.
- Firma de artefactos: procedencia verificable, política de confianza; ML-DSA/SLH-DSA en laboratorio separado.
- Firma administrativa: @firma, prestadores y formatos autorizados; no reemplazar firma/sello/CSV con firma de código.
- Datos históricos: preservar validación, sellado y evidencias conforme conservación aplicable; no invalidar expedientes por rotación.
No crear combinadores, formatos criptográficos ni algoritmos propios; usar protocolos especificados y bibliotecas mantenidas. Prohibir downgrade silencioso; si no hay combinación elegible, rechazar o escalar, sin reenviar datos.