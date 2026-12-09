# Playbooks y responsabilidad compartida
Cada runbook exige actor autorizado, caso/correlation, snapshot de evidencia minimizada, comunicación institucional, criterios de recuperación y revisión. No automatizar notificaciones legales por LLM. No publicar secretos o logs reales en GitHub.
1. Incidente de identidad: validar alerta, revocar sesión/delegación, preservar logs, investigar alcance, restituir sólo con aprobación.
2. Fuga potencial entre tenants: suspender rutas afectadas, preservar evidencia segregada, responsable tratamiento y DPD evalúan obligaciones; no copiar datos ajenos a ticket.
3. Proveedor/modelo cambia condiciones: revocar admisión, bloquear egress, identificar tareas pendientes y reconciliar efectos, usar sólo modelo autorizado.
4. Artefacto comprometido: cuarentena, revocar promoción y confianza afectada, inventariar releases por digest, rebuild desde fuente aprobada, verificar rollback.
5. Vulnerabilidad crítica: triage y alcance, mitigación aprobada, parche en lab, retest, promoción y vigilancia; no saltar gates.
6. Pérdida de cluster/DB: activar continuidad, restaurar infra/DB/registry por dependencias MT05, validar aislamiento, recibos, claves y consistencia, aceptar recuperación.
7. Caducidad CPSTIC/PES: alerta previa por registro de vigencia, reevaluación, bloquear nuevas promociones afectadas, plan transición autorizado.
8. Incidente de IA/coder: aislar job, detener efectos externos, conservar propuesta/receipt minimizados, revisar corpus y políticas, retest.
RACI: institución accountable por servicio y autoridad; GOV responsable del producto y controles contratados; infraestructura responsable de plataforma asignada; proveedor responde por servicio contratado; SOC coordina detección; seguridad y responsables institucionales deciden riesgo y comunicación. Revisar contrato por control, acceso y tiempos legales, incluidos CCN-CERT y protección datos según aplicabilidad. No inventar plazos de notificación universales.