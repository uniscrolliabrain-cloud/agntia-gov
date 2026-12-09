# Capacidad y adaptación upstream
No comprar hardware. Variables: instituciones N, sesiones concurrentes, jobs simultáneos J, pico tokens/s, contexto máximo, modelo/quant, IOPS y WAL diarios, tamaño imágenes por digest, retención y tasa de cambio. CPU/memoria build = medida por job × concurrencia + overhead; GPU = pesos + KV cache + buffers + margen medido (MT06); storage = artefactos únicos + DB/WAL + corpus + evidencia + copias + reserva; red importación = tamaño bundle/ventana autorizada; no sumar deduplicación dos veces. Medir p95/p99, TTFT, tokens/s, cola, OOM, IOPS, recuperación y coste por tarea útil. HA requiere dominios de fallo, quorum y almacenamiento adecuados; no prometer a partir de replicas.
## Backlog de adaptación (no patchsets ejecutados)
I01 sustituir dependencia obligatoria Fly/Vercel/Neon por configuración institucional, sin romper otros perfiles; MT01 baseline agente 0643edc9e33653ae78be727fde6eafa4c5b5e4e6.
I02 empaquetar server/web/worker/coder con imágenes nonroot UID arbitrario, sin Docker socket, browser dependencias espejadas. Validar rutas Dockerfile y tests antes de tocar código.
I03 CodeBridgePort/code_run/code_await → broker job aislado, idempotencia, leases, cancelación, receipt; no acceso directo LLM a K8s.
I04 DB PostgreSQL/pgvector institucional; transacciones obligatorias y perfiles legacy revisados (hallazgos MT01); no bypass RLS; backups por tenant/riesgo.
I05 Git institucional y mirror paquetes, sin npm/GitHub en runtime; sustituir integraciones reales por mocks en PMV.
I06 gateway local/remoto institucional según D03, proxy y fail-closed; MT06.
I07 Observer/event bus y expediente íntegro sin telemetría externa; logs sin secretos.
I08 build/promotion GitOps con actor independiente y policy digest, revocación MT03.
Cada tarea requiere contrato exacto, rutas/SHA actualizados, test focal y revisión de no regresión antes de implementación. No modificar upstream en campaña documental.