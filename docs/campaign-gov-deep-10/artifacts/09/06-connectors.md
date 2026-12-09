# Interoperabilidad — fuentes y contratos
Consulta HTML 2026-12-09; no WSDL/XSD descargados ni llamadas. No presentar mock OpenAPI como API oficial.
| Servicio | Fuente | Evidencia / condición |
|---|---|---|
| DIR3 | https://administracionelectronica.gob.es/ctt/verIniciativaPInfoAdicional.htm?idIniciativa=dir3&idioma=es | directorio servicio nube; códigos y acceso autorizados; snapshot local controlado |
| @firma | https://administracionelectronica.gob.es/estrategias/racionaliza-comparte/elementos-comunes/servicios-comunes-firma-electronica/faq-afirma | entorno pruebas y alta, WSDL/XML; no inventar REST |
| Integrados | https://administracionelectronica.gob.es/ctt/integrados | intermediación DSS en RED SARA; revisar acceso |
| Cl@ve Firma | https://administracionelectronica.gob.es/ctt/clavefirma | alta proveedor de servicio, no equivale a Cl@ve identidad |
| libSIR | https://administracionelectronica.gob.es/ctt/libsir | WS intercambio, @firma, CSV y DIR3; condiciones nodo compartido |
| DEHú/LEMA | https://administracionelectronica.gob.es/ctt/lema/infoadicional | integración grandes destinatarios, no API genérica de envío |
| INSIDE/Archive | https://administracionelectronica.gob.es/pae_Home/pae_Estrategias/Archivo_electronico/pae_herramientas_para_la_gestion_de-documentos_y_expedientes_electronicos0.html | documentos/expedientes ENI y archivo; no sustituir con logs |
| PID/SIR/GEISER/ORVE/CTT | https://administracionelectronica.gob.es/pae_Home/pae_Estrategias/pae_Leyes-39-y-40-2015/herramientas.html | adhesión EELL vía convenios; condiciones específicas pendientes |
| Adhesiones | https://administracionelectronica.gob.es/ctt/adhesiones | representante autorizado firma condiciones |
| datos.gob.es | https://datos.gob.es/es/apidata ; https://datos.gob.es/es/sparql | API catálogo semántico y SPARQL, licencia por dataset |
Cl@ve identidad, SIA, FACe, Catastro y servicios GIS oficiales quedan candidatos sin contrato verificado. 
ConnectorManifest propuesto: id/version, providerRef, officialContractRef/hash, operationIds, authRef, adhesionRef, institutionRef, purposeRef, scopes, dataClass, profile, timeout, retryPolicy, reconciliationPolicy, schemaRefs, retentionRef, auditRef, mockRef, tests. P0 local GeoJSON y Open311 mock; DIR3/@firma/SIR sólo mocks P1. Mock inputs/outputs: dir3.lookup(code)→syntheticUnit; identity.resolve(fixture)→syntheticSubjectRef; afirma.validate(fixtureDocRef)→syntheticValidation; sir.submit(fixtureRecord)→syntheticReceipt marked NOT_REGISTERED; open311.submit(fixtureReport)→mockTicket; geojson.export(assetRefs)→localArtifactRef. All server-authorized, no actual credentials or official identifiers. Airgap prohibits live calls; imports via approved snapshot. Before real integration: obtain adhesion and specific purpose, exact WSDL/schema/version, test environment, credentials broker, rate limits and data protection; contract tests and independent review.