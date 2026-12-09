# Matriz técnica y autorización
| ID | Función | Estándar / candidato | Implementación | Estado |
|---|---|---|---|---|
| M01 | KEM | FIPS203 ML-KEM-512/768/1024 | OpenSSL3.5 serie LTS | LAB candidato |
| M02 | firma | FIPS204 ML-DSA | OpenSSL3.5 | LAB candidato |
| M03 | firma hash | FIPS205 SLH-DSA | OpenSSL3.5 | LAB candidato |
| M04 | TLS híbrido | RFC10024 X25519MLKEM768 | OpenSSL3.5, patch/digest pendiente | LAB, interoperabilidad pendiente |
| M05 | TLS híbrido | RFC10024 SecP256r1MLKEM768 | OpenSSL3.5 | LAB |
| M06 | TLS híbrido | RFC10024 SecP384r1MLKEM1024 | OpenSSL3.5 | LAB |
| M07 | TLS ML-KEM puro | draft-ietf-tls-mlkem-11 | implementación no evaluada | DEFER |
| M08 | cifrado datos | AEAD AES-256-GCM candidato | módulo aprobado pendiente | DEFER |
| M09 | claves | KMS/HSM institucional | proveedor, firmware, interfaces y PES UNKNOWN | BLOCKED |
| M10 | API runtime | Node24.22.2 docs, encapsulate desde24.7 | runtime actual upstream >=22.6; verificar build efectivo | ADAPT/LAB |
| M11 | firma legal | eIDAS/formatos institucionales | @firma y prestador autorizado | DEFER |
| M12 | firma supply chain | Tekton Chains/GitOps, algoritmos admitidos por verificador | versiones MT05, compatibilidad PQ UNKNOWN | DEFER |
| M13 | backup | cifrado y envoltura autorizados | DB/CSI/KMS exactos UNKNOWN | DEFER |
| M14 | ingress/mesh | TLS y terminación por hop | OCP4.20 candidato; backend crypto efectivo UNKNOWN | BLOCKED |
RFC10024 reemplaza la referencia a draft de foundation/05; no equiparar soporte pre-RFC con interoperabilidad final. OpenSSL3.5 LTS no implica módulo FIPS validado ni autorización CCN; consultar patch, configuración, provider, certificado, alcance, soporte y vulnerabilidades. No asumir Node22 carece de todo soporte PQ; medir runtime y biblioteca realmente enlazada. No imponer actualización mayor sin regresión. HSM: comprobar generación, custodia, mecanismos, no exportabilidad, HA, backup, recuperación, rotación, auditoría y condiciones de empleo; no elegir producto sin ficha y certificado. No hay certificado/PES PQ específico confirmado.