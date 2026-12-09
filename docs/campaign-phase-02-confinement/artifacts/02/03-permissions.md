# Matriz de permisos candidata
No roles reales designados. Cada celda permitida es condicional a PDP, autoridad, finalidad, tenant, recurso, clasificación y perfil. NO significa denegación por defecto, no excepción automática. 
| Actor | Lectura | Uso interno | Administración | Aprobación | Egreso |
|---|---|---|---|---|---|
|Participante beta|vista propia autorizada|ejecución interna asignada|NO|solicitar|NO|
|Técnico municipal|proyección scoped|plan/build/preview interno|configuración funcional limitada|solicitar|NO|
|Agente/LLM|contexto mínimo|proponer; runner ejecuta autorizado|NO|NO|NO|
|Worker|objeto de job scoped|efecto exacto autorizado|NO|NO|NO|
|Responsable funcional|alcance asignado|aceptación funcional interna|reglas servicio revisadas|revisión funcional|NO por rol|
|Seguridad|evidencia scoped|contención autorizada|política seguridad revisada|revisión seguridad|NO por rol|
|DPD/jurídica|evidencia necesaria|asesoramiento/revisión|NO|revisión aplicable|NO por rol|
|Autoridad institucional designada|expediente scoped|NO por defecto|delegación según competencia|aprobar objeto/finalidad/destino|NO directa|
|Custodio/broker|objeto exacto|transferencia autorizada MT03|custodia limitada|NO autoaprobar|sólo grant consumible|
|Administrador infraestructura|metadatos necesarios|operación técnica|plano separado JIT|NO por admin|NO|
|Soporte provincial|scope por convenio|operación delegada|NO global|NO por defecto|NO|
|Fundador|agregados autorizados|mantenimiento autorizado|producto no autoridad municipal|NO por licencia|NO|
|Auditor independiente|evidencia autorizada|verificación|NO|revisión independiente|NO por defecto|
Separar roles de ejecución y aprobación por objeto; no asumir que DPD aprueba tratamiento o secretaría toda liberación. Delegación requiere instrumento, ámbito y vigencia. Mismo humano con varios roles no puede autoaprobar cuando existe conflicto; revisar incompatibilidades. Licencia habilita oferta comercial, no acceso transversal. Operadores del proveedor sin acceso automático a datos. Accesos de auditoría o derechos legales por procedimiento autorizado, no bloqueo absoluto.