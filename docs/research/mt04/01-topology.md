# Topología institucional y fronteras
## Z0 importación conectada
Estación administrada separada: adquisición de imágenes, operadores, repositorios de paquetes, pesos, tokenizers, fuentes normativas, firmas y metadatos de vulnerabilidades. No datos de producción. Transferencia aprobada mediante cuarentena y verificación independiente.
## Z1 servicios de confianza
Registro privado (Quay candidato), Git institucional, PKI, DNS/NTP interno, gestor de secretos/HSM, repositorios pnpm/Python, repositorio de modelos, catálogo normativo firmado. Alta disponibilidad y recuperación según impacto. Registro de promoción separado del registro de cuarentena.
## Z2 control de Agntia
Kernel y API; runtime/colas durables; cognición/RAG; Observer; interfaz de revisión. Separación de cuentas de servicio; ninguna credencial de producción en contexto LLM. Conservar causalidad de plan a artefacto. Adaptar contratos upstream reales en MT10.
## Z3 ejecución no confiable
Cluster build separado preferentemente; sandbox efímero por job, runtime Kata candidato donde soporte y hardware confirmados, sin host network, socket CRI, hostPath ni privilegios. Recursos y timeout, egress restringido a mirrors aprobados; no acceso a DB municipal. Resultados tratados como no confiables. Preview sintética separada. No asumir namespaces como frontera suficiente para adversarios.
## Z4 inferencia
Workers GPU dedicados, endpoints internos autenticados, pesos fijados por digest, cuotas y protección de contexto. Sin fallback externo; salida de modelo no autoridad. Operadores GPU y firmware sujetos a evaluación.
## Z5 producción
Cluster distinto del build como referencia para cargas sensibles; operador institucional aplica manifiesto promovido mediante GitOps con identidad independiente. Sin agente de coding con permisos de despliegue. Staging y producción separados; DB y claves por riesgo/tenant. Exponer sólo rutas explícitas. Integraciones administrativas reales sólo en perfil conectado autorizado.
## Z6 evidencia y recuperación
Logs minimizados, almacenamiento con controles de integridad, backups segregados, restauración probada y custodia independiente. Mantener acceso a servicios esenciales ante caída del coder.
## Perfiles
LAB sintético; GOV-CONNECTED egress autorizado; GOV-RESTRICTED mirrors internos; GOV-AIRGAP sin conexión externa de runtime. Airgap no es sinónimo de ENS ni garantía de seguridad. Flujo unidireccional lógico de promoción, no afirmar diodo físico. Flujos de red y clasificación revisados por institución.