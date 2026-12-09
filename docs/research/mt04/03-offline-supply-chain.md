# Cadena de suministro desconectada
Red Hat documenta ImageSetConfiguration y flujo mirror-to-disk / disk-to-mirror con oc-mirror v2. Fuente https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/disconnected_environments/about-installing-oc-mirror-v2
Actualización: https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/disconnected_environments/updating-a-cluster-in-a-disconnected-environment
## SOP propuesto
1. Resolver BOM exacto y grafo transitivo: release payload, catálogos y bundles operadores, imágenes operand, paquetes, herramientas CLI, pesos, tokenizer, corpus, fuentes y assets UI.
2. Generar plan ImageSetConfiguration conforme a versión instalada; validar schema; simular y calcular espacio. No copiar etiquetas de ejemplo a producción.
3. Descargar a cuarentena; verificar origen, hash, firmas, licencias y vulnerabilidades con base fechada; discrepancia bloquea. No asumir que mirror verifica toda procedencia.
4. Empaquetar manifiesto firmado, hashes y evidencias; aprobar transferencia según procedimiento institucional.
5. Importar a registro interno, verificar integridad nuevamente; aplicar recursos de mirror generados revisados (IDMS/ITMS y catálogos según versión); impedir fallback a orígenes públicos con controles de red y configuración.
6. Instalar desde repositorios internos; registrar accesos de red; comparar inventario real vs BOM.
7. Actualizar con ruta soportada y ensayada; backup y recuperación documentados; no asumir downgrade de cluster soportado.
## Build de aplicaciones
Código + lockfiles + policy digest + builder digest → job aislado → tests → SBOM → scan → imagen digest → procedencia firmada → revisión → registro promoción → GitOps autorizado. Tekton Chains candidato: https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.24/html/securing_openshift_pipelines/signing-secrets-in-tekton-chains_using-tekton-chains-for-openshift-pipelines-supply-chain-security
Firmante fuera del alcance de tareas no confiables. Verificador distinto del firmante. En offline usar confianza institucional y mecanismo de verificación compatible, sin depender de servicio público de transparencia. Verificar esquema y soporte antes de elegir. Firmar no prueba ausencia de vulnerabilidades.
## Contract ReleaseManifest
sourceCommit, lockDigest, builderDigest, imageDigest, sbomDigest, provenanceDigest, policyDigest, tests, vulnerabilitiesDbRevision, approvalRef, targetProfile, tenantScope. Sólo promoción por digest. Rechazar artefacto modificado, firma inválida, evidencia caducada o identidad no autorizada. Mantener inventario de releases vulnerables y revocación.