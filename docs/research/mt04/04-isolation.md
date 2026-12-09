# Seguridad de contenedores y red
Fuentes: https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy ; https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/admin-network-policy ; https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/authentication_and_authorization/managing-pod-security-policies ; https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.6/html/user_guide/about-osc
## Baseline propuesto
SCC restringida según versión; imágenes aptas para UID arbitrario no root; allowPrivilegeEscalation false; drop capabilities; seccomp RuntimeDefault; filesystem root read-only cuando compatible; volúmenes efímeros y persistentes mínimos. Prohibir host namespaces/hostPath/privileged; operadores excepcionales sólo administrados y revisados. No modificar SCC por defecto para hacer funcionar una app.
RBAC específico por identidad: agente propone plan; runtime crea job vía capacidad acotada; builder escribe cuarentena; promotor verifica y aprueba; GitOps aplica namespace autorizado; administrador cluster independiente. Prohibir creación de RoleBinding y lectura secretos al agente. Desactivar automount token si no necesario. Webhook/admission fail-closed según riesgo y disponibilidad, evaluar mecanismos soportados.
## Ejemplo ilustrativo no probado
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```
Aplicar sólo al namespace workload correspondiente con allowlists explícitas de DNS interno, mirrors y servicios autorizados. No aplicar indiscriminadamente a namespaces de plataforma. NetworkPolicy no basta para host-network, rutas de nodo, DNS tunneling, redes secundarias ni canales de administración: complementar firewall, segmentación, control DNS, admisión y observación.
## Sandbox
Kata ofrece aislamiento adicional mediante VM ligera; no garantiza invulnerabilidad. Confirmar compatibilidad de hardware, RHCOS, release y modo de despliegue. Si no disponible, evaluar cluster dedicado y aislamiento equivalente; no degradación silenciosa. Cuotas CPU/memoria/PID/almacenamiento, timeout, cancelación, limpieza, no reutilizar workspace entre tenants sin borrado verificable.
## Pruebas negativas
Rechazar pod privilegiado, hostPath, hostNetwork, escalada RBAC, imagen externa, digest no aprobado; comprobar denegación tenant A→B, build→DB, build→metadata cloud, DNS externo, lectura secretos, uso de token ajeno. Probar allowlist necesaria y registrar falsos positivos. No ejecutar ataques fuera del laboratorio autorizado. Ninguna prueba ejecutada.