# Matriz obligación → control → prueba → evidencia
V=referencia parcialmente contrastada por HTML/extracto, U=UNKNOWN revisión normativa actual, P=decisión producto. Todos DRAFT, no dictamen ni regla activa. Cada fila tiene test T-ID: fixture sintético con predicado verdadero y evidencia ausente/incorrecta debe bloquear operación sensible o exigir revisión; fixture correcto permite sólo continuar evaluación PDP, nunca concede permiso. Resultado NOT_RUN. Dueños propuestos, no designación real.
|ID|Fuente|Predicado|Control propuesto|Evidencia esperada|Responsable propuesto|Estado|
|---|---|---|---|---|---|---|
|ENS01|S01 art2|sistema dentro ámbito|clasificar plataforma y app por separado|ficha alcance|seguridad|U|
|ENS02|S01 arts11,13|sistema ENS|diferenciar información/servicio/seguridad/sistema; compensación excepcional revisada|designaciones y matriz|dirección|V|
|ENS03|S01 anexos I–II|sistema ENS|categoría por impacto y declaración aplicabilidad|ficha impacto y medidas|seguridad|U|
|ENS04|S01 art38 anexo III|conformidad exigible|bloquear release sin declaración/certificación según categoría|evidencia alcance vigente|seguridad|V|
|ENS05|S01 anexo II|medidas aplicables|control acceso, trazabilidad, continuidad|suite negativa y restore|sistema|U|
|ENI01|S02 art17; S04 art157|desarrollo/adquisición aplicable|buscar reutilización y justificar excepción|búsqueda y decisión|contratación|V|
|ENI02|S02 art16|cesión/reutilización|licencia y derechos revisados|SPDX y dictamen|jurídica|U|
|ENI03|S02 y S24|documentos/intercambio aplicables|formatos, metadatos, semántica y exportación|validación NTI concreta|interoperabilidad|U|
|ADM01|S04 arts8–9; S19 arts7,25–27|ejercicio competencia|instrumento y territorio válidos|asignación y test caducidad|secretaría|U|
|ADM02|S04 art41; S05; S06 DA8|actuación íntegramente automatizada|órganos responsables y revisión local|designación y resolución cuando proceda|órgano competente|V|
|ADM03|S04 art42|firma automatizada|adaptador sello/CSV autorizado|validación firma|secretaría|V|
|ADM04|S03 art70|expediente administrativo|separar expediente/log; índice autenticado|export e índice|archivo|V|
|ADM05|S03 arts14,16|relación y registro|canales adecuados; no recibo ficticio oficial|test redirección y recibo|atención|U|
|ADM06|S03 arts21,30,32|procedimiento y plazos|calendario jurídico revisado, no reloj de reservas|fixture festivo y suspensión|secretaría|U|
|ADM07|S03 arts40–43|notificación formal|adaptador autorizado, no email informal equivalente|acuse y revisión|órgano|U|
|ADM08|S03 art17|archivo electrónico|conservación y acceso según régimen|plan retención|archivo|U|
|ACC01|S07 art15|web/app pública en ámbito|declaración accesibilidad y actualización|declaración revisada|accesibilidad|V|
|ACC02|S07 arts5,17|web/app en ámbito|pruebas manuales/automáticas, versión estándar aplicable|informe teclado/lector|accesibilidad|U|
|PROC01|S08 art126|contratación para personas|prescripciones accesibles y equivalencia cuando proceda|pliego motivado|contratación|V|
|PROC02|S08 arts122,202|contrato aplicable|cláusulas y condiciones según objeto|revisión pliego|contratación|U|
|PRIV01|S09 arts5–6|datos personales|finalidad y base válida|registro y prueba minimización|responsable tratamiento|U|
|PRIV02|S09 arts12–22|datos personales|información y derechos; clasificar decisiones automatizadas|procedimiento derechos|responsable tratamiento|U|
|PRIV03|S09 arts25,28|diseño/encargado|privacidad por diseño, DPA|flujos y contrato|responsable tratamiento|U|
|PRIV04|S09 arts30,32|ámbito aplicable|registro y medidas proporcionales|RAT y pruebas|responsable tratamiento|U|
|PRIV05|S09 arts33–34|brecha aplicable|triage, evaluación y notificación|simulación incidente|responsable tratamiento|U|
|PRIV06|S09 arts35–36|alto riesgo|EIPD/consulta cuando proceda|EIPD revisada|responsable tratamiento|U|
|PRIV07|S09 arts44–49|transferencia internacional|evaluar acceso y mecanismo|contrato y flujo|responsable tratamiento|U|
|PRIV08|S09 arts37–39; S10 art34|DPD exigible|designación y asesoramiento independiente|designación|institución|U|
|AI01|S11 arts2,3,6; S12|sistema IA y finalidad|clasificar coder vs app, rol proveedor/desplegador|ficha clasificación|producto/jurídica|U|
|AI02|S11 arts4–5|operador en ámbito|alfabetización y prácticas prohibidas|formación y evaluación|institución|U|
|AI03|S11 arts9–15|alto riesgo según fecha aplicable|riesgo, datos, documentación, logs, supervisión y robustez|expediente evaluación|proveedor|U|
|AI04|S11 arts26–27|desplegador y caso incluido|supervisión y evaluación derechos fundamentales|evaluación revisada|desplegador|U|
|AI05|S11 art50; S12|transparencia según modalidad|informar interacción IA y marcado cuando proceda|UI y artefacto|proveedor/desplegador|U|
|AI06|S12 art1 modificación art113|alto riesgo anexo I/III|resolver fecha por categoría y transición|pruebas frontera fecha|jurídica|V|
|CRA01|S13 arts2,3,13|producto digital comercializado en ámbito|clasificar producto/fabricante y ciclo soporte|ficha alcance|fabricante|U|
|CRA02|S13 arts14,71|producto en ámbito|reporte vulnerabilidades explotadas/incidentes graves desde fecha aplicable|runbook y simulación|fabricante|V|
|CRA03|S13 anexo I art71|producto en ámbito y fecha|requisitos esenciales, gestión vulnerabilidades|SBOM y expediente|fabricante|U|
|NIS01|S14|entidad en ámbito/directiva transpuesta|verificar derecho español aplicable; no activar por suposición|norma nacional y ficha entidad|jurídica|U|
|TRUST01|S15|firma/identidad legal|prestador y perfil autorizado; no reemplazar por PQ experimental|validación y alcance|secretaría|U|
|EUINT01|S16 art3|requisitos vinculantes servicio transeuropeo con impacto transfronterizo|evaluación interoperabilidad|informe y publicación cuando proceda|interoperabilidad|V|
|DATA01|S17 capítulo VI|servicio tratamiento datos en ámbito|portabilidad/cambio proveedor|export y contrato|contratación|V|
|DATA02|S18|intermediación/reutilización protegida en ámbito|clasificar servicio antes de aplicar|ficha alcance|jurídica|U|
|LOC01|S20–21|municipio/cabildo Canarias|competencia y convenio específico|instrumento revisado|secretaría|V|
|LOC02|S19–21 y ordenanzas|reservas, avisos, parques|identificar titularidad, tarifa, reglas y sector|ordenanza concreta|servicio|U|
|OPEN01|S22–23|publicación/reutilización datos|revisión límites privacidad y derechos|aprobación publicación|transparencia|U|
|PMV01|D06 decisión producto|todo PMV|sólo sintéticos, sin actos vinculantes|test bloqueo PII y firma|producto|P|
## Clasificación
Separar obligación jurídica, guía CCN/AEPD, estándar técnico y política producto. PMV01 no es ley. Medidas ENS granulares se desarrollan en MT07; NTI exactas en MT09. Una guía no se convierte en obligación universal; revisar incorporación normativa o contractual.
