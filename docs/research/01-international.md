# Referentes internacionales contrastados
Consultados 2026-12-09. Métricas declaradas por operadores, no auditoría independiente. No equiparar adopción con ahorro demostrado ni afirmar que estas plataformas sean agentes de coding.
## Estonia: X-Road
Fuente: https://e-estonia.com/service/interoperability-services/x-road/
La página reporta más de 3800 servicios, 2.200 millones de transacciones anuales y federación Estonia-Finlandia desde 2018. Intercambio autenticado, cifrado, firmado y registrado; cada organismo mantiene su sistema.
Transferencia: broker de interoperabilidad con catálogo de contratos, identidad institucional, autorización por finalidad, correlación y recibos. No construir una megabase ciudadana. X-Road es candidato a estudiar, no dependencia española obligatoria: priorizar servicios nacionales existentes. Verificar licencias y perfiles técnicos antes de reutilizar.
Prueba: dos organismos ficticios conservan sus propios registros; solicitud autorizada obtiene exclusivamente atributos permitidos; revocación y replay no causan fuga.
## Reino Unido: GDS
Fuentes: https://www.gov.uk/service-toolkit ; https://www.notifications.service.gov.uk/
Notify declara 1778 organizaciones y 13095 servicios. El toolkit agrupa formularios, pagos, identidad y comunicaciones. Transferencia: componentes horizontales con API estable, documentación, sandbox y soporte, no copias por aplicación. Diseñar GOV.Notify adapter, Forms, Identity y Payments como contratos, no sustituir proveedores públicos españoles. Prueba: tres apps consumen el mismo componente con configuraciones separadas; cambio compatible sin regenerar las tres.
## Francia: DINUM LaSuite
Fuentes: https://www.numerique.gouv.fr/offre-accompagnement/expertise-suite-numerique/ ; https://lasuite.numerique.gouv.fr/fr
Suite pública open source; Docs y Visio utilizan alojamiento SecNumCloud y han pasado revisión de seguridad descrita por DINUM. No extender esa cualificación a toda la suite ni trasladarla automáticamente a ENS.
Transferencia: suite institucional coherente, control de alojamiento, auditorías externas, componentes abiertos, soporte territorial. Prueba: exportar proyecto y documentos, desplegar sin proveedor SaaS externo y verificar que no hay telemetría saliente.
## India: DIGIT / UPYOG
Fuentes: https://docs.digit.org/platform ; https://egov.org.in/newsletter/2024-at-egov-the-year-of-possibilities/
El operador declara presencia en más de 1000 ciudades; su informe 2024 refiere despliegue en 94 entidades urbanas de Kerala. Patrones modulares, APIs, adaptadores, analítica operativa y formación. Transferencia: catálogo de servicios municipales compuesto de bloques comunes y despliegues configurables; academia y ecosistema integrador. No transferir legislación ni datos indios. Prueba: reservas, incidencias e inventario comparten identidad, workflow y auditoría; analítica minimizada y segregada.
## GovStack
Fuentes: https://govstack.global/our-offerings/govspecs/ ; https://specs.govstack.global/overview/development/technical-specifications/building-blocks ; https://sandbox.govstack.global/ ; https://govstack.global/our-offerings/govtest/
Especificaciones de bloques y entorno de demostración y pruebas. Es referente arquitectónico, no evidencia cuantitativa de adopción. Transferencia: manifiestos, OpenAPI, suites de conformidad, composición y compatibilidad versionada.
## Síntesis
Adoptar patrones: federación, bloques comunes, soberanía, pruebas de conformidad, formación y reutilización. Agntia añade generación agéntica gobernada; esa diferenciación aún necesita prueba. Próximo estudio: casos municipales europeos, reutilización española CTT, estándares de servicio y compras públicas. Comparar indicadores de calidad, adopción, costes de mantenimiento, licencias, incidentes y accesibilidad; no inventar ROI.