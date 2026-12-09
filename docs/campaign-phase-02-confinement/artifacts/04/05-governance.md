# Gobernanza participativa por gates
No hay participantes ni acuerdos reales confirmados. Propuesta: fundador/product owner decide roadmap y oferta; cada institución decide sus necesidades, autoridad y uso; responsable funcional acepta utilidad; seguridad revisa riesgo; jurídica/DPD revisan según función; revisor independiente verifica evidencia; operador ejecuta despliegue autorizado. No se asigna potestad pública al fundador ni se concede acceso por financiar el piloto.
| Gate de aprendizaje | Entrada | Salida |
|---|---|---|
| L0 Observación | caso y evidencia minimizada | necesidad reproducible |
| L1 Priorización | necesidad, impacto, alcance | hipótesis y decisión conjunta documentada |
| L2 Diseño | hipótesis, riesgos, requisitos | experimento revisado, criterios previos |
| L3 Experimentación | sandbox aislado y fixtures | resultados positivos/negativos |
| L4 Revisión | resultados, diff y riesgos | aceptar/rechazar/reformular, responsable |
| L5 Rollout | aprobación por tenant/capacidad/digest | versión acotada y receipts |
| L6 Reevaluación | observación de cambio | mantener, revocar o revertir |
Sesiones de trabajo por gate/evidencia, no calendario. Registro DecisionRecord: id, tenantScope, needRef, hypothesisRef, alternatives, evidenceRefs, dissentRefs, riskRefs, affectedCapabilities, changeDigest, reviewers, decision, reasons, policyRevision, rollbackRef. Registrar desacuerdo sin obligar consenso ni imponer cambios a otras instituciones. Compartir mejoras de producto sin transferir código o datos protegidos hasta autorización MT03 y derechos verificados.
Entitlement comercial: institutionRef, licenseRef, productEdition, allowedCatalogRef, validity, supportRef. Intersección con permisos PDP y perfil; no habilita release, acceso fundador o acto administrativo. Vencimiento: transición contractual segura, preservación de derechos y acceso/portabilidad autorizados, no borrar datos ni interrumpir servicio esencial arbitrariamente. Licencias y contratación específicas pendientes.