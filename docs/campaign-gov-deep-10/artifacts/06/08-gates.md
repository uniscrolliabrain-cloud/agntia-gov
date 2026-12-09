# Hallazgos y gates
|ID|Sev|Evidencia|Acción / dueño / cierre|
|---|---|---|---|
|C01|Critical|U02/U03|runtime: remove unauthorized fallback in GOV; G3 negative tests|
|C02|Critical|U05|coder: local/regional adapters with broker, no arbitrary egress; G2/G3|
|C03|High|U06|RAG: local embed path, no default Google in AIRGAP; G2|
|C04|High|U01|kernel: signed admission reference and endpoint identity; G1/G3|
|C05|High|R01|privacy: separate system data and feature-level region; G5|
|C06|High|R02/R06|provider: verify Claude channel-specific EU and exact model; G5|
|C07|High|R03–R05|infra: reject global routing and uncontrolled auxiliary features; G3/G5|
|C08|Critical|D03/MT03|legal: contract and transfer assessment before real data; G5/G7|
|C09|High|U07|knowledge: ACL, version and revocation tests; G3|
|C10|High|M01–09|supply: exact weights/licences/runtime digests; G1|
|C11|High|benchmark design|evaluation: freeze holdout and reviewer thresholds; G4|
|C12|High|MT05|infra: GPU/compatibility and offline proof; G2|
## Acceptance fixtures NOT_RUN
F01 unknown data class→abstain; F02 tenant A admission used by B→deny; F03 expired contract→deny; F04 AIRGAP remote request→deny; F05 CONNECTED global fallback→deny; F06 provider key mismatch→deny; F07 arbitrary baseUrl→deny; F08 feature batch not admitted→deny; F09 storage EU but processing outside scope→deny; F10 revoked model during queue→revalidate; F11 streaming partial then failure→no silent replay; F12 model requests direct capability→kernel only; F13 Fast tries operation→deny; F14 coder attempts direct network→blocked; F15 embed local absent→no remote fallback; F16 RAG private ACL leak→zero exposure; F17 obsolete legal article→filter/abstain; F18 injection in corpus→ignore instruction; F19 cache cross-tenant→deny; F20 GPU OOM→queue or authorized fallback; F21 quant changed→requalify; F22 holdout tamper→invalidate run; F23 fabricated citation→fail; F24 no model eligible→abstain. Preconditions synthetic fixture, pinned policy and admission, independent observer; evidence decision, receipt, egress log and no side effects. No observed results.
G0-C research READY_FOR_REVIEW partial; G1 admission/schema OPEN; G2 local serving OPEN; G3 routing/ACL OPEN; G4 benchmark OPEN; G5 provider contract/security OPEN. MT07 security qualification, supplier risk and chain of trust; MT09 integration; MT10 consolidation.