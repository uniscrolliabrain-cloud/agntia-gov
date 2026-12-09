# Inventario de puntos de enforcement
12 familias conceptuales mapeadas a superficies MT01; no auditoría exhaustiva de callers. Todos UNKNOWN para clon fase01.
| ID | Camino | Superficies | Control | Tests |
|---|---|---|---|---|
|D01|HTTP/REST, WebSocket/SSE, chat|SFC01–03/06/07/24|middleware y fieldFilter/PDP|K01,K02,K03|
|D02|SOP y tools directas|SFC12/13|SOPExecutor/runner; inventario dispatch|K04,K05|
|D03|Registry/discovery/publication|SFC13/20|CapabilityProvider fresco; published/governed_v2|K06,K07|
|D04|Coder/terminal/Computer/git|SFC08–11/25|CodeBridgePort, sandbox, approvals tipadas|K08,K09|
|D05|Worker/cron/retry/resume|SFC12|claim/fence, revocación|K10,K11,K12|
|D06|LLM/embeddings/RAG/MCP|SFC13–15|admisión común, ACL y no fallback|K13,K14|
|D07|DB, logs, backup, eventos|SFC16/17/32|tenant scope, transaction/outbox|K15,K16|
|D08|Import/mirror/registry/CI|SFC19/20/27|admission y revisión digest|K17|
|D09|Admin/soporte/endpoint|SFC04/05/21/22/28/29/31|plano separado, JIT y vistas|K18,K19|
|D10|Notificaciones/apps generadas|SFC23/26|mock local y misma frontera|K20|
|D11|Observer/fundador|SFC30|proyección minimizada y scope|K21|
|D12|DNS/NTP/perímetro|SFC18/31|firewall externo, identidad workload|K22|
Antes de implementación extraer rutas registradas, middleware, imports, llamadas fetch/SDK/subprocess, jobs, side effects, DB queries, scripts CI y configuración efectiva del SHA fase01. Registrar cada sink, fuente de identidad, autorización, estado y prueba negativa. No publicar secretos. Todo sink sin mediación queda bloqueado; controles infraestructura complementan PDP y no lo sustituyen. Reusar R01–R25 deep-10 y U01–06 actuales.