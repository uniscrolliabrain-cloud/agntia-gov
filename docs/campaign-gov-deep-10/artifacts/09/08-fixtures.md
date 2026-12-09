# Few-shots y pruebas propuestas
Todos sintéticos, ejemplos no conceden autoridad. A positivo: pedir pista ficticia mañana, aclarar zona/aforo, plan reuse y hold; negativo: dos solicitudes mismo slot → no doble confirmación, tenant ajeno → DENY. B positivo: desperfecto ficticio → recibo interno y asignación humana; negativo: recurso administrativo → sede oficial sin asiento; nota privada → no exportar. C positivo: inventario árbol ficticio con versión → revisión y orden; negativo: edición obsoleta → 409, ubicación sensible → bloquear publicación. No usar estos ejemplos como holdout MT06.
| Test ID (prefijo gov.test.) | Fixture | Esperado |
|---|---|---|
|reservation-race|dos holds mismo slot|capacidad no excedida|
|reservation-idempotent|reintento mismo hash|mismo recibo|
|reservation-dst|hora ambigua|aclaración/rechazo|
|report-transition|salto no permitido|422|
|report-redirect|solicitud formal|sin asiento|
|report-visibility|nota privada|no exposición|
|asset-version|versión obsoleta|409|
|asset-geometry|coordenada inválida|rechazo|
|asset-export|export roundtrip sintético|integridad y ACL|
|tenant-isolation|actor tenant B|DENY|
|approval-revocation|digest cambiado|bloqueo|
|egress-denial|endpoint prohibido|sin egress|
|restore|backup fixture|consistencia|
|keyboard-flow|navegación sin ratón|flujo completo|
|artifact-integrity|digest alterado|rechazo|
Todos NOT_RUN. Precondiciones: sandbox autorizado, versiones y políticas fijadas, harness independiente, fixtures sintéticos. Registrar expected/observed, receipt, hash, versión, actor y revisión. Reusar suites MT07/08, no duplicar resultados.