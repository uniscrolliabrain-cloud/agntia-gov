# Registro normativo y compilación de cumplimiento
Inventario inicial no exhaustivo ni dictamen. Validar vigencia, ámbito, transposición, excepciones y fechas en fuentes oficiales antes de implementar cada obligación. No equiparar norma jurídica, guía y estándar.
## España
ENS RD 311/2022; ENI RD 4/2010 y NTI; LOPDGDD LO 3/2018; Ley 39/2015; Ley 40/2015 (incl. actuación automatizada y reutilización arts. 41, 157-158); RD 203/2021; RD 1112/2018 accesibilidad; Ley 9/2017 contratación; Ley 19/2013 transparencia; Ley 37/2007 reutilización información pública; legislación local y autonómica, archivos, conservación y sectorial según finalidad.
## Europa
RGPD 2016/679; Reglamento IA 2024/1689; NIS2 2022/2555 (ver transposición); CRA 2024/2847 (ver ámbito producto y plazos); eIDAS 910/2014 modificado por 2024/1183; Interoperable Europe Act 2024/903; Data Act 2023/2854; Data Governance Act 2022/868; directivas de accesibilidad y contratación aplicables. Clasificar por caso, no imponer universalmente. IA de desarrollo y sistema IA entregado se evalúan por separado.
## Guías y estándares
CCN-STIC, catálogo ENS, AEPD, ENISA, ISO 27001/27002/27701/42001, OWASP ASVS/SAMM, WCAG y EN 301 549 en versión aplicable. Licencias de estándares deben respetarse.
## Modelo LegalRequirement
id; jurisdiction; instrument; article; officialUrl; version; effectiveFrom/To; applicabilityPredicate; obligation; actor; risk; controlIds; testIds; evidenceIds; owner; reviewStatus; reviewer; lastChecked. Estados: draft, reviewed, active, superseded, disputed. No convertir texto recuperado automáticamente en política activa.
## Compilador
Ingesta BOE/EUR-Lex/CCN/AEPD → diff → grafo obligación-control → propuesta humana → revisión jurídica/técnica → política versionada → test determinista → evidencia. Conflictos se escalan; no inventar interpretaciones. Matriz de impacto por tenant, aplicación, versión y dato. Excepciones documentadas con base, responsable, alcance, caducidad; no excepción a obligación indisponible.
## Fuentes a conectar
https://www.boe.es/ ; https://eur-lex.europa.eu/ ; https://www.ccn-cert.cni.es/ ; https://www.aepd.es/ ; https://administracionelectronica.gob.es/ ; https://www.enisa.europa.eu/ . Esta lista es de fuentes a verificar, no una revisión jurídica efectuada.
## Gates
Clasificar ENS por impacto y categoría, responsabilidades, análisis de riesgos y declaración de aplicabilidad. Básica: declaración según régimen aplicable; media/alta: auditoría y certificación conforme a requisitos. Evaluar EIPD, base jurídica, minimización, plazos y encargados. Revisar accesibilidad manual y automática. Verificar reutilización previa y derechos/licencias. Bloquear producción sin autorizaciones y evidencias exigibles.