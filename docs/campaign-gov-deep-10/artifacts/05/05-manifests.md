# Manifiestos ilustrativos — NO APLICAR
Ejemplos parciales para revisión, no instalación completa. Validar API y SCC por versión, labels y namespace de laboratorio. No incluir secretos ni imágenes inventadas como releases reales.
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: gov-build-job
  namespace: gov-build-lab
automountServiceAccountToken: false
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: gov-build-lab
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: build-budget
  namespace: gov-build-lab
spec:
  hard:
    pods: "4"
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
```
Cifras quota únicamente fixture de laboratorio, no dimensionamiento. Añadir allowlists DNS/mirror específicas antes de job. Fragmento PodSpec: automountServiceAccountToken:false; securityContext.runAsNonRoot:true; seccompProfile.type:RuntimeDefault; container.securityContext.allowPrivilegeEscalation:false; capabilities.drop:[ALL]; readOnlyRootFilesystem:true cuando compatible; volúmenes emptyDir limitados; no hostPath/hostNetwork/privileged. No fijar UID arbitrario incompatible con SCC; adaptar imagen a UID asignado. RuntimeClass Kata sólo si runtime y nombre verificados; si no, bloquear perfil que la exige. S13 documenta restricted-v2; no alterar SCC por defecto.
Admission policy propuesta: sólo imágenes digest de registros autorizados, rechazar permisos privilegiados y tokens indebidos, verificar release manifest/firmas en promoción con verificador separado; política por namespace y excepción operador documentada. Validar APIs nativas/operador elegido antes de codificar. No desplegar ejemplos sin revisión. Prueba dry-run server-side y negativa en lab autorizada; todas NOT_RUN.