# Patrones para Factory y cooperación municipal
| ID | Referente | Activo propuesto | Evidencia futura |
|---|---|---|---|
| GOV-P01 | CTT | discovery/reuse SOP | consultas y decisión |
| GOV-P02 | EU OSS | manifest publiccode.yml | validación schema fijado |
| GOV-P03 | Decidim/CONSUL | módulo participación configurable | tests roles y publicación |
| GOV-P04 | eVaka | agenda/capacidad parametrizada | concurrencia y reglas locales |
| GOV-P05 | OS2 | cartera compartida y gobernanza | responsables y mantenimiento |
| GOV-P06 | OpenFisca | reglas temporales computables | fixtures y citas versionadas |
| GOV-P07 | Municipio CMS | portal institucional accesible | auditoría teclado/lector |
| GOV-P08 | INSIDE/Archive | ciclo expediente/archivo | roundtrip sintético |
| GOV-P09 | DIR3 | códigos organizativos | integridad y actualización |
| GOV-P10 | @firma/SIR | adaptadores confianza y registro | mocks y validación autorizada |
## Publicación y reutilización
Añadir publiccode.yml según versión oficial del estándar, SPDX, README instalación offline, catálogo funcional, arquitectura, owners, changelog, SBOM, guías actualización, accesibilidad y tests. El manifiesto de catálogo no contiene secretos ni información ciudadana. Separar repositorio público, overlays institucionales privados y datos; revisar derechos antes de publicar. Fuentes https://github.com/publiccodeyml/publiccode.yml ; https://github.com/publiccodenet/standard
## Red de municipios
Propuesta: mantener núcleo común y overlays declarativos; consejo de mantenedores, revisión de cambios y compatibilidad; aportaciones voluntarias o convenios legalmente revisados; no centralizar datos ciudadanos. Los agentes proponen PR, no fusionan sin gates. Probar actualización común en dos instalaciones sintéticas sin romper configuración local.
## PMV
Reservas, incidencias, inventario parques se mantienen como candidatos de bajo riesgo relativo, condicionados a búsqueda real por caso. No se ha realizado búsqueda exhaustiva de alternativas para cada demostrador; no declararlos autorizados para BUILD.