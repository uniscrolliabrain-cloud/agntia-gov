# Gates y decisión de entrada Beta
| Gate | Bloques | Evidencia obligatoria | Revisor propuesto | Relación deep-10 |
|---|---|---|---|---|
| F2-G0 | C01 | baseline funcional, derechos, contratos y suite revisados | arquitectura/QA | G0–G6 según alcance fase01 |
| F2-G1 | C02,C05 | inventario real, perímetro, N y positivos | infra/seguridad | G2/G5 |
| F2-G2 | C03–05 | PDP, actor/tenant, atomicidad, K y revocación | runtime/seguridad | G3/G5 |
| F2-G3 | C06–09 | custodia, release exacto, R y revisión derechos | seguridad/jurídica/autoridad | G4/G5/G7 si operación real |
| F2-G4 | C08–10 | privacidad, eventos, métricas y O, aprendizaje gobernado | producto/DPD según función/QA | G3/G4/G5 |
| F2-G5 | C11–12 | suites, no regresión, expediente y aceptación por institución | revisor independiente y autoridad competente | G6; G7/G8 no sustituidos |
Todos OPEN. GO restringido sólo si F2-G0–5 PASSED, scope sintético aprobado, ningún fallo crítico ni requisito crítico UNKNOWN/NOT_RUN, riesgos residuales revisados por autoridad competente, operación/soporte y retirada definidos. NO_GO ante evidencia insuficiente, permiso inválido, fuga observada, bypass, regresión crítica o incumplimiento aplicable. No waivers para prohibiciones obligatorias.
Reabrir gates por SHA, policy, identidad/autoridad, licencia, infraestructura, modelo, destino, clasificación, contrato, restore o cambio relevante. Suspender capacidad/tenant afectado si no puede mantenerse seguridad. Auditoría interna no es certificación ENS ni autorización legal. Determinar categoría, alcance, aplicabilidad y evaluación competente por sistema; G7/G8 aplicables a piloto/producción reales.