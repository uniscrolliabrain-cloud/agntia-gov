# Métricas para aprender del producto
| ID | Indicador | Definición | Salvaguarda |
|---|---|---|---|
|M01|Tareas aceptadas|tareas aceptadas / tareas evaluadas|no incluir pendientes|
|M02|Éxito funcional|casos E2E aceptados / casos ejecutados|NOT_RUN separado|
|M03|Bloqueos de política|decisiones DENY por reasonCode / decisiones|no optimizar reduciendo denegaciones legítimas|
|M04|Fallos runtime|runs fallidos / runs terminales|cancelación separada|
|M05|Reconciliación|efectos inciertos abiertos y cerrados|no afirmar éxito sin receipt|
|M06|Latencia|distribución por clase de operación|sin ranking de personas|
|M07|Coste tarea aceptada|coste atribuible / tareas aceptadas|sin doble conteo|
|M08|Reutilización|assets verificados usados / assets usados|no contar drafts como verificados|
|M09|Accesibilidad|casos revisados / casos previstos|manual y automático separados|
|M10|Incidentes|casos por severidad y estado|detalle sólo seguridad autorizada|
|M11|Feedback útil|propuestas revisadas / feedback recibido|sin identidad en tablero|
|M12|Cambios aceptados|experimentos aceptados / evaluados|negativos conservados|
|M13|No regresión|tests baseline pasados / ejecutados|NOT_RUN y FAIL visibles|
|M14|Confinamiento|transferencias no autorizadas observadas en fixtures|no garantía universal|
|M15|Cobertura observación|eventos esperados vs observados por schema|pérdidas y sampling explícitos|
|M16|Retirada/restore|restauraciones verificadas / ensayadas|objetivos institucionales previos|
Todos sin observaciones. Definir ventana, población, exclusiones, versión, fuente, denominador y cobertura antes de medir. Denominador cero → null/indefinido. No generar ranking de ayuntamientos ni trabajadores. Comparación interinstitucional sólo con finalidad y autorización, revisión de comparabilidad y riesgo de reidentificación. Tableros internos por tenant; fundador recibe vista minimizada autorizada, nunca datos brutos por licencia. M03 se interpreta con contexto: un bloqueo correcto es control exitoso, no defecto a eliminar.