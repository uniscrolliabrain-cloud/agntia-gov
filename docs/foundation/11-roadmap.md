# Campaña de construcción
Estimaciones condicionales, no compromiso: demo 7–10 días; PMV 3–5 semanas intensivas si Agntia Code está estable; piloto bajo riesgo 6–12 semanas; madurez 4–6 meses; preparación ENS Alta 6–12 meses o más. Contratación/certificación independientes. El repo está en fase documental.
## 30 macroturnos (seis sprints por macroturno como metodología propuesta)
01 auditar upstream; 02 fijar versiones y contratos; 03 instalar vertical y CI.
04 ontología institucional; 05 roles/tenants; 06 clasificación de procesos y datos.
07 registro normativo; 08 grafo y revisión; 09 policy gates.
10 threat model; 11 sandbox y aislamiento; 12 supply chain y pruebas.
13 CBOM y provider; 14 PoC híbrida; 15 crypto-agility y verificación.
16 catálogo y manifiestos; 17 boilerplates; 18 tres plantillas funcionales.
19 skills tipadas; 20 SOPs durables; 21 few-shots y evaluación cognitiva.
22 adaptadores mock; 23 identidad e interoperabilidad; 24 despliegue soberano.
25 UX chat/plan/code; 26 preview y expedientes; 27 aprobaciones y operación.
28 E2E tres apps; 29 auditoría independiente y remediación; 30 demostración y handoff.
## Disciplina por macroturno
Leer README, contratos, informes previos y HEAD; identificar dependencias transversales; especificar alcance y no alcance; ejecutar patchset acotado; pruebas reales; reportar rutas/SHA, resultados, riesgos, deuda y siguiente paso. No inventar resultados. Agentes paralelos coordinan contratos y bitácora; no modificar upstream sin autorización.
## Prioridad
P0: estabilidad coder, aislamiento, generación determinista verificable, tres apps, revisión, exportación. P1: catálogo ampliado, normativa revisada, crypto híbrida interoperable en laboratorio. P2: integraciones reales autorizadas, piloto, evaluación externa. P3: escala y certificaciones. La seguridad y privacidad mínima son P0, no aplazables.
## Primer sprint
Inventariar main de agente/agntia-coder/agntia-ciberseguridad; mapear contratos reales vs propuestos; crear matriz reuse/adapt/build; seleccionar baseline y estrategia de actualización; no clonar secretos ni datos. Entregar ADR y plan reproducible.