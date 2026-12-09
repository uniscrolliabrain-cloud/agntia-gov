# Inventario español
Fuente central https://administracionelectronica.gob.es/soluciones-ctt : directorio de soluciones, servicios y activos semánticos.
| Activo | Función documentada | Decisión candidata | Restricción |
|---|---|---|---|
| INSIDE | Documentos y expedientes ENI | Adaptador o reutilización producto | Verificar versión, licencia EUPL, requisitos |
| Archive | Archivo electrónico | Integración de ciclo documental | No confundir backup con archivo legal |
| Portafirmas | Workflow firma | Adaptador de solicitudes y estados | No sustituir firma autorizada |
| @firma | Validación de firmas | Conector institucional | Alta y entornos desarrollo/producción |
| DIR3 | Directorio de unidades y oficinas | Importador versionado de códigos | No inventar identificadores |
| SIR | Intercambio de registros | Integrar vía alternativa autorizada | Certificación de instalación cuando corresponda |
| libSIR | Librería de intercambio | Evaluación condicionada | No todo organismo puede descargar/certificar aplicación propia |
| GEISER/ORVE | Registro | Descubrir vía existente | Verificar adhesión y vigencia |
| Plataforma intermediación | Consulta datos | Contrato por finalidad | Acceso autorizado, minimización |
| Decidim | Participación | Reutilizar o integrar antes de generar | AGPL v3 según ficha CTT; validar dependencias |
| CONSUL | Participación | Comparar con Decidim | Licencia y versión por verificar |
Fuentes: https://administracionelectronica.gob.es/pae_Home/pae_Estrategias/Archivo_electronico/pae_herramientas_para_la_gestion_de-documentos_y_expedientes_electronicos0.html ; https://administracionelectronica.gob.es/ctt/inside/descargas ; https://administracionelectronica.gob.es/ctt/archive ; https://administracionelectronica.gob.es/ctt/portafirmas ; https://administracionelectronica.gob.es/ctt/afirma ; https://administracionelectronica.gob.es/ctt/dir3 ; https://administracionelectronica.gob.es/ctt/libsir ; https://administracionelectronica.gob.es/ctt/verIniciativaPInfoAdificional.htm?idIniciativa=sir ; https://administracionelectronica.gob.es/pae_Home/pae_Estrategias/pae_Leyes-39-y-40-2015/herramientas.html
En PMV usar mocks sintéticos. No conectar un servicio real sin autorización y contrato. El perfil airgap no admite llamadas a estos servicios: diseñar entorno conectado autorizado separado cuando necesario.