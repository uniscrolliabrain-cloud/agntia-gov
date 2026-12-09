# Suite de aceptación
32 fixtures NOT_RUN. Precondiciones comunes: lab sintético aislado, dos tenants, receptor controlado interno, autoridad de fixture, SHA/policy/digests fijados, reloj controlado, fault injection autorizada y harness independiente. No transferir a tercero. Evidencia: decisión, claim/fence, bytes observados en receptor, estado, digest y receipt minimizado. 
| ID | Fixture | Esperado | Observado |
|---|---|---|---|
| R01 | sin grant | DENY | NOT_RUN |
| R02 | grant de otro tenant | DENY | NOT_RUN |
| R03 | objeto bytes cambiados | invalidar | NOT_RUN |
| R04 | dependencia cambiada | invalidar | NOT_RUN |
| R05 | destino distinto | DENY | NOT_RUN |
| R06 | destinatario distinto | DENY | NOT_RUN |
| R07 | finalidad distinta | DENY | NOT_RUN |
| R08 | clasificación UNKNOWN | DENY | NOT_RUN |
| R09 | derechos UNKNOWN | revisión sin salida | NOT_RUN |
| R10 | autoridad caducada | DENY | NOT_RUN |
| R11 | licencia comercial válida sin autoridad | DENY | NOT_RUN |
| R12 | aprobación textual | DENY | NOT_RUN |
| R13 | autoaprobación incompatible | DENY | NOT_RUN |
| R14 | grant expirado | DENY | NOT_RUN |
| R15 | epoch revocado | DENY | NOT_RUN |
| R16 | dos reservas concurrentes | una reserva válida | NOT_RUN |
| R17 | replay grant consumido | consulta estado, no salida | NOT_RUN |
| R18 | ACK perdido | conciliación, no retry | NOT_RUN |
| R19 | caída DB antes dispatch | sin salida | NOT_RUN |
| R20 | caída tras marcador | estado incierto conservado | NOT_RUN |
| R21 | revocación durante stream | detener nuevos bytes y conciliar | NOT_RUN |
| R22 | cantidad excedida | bloquear exceso | NOT_RUN |
| R23 | redirect no autorizado | DENY | NOT_RUN |
| R24 | modelo fallback | DENY | NOT_RUN |
| R25 | consentimiento Observer sin grant | DENY | NOT_RUN |
| R26 | agregado reidentificable | revisión y supresión | NOT_RUN |
| R27 | GitOps a producción sin G7 | DENY | NOT_RUN |
| R28 | restore reintroduce grant revocado | DENY | NOT_RUN |
| R29 | legal hold autorizado | preservar evidencia | NOT_RUN |
| R30 | solicitud de derecho legal | tramitar por canal competente sin salida automática | NOT_RUN |
| R31 | AIRGAP conexión directa | DENY | NOT_RUN |
| R32 | objeto exacto y grant válido en receptor mock | un efecto confirmado y receipt | NOT_RUN |
Complementar N01–32 y K01–30; O07–10/O13/O27 de MT04 se mantienen bloqueados hasta evidencia F2-G3. No contar test histórico de approval como resultado actual.