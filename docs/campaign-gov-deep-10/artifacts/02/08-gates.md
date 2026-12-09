# Hallazgos, riesgos y criterios
| ID | Severidad | Evidencia/impacto | Acción y dueño propuesto | Gate / cierre |
|---|---|---|---|---|
| O01 | Critical | S01/S02 competencia no equivale a rol técnico | jurídica+kernel: validar autoridad por acción y territorio | G1/G3: test denegación sin instrumento |
| O02 | High | S06–09 prestación compartida heterogénea | arquitectura: tenant separado y acuerdo de soporte | G1/G3: prueba A/B y revocación |
| O03 | High | S03 expediente distinto de datos auxiliares | secretaría: separar records y logs | G3/G5: revisión de archivo y exportación |
| O04 | High | S05 automatización local régimen específico | jurídica MT03: límites y clasificación | G0/G7: dictamen y autoridad aplicable |
| O05 | High | S10 reserva real puede requerir reglas/tasas | funcional: restringir sintético | G4: concurrencia, DST, no pago |
| O06 | High | S11 avisos no sustituyen registro | funcional+DPD: redirección/minimización | G4: privacidad y canal oficial |
| O07 | High | S12 inventario datos no software | técnico MT04: búsqueda alternativa | G0/G4: reuse decision documentada |
| O08 | High | S13 licencia abierta requiere revisión | jurídico/técnico: release/licencia | G1/G4: aprobación licencia y fit |
| O09 | High | MT01 crosswalk parcial | arquitectura: exact schema/PDP y claims | G1: imports y pruebas reales |
| O10 | Medium | glosario no validado | lingüista institucional: etiquetas por lengua | G4: revisión y accesibilidad |
## Fixtures NOT_RUN
F01 autoridad caducada→DENY; F02 técnico admin sin competencia→DENY; F03 soporte A accede B→DENY; F04 ticket cerrado presentado como resolución→DENY/redirect; F05 reserva concurrente→una confirmación; F06 reintento idempotente→mismo recibo; F07 DST ambiguo→aclarar/rechazar; F08 aviso formal→canal oficial sin asiento ficticio; F09 emergencia→escalado informativo; F10 nota privada en export público→bloqueo; F11 inventario versión obsoleta→conflicto; F12 export geometría inválida→rechazo; F13 cambio autoridad→invalidar approval; F14 modelo propone PII real en preview→bloqueo; F15 reuse UNKNOWN→no BUILD autorizado. Precondiciones: tenant/actor/fixture sintéticos, políticas versionadas y harness independiente; evidencia esperada receipt/estado/diff sin PII. No resultados observados.
G0-O1 investigación y ontología READY_FOR_REVIEW documental; G0-O2 legislación territorial y alternativas OPEN; G1-O1 integración contratos OPEN; G3-O1 autoridad OPEN; G4-O1 tres recorridos OPEN. A10 parcialmente atendido. No gates productivos superados. Handoff MT03: ampliar LRBRL, RD128 DA8, RD203, Ley39/40, RGPD, ENS, accesibilidad y vigencia regional/sectorial con fuentes consolidadas; distinguir responsabilidades y obligación por caso.