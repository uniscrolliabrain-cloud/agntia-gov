# Estado y ejecución sin doble liberación
```mermaid
flowchart TD
A[Objeto interno] --> B[Petición]
B --> C[Revisión técnica y jurídica aplicable]
C -->|rechazo| X[Bloqueado]
C -->|válido| D[Autoridad competente]
D -->|deniega| X
D -->|aprueba exacto| E[Grant de un uso]
E --> F[Reserva durable y fence]
F --> G[Revalidación y dispatch broker]
G -->|confirmado| H[Consumido y receipt]
G -->|incierto| I[Conciliación sin reenvío]
E -->|caduca o revoca| X
F -->|cambio| X
```
PETITION→REVIEW→APPROVED→ISSUED→RESERVED→DISPATCHING→CONSUMED/RECONCILIATION_REQUIRED; REJECTED/EXPIRED/REVOKED según etapa. Un grant por operación exacta; usar compare-and-swap/lock y transacción local para reservar claim, epoch y auditoría crítica. Marcador durable antes de salida; revalidar inmediatamente antes de efecto, no confiar en caché. Stream: limitar bytes, verificar objeto sellado antes del envío, revalidar autorización por unidades de transferencia según protocolo, abortar si revocación; no prometer recuperar bytes ya enviados. Receptor puede verificar hash y confirmar recepción; recepción parcial o ACK perdido se registra, no reenvío automático. Un efecto externo no es atómico con DB local; no prometer exactly-once remoto. Si se demuestra positivamente no dispatch, autoridad puede autorizar nueva reserva conforme política; grant consumido/ambiguo nunca reutilizar. Reintento de mismo claim sólo consulta estado, no nueva transferencia. Revocación previene operaciones futuras, no borra evidencia ni datos recibidos. Fallo de audit crítico bloquea antes de dispatch; tras efecto incierto mantener estado conciliación, conservar evidencia.
No usar broker como proxy arbitrario; adaptadores específicos para canal y destino aprobado, sin redirects no autorizados, credencial de alcance mínimo, sin control del LLM sobre URL. Supervisión de red independiente.