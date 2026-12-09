# CBOM: inventario criptográfico
Schema lógico propuesto, adaptar a CycloneDX CBOM tras verificar versión y schema oficial. No afirmar conformidad con un formato externo. Campos: assetId, tenantScopeRef, systemRef, releaseDigest, endpointRef, purpose, dataClassRef, retentionRef, secrecyHorizonRef, protocolVersion, algorithmId, parameterSet, cryptoLibrary, libraryVersion, moduleDigest, keyRefOpaque, keyOrigin, custodyRef, trustAnchorRef, certRef, certExpiry, rotationPolicyRef, approvalRef, pesRef, dependencyRefs, evidenceRefs, migrationState, ownerRef, reviewStatus. Nunca private keys, tokens, contraseñas, semillas ni secretos compartidos. Export público sólo agregado y revisado; inventario operativo sensible.
| ID | Activo a inventariar | Dependencias | Estado |
|---|---|---|---|
| B01 | navegador→ingress | cliente, terminación TLS, certificados | UNKNOWN |
| B02 | ingress→API | router, service mesh | UNKNOWN |
| B03 | API→worker | identidad servicio, mTLS | UNKNOWN |
| B04 | API→DB | TLS, credenciales, CA | UNKNOWN |
| B05 | DB/PV reposo | CSI, KMS, cifrado | UNKNOWN |
| B06 | backups y export | wrapping, claves históricas | UNKNOWN |
| B07 | IdP y tokens | firma, rotación, trust anchors | UNKNOWN |
| B08 | RAG/documentos | almacenamiento y acceso | UNKNOWN |
| B09 | inferencia local | servicio, canal interno | UNKNOWN |
| B10 | inferencia remota | todos saltos y proveedor | UNKNOWN |
| B11 | mirror/registry | firmas, certificados, digest | UNKNOWN |
| B12 | CI y artefactos | signing key, verifier | UNKNOWN |
| B13 | GitOps | autorización, certificados | UNKNOWN |
| B14 | expediente técnico | integridad, timestamp, archivo | UNKNOWN |
| B15 | firma administrativa | prestador, sello, validación | UNKNOWN |
| B16 | HSM/KMS | firmware, interfaces, backup | UNKNOWN |
Discovery: escanear manifiestos, lockfiles, runtime inventory, configuración efectiva y endpoints autorizados; combinar análisis estático y observación de handshake en lab. Distinguir dependencia presente de uso activo, terminación por salto y algoritmos negociados. Revisar por release y cambio de configuración; asociar SBOM y evidence records MT07. Sin inventario real obtenido.