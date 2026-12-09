# Hallazgos y cierre
| ID | Prioridad | Evidencia | Acción/propietario | Gate/cierre |
|---|---|---|---|---|
| H01 | Alta | C01–05 | jurídica: revisar hoja íntegra y aplicabilidad | G0/G-C1 revisión |
| H02 | Alta | C09 | arquitectura: actualizar draft a RFC10024 | G-C2 interoperabilidad |
| H03 | Crítica | C11–13 | infra: comprobar versiones y módulos reales | G-C2 BOM |
| H04 | Crítica | MT07 Q09 | seguridad/contratación: PES y autorización HSM/crypto | G-C3 aprobación |
| H05 | Crítica | B01–16 UNKNOWN | arquitectura: CBOM real por salto | G-C0 inventario |
| H06 | Alta | C16 | jurídica: preservar firma administrativa | G-C3 revisión |
| H07 | Crítica | perfil P2 BLOCKED | seguridad: prohibir downgrade | G-C2 QP09/20 |
| H08 | Alta | C14–15 | QA: pin vectores y ejecutar | G-C2 QP01–04 |
| H09 | Alta | MT05 backup | operación: probar restore y rotación | G-C5 QP16–18 |
| H10 | Alta | MT06 proveedores | privacidad: verificar cada hop remoto | G-C3 contrato |
| H11 | Alta | MT01 runtime >=22.6 | ingeniería: verificar Node/OpenSSL efectivo | G-C2 QP19 |
| H12 | Alta | inventario y export | seguridad: minimizar CBOM y evidencia | G-C0 QP22 |
G0-C investigación READY_FOR_REVIEW parcial, G-C0 a G-C6 OPEN/BLOCKED según dependencias. G1/G2/G5/G7 no superados. No código, pruebas, compras ni certificados confirmados. A09 parcialmente atendido. Próximo MT09 Pattern Factory: manifests con cryptoProfileRef, CBOM refs, pruebas y autorización; no generar criptografía propia, preservar upstream y distinguir firma legal.