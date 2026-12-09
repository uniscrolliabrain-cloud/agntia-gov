# Fuentes consultadas 2026-12-09
Consulta web HTML/indexada; no lectura integral de PDF, certificados o PES. Fechas de las hojas de ruta son referencias institucionales, no estimaciones de proyecto.
| ID | Fuente exacta | Evidencia y límite |
|---|---|---|
| C01 | https://www.ccn-cert.cni.es/es/seguridad-al-dia/actualidad-ccn/13212-el-centro-criptologico-nacional-publica-la-hoja-de-ruta-de-la-transicion-a-la-criptografia-postcuantica-en-espana.html | hoja nacional publicada 19/11/2026; primeros pasos europeos antes 31/12/2026; documento completo no leído |
| C02 | https://www.ccn-cert.cni.es/ca/seguretat-al-dia/actualitat-ccn/13220-el-ccn-pide-mantener-el-ritmo-de-la-transicion-postcuantica-los-avances-recientes-en-ia-no-cambian-el-riesgo-actual-pero-refuerzan-la-necesidad-de-planifica.html | 04/12/2026: CCN no considera avances recientes IA amenaza inmediata, recomienda migración sin dilación |
| C03 | https://www.ccn-cert.cni.es/es/seguridad-al-dia/actualidad-ccn/13174-el-centro-criptologico-nacional-advierte-de-los-graves-riesgos-que-supone-la-amenaza-cuantica-para-la-seguridad-de-la-informacion-y-llama-a-prepararse-frente-a-ella.html | CCN-TEC009/BP37 anunciado 22/07/2026; contenido íntegro pendiente |
| C04 | https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography | hoja coordinada UE junio 2025 |
| C05 | https://digital-strategy.ec.europa.eu/en/library/recommendation-coordinated-implementation-roadmap-transition-post-quantum-cryptography | recomendación Comisión 11/04/2024 |
| C06 | https://csrc.nist.gov/pubs/fips/203/final | ML-KEM final agosto 2024 |
| C07 | https://csrc.nist.gov/pubs/fips/204/final | ML-DSA final agosto 2024 |
| C08 | https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/ | confirma FIPS205 SLH-DSA y publicación de tres estándares |
| C09 | https://datatracker.ietf.org/doc/rfc10024/ | RFC publicado, tres grupos híbridos TLS1.3, reemplaza draft-ietf-tls-ecdhe-mlkem |
| C10 | https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/ | ML-KEM puro TLS, draft-11 localizado; no afirmar RFC |
| C11 | https://www.openssl-library.org/post/2025-04-08-openssl-35-final-release/ | OpenSSL3.5 LTS, soporte ML-KEM/ML-DSA/SLH-DSA |
| C12 | https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/ | tres grupos híbridos soportados; comprobar interoperabilidad con RFC final |
| C13 | https://nodejs.org/download/release/v24.22.2/docs/api/crypto.html | Node24 API encapsulate; añadida v24.7.0, no inferir soporte Node22 |
| C14 | https://github.com/usnistgov/ACVP-Server/releases | formatos vectores y cambios; pin exacto antes de uso |
| C15 | https://github.com/usnistgov/ACVP | especificaciones ACVP; no equivalencia con certificado |
| C16 | https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ%3AL_202401183 | eIDAS modificado, dispositivos y servicios cualificados; no sustituir firma legal |
Referencias candidatas adicionales a contrastar MT10: CycloneDX CBOM https://cyclonedx.org/ ; PKCS#11 https://www.oasis-open.org/ ; CPSTIC y guías CCN específicas. No afirmar autorización por FIPS ni RFC.