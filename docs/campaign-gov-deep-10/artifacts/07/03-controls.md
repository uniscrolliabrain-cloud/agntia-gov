# Matriz inicial ENS→responsable→evidencia→prueba
48 filas de referencia candidatas. No transcripción íntegra ni SoA aprobada. Identificadores y títulos abreviados deben contrastarse fila por fila con anexo II vigente, refuerzos y 808 antes de activar. S01 confirma en lectura focal op.pl.1–5; resto índice candidato, no afirmar cobertura completa. Dueños son roles propuestos, no designaciones. Todas DRAFT, pruebas NOT_RUN.
| Medida | Área | Dueño | Evidencia | Fixture |
|---|---|---|---|---|
|org.1|política seguridad|órgano/seguridad|política aprobada y versión|P01|
|org.2|normativa seguridad|seguridad|normas aplicables y revisiones|P01|
|org.3|procedimientos|operación|runbooks aprobados y simulacro|P20|
|org.4|autorización|órgano competente|matriz autoridades y approvals|P02|
|op.pl.1|riesgos|seguridad|análisis formal y residual firmado|P01|
|op.pl.2|arquitectura|arquitectura|DFD, fronteras y validación de datos|P03|
|op.pl.3|adquisición|contratación|decisión BOM y evaluación de alternativas|P04|
|op.pl.4|capacidad|infra|mediciones y límites aprobados|P18|
|op.pl.5|componentes certificados|seguridad/contratación|fichas, certificado, PES, alcance|P04|
|op.acc.1|identificación|IAM|identidad autenticada y actor causal|P02|
|op.acc.2|requisitos acceso|IAM|PDP, ámbito y denegaciones|P02|
|op.acc.3|segregación funciones|seguridad|incompatibilidades y revisión|P05|
|op.acc.4|gestión derechos|IAM|alta baja revisión y revocación|P06|
|op.acc.5|autenticación externos|IAM|config y prueba de autenticación|P02|
|op.acc.6|autenticación internos|IAM|MFA y cuentas servicio según perfil|P02|
|op.exp.1|inventario|infra|inventario y digest|P04|
|op.exp.2|configuración|infra|baseline hardening y drift|P07|
|op.exp.3|gestión configuración|infra|cambio aprobado y reproducible|P07|
|op.exp.4|mantenimiento|infra|parches y reevaluación|P08|
|op.exp.5|gestión cambios|release|diff, revisión y binding|P05|
|op.exp.6|protección código dañino|seguridad|scanner y política admisión|P09|
|op.exp.7|incidentes|SOC|caso, contención, comunicación|P20|
|op.exp.8|registro actividad|runtime|receipts causales y acceso|P10|
|op.exp.9|registro incidentes|SOC|expediente incidente|P20|
|op.exp.10|protección claves|custodio|KMS/HSM y rotación|P11|
|op.ext.1|contratación y acuerdos|contratación|SLA, alcance y responsabilidades|P04|
|op.ext.2|gestión diaria|operación|monitorización proveedores|P20|
|op.nub.1|servicios nube|seguridad|contrato, región, categoría y alcance|P12|
|op.cont.1|impacto|servicio|BIA y objetivos aprobados|P19|
|op.cont.2|plan continuidad|operación|plan y dependencias|P19|
|op.cont.3|pruebas periódicas|operación|restauración observada|P19|
|op.mon.1|detección intrusión|SOC|alertas y validación|P20|
|op.mon.2|métricas|seguridad|indicadores y revisión|P18|
|op.mon.3|vigilancia|SOC|telemetría y respuesta|P20|
|mp.sw.1|desarrollo aplicaciones|ingeniería|SDLC, aislamiento, SBOM y revisión|P09|
|mp.sw.2|aceptación y puesta servicio|release|E2E y aprobación independiente|P05|
|mp.com.1|perímetro|infra|red y allowlist|P12|
|mp.com.2|confidencialidad|infra|transporte y claves|P11|
|mp.com.3|integridad/autenticidad|infra|validación certificados y protocolo|P11|
|mp.com.4|segregación redes|infra|pruebas de límites de zona|P03|
|mp.info.1|datos personales|responsable tratamiento|registro finalidad y ACL|P13|
|mp.info.2|calificación información|información|clasificación revisada|P13|
|mp.info.3|cifrado|custodio|perfil crypto y CBOM|P11|
|mp.info.4|firma electrónica|autoridad|firma autorizada, no simulación legal|P11|
|mp.info.6|limpieza documentos|datos|export sin metadatos indebidos|P13|
|mp.info.7|copias seguridad|operación|restore y aislamiento|P19|
|mp.s.2|servicios web|ingeniería|validación, auth y pruebas web|P14|
|mp.s.8|protección denegación servicio|infra|cuotas y capacidad|P18|
## Cobertura faltante
Completar familias físicas, personal, equipos, soportes, servicios y restantes medidas/refuerzos por alcance (no omitir controles organizativos porque GOV sea software). MT03 registro jurídico se enlaza por sourceRevision y controlId; no segundo motor legal. Revisar especialmente op.pl.5: para MEDIA/ALTA selección de productos/servicios de seguridad de terceros y los expresamente referenciados; si catálogo no satisface funcionalidad, vía art19 conforme condiciones. No exigir CPSTIC a cada paquete npm indistintamente. Si GOV presta servicio de seguridad a terceros, evaluar op.pl.5.2 y PCE-SSG; no asumir que módulo Cyber constituye SSG.