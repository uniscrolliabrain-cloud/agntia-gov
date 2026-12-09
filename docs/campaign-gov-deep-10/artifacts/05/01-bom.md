# BOM de referencia y evidencia de compatibilidad
Consulta 2026-12-09 a documentación HTML/indexada. No análisis PDF. Candidato OCP 4.20.z x86_64, no patch seleccionado. No confundir disponibilidad documentada, soporte vigente, suscripción, cualificación CCN ni certificación de sistema. Validar todas juntas antes de congelar digest. No elegir versiones futuras ni latest.
|ID|Componente y versión candidata|Evidencia|Bloqueo|
|---|---|---|---|
|B01|OCP 4.20.z|S1,S2 documentación release|patch y contrato EUS/upgrade exactos UNKNOWN|
|B02|RHCOS/CRI-O/OVN integrados en payload B01|S2|no versionar separadamente del payload; HW/firmware UNKNOWN|
|B03|oc-mirror v2|S2|binario/digest compatible y grafo cerrado UNKNOWN|
|B04|Quay 3.16–3.18 o 5.0|S3 matriz prueba OCP4.20|elegir patch, soporte DB/objeto, HA y licencia|
|B05|GitOps 1.19.7|S4 disponibilidad OCP4.20|vigencia de rama y digest UNKNOWN; seleccionar versión aún soportada|
|B06|Pipelines 1.23.2|S5 GA para OCP4.20|vigencia y dependencias Chains/firmante UNKNOWN|
|B07|OpenShift sandboxed containers/Kata|S1|versión compatible exacta, bare metal/virtualización y soporte UNKNOWN|
|B08|Red Hat build Keycloak 26.4.10 candidato|S6 consulta de upgrade|consulta no prueba soporte; matriz y ciclo UNKNOWN|
|B09|PostgreSQL 17.x institucional externo al cluster|MT01 stack upstream|patch, proveedor soporte, pgvector, TLS, PITR UNKNOWN|
|B10|CloudNativePG 1.30.2 alternativo|S7 release y soporte Kubernetes 1.34–1.36; S8 SCC|no aprobar sobre OCP4.20 sin matriz K8s efectiva y soporte; externo B09 preferido mientras gap|
|B11|OpenShift AI 3.4 o 3.5|S9 matriz incluye OCP4.20; S10 3.3 documenta offline|no extrapolar offline 3.3 a 3.4/3.5; seleccionar patch y dependencias exactos|
|B12|GPU operator NVIDIA/AMD + NFD|S11|GPU, driver, firmware, CUDA/ROCm, licencias y versiones UNKNOWN|
|B13|CSI institucional / ODF candidato|S1|release, snapshot/restore, topology, cifrado, IOPS UNKNOWN|
|B14|OADP/Velero candidato|S12|versión soporte B01 y backend compatible UNKNOWN|
|B15|Compliance Operator candidato|S1|perfil y versión UNKNOWN; no certificación|
|B16|OpenTelemetry/Prometheus local|MT04 anterior|versión, retención y soporte UNKNOWN|
|B17|PKI, DNS/NTP, IdP, HSM/KMS institucional|D02/D04|producto, SLA, CPSTIC y perfil criptográfico UNKNOWN|
|B18|Git y mirrors pnpm/Python, modelo/corpus internos|MT01|versiones, licencia, trazabilidad y backup UNKNOWN|
## Fuentes
S1 https://access.redhat.com/support/policy/updates/openshift_operators y https://access.redhat.com/support/policy/updates/openshift-eus (consultadas, no se extrajo toda tabla de vida).
S2 https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/disconnected_environments/disconnected_environments (oc-mirror v2, registro Docker V2-2).
S3 https://access.redhat.com/kb/4067991 (matriz de pruebas Quay; 3.15 también aparece probado, no implica selección).
S4 https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.19/html/release_notes/gitops-release-notes (1.19.7).
S5 https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.23/html/release_notes/op-release-notes-1-23 (1.23.2 y componentes GA/TP).
S6 https://access.redhat.com/solutions/7142581 (consulta compatibilidad, no conclusión completa).
S7 https://cloudnative-pg.io/releases/cloudnative-pg-1-30.2-released/ y https://cloudnative-pg.io/docs/1.30/release_notes/v1.30/ (versiones declaradas).
S8 https://github.com/cloudnative-pg/cloudnative-pg/blob/main/docs/src/security.md (SCC heredada, rama mutable).
S9 https://access.redhat.com/kb/rhoai-supported-configs (3.4/3.5 soportan 4.20 según matriz indexada).
S10 https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.3/html-single/installing_and_uninstalling_openshift_ai_self-managed_in_a_disconnected_environment/installing_and_uninstalling_openshift_ai_self-managed_in_a_disconnected_environment (dependencias offline).
S11 https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/hardware_accelerators/hardware_accelerators (GPU y SNO no HA).
S12 https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/backup_and_restore/backup_and_restore (OADP y etcd).
S13 https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/security_and_compliance/seccomp-profiles (restricted-v2).
S14 https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/observability/backup_and_restore/control-plane-backup-and-restore (restore etcd misma versión z).
S15 https://kubernetes.io/releases/ y https://kubernetes.io/releases/patch-releases/ (alternativa upstream; no equivalencia de soporte).
## Congelación
Cada BOMEntry: component, release, digest, arch, source, supportEvidence, supportEnd, entitlementRef, license, dependsOn, offlineClosure, configDigest, qualificationRef, reviewer, status. B01→B02/B03/B05/B06/B07/B11/B13/B14/B15; B11→B12/CSI; B04→DB/objeto; B09→backup/pgvector; B05→Git/PKI; B06→registry/firmante. No combinación completa aprobada. Resolver dependencias GA; no TP como base productiva. Antes de lock consultar matriz actual y verificar paquete exacto. Fuentes dinámicas aún sin snapshot firmado.