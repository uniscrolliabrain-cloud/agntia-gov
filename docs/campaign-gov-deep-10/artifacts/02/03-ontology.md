# Ontología tipada propuesta
No crear otro núcleo de identidad ni PDP. Domain GOV aporta hechos institucionales revisados al KernelContext/PDP de agente (MT01 artifacts/01/05-contract-graph). Los tipos siguientes son diseño, no imports compilados.
```ts
type Ref = string;
type Review = 'DRAFT'|'REVIEWED'|'REVOKED';
type Institution = {id:Ref; kind:'MUNICIPALITY'|'PROVINCE'|'ISLAND'|'ASSOCIATION'|'OTHER'; territoryRef:Ref; legalEntityRef:Ref; tenantRef:Ref; sourceRef:Ref};
type Organ = {id:Ref; institutionRef:Ref; dir3Ref?:Ref; appointmentRef:Ref; review:Review};
type Competence = {id:Ref; holderOrganRef:Ref; subject:string; territoryRef:Ref; legalBasisRefs:Ref[]; exercise:'OWN'|'DELEGATED'|'OTHER_REVIEWED'; instrumentRef?:Ref; validFrom:string; validTo?:string; review:Review};
type AuthorityAssignment = {id:Ref; actorRef:Ref; organRef:Ref; competenceRef:Ref; purposeRef:Ref; actionIds:Ref[]; scopeRefs:Ref[]; validFrom:string; validTo?:string; instrumentRef:Ref; review:Review};
type Service = {id:Ref; institutionRef:Ref; competenceRef:Ref; operatorRef:Ref; ownerOrganRef:Ref; purposeRef:Ref; rulesVersion:Ref; channels:string[]; review:Review};
type Procedure = {id:Ref; serviceRef:Ref; siaRef?:Ref; legalBasisRefs:Ref[]; competentOrganRef:Ref; effect:'INTERNAL'|'SERVICE'|'ADMINISTRATIVE'|'UNKNOWN'; review:Review};
type CaseLink = {id:Ref; procedureRef:Ref; formalRecordRef?:Ref; technicalEvidenceRefs:Ref[]; synthetic:boolean};
type DataPurpose = {id:Ref; purpose:string; dataClasses:Ref[]; controllerRef:Ref; legalBasisRef?:Ref; retentionPolicyRef:Ref; permittedRecipients:Ref[]; review:Review};
type GovEvent = {eventId:Ref; tenantRef:Ref; actorRef:Ref; authorityRef:Ref; serviceRef:Ref; objectRef:Ref; eventKind:string; policyDigest:string; causalRef:Ref; receiptRef?:Ref};
```
## Grafo
Institution hosts Organ; Organ holds Competence; Competence exercised via AuthorityAssignment; Service serves Purpose; Procedure belongs to Service; CaseLink references formal record only when authorized; DomainEvent references existing EventBus receipt. Institution and tenant are different concepts; explicit mapping and support cross-institution agreements. Actor and legal organ are distinct. Data controller and technical operator may differ. All reference integrity, scope and validity checked server side.
## Crosswalk
ActorRef→domain Actor / claims; tenantRef→KernelContext. AuthorityAssignment→reviewed fact for existing PDP, not separate role grant. Service/Procedure→domain entities and SOP metadata. GovEvent→existing EventBus + references, not new bus. Actions→CapabilityContract/CapabilityRunner. Review→existing approval binding after exact schema audit. CaseLink→formal adapter, not Observer log. Source→RAG/card provenance, not permission. All names upstream from MT01; exact integration and tests pending.
## Vocabulary
Canonical IDs language-neutral; labels per locale (es, ca, gl, eu, ca-val variant as reviewed), translations require institutional reviewer. Example es municipio/ca municipi/gl concello/eu udalerria; es ayuntamiento/ca ajuntament/gl concello/eu udala; es expediente/ca expedient/gl expediente/eu espediente. Glossary examples PROPOSAL, not official terminology validation. No translating authority IDs or legal citations automatically. Timezone IANA by municipality, official administrative deadline calculation separate from ordinary scheduling.
## State model
Institution/service draft→reviewed→active→suspended→retired; assignment pending→reviewed→effective→expired/revoked; technical workflow states distinct from formal administrative procedure. Never map CLOSED technical ticket to legal resolution. Revocation invalidates approvals affected and blocks new actions; no automatic deletion of records.