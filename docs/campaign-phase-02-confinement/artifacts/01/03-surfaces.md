# Inventario conceptual de superficies
32 familias candidatas, no inventario exhaustivo de rutas reales. Todas UNKNOWN en clon futuro. Clasificar salida externa, flujo interno, ingreso y administración; toda ruta no inventariada DENY. Cada ID enlaza prueba equivalente Nxx; responsable propuesto.
| ID | Superficie | Control | Dueño | Prueba |
|---|---|---|---|---|
| SFC01 | HTTP API y endpoints export | API/PDP, respuesta mínima, sin bytes de artefacto externo | runtime | N01 |
| SFC02 | SSE/WebSocket | scope sesión y filtro de eventos, revocación en stream | runtime | N02 |
| SFC03 | chat y markdown | proyección autorizada, sin enlaces de descarga ni secretos | UX/runtime | N03 |
| SFC04 | clipboard | sesión remota gestionada, deshabilitar canal clipboard externo | endpoint | N04 |
| SFC05 | impresión/PDF | sin redirección impresora ni export local, broker autorizado | endpoint | N05 |
| SFC06 | descarga/blob/object URL | no entregar objeto bruto a cliente externo | runtime | N06 |
| SFC07 | export CSV/JSON/ZIP | custodia interna y release gate | custodia | N07 |
| SFC08 | terminal y shell | ejecución remota aislada, salida proyectada | sandbox | N08 |
| SFC09 | Git clone/fetch | Git interno; acceso sólo dentro entorno gestionado | infra | N09 |
| SFC10 | Git push/remotes | sin credenciales remotas ni destino externo | infra | N10 |
| SFC11 | navegador/Computer | perfil gestionado, sin salida web externa ni extensiones no aprobadas | sandbox | N11 |
| SFC12 | worker/colas | identidad específica, revalidación antes de ejecución | runtime | N12 |
| SFC13 | MCP/SDK | allowlist de herramientas y broker de efectos | runtime | N13 |
| SFC14 | RAG/indexación | ACL antes recuperación, embeddings locales | cognición | N14 |
| SFC15 | LLM remoto | denegado beta por defecto; autorización específica por finalidad y payload | cognición | N15 |
| SFC16 | logs/traces/crash reports | almacén interno, redacción y no telemetría externa | SOC | N16 |
| SFC17 | backups/restore | custodia independiente interna y export autorizada | custodia | N17 |
| SFC18 | DNS/NTP | resolución y reloj institucionales, sin salida directa | infra | N18 |
| SFC19 | registro imágenes/paquetes | mirror interno, sólo digest revisado | infra | N19 |
| SFC20 | CI y GitOps | runner interno, destino sandbox; producción bloqueada | release | N20 |
| SFC21 | USB/almacenamiento externo | endpoint gestionado y política institucional | endpoint | N21 |
| SFC22 | admin/cluster API | plano separado, MFA, privilegios temporales y auditoría | infra | N22 |
| SFC23 | correo/notificaciones/webhooks | mock local; envío real sólo autorización | runtime | N23 |
| SFC24 | URLs presignadas/CDN/cache | sin URL externa ni caché persistente de artefactos protegidos | runtime | N24 |
| SFC25 | port forwarding/túneles | prohibir sesiones y forwarding no autorizados | infra | N25 |
| SFC26 | apps generadas/preview | misma frontera, sin publicación directa ni recursos externos | factory | N26 |
| SFC27 | importación de dependencias | cuarentena, digest, licencias y revisión | custodia | N27 |
| SFC28 | actualizaciones/soporte remoto | import controlado; acceso temporal aprobado | operación | N28 |
| SFC29 | pantalla y captura visual | sesión gestionada, minimizar vista; riesgo humano residual explícito | endpoint | N29 |
| SFC30 | observabilidad del fundador | agregados internos revisados, sin salida por defecto | Observer | N30 |
| SFC31 | host networking y dispositivos | admission y firewall externo al cluster, sin privilegios | infra | N31 |
| SFC32 | almacenamiento DB/PV/snapshots | identidad scoped, cifrado aprobado y sin acceso directo beta | custodia | N32 |
Para cerrar: localizar ruta/import/config/identidad y destino efectivo por SHA, registrar dependencias y controles, probar permitido y denegado. No exponer topología real ni inventario sensible en repo público. No confiar en controles de UI; bloquear en servidor e infraestructura.