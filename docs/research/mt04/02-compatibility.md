# Matriz de componentes y soporte
Todos CANDIDATE. No certificados individuales confirmados. Seleccionar versión exacta sólo tras verificar ciclo de vida, suscripción, arquitectura CPU/GPU, infraestructura y compatibilidad cruzada. EUS no implica soporte de todos los operadores.
| Componente | Referencia candidata | Evidencia previa a APPROVED |
|---|---|---|
| OCP | OpenShift Container Platform release soportada/EUS según contrato | ciclo soporte, BOM, upgrade path |
| Nodos | RHCOS; RHEL sólo cuando compatible | soporte hardware y OS |
| Red | OVN-Kubernetes | NetworkPolicy, egress y límites |
| Runtime | CRI-O; Kata/OSC para build | matriz OSC/OCP, virtualización, pruebas escape |
| Registro | Quay | capacidad offline, HA, backup |
| Mirror | oc-mirror v2 | versión CLI, inventario completo |
| GitOps | OpenShift GitOps/Argo CD | compatibilidad, permisos, offline |
| CI | Pipelines/Tekton/Chains | firmado y verificación independiente |
| Identidad | Red Hat build of Keycloak | OIDC, MFA institucional, soporte |
| Persistencia | PostgreSQL y operador soportado | compatibilidad SCC, CSI, failover/PITR |
| IA | OpenShift AI o runtime local aprobado | GPU driver/firmware, modelos, offline |
| Compliance | Compliance Operator | perfiles, reglas, revisión humana |
| Observabilidad | OpenTelemetry/Prometheus | retención, red y minimización |
| Claves | KMS/HSM institucional | autorización y alcance concreto |
## BOM contract
componentId, exactVersion, digest, arch, vendor, source, SPDX, supportedUntil, subscriptionRef, compatibilityRefs, securityApprovalRef, configDigest, lifecycleOwner, offlineDependencies, status. UNKNOWN bloquea aprobación productiva. No fijar automáticamente latest. Revisar CPSTIC y guías CCN por función en MT06.
## Fuentes
https://access.redhat.com/support/policy/updates/openshift-eus
https://access.redhat.com/support/policy/updates/openshift_operators
https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.6/html/user_guide/about-osc
Versiones de documentación no equivalen a BOM aprobado. Ningún dimensionamiento ni compra decididos.