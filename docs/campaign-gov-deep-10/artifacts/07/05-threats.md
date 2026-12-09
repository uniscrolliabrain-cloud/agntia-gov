# Threat model y registro de riesgo
Activos: identidad, expedientes, políticas, código, secretos, modelos, artefactos, receipts, disponibilidad y autoridad institucional. Actores: externo, insider, tenant malicioso, dependencia comprometida, proveedor, agente manipulado. Fronteras MT05 Z0–Z6 y MT06 lanes; no nuevo runtime. C/H son prioridad propuesta (crítica/alta), no cálculo formal ni riesgo residual aceptado. Todos OPEN; bloqueo de promoción si evidencia falta.
| ID | Prioridad | Frontera | Escenario | Control propuesto | Prueba |
|---|---|---|---|---|---|
|T01|C|identidad API→PDP|actor/tenant falsificado|claims servidor, authority ref, deny por defecto|P02|
|T02|C|tenant→DB/RAG/eventos/cache|lectura cruzada|scope obligatorio y aislamiento E2E|P03|
|T03|C|SOP→runtime|ruta legacy evita control|governed_v2, inventario dispatch, startup gate|P15|
|T04|C|kernel→audit/store|efecto sin evidencia atómica|transacción obligatoria y reconciliación externa|P10|
|T05|C|approvals→release|reutilizar aprobación obsoleta|binding digest/tenant/policy/revocación|P05|
|T06|C|RAG→LLM→tools|instrucción hostil induce efecto|datos no instrucciones, schemas y PDP|P16|
|T07|C|provider→red|fallback externo no autorizado|admisión por intento + firewall/proxy|P12|
|T08|C|coder→sandbox→host|escape o acceso a secretos|cluster aislado, sin privilegios, identidad mínima|P17|
|T09|C|mirror→build→registry|dependencia o imagen manipulada|digest, firmas, cuarentena, promoción independiente|P09|
|T10|C|GitOps→producción|despliegue directo no aprobado|separar identidades, admission policy, artefactos inmutables|P05|
|T11|H|logs→operador|PII o secretos en trazas|redacción, ACL, retención y export|P13|
|T12|H|KMS→worker|clave expuesta o vencida|referencias, rotación y revocación|P11|
|T13|H|DB/registry→backup|restauración falla o mezcla tenants|copias segregadas y simulacro|P19|
|T14|H|LLM/API→capacidad|agotamiento recursos|cuotas, circuitos, abort y backpressure|P18|
|T15|H|UI→API|entrada no válida o sesión abusada|validación, CSRF/CSP, autorización objeto|P14|
|T16|H|proveedor remoto→datos|retención/feature/region cambia|contrato y reevaluación, fail closed|P12|
|T17|H|soporte provincial→tenant|privilegios excesivos|delegación por finalidad, revocación|P06|
|T18|H|incidente→evidencia|borrado o alteración de registro|custodia independiente, hashes y respuesta|P20|
|T19|H|Cyber bridge→scope|lectura fuera delegación|token uso único, recurso explícito|P21|
|T20|H|compilador legal→PDP|norma no revisada activa permiso|predicados revisados, UNKNOWN bloquea|P22|
Dueño por control en matriz y upstream; T06/T07 cognición, T08/T09/T10 infra/release, T19 seguridad, T20 jurídica/kernel. Revisar amenazas por generador y cada app, particularmente concurrencia reservas, privacidad avisos y export GIS. Valorar probabilidad, impacto por dimensión, eficacia observada, dependencias, riesgo residual y aceptación por autoridad competente; para Alta emplear método formal reconocido, no puntuación inventada.