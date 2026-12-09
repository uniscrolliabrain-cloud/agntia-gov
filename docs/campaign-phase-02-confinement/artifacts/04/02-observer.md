# Arquitectura — observar sin liberar
Estado PROPOSED. Reusar EventBus y Observer, no crear segundo bus, memoria global ni PDP. Tres planos separados: evidencia de seguridad/receipts (custodia restringida, no se pierde por sampling); métricas operativas (agregación y retención propia); feedback e hipótesis (voluntario donde proceda, texto revisado y acceso scoped). No registrar prompts completos, respuestas, documentos, pulsaciones, capturas, tokens, secretos, contenido de expediente o rankings de empleados por defecto.
```mermaid
flowchart TD
A[Kernel Runtime Factory] --> B[EventBus y receipts]
B --> C[Proyección por tenant]
C --> D[Collector interno]
D --> E[Agregados institucionales]
C --> F[Evidencia custodiada]
G[Feedback participante] --> H[Revisión y minimización]
H --> I[Registro de necesidades]
E --> I
I --> J[Hipótesis y decisiones conjuntas]
J --> K[Sandbox de experimento]
K --> L[Pruebas y revisión]
L --> M[Rollout autorizado por tenant]
E --> N[Release Gate MT03 pendiente]
N --> O[Agregado externo autorizado]
```
N inicialmente cerrado. Inferencia local; exportadores OTLP/Kafka/Sentry y notificaciones externas no habilitados por defecto. No confundir red interna con autorización cross-tenant. Collector valida schema y cardinalidad, elimina atributos no permitidos antes de persistir telemetría de producto; evidencia obligatoria se conserva por canal separado con integridad. Evento desconocido: cuarentena restringida o rechazo según política, no exportar. Falta de auditoría crítica bloquea nuevos efectos según MT02; fallo de métricas opcionales se registra sin inventar datos.
Fundador no es superadmin de datos municipales. Acceso sólo a vistas autorizadas, agregados con revisión de reidentificación y MT03 si cruzan perímetro. Agregación no garantiza anonimato; suprimir celdas pequeñas y combinaciones raras, controlar consultas repetidas y ventanas; umbrales a aprobar según riesgo, no número arbitrario. No usar telemetría para sancionar, evaluar productividad individual o entrenar modelos por defecto. Informar finalidad, responsables, destinatarios, conservación, derechos y canales de reclamación; revisión jurídica/DPD y representantes si procede.