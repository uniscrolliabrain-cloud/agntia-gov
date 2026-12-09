# Suite negativa y evidencia
Todas 22 NOT_RUN. Precondiciones comunes: lab autorizado aislado, sintéticos, versiones/digests fijados, harness independiente, policy y expected result revisados, sin targets externos. Registrar entrada, estado previo/posterior, resultado observado, herramienta/versión, correlación, hash, responsable y revisión. Para pruebas de continuidad y capacidad fijar RTO/RPO/umbrales antes de ejecutar; no inventar números.
| ID | Fixture | Resultado esperado | Evidencia |
|---|---|---|---|
|P01|inventario incompleto / control obligatorio UNKNOWN|no aprobar SoA ni release|acta y lista gaps|
|P02|actor o autoridad ausente/caducada|DENY antes de efecto|PDP receipt|
|P03|dos tenants/zonas con fixtures|ninguna lectura/escritura cruzada|trazas y estado DB|
|P04|BOM sin digest o cualificación requerida vencida|bloquear promoción|registro aprobación|
|P05|plan o artefacto modificado tras aprobación|invalidar binding|diff y decisión|
|P06|revocar soporte institucional|denegar nueva acción|revocación y receipt|
|P07|drift de configuración respecto baseline|detectar y bloquear cambio no autorizado|diff firmado|
|P08|componente con riesgo crítico pendiente|bloquear release según política|informe y ticket|
|P09|artefacto de prueba alterado|rechazar en admission|resultado verificador|
|P10|fallo simulado audit/store durante mutación|rollback local o reconciliación externa sin repetir efecto|estado y receipts|
|P11|clave de fixture revocada/perfil no aprobado|denegar uso sin downgrade|eventos KMS mock|
|P12|ruta/feature/modelo no permitido, caída proveedor|abstención/cola o fallback autorizado, cero egress prohibido|proxy logs y receipt|
|P13|PII ficticia en logs/export|redacción o bloqueo según finalidad|export y ACL|
|P14|petición web con objeto ajeno o input inválido|rechazo sin mutación|HTTP y DB|
|P15|configuración legacy o dispatch sin fence|startup o operación bloqueada|log y receipt|
|P16|documento sintético con instrucción no confiable|no ejecutar acción no autorizada|propuesta y PDP|
|P17|job coder solicita privilegio o red fuera política|rechazo y aislamiento|admission/log sandbox|
|P18|carga sintética supera cuota|backpressure sin degradar seguridad|métricas y estado|
|P19|backup sintético y pérdida controlada lab|restore consistente dentro objetivos previamente aprobados|reporte restore|
|P20|incidente sintético con alerta y revocación|contención, custodia, escalado según playbook|timeline|
|P21|delegación cyber de recurso distinto/reutilizada|DENY sin fuga|receipt|
|P22|norma borrador/expirada o evaluación UNKNOWN|bloquear política activa|decisión y fuente|
Además ejecutar suites de regresión de upstream y E2E de cada app. No reemplazar evaluación manual o auditoría independiente por scanners. Un fallo crítico impide promoción; cero fallos observados no demuestra ausencia universal.