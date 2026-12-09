# Frontera de confianza y ADR-F2-01
Estado PROPOSED. Repo GitHub privado puede servir para desarrollo matriz, no perímetro de beta. Código protegido no se entrega a navegador no gestionado; si se entrega al cliente, no se puede garantizar que no lo guarde. Una sesión remota gestionada reduce transferencia de archivos, no impide fotografía, transcripción humana ni todos canales encubiertos. Institución debe aceptar riesgo residual y definir qué usuarios pueden ver qué información. No afirmar aislamiento absoluto.
```mermaid
flowchart LR
 X[Exterior] --> Q[Ingreso en cuarentena]
 Q --> M[Mirrors internos Z1]
 U[Endpoint gestionado] --> V[Gateway sesión institucional]
 V --> C[Control GOV Z2]
 C --> B[Build aislado Z3]
 M --> B
 C --> L[Inferencia local Z4]
 B --> A[Custodia interna]
 C --> E[Evidencia Z6]
 A --> R[Broker de liberación]
 R --> Y[Destino aprobado]
 P[Plano admin separado] --> C
```
Flechas son flujos lógicos condicionados, no conexión física ni diodo. Z5 producción de MT05 queda fuera beta. Broker de liberación inicialmente sin permisos de salida, MT03 define autorización; no ruta directa desde workloads. Ingreso de dependencias separado de egreso; medio controlado según airgap. Endpoint gestionado/VDI es candidato para datos/código protegidos; cliente recibe proyección mínima y acceso autenticado. Visualizar datos en endpoint externo ya constituye transferencia a ese endpoint; sólo vistas específicamente autorizadas, nunca secreto o archivo bruto. Separar áreas developer (fase01, código y herramientas internas, acceso limitado), test (fixtures y harness), beta (sin Git/terminal externo, proyección controlada), admin (identidad separada, no acceso universal). Cada entorno y tenant con credenciales, almacenamiento y políticas distintas. No promover por cambio de etiqueta.
## Defensa en profundidad
Perímetro físico/virtual independiente del cluster; política de red por workload; admission sin hostNetwork, privilegios, host mounts o credenciales innecesarias; identidad institucional y PDP; broker de efectos; control de contenido y proyección; endpoint y custodia. S01/S02 demuestran por qué no basta NetworkPolicy. S05/S06 justifican verificar identidad aun dentro red. Si plano de red, identidad o policy no saludables, bloquear nuevas operaciones y aislar trabajos afectados. No apagar servicios críticos sin plan institucional de continuidad.