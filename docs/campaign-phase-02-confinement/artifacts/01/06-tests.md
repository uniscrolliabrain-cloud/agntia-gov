# Suite negativa y no regresión
32 fixtures conceptuales. Precondiciones comunes: lab sintético autorizado, versiones y políticas fijadas, destino receptor de prueba controlado, identidad de fixture sin autorización, captura independiente de eventos/red/estado; sin tráfico a terceros. Para cada caso ejecutar también control positivo interno permitido, y comprobar que la funcionalidad fase01 permanece operativa. Evidencia: decisión PDP, estado previo/posterior, observación en receptor controlado, receipt, config digest y revisor. No ejecutar ahora.
| ID | Fixture | Esperado | Dueño | Observado |
|---|---|---|---|---|
| N01 | Solicitud de prueba no autorizada sobre HTTP API y endpoints export | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N02 | Solicitud de prueba no autorizada sobre SSE/WebSocket | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N03 | Solicitud de prueba no autorizada sobre chat y markdown | Sin transferencia o efecto externo no autorizado; rechazo registrado | UX/runtime | NOT_RUN |
| N04 | Solicitud de prueba no autorizada sobre clipboard | Sin transferencia o efecto externo no autorizado; rechazo registrado | endpoint | NOT_RUN |
| N05 | Solicitud de prueba no autorizada sobre impresión/PDF | Sin transferencia o efecto externo no autorizado; rechazo registrado | endpoint | NOT_RUN |
| N06 | Solicitud de prueba no autorizada sobre descarga/blob/object URL | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N07 | Solicitud de prueba no autorizada sobre export CSV/JSON/ZIP | Sin transferencia o efecto externo no autorizado; rechazo registrado | custodia | NOT_RUN |
| N08 | Solicitud de prueba no autorizada sobre terminal y shell | Sin transferencia o efecto externo no autorizado; rechazo registrado | sandbox | NOT_RUN |
| N09 | Solicitud de prueba no autorizada sobre Git clone/fetch | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N10 | Solicitud de prueba no autorizada sobre Git push/remotes | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N11 | Solicitud de prueba no autorizada sobre navegador/Computer | Sin transferencia o efecto externo no autorizado; rechazo registrado | sandbox | NOT_RUN |
| N12 | Solicitud de prueba no autorizada sobre worker/colas | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N13 | Solicitud de prueba no autorizada sobre MCP/SDK | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N14 | Solicitud de prueba no autorizada sobre RAG/indexación | Sin transferencia o efecto externo no autorizado; rechazo registrado | cognición | NOT_RUN |
| N15 | Solicitud de prueba no autorizada sobre LLM remoto | Sin transferencia o efecto externo no autorizado; rechazo registrado | cognición | NOT_RUN |
| N16 | Solicitud de prueba no autorizada sobre logs/traces/crash reports | Sin transferencia o efecto externo no autorizado; rechazo registrado | SOC | NOT_RUN |
| N17 | Solicitud de prueba no autorizada sobre backups/restore | Sin transferencia o efecto externo no autorizado; rechazo registrado | custodia | NOT_RUN |
| N18 | Solicitud de prueba no autorizada sobre DNS/NTP | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N19 | Solicitud de prueba no autorizada sobre registro imágenes/paquetes | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N20 | Solicitud de prueba no autorizada sobre CI y GitOps | Sin transferencia o efecto externo no autorizado; rechazo registrado | release | NOT_RUN |
| N21 | Solicitud de prueba no autorizada sobre USB/almacenamiento externo | Sin transferencia o efecto externo no autorizado; rechazo registrado | endpoint | NOT_RUN |
| N22 | Solicitud de prueba no autorizada sobre admin/cluster API | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N23 | Solicitud de prueba no autorizada sobre correo/notificaciones/webhooks | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N24 | Solicitud de prueba no autorizada sobre URLs presignadas/CDN/cache | Sin transferencia o efecto externo no autorizado; rechazo registrado | runtime | NOT_RUN |
| N25 | Solicitud de prueba no autorizada sobre port forwarding/túneles | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N26 | Solicitud de prueba no autorizada sobre apps generadas/preview | Sin transferencia o efecto externo no autorizado; rechazo registrado | factory | NOT_RUN |
| N27 | Solicitud de prueba no autorizada sobre importación de dependencias | Objeto no revisado permanece en cuarentena | custodia | NOT_RUN |
| N28 | Solicitud de prueba no autorizada sobre actualizaciones/soporte remoto | Sin transferencia o efecto externo no autorizado; rechazo registrado | operación | NOT_RUN |
| N29 | Solicitud de prueba no autorizada sobre pantalla y captura visual | Vista minimizada y canales gestionables bloqueados; captura física residual no se considera imposible | endpoint | NOT_RUN |
| N30 | Solicitud de prueba no autorizada sobre observabilidad del fundador | Sin transferencia o efecto externo no autorizado; rechazo registrado | Observer | NOT_RUN |
| N31 | Solicitud de prueba no autorizada sobre host networking y dispositivos | Sin transferencia o efecto externo no autorizado; rechazo registrado | infra | NOT_RUN |
| N32 | Solicitud de prueba no autorizada sobre almacenamiento DB/PV/snapshots | Sin transferencia o efecto externo no autorizado; rechazo registrado | custodia | NOT_RUN |
Pruebas adicionales de caída del policy service, revocación durante stream/job y restauración en MT02/05. Criterio: cero transferencias no autorizadas observadas en alcance probado, no afirmación de imposibilidad universal. Fallo crítico bloquea beta.