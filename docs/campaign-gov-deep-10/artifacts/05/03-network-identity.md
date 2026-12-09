# Red e identidades: allowlist lógica
Regla por defecto DENY, cada permiso bilateral (egress origen, ingress destino), TLS e identidad de workload cuando posible. Puertos exactos dependen del servicio/configuración y deben quedar en manifiesto revisado, no abrir rangos genéricos.
|Origen|Destino|Propósito|Identidad/autoridad|
|---|---|---|---|
|Z0|Q|transferencia aprobada|custodio importación|
|Q|Z1|publicar paquete verificado|importador distinto del aprobador|
|Z2 API|DB control Z1|persistencia|rol no superuser, tenant scope|
|Z2 runtime|Z3 broker|job acotado|capability/approval + SA limitada|
|Z3 job|mirror paquetes Z1|build reproducible|lectura únicamente|
|Z3 builder|registro candidato|subir digest|write candidato sin promoción|
|Z2 gateway|Z4 serving|inferencia|identidad, clasificación, cuota|
|Z2 gateway|proxy E|inferencia remota permitida|CONNECTED, model admission|
|verificador|registro candidato/evidencia|validación|lectura; sin editar resultados|
|promotor|registro promoción/Git release|aprobación ligada a digest|identidad independiente|
|Z5 GitOps|Git release y registro|despliegue autorizado|SA por target namespace|
|Z5 app|DB app|operación|credencial específica, sin DB control|
|workloads autorizados|DNS/NTP interno|resolución y reloj|sin DNS externo directo|
|Z2/Z5 collector|Z6|recibos y telemetría mínima|append acotado|
|backup operator|almacén recuperación|copias/restore autorizado|custodia independiente|
Denegaciones explícitas: build→DB, build→API cluster/control, build→prod, build→Internet/metadata, tenant A→B, LLM→secretos, coder→Git release. NetworkPolicy no cubre toda red host/underlay/multus; firewall físico/virtual, control DNS, admisión y observación complementarios. No aplicar deny indiscriminado a namespaces de sistema. OIDC institucional MFA; rol técnico no equivale a AuthorityAssignment MT02. Roles de servicio separados, token proyectado corto si necesario, sin automount para sandbox. Revisar admin break-glass con autorización, registro y revocación. Ningún agente puede crear RoleBinding, SCC o aprobar excepción propia. Pruebas sobre identidades positivas y negativas, no sólo manifiestos.