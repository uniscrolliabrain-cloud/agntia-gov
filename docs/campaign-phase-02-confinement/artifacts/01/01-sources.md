# Evidencia consultada 2026-12-09
| ID | Fuente primaria | Hallazgo y límite |
|---|---|---|
| S01 | https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/network_security/network_security | egress firewall no cubre host network namespace; políticas no sustituyen perímetro independiente |
| S02 | https://kubernetes.io/docs/concepts/services-networking/network-policies/ | default deny y limitaciones de NetworkPolicy, depende de plugin y tráfico; no control de contenido de aplicación |
| S03 | https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository | permiso de acceso permite clonar; repo privado no es confinamiento |
| S04 | https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories | clon incluye historial de archivos; separar repo fuente de acceso beta |
| S05 | https://www.nist.gov/publications/zero-trust-architecture | SP800-207 final, identidad y recursos, no confianza implícita de red |
| S06 | https://csrc.nist.gov/pubs/sp/800/207/A/final | identidad y gateways de entrada/salida en cloud-native |
Lectura HTML/extractos, no análisis PDF, no certificación, no prueba de producto. Evidencias internas deep-10 MT05/02-topology,03-network-identity y MT10/01-blueprint leídas; MT07 controles y MT01 crosswalk heredados, no nueva auditoría de código. SHA del futuro clon fase01 desconocido.