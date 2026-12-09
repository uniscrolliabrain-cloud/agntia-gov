# Evidencia de referencia
Lectura directa selectiva 2026-12-09 sobre agente SHA 0643edc9e33653ae78be727fde6eafa4c5b5e4e6. Base https://github.com/uniscrolliabrain-cloud/agente/blob/0643edc9e33653ae78be727fde6eafa4c5b5e4e6/
| ID | Ruta y líneas | Hallazgo |
|---|---|---|
| U01 | apps/server/src/engine/execution/capability-runner.ts L245–285 | claim tenant/owner/operation/fence/digest, replay revisa autoridad y approval; accepted/outcome_unknown exige conciliación |
| U02 | misma ruta L396–440 | marcador dispatching durable, revalidación antes de exec.run, fallo ambiguo no equivale ausencia de efecto |
| U03 | apps/server/src/engine/execution/pattern-publication.ts L18–50 | staging con lock/transaction/digest y approval; authority none |
| U04 | misma ruta L53–93 | activación separada, dependencia y digest, evento staged, aprobación exacta; no concede ejecución |
| U05 | tests/trans01-approval-binding.test.ts L118–210 | fixtures de contenido, tenant, principal, capability, expiración y ausencia de aprobación; NOT_RUN |
Conservar contratos y receipts existentes. No equiparar publicación de SOP con salida de información. No afirmar que upstream implementa release broker. No relectura completa ni HEAD actual.
Referencias normativas heredadas deep-10 MT03/07 y F2 MT04: RD311/2022 https://www.boe.es/eli/es/rd/2022/05/03/311/con ; Ley40/2015 art157–158 https://www.boe.es/eli/es/l/2015/10/01/40/con ; RGPD https://eur-lex.europa.eu/eli/reg/2016/679/oj ; LOPDGDD https://www.boe.es/eli/es/lo/2018/12/05/3/con . No nueva verificación web ni dictamen; revisión competente de derechos y obligaciones de salida pendiente.