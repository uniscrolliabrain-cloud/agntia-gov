# Topología operativa propuesta
```mermaid
flowchart LR
 Z0[Importación conectada] --> Q[Cuarentena y revisión]
 Q --> Z1[Mirrors internos y confianza]
 Z1 --> Z3[Cluster build aislado]
 Z2[Control GOV y kernel] --> Z3
 Z2 --> Z4[Inferencia local]
 Z2 --> E[Proxy institucional autorizado]
 Z3 --> A[Registro candidato]
 A --> V[Verificación independiente]
 V --> P[Registro promoción]
 P --> Z5[GitOps producción]
 Z2 --> Z6[Evidencias y recuperación]
 Z5 --> Z6
```
E sólo CONNECTED con D03 y política de clasificación; ninguna dependencia obligatoria. No confundir flecha lógica con diodo físico. Z0 nunca datos de producción. Z1 identidad/PKI, DNS/NTP, Git, paquetes, imágenes, corpus y pesos; acceso diferenciado. Z2 control y runtime sin cluster-admin. Z3 código no confiable por job y tenant; cluster separado del control/producción para cargas hostiles. Z4 GPU e inferencia sin credenciales de despliegue. Z5 apps independientes del coder: caída del generador no interrumpe servicio ciudadano. Z6 respaldo cifrado y evidencias separadas.
|Perfil|Datos|Salida|Aislamiento y operación|
|---|---|---|---|
|LAB|sintéticos|allowlist desarrollo revisada|no pretensión HA/certificación; SNO sólo lab si apropiado|
|GOV-CONNECTED|según autorización|proxy a servicios/LLM privados europeos aprobados|identidad, propósito, región y auditoría; resto deny|
|GOV-RESTRICTED|según clasificación|sin egress rutinario de runtime|mirrors internos; cambio formal perfil para ampliar|
|GOV-AIRGAP|según clasificación|sin salida externa runtime|importación controlada por custodia; inferencia local obligatoria|
No promover entre perfiles automáticamente. Federación cabildo: tenant e institución diferenciados; cluster/DB dedicados cuando análisis de riesgo lo requiera. Servicios de confianza comunes no otorgan acceso común a expedientes. PMV sintético en todos los perfiles. Separar control de infraestructura del PDP de negocio: plataforma limita efectos pero no concede competencia.