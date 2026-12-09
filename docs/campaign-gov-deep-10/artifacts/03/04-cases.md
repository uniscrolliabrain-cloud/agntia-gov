# Cobertura por sistema y caso
G=generador GOV; A=reservas; B=avisos; C=parques. P=probable aplicabilidad en producción según ámbito, C=condicional, X=excluido por alcance sintético, ?=clasificación pendiente. No asigna categoría ENS ni dictamen.
|Familia|G|A|B|C|Condición y brecha|
|---|---|---|---|---|---|
|ENS/ENI|P|P|P|P|clasificar cada sistema, titular, interfaces, medidas, NTI|
|Competencia/autoridad|P|P|P|P|instrumento y territorio; convenio en operación compartida|
|Actuación automatizada/firma legal|X|X|X|X|PMV no actos; reabrir si finalidad real cambia|
|Registro/expediente/notificación|C|C|C|C|no confundir tickets con trámites; canal oficial separado|
|RGPD/LOPDGDD|C|C|C|C|incluso generador puede tratar datos de personal en producción|
|Accesibilidad|C|P|P|C|clasificar intranet y público; revisar ámbito|
|LCSP/reuse|P|P|P|P|adquisición/desarrollo, derechos y alternativa|
|AI Act|P|?|?|?|clasificar cada sistema IA; app sin IA no hereda clasificación del coder|
|CRA|?|?|?|?|producto en mercado, rol y excepciones, no asumir SaaS incluido/excluido|
|NIS2|?|?|?|?|entidad y transposición española no confirmada|
|eIDAS|C|X|X|X|identidad y firma oficial futura|
|Europa Interoperable|C|C|C|C|sólo supuesto art3, no cualquier API|
|Data Act/DGA|C|C|C|C|rol de proveedor, cambio servicio y datos|
|Ordenanzas/sector|C|P|P|P|A tarifas/aforo/titularidad; B vía y responsabilidad; C protección ambiental/titularidad|
|Transparencia/PSI|C|C|C|C|publicación revisada y anonimización|
## Perfil Canarias
Ley 7/2015 municipios y Ley 8/2015 cabildos como punto de partida; revisión de texto vigente, BOC/BOP Tenerife o provincia correspondiente, ordenanzas reales y competencias sectoriales antes de piloto. No hay municipio cliente seleccionado ni ordenanza aplicable concreta. Para cada caso abrir LocalLawProfile(institution,territory,service,authority,officialSources,review). Convenio no otorga por sí solo acceso a todos los tenants.