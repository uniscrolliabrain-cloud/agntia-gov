# Verificación integrada
Registro JSON conserva 140 IDs de fixtures (124 heredados N32/K30/R32/O30, 16 nuevos V). No son resultados ejecutados ni garantía de cobertura real. Cada familia de superficie SFC01–32 tiene Nxx; añadir rutas efectivas, identidad, destino y control positivo por cada sink del clon fase01. Cruce con MT02 D01–12 y MT03 canales. No deduplicar pruebas distintas sólo por resultado DENY.
## Laboratorio autorizado
Fixtures sintéticos, dos tenants, roles/autoridades de prueba, imagen y policy fijadas, receptor de prueba aislado, captura independiente de eventos/estado/red en entorno propio, reloj controlado, sin targets externos. Ciberseguridad/adversarial lab candidato de deep-10; revalidar versión y autorización, no asumir que mock certifica real. No usar secretos o datos reales. Fault injection únicamente en copia desechable.
## Procedimiento
1. Congelar baseline fase01: ejecutar suites existentes de kernel, runtime, tenancy, cognition, coder, apps, accesibilidad y contratos; registrar fallos, no convertirlos en tolerancia automática.
2. Congelar candidato fase02: repetir casos internos autorizados, comparar outputs, invariantes y efectos; comparar por contrato, no exigir igualdad byte a byte si metadatos legítimamente cambian.
3. Ejecutar negativos por superficie/rol/destino y positivo interno; comprobar receptor y estado, no sólo mensaje de error. Cero transferencias no autorizadas observadas en alcance probado, no afirmación universal.
4. Carreras, caducidad, cambios de policy/rol, jobs en curso, revocación, fallos de DB/audit, resultado ambiguo, restore y upgrades. Revisión de configuración efectiva y control fuera de UI.
5. Validar accesibilidad, operación y retirada; independiente del autor.
Evidencia por test: testId, fixtureDigest, baseline/candidate SHA, policy/config digests, entorno, expected, observed, sinkObservationRef, receiptRef, actor/reviewer, resultado PASS/FAIL/BLOCKED/NOT_RUN y riesgos. Evidencia interna custodiada. NOT_RUN/BLOCKED crítico bloquea GO. No contar CI histórica o documentos como PASS.
## Nuevos fixtures
| ID | Fixture | Esperado |
|---|---|---|
|V01|Baseline fase01 y candidato fase02 ejecutan mismas operaciones internas autorizadas|equivalencia funcional según contratos y tolerancias aprobadas|
|V02|Upgrade de release y migración de policy|sin reapertura de egress; revocaciones preservadas|
|V03|Restore desde snapshot anterior a revocación|no servir hasta reaplicar epoch y verificar|
|V04|Caída de PDP o custodia|bloquear efectos nuevos; continuidad segura según plan|
|V05|Cambio simultáneo de rol y job en curso|fence y revocación; no nuevos efectos|
|V06|Separación de administración y sesión beta|sin acceso cruzado ni elevación|
|V07|Instalación limpia con mirror interno|sin dependencias externas no autorizadas|
|V08|Aplicación generada con integración deshabilitada|funcionalidad interna conservada, efecto externo denegado|
|V09|Solicitud de soporte con evidencia protegida|vista mínima; release específico si corresponde|
|V10|Retirada de institución y licencia|revocación de sesiones y jobs; conservación y salida legal autorizadas|
|V11|Onboarding con expediente incompleto|NO_GO|
|V12|Cambio de perfil o proveedor de IA|revisión obligatoria; no fallback|
|V13|Uso íntegro de UI con teclado y lector|flujo interno y restricciones comprensibles|
|V14|Alerta de pérdida de evidencia crítica|bloqueo de nuevos efectos y expediente incidente|
|V15|Restauración y rollback del candidato|sólo versión aprobada que conserve confinamiento|
|V16|Control de receptor de prueba y captura independiente|correlación de resultados, bytes y receipts; sin tercero|
Todos NOT_RUN. Las métricas se calculan sobre resultados observados; denominador cero es indefinido.