# Canales y controles
Todos BLOCKED por defecto en beta hasta autorización, salvo vistas internas previamente aprobadas y limitadas. No confundir sesión de usuario autorizada con permiso de exportación. Referencias MT01 SFC01–32 y MT02 D01–12.
| ID | Canal | Binding específico |
|---|---|---|
|01|Descarga/export/impresión|archivo exacto y endpoint gestionado|
|02|Git push/publicación código|commit/tree y dependencias, repo receptor exacto|
|03|OCI/build/despliegue|imagen digest, target institucional, manifest|
|04|Modelo remoto|payload/corpus exactos, proveedor/modelo/feature/región|
|05|Observer agregado|vista minimizada, riesgo reidentificación, destinatario|
|06|Auditoría/regulador|expediente mínimo, base y destinatario competente|
|07|Portabilidad/fin contrato|derechos, formato, objeto y destino acordados|
|08|Backups/recuperación externa|alcance, cifrado y custodia aprobada|
|09|Notificación/webhook/correo|contenido y receptor exacto|
|10|Soporte/actualización|flujo ingreso separado; salida de diagnóstico revisada|
|11|API/stream/preview|proyección autorizada, no objeto bruto|
|12|Medio físico en airgap|cadena de custodia y transferencia humana aprobada|
Modelos remotos: consentimiento técnico Observer no basta; permiso de procesamiento, finalidad, contrato, región, clasificación y payload exacto, revalidar cada intento, sin fallback global. No enviar historial no autorizado. Observer MT04: eventos internos y agregados no liberados por defecto; no IDs resolubles fuera. Cada agregado exportado es objeto de custodia con revisión de reidentificación y grant. No entrenamiento interinstitucional por defecto.
GitOps beta sólo interno, promoción real exige G7 y autorización del sistema; aprobación de exportación no sustituye autorización de despliegue. Publicación de software reutilizable exige revisión de PI/licencias. Canales de derechos legales no se bloquean indefinidamente: trámite institucional alternativo controlado.