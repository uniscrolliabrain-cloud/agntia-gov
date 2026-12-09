# Ciclo de vida y revocación
Capacidad funcional de fase01 permanece en registro; overlay BLOCKED por defecto → INTERNAL_ONLY tras revisión → REVIEW_REQUIRED para efectos que necesitan autorización; SUSPENDED/REVOKED bloquean. Publicación de bundle no autoriza ejecución. No estado global EXTERNAL_ALLOWED: egreso sólo grant exacto y temporal MT03.
```mermaid
flowchart TD
A[Intención] --> B[PDP y clasificación]
B -->|deny| X[Receipt denegación]
B -->|review| C[Revisión independiente]
C --> B
B -->|interno| D[Claim durable]
D --> E[Revalidación fresca y fence]
E --> F[Efecto interno]
F --> G[Receipt y outbox]
B -->|salida| H[Release Gate MT03]
H --> I[Broker único autorizado]
I --> G
E -->|revocado| X
```
Cola: PROPOSED→WAITING_REVIEW→AUTHORIZED→CLAIMED→RUNNING→SUCCEEDED/FAILED/CANCELLED/RECONCILIATION_REQUIRED. No asumir estados upstream exactos; mapear sin motor paralelo. Claim incluye binding digest, epoch y clave idempotente por tenant/capability/intención. Revalidar al claim, antes de dispatch, al reanudar, antes de cada subefecto y retry. Si un resultado es incierto, reconciliar por requestId/journal, no repetir. Si cambia policy/authority/contract/destination, invalidar autorización anterior; detener nuevos subefectos, cancelar o aislar job. No prometer cancelación retroactiva de efecto remoto. 
Mutación local y evidencia durable en transacción común; si no hay wiring, no iniciar perfil beta. Eventos críticos mediante outbox idempotente; hooks de observación no sustituyen evidencia. Locks/fences deben cubrir acción y revocación según recurso; probar carrera. Separar auditoría de logs técnicos, minimizar contenido.
Break-glass: incidente documentado, identidad humana específica, MFA, ámbito mínimo y caducidad, aprobación independiente cuando posible y revisión posterior conforme política institucional. Sólo contención/recuperación interna; nunca autoriza egress, evita revisión legal ni desactiva aislamiento. Si se requiere transferencia de evidencia por obligación, usar procedimiento MT03 y autoridad competente.