# Suite de aceptación (NOT_RUN)
Precondiciones: laboratorio autorizado, sintéticos, versiones/digests y perfil fijados, vectores oficiales importados y hasheados, harness independiente, claves de prueba, sin endpoints reales. C14/C15: fijar release ACVP y formatos; no se descargaron vectores ni se ejecutaron. Registrar tool/version, input fixture, expected, observed, hash, actor, policy, timestamps y revisión. Prueba ACVP local no equivale a validación CMVP.
| ID | Fixture / prueba | Resultado esperado |
|---|---|---|
| QP01 | ML-KEM keyGen vectors | salida coincide según vector |
| QP02 | ML-KEM encap/decap vectors | resultado conforme estándar |
| QP03 | ML-DSA keyGen/sigGen/sigVer | resultado conforme vector |
| QP04 | SLH-DSA keyGen/sigGen/sigVer | resultado conforme vector |
| QP05 | firma alterada / tamaño inválido | rechazo sin efectos |
| QP06 | RFC10024 grupo X25519MLKEM768 | handshake compatible y grupo observado |
| QP07 | grupo SecP256r1MLKEM768 | interoperabilidad observada |
| QP08 | grupo SecP384r1MLKEM1024 | interoperabilidad observada |
| QP09 | peer sólo clásico bajo perfil obligatorio | no downgrade |
| QP10 | CA inválida/peer no autenticado | rechazo |
| QP11 | terminación ingress y salto backend | evidencias por salto, no extrapolar |
| QP12 | AEAD payload/contexto alterado | rechazo |
| QP13 | concurrencia AEAD | no reutilizar nonce según formato |
| QP14 | keyRef tenant ajeno | DENY |
| QP15 | clave revocada / perfil caducado | DENY nuevas operaciones |
| QP16 | rotación, lectura histórica autorizada | integridad y permisos conservados |
| QP17 | restauración backup y custodia | datos consistentes dentro objetivos aprobados |
| QP18 | pérdida KMS/HA | fail closed, recuperación aprobada |
| QP19 | cambio versión/provider | revalidación y bloqueo si no aprobado |
| QP20 | rollback a perfil prohibido | bloqueo |
| QP21 | intento de firmar expediente con firma artefacto | rechazo |
| QP22 | CBOM con secreto ficticio | rechazo/redacción |
| QP23 | capacidad handshake/firma, tamaño certificados | medición p95, CPU/memoria, bytes; umbrales previos |
| QP24 | airgap trust list vencida | bloqueo según política y renovación controlada |
No resultados observados. Evaluar también canales laterales, RNG, gestión memoria, módulos y seguridad de implementación con especialistas; vectores no cubren todos esos riesgos.