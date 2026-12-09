# ADR-08 — Confianza y adaptadores
Estado PROPOSED. Decisión: capa crypto-agile sobre servicios de plataforma y proveedores autorizados, no librería de primitivas nueva, ni lógica criptográfica generada por coder. Reutilizar kernel/PDP y CapabilityRunner para operaciones de claves y aprobación; TLS se configura en infraestructura y no se negocia por LLM. Cada app hereda configuración probada por perfil, no una etiqueta PQ.
```ts
type KeyRef = {id:string; custodyRef:string; version:string};
type CryptoPurpose = 'TRANSPORT'|'DATA_AT_REST'|'BACKUP'|'ARTIFACT_SIGN'|'LEGAL_SIGN'|'IDENTITY';
type CryptoRequest = {tenantRef:string; actorRef:string; purpose:CryptoPurpose; objectRef:string; policyDigest:string; dataClassRef:string; correlationId:string};
type CryptoProfileRef = {id:string; revision:string; approvalRef:string; providerDigest:string};
type CryptoReceipt = {correlationId:string; profile:CryptoProfileRef; operation:string; keyRef?:KeyRef; result:'OK'|'DENY'|'FAILED'; evidenceRef:string};
interface CryptoPort {
  seal(req:CryptoRequest, inputRef:string):Promise<CryptoReceipt>;
  open(req:CryptoRequest, envelopeRef:string):Promise<CryptoReceipt>;
  signArtifact(req:CryptoRequest, artifactRef:string):Promise<CryptoReceipt>;
  verifyArtifact(req:CryptoRequest, artifactRef:string, signatureRef:string):Promise<CryptoReceipt>;
}
```
Ilustrativo: no import compilado. seal/open son operaciones de envelope con formato estándar aprobado, no implementar construcción ad hoc. No exponer claves brutas ni KEM shared secrets a agentes. Firma legal mediante puerto separado y autoridad humana. Resolver finalidad, tenant, perfil, algoritmo, proveedor, vigencia y keyRef antes de operación; validar binding a objeto y aprobación, outputs por referencia. TLS admission configura grupos permitidos; observar negociación efectiva por salto. AEAD exige nonce único por clave y contexto autenticado según formato estándar; errores indistinguibles hacia cliente. Keys lifecycle: generación en custodia autorizada→activo→rotación→retirado para cifrar→descifrado histórico controlado→destrucción autorizada según conservación. Revocación invalida operaciones nuevas; preservar evidencia y acceso histórico autorizado. Rollback no puede reintroducir perfil prohibido.
Alternativas descartadas: combinar KEM casero, cifrar archivos directamente con ML-KEM, inyectar SDK PQ en cada app, imponer firma PQ a expedientes legales, migrar sólo ingress ignorando saltos internos. Consecuencia: dependencia de cualificación y interoperabilidad real, necesidad de pruebas por entorno.