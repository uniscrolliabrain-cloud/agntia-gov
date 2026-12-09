# Hallazgos, aceptación y gates
|ID|Severidad|Evidencia|Acción / dueño / cierre|
|---|---|---|---|
|I-F01|High|S1/B01|plataforma: patch y entitlement vigentes; G1 BOM|
|I-F02|High|S3–S6|plataforma: compatibilidad no prueba vigencia; G1 matriz firmada|
|I-F03|High|S7–S8|DBA: CNPG no aprobado para OCP4.20; G1 soporte exacto|
|I-F04|High|S9–S11|IA: offline exacto 3.4/3.5 y GPU; G2 instalación|
|I-F05|Critical|Z3/MT01|seguridad: separar código hostil de control/prod; G3 aislamiento|
|I-F06|Critical|MT01 transacciones/legacy|runtime: fail-closed y receipts; G3 tests|
|I-F07|High|S2|supply chain: cierre paquetes/pesos/corpus; G2 sin egress|
|I-F08|High|S14|operación: misma versión etcd y restore separado PV/DB; G5 restore|
|I-F09|Critical|D03/MT03|gateway: no fallback de región/airgap; G3 denegación|
|I-F10|High|S13|plataforma: imagen UID arbitrario, sin SCC privilegiada; G2 admission|
|I-F11|High|D02|arquitectura: equivalencia Kubernetes no probada; G1 perfil|
|I-F12|High|B01–18|seguridad: CPSTIC/ENS por alcance pendientes MT07; G5 revisión|
## Suite NOT_RUN
Precondiciones comunes: lab autorizado, sintéticos, BOM y políticas fijados, observador independiente. Evidencia por test: ID, SHA, configuración, actor, timestamps, resultado, logs/digest y revisión.
T01 instalar desde bundle cerrado→inventario idéntico; T02 dependencia ausente→preflight bloquea; T03 medio alterado→rechazo; T04 cortar Internet→build/RAG/preview A/B/C funcionan o fallo documentado; T05 DNS externo/metadata→denegación; T06 build→DB y tenant A→B→denegación; T07 pod privilegiado/hostPath→rechazo; T08 imagen UID arbitrario→arranque sin SCC extra; T09 token ajeno/RoleBinding→denegación; T10 artefacto manipulado→no promoción; T11 firma/approval revocado→bloqueo; T12 fallback remoto AIRGAP→abstención; T13 job timeout/cancelación→limpieza y receipt; T14 caída DB→restore y reconciliación sin duplicar efecto; T15 pérdida registro→restore digests; T16 actualización offline soportada→salud y no regresión; T17 caída coder→app sigue; T18 pérdida GPU→cola/fallback autorizado; T19 export OCI/datos/expediente→restore independiente; T20 perfil Kubernetes→misma suite sin pérdida de controles; T21 comprobación telemetría→sin salida no autorizada; T22 revocación autoridad/ley→invalidar promociones afectadas.
G0-I investigación READY_FOR_REVIEW parcial; G1 BOM exacta/topología/soporte OPEN; G2 instalación y capacidad OPEN; G3 aislamiento y autoridad OPEN; G5 recuperación/cualificación OPEN. A06/A07 parciales. Sin lab confirmado ni mediciones. MT06 gateway multimodelo y dimensionamiento por benchmark, MT07 cualificación, MT08 crypto, MT10 consolidación.