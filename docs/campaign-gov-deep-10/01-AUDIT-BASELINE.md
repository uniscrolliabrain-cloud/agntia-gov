# Auditoría documental de arranque
Baseline 2364856da6034f5a56f57ad980a6415f4460d730, árbol cb02193d963e94513a0eb3cb4c1e935b7d1049ce. Inventario completo por Git: README + 12 foundation + 6 research MT01 + 6 MT02 + 6 MT03 + 7 MT04 + 8 MT05 = 46. Revisión de documentos originales visibles en conversación y relectura directa de 20 rutas críticas del baseline; intento de lectura masiva excedió límite de herramientas, por tanto no afirmar relectura directa exhaustiva ni verificación externa de cada URL. No hay código, schemas ejecutables ni pruebas en árbol.
| ID | Severidad | Evidencia | Hallazgo / remediación |
|---|---|---|---|
| A01 | Critical | foundation/02; mt05/02 | Contratos upstream no auditados; MT01 fijará SHAs y rutas. |
| A02 | High | mt02/01 | 17 filas DRAFT, cobertura parcial y artículos sin revisión competente; MT03. |
| A03 | High | foundation/11; research/05; mt02/03 | Estimaciones históricas conviven con gates; decisiones canónicas de esta campaña prevalecen. |
| A04 | High | research/00-INDEX; README | Índices desactualizados; añadir entrada canónica sin borrar fuentes. |
| A05 | High | foundation/06 | 780 objetivos no son activos registrados; MT09. |
| A06 | High | mt04/02 | BOM candidato sin versión exacta ni certificados; MT05/07. |
| A07 | High | mt04/06; mt05/05 | Pruebas NOT_RUN, no lab confirmado; MT05/06/07/10. |
| A08 | High | mt05/00,06; research/02,03 | Multimodelo permitido pero condiciones requieren consolidación; MT06. |
| A09 | High | foundation/05 | Crypto conceptual; protocolos, autorización, CBOM y librerías pendientes; MT08. |
| A10 | High | foundation/07–09 | Catálogo 30 candidatos, no ontología ni journeys completos; MT02/09. |
| A11 | High | mt03/02,03 | Métricas operador, licencias y búsquedas por caso no exhaustivas; MT04. |
| A12 | High | foundation/04,10; research/04 | No matriz ENS granular, alcance certificados ni threat model completo; MT07. |
| A13 | High | mt02/02, mt03/03, mt05/02 | Tipos ilustrativos desconectados de runtime real, no schemas ni pruebas de composición; MT01/09. |
| A14 | High | foundation/08; mt03/01 | Integraciones inventariadas pero no contratos/adhesión comprobados; MT09. |
| A15 | Medium | mt02/03; mt04/06; mt05/07 | Subgates sin registro consolidado, propietario ni dependencias verificadas; MT10. |
| A16 | High | todos | Fuentes URL dispersas; no registro de snapshots/hash/vigencia por afirmación; MT03 y protocolo. |
| A17 | Medium | foundation/12 | Escenarios económicos no validados; MT10 modelará variables, no previsión. |
## Conclusión
Conocimiento útil, pero G0 OPEN. Ningún gate de implementación o certificación superado. No se debe multiplicar documentación genérica: cada nuevo documento debe aportar evidencia, decisión, contrato o prueba trazable. Conservar historia y marcar precedencia, no reescribir decisiones sin registro.
