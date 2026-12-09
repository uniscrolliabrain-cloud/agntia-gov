# Alternativa Kubernetes institucional
PROPOSAL: distribución Kubernetes soportada por institución, no upstream sin contrato por defecto. Kubernetes 1.35/1.36 candidatos de evaluación con CNPG 1.30.x según S7, verificar ciclo y patch vigente S15; no usar 1.37 por novedad sin matriz. No homologación automática.
|OCP|Alternativa funcional|Evidencia de equivalencia|
|---|---|---|
|SCC restricted-v2|Pod Security Admission restricted + admisión adicional|mismos rechazos y UID/volúmenes revisados|
|OVN-Kubernetes|CNI con NetworkPolicy y control egress|pruebas host/tenant, DNS, rutas nodo|
|Quay/oc-mirror|registro privado y mecanismo offline de distro|inventario cerrado, firma, sin fallback|
|GitOps/Pipelines|Argo CD/Tekton compatibles|identidad, provenance, promoción separada|
|OSC/Kata|RuntimeClass sandbox o cluster dedicado equivalente|aislamiento, limpieza y soporte|
|OpenShift AI|serving vLLM/alternativa local aprobada|modelo, GPU, licencias y benchmark|
|OADP|Velero/backup distro y DB|restore medido, consistency y versión|
|Routes|Ingress/Gateway soportado|TLS, acceso, política y pruebas|
|Compliance Operator|controles verificables específicos|evidencias mapeadas ENS, revisión externa|
Base manifests OCI/Kustomize o Helm; overlays por distribución, sin dependencia obligatoria de Route/SCC en app portable. No emular SCC únicamente con PSA. Comparar soporte, CVEs, supply chain, identidad, storage, firma, red, actualización, HA, operación y costes de mantenimiento. Si una protección no tiene equivalente probado, perfil no aprobado. Misma suite de aceptación y evidencia por perfil. OpenShift sigue referencia D02. Todos NOT_RUN.