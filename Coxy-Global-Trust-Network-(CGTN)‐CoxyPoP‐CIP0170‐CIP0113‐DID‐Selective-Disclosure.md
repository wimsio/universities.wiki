<img  alt="image" src="https://github.com/user-attachments/assets/85f3ac7b-1623-4459-90f7-9fa36395f403" />

## Plug-and-play decentralized proof of personhood, cybersecurity, Midnight privacy and Cardano programmable asset controls

**Architecture proposal:** v1.3.0 | **Date:** 2026-10-12 | **Status:** Design specification, not a deployed or audited implementation.

## Executive summary

Coxy Global Trust Network (CGTN) expands CoxyPoP from a voting identity mechanism into a portable, multi-tenant service for Coxygen and independent organizations. It offers reusable personhood attestation, credential issuance and verification, scope-bound zero-knowledge eligibility proofs, user-facing cybersecurity controls, wallet risk checks, staked attestor governance and carefully governed Cardano programmable-token compliance operations.

CGTN does **not** mandate a commercial KYC service for contest voting. It is a *proof-of-personhood* framework, distinct from legal-identity verification that a regulated financial service may be obliged to perform. Its core commitments are (1) protect legitimate people from repeat-verification friction, (2) reduce duplicate human registration, (3) avoid collecting or revealing unnecessary personal data, (4) avoid irrevocable penalties for unproven allegations and (5) integrate without breaking Coxy Wallet or the 11 existing projects.

This proposal is explicitly *not* a claim that a unique biometric hash can be computed from a face or palm. Ordinary hashes change between captures. Automatic duplicate detection requires protected biometric representations and/or independent human and cryptographic evidence, with measurable false-match rates. The no-biometric-retention mode must accept lower automated deduplication assurance.

## 1. Standards and responsibilities

| Component | Standard / implementation | Responsibility | Important limitation |
|---|---|---|---|
| Accountable organizations and attestors | **CIP-0170**, KERI AIDs, ACDC credentials | Bind signer authority and credential chains to Cardano metadata and verify issuer governance | Not a programmable token or privacy standard. Do not publish citizens' identity in transaction metadata. CIP-0170 remains Proposed (2026-10-12). |
| Transfer-controlled Cardano assets | **CIP-0113**, programmable token framework with a validated freeze-and-seize substandard | Restrict transfers and enable issuer-authorized freeze/unfreeze/seize on *participating assets* | Does not provide control over ordinary ADA, BTC, existing unrestricted tokens or assets issued by others. CIP-0113 specification is Proposed; reference framework launched on mainnet in October 2026. |
| Confidential verification | **Midnight Compact**, proof verification, public commitments and local private witnesses | Enforce anonymous group membership and one-vote-per-human nullifiers; reveal only required predicates | Proof server can see witness data; keep it local/user-controlled or in an explicitly trusted private environment. Public Midnight ledger fields remain visible. |
| Portable identities | **W3C DID Core**, **VC Data Model 2.0**, Bitstring Status List 1.0 | Credential issuance, delegated authority, suspension and revocation | A DID is not uniqueness proof. A publicly reused DID can correlate a person's activities. |
| Cross-chain security | Verified Cardano and Midnight chain-state adapters, narrow attestation gateway | Carry validated eligibility decisions between chains | This is a bridge/trust-assumption problem; do not assume a Midnight proof is natively executable or verifiable in arbitrary Cardano scripts. |

Sources: https://cips.cardano.org/cip/CIP-0170 ; https://cips.cardano.org/cip/CIP-0113 ; https://docs.midnight.network/guides/build-a-private-smart-contract ; https://www.w3.org/TR/vc-data-model-2.0/ ; https://www.w3.org/TR/vc-bitstring-status-list/ ; https://cardano.org/news/2026-10-07-programmable-tokens-cardano-mainnet/ .

## 2. Architectural goals and explicit non-goals

**Goals.** A person enrolls once into an underlying trust record, controls their own credential, independently proves wallet ownership and reuses personhood eligibility in multiple consenting organizations. One person can have multiple linked addresses on Cardano, EVM, Solana and other supported chains. Each organization requests only one-purpose evidence, ideally an unlinkable proof. At least two genuinely independent attestors reach quorum before an elevated-assurance identity is issued. The service provides public issuer verification while keeping personal data private.

**Non-goals.** CGTN cannot guarantee that an identity farm never passes enrollment; cannot authenticate real-world age or legal name solely from facial movements; cannot stop all AI-generated media with a browser camera; cannot freeze assets outside an opted-in programmable-token policy; cannot infer that a person is a criminal from a risk score; and cannot prove third-party financial compliance without jurisdiction-appropriate evidence.

## 3. Services and trust boundaries

```mermaid
flowchart TB
  U[People: phone browser / Coxy Wallet PWA] --> H[Hosted consent and enrollment UI]
  O[External organizations: SDK / OAuth / REST] --> G[Gateway: tenants, domains, OAuth, mTLS, quotas]
  H --> G
  G --> P[Policy and personhood orchestration]
  P --> B[Ephemeral biometric challenge and protected dedup]
  P --> A[Independent attestor assignment and quorum]
  P --> I[Identity / VC issuer and credential status]
  A --> E[Cardano Preprod attestor escrow and dispute process]
  I --> M[Midnight Compact: eligibility roots / ZK / nullifiers]
  P --> C[Cybersecurity risk engine and case management]
  C --> T[User self-service security center]
  G --> V[Proof verifier and signed webhooks]
  V --> O
  C --> D[Scoped CIP-0113 asset-policy adapter]
  I --> K[KERI / CIP-0170 institutional accountability]
  D --> L[Cardano programmable-token policies]
```

**Trust boundaries:**

1. A browser, iframe, client JavaScript, `localStorage`, device identifier or user-entered wallet address is not intrinsically trusted.
2. A Coxy app receives a scoped eligibility result and no vault secrets or raw biometrics. Private wallet signing never occurs on an app's instruction without transaction-specific user consent.
3. Identity matching, individual attestors, credential issuance, finance policy enforcement and audit/appeals have separate permissions and keys.
4. Cross-chain eligibility remains an explicit bridge-oracle assumption until an audited end-to-end state proof can be verified on each settlement chain.
5. Biometric review and credential validity are separate: passing a camera challenge does not confer unilateral global identity issuance.

## 4. Mobile-first enrollment and duplicate-human protection

1. **Consent and risk notice:** user selects use case, sees data use, retention and contest eligibility terms; accessibility and non-biometric paths are provided. Never force legal name disclosure for basic contest eligibility.
2. **Fresh challenge:** signed server nonce, allowed origin, purpose, TTL and randomly selected face movements (blink, smile, look left/right/up/down). Video/audio is transient, not saved.
3. **Random phrase:** user reads a fresh phrase; check recognized content and synchronized lip movement. A recorded audio hash alone proves neither speaker identity nor liveness.
4. **Optional left/right palms:** use texture and shape only as supplemental evidence. Commodity phone cameras cannot provide certified fingerprint identification of the hands.
5. **Protected duplicate check:** compare protected, encrypted/renewable references in an isolated matching service with explicit access controls. If policy prohibits all retained biometric data, rely on attestor checks and accept lower automatic accuracy. Never expose embeddings/templates, raw images or deterministic biometric hashes to organizations.
6. **Account and wallet control:** verify email/phone where useful, device possession as a risk signal, and a fresh chain-specific signature by each linked wallet. A wallet link also requires authorization from the existing identity controller; never permit a new wallet signature alone to take over a DID.
7. **Independent attestation:** authorized organizer certifies membership, and an independent sampled set of staked attestors certifies the personhood process. Organizer approval alone is not enough for a contest in which that organizer benefits from participation.
8. **Issue holder credential:** bind a stable, nonpublic root identity commitment to the credential; return only a privacy-preserving presentation to tenants. No public blockchain entry contains name, email, phone, facial representation, voice or fingerprints.
9. **Revocation and appeal:** separate states for valid, temporarily suspended, under appeal, permanently revoked credential and reinstated-by-new-credential. Preserve the subject's identity continuity and existing property rights.

A cryptographic commitment provides integrity, not semantic uniqueness. Defeating duplicate human enrollment requires credible upstream matching/attestation. Never advertise 'perfect unique humans.'

## 5. Staked attestor network

- **Founding membership:** Super Admin approves the first organizer and attestor cohort. Use cryptographically verifiable institutional authority, then migrate privileges to a multisignature/elected federation as membership broadens.
- **Bond:** attestors lock real-value ADA or an approved liquid asset into a purpose-built Cardano escrow contract. Bond transaction must be independently verified on-chain; never trust a user-supplied tx hash or status flag.
- **Selection:** randomized by workload, with conflict exclusions, anti-concentration caps, geographic/community diversity where practical and no self-attestation. Disqualify individuals with a stake in the particular contest outcome.
- **Quorum:** a sample rule is two of three independent attestors, plus independent organizer-membership confirmation where needed. Increase quorum for higher-risk withdrawals or disputed biometric matches.
- **Economics:** attestors earn from published tenant verification fees, not unlimited speculative rewards. Delay a fraction of payment through a challenge period; maintain a dispute reserve.
- **Disputes:** distinguish negligent mistakes, unsupported suspicion, deliberate fraud, collusion and forged cryptographic evidence. Automatically slash only objectively defined, provable protocol breaches; contested facts require independent evidence review and appeal.
- **Slashing:** direct losses only against the attestor's *specifically bonded escrow* under predefined policy. Never slash an unrelated user's ADA, Coxy Wallet holdings or ordinary assets.
- **Quality:** adversarial rechecks, sampling, rotating attestor panels and documented sanctions counteract collusion and fake-account farming.

Regular Cardano delegation to an SPO does **not** itself expose delegators to slashing. A separate escrow script must implement enforceable bonds and dispute settlement.

## 6. Credential and identity model

- One internal `person_root_id` / cryptographic commitment per accepted underlying participant, controlled by a renewable holder secret. It is never published as a universal tracking identifier.
- `did:web` or another supported W3C DID can identify the issuer and holder relationship. Use pairwise holder identifiers so organizations cannot collude by comparing a global DID.
- KERI AIDs identify authorized credential issuers, organizations, governance entities and staked attestor operators. Support key rotation and verify KERI event logs and ACDC authorization chains.
- Credential types: `CoxyPersonhoodCredential`, `CoxyOrganizerCredential`, `CoxyAttestorCredential`, `CoxyWalletControlCredential`, `CoxyEligibleVoterCredential`, `CoxyRestrictedPaymentEligibilityCredential` and `CoxyCaseDecisionCredential`.
- Credentials carry issuer signature, validity, assurance level, root commitment, policy version and privacy-respecting status metadata; no facial template or contact details are placed on chain.
- Support reversible temporary **suspension** and permanent **revocation** in line with the W3C Bitstring Status List. Reinstatement after final revocation issues a new credential linked privately to the same underlying identity.
- Never publish human-level KERI IDs or a universal DID alongside every financial transaction: on-chain permanent linkage defeats the privacy goal.

## 7. Real Midnight selective disclosure

**Execution boundary:** implement a Compact smart contract and test on a local devnet and Midnight Preprod, not a `dev_hash_verifier`. Compile with the current toolchain to obtain real ZK circuits, proving/verifying keys and bindings. User private witnesses remain local where possible. Running a remote proof server with witness input should be treated as data disclosure to that server.

**Public contract state (non-personal):** authorized issuer/root commitments, approved personhood accumulator or Merkle roots, revoked-credential/status root, policy version, credential expiry validation parameters and spent nullifier registry keyed to a single organization's single event/action.

**Private witnesses (never published):** holder secret, private credential material, relevant membership path, issuer-authorized witness and optional attribute proof. Do not feed raw biometric reference or identity document into on-chain circuits when the claim can be attested instead.

**Public result:** `eligible: true` or a minimal proof outcome, time bound and audience bound, plus a **scope-specific nullifier** such as:

`nullifier = PRF(holder_personhood_secret, "coxy/pop/v1", tenant_id, event_id, action_type)`

The PRF and its security/circuit compatibility must be selected and audited; the above is a conceptual formula, not runnable Compact code. The credential/uniqueness protocol must enforce one canonical secret per person for nullifier uniqueness to be meaningful.

**Candidate Compact interfaces (architectural IDL, not compile-ready syntax):**

- `registerIssuerRoot(issuerId, newRoot, governanceApproval)`
- `publishEligibilityRoot(epoch, root, authorizedIssuerApproval)`
- `publishRevocationRoot(epoch, root, authorizedIssuerApproval)`
- `proveAndConsumeVote(eventScope, commitment, membershipWitness, nonRevocationWitness, holderSecret)`
- `proveMinimumEligibility(conditionId, credentialWitness, holderSecret)`
- `verifyCredentialAndRevealOnlyApprovedAttributes(requestedClaims, holderConsent)`

**Checks enforced by the ZK circuit/contract:** valid issuer-approved root, valid member credential, not revoked, not expired, proof audience and scope, latest acceptable status epoch, nullifier unused, and the selected disclosed statement true. **Other requirements** such as excluding organizer votes and voting on one's own entry require a link between *the issuer's canonical personhood commitment* and the privately checked organizer/entry identity; do not rely solely on wallet addresses or separate unhashed flags.

**Selective disclosure examples:** `isHuman`, `personhoodAssurance >= threshold`, `hasNotVotedInContest`, `participantWasPresentAtEvent`, `eligibleToReceiveReward`, `isOverLegalAge` (only where independently attested), `hasApprovedIssuer` and `credentialNotSuspended`. Avoid revealing full legal identity, wallet collection or demographic information.

**Important:** Midnight's `disclose()` keyword marks a privacy-boundary crossing; it is not a universal encryption switch or an automatic human-consent mechanism. Ledger fields remain public. A well-designed Compact circuit returns a narrow public fact or commitment while secrets remain private.

## 8. CIP-0170: institutional accountability without exposing individuals

CIP-0170 publishes KERI-backed attestations in Cardano transaction metadata under label `170`. Use it only when public accountability is appropriate:

- Register that an organizational governance authority was authorized to configure attestor policies.
- Anchor a credential issuer's authority, attestor bond policy or a governance decision digest.
- Attest to an approved token-policy upgrade decision and incident-response governance procedure.
- Verify the full KERI Key Event Log, ACDC credential chain and the exact transaction metadata bytes from transaction CBOR; do not verify against normalised JSON.

Publish **institutional AIDs and evidence hashes** rather than user identity, biometrics, email, phone, personal case details or a reusable unique person ID. A transaction hash is not itself evidence of compliance; the signed authority chain must be checked.

## 9. CIP-0113 programmable tokens and exceptional controls

**Supported:** assets issued under the Coxy programmable-token policy and adopting an audited freeze-and-seize module. **Not supported:** arbitrary ADA, BTC, ETH, private non-programmable holdings or native tokens minted by independent issuers without this policy.

Three independent state machines must not be conflated:

1. **Identity eligibility**: valid/suspended/revoked personhood credential, controlling whether a service allows a new protected action.
2. **Attestor collateral**: bonded/unbonding/under-dispute/slashed collateral, controlled by the attestor escrow terms.
3. **Programmable asset state**: transferable/frozen/unfrozen/seized assets, enforced only by that issuer's CIP-0113 scripts and an expressly authorized policy.

Recommended token-control policy:

- Every token advertises whether freeze/seize exists, who can exercise it, policy version and governing terms before acquisition.
- New transfer checks confirm allowed token type, issuer registry proof, wallet authorization and required compliance conditions.
- **Freeze:** temporary, scope-specific and reason-coded with an expiry/review deadline. A high-confidence security emergency may justify a narrow time-limited precautionary hold where contract terms authorize it; identity suspicion alone does not justify indefinite freezes.
- **Seize:** available only for contractually or legally authorized reasons, backed by a final determination and a separately authorized execution quorum. Require distinct investigation and approval roles, threshold multisignature authorization, evidence commitment, notice when legally permissible, formal appeal and immutable audit of disposition.
- Recovery from a false positive unfreezes promptly and provides a dispute trail. A mistaken suspension never burns identity or transfers user assets.
- Script upgrades use timelocks, public notice where possible and audited migration procedures. Emergency pause must be narrow, time-limited and externally reviewable.
- For personal disputes and sanctions, seek jurisdiction-specific legal advice before production activation.

Reference: https://cips.cardano.org/cip/CIP-0113 and https://github.com/cardano-foundation/cip113-programmable-tokens .

## 10. Across-chain proof decisions and wallet security

For Midnight-only applications the Compact verifier can enforce proofs directly. For Cardano assets and contest smart contracts, create an explicit **Eligibility Attestation Gateway**:

1. Midnight-side proof verifier validates a finalized decision.
2. Gateway binds outcome to `tenant`, `subject-purpose`, `action`, `network`, `token policy`, `destination`, expiry and nonce.
3. Independent gateway signers approve only a cryptographically authenticated outcome, producing a short-lived, threshold-signed eligibility attestation.
4. Cardano contract validates trusted signer quorum and strict transaction-bound fields or consumes an audited bridge/light-client proof if such a path exists and is approved.
5. Every verification and use is replay-protected. Revocation freshness must be bounded; when status cannot be checked, high-value actions fail closed with a clear retry/review path.

This gateway is not described as trustless unless its chain-state verification is independently audited and contains no privileged shortcut. Support multiple relayers, chain finality, reorg handling, outages and key rotation.

Coxy Wallet remains mobile-browser-first. Preserve PIN convenience but never let a PIN alone protect a recoverable seed in a server-accessible vault. Use device-bound key protection or secure key wrapping, passkeys where supported, transaction-specific approval, phishing-resistant origin binding and safer recovery. Apps cannot silently request `signData` or `signTx`; spending permission must be a separate human-approved action with decoded recipient, assets, network, fees and change.

## 11. Cybersecurity foundation and user-facing security center

**Security operations for platform and customers:**

| Threat | Control |
|---|---|
| Compromised or malicious organization | Verified domains, OAuth 2.1 style authorization with PKCE, tenant-scoped roles, per-action permissions, signed response and webhook, separate environment keys |
| IDOR / tenant leakage | Enforce object-level authorization at every API and SQL query, explicit tenant_id, separate encryption domains, automated abuse tests |
| Deepfake / camera injection | Fresh challenge, server-side evidence integrity checks, optional independent live attestation, red-team presentation-attack testing and accessibility alternatives |
| Synthetic accounts | Progressive assurance, cross-tenant private duplicate screening under consent and lawful policy, independent attestors, nullifier enforcement |
| Replay / fake ZK proof | Real cryptographic verifier, circuit-version allowlist, nonce, audience, chain/network, expiry, revocation freshness, per-action nullifier uniqueness |
| Attestor collusion | Stake bond escrow, randomized quorum, related-party exclusions, challenge window, independent auditors, slashing governed by due process |
| Wallet phishing / bad signing | Domain display, transaction simulation and decoded outputs, high-risk warnings, per-app grant review, spender exposure detection |
| Compromised device / SIM swap | Device approval, revoke all sessions, recovery delay, separate out-of-band reauthorization for sensitive changes; phone number not sole auth |
| Key leakage / insider abuse | Key isolation/KMS/HSM where appropriate, strong audit, least privilege, 2-person approvals for governance and financial controls |
| DoS / bot floods | WAF, ingress quotas, per-tenant budgets, queues, challenge abuse limits and safeguards against blocking ordinary participants |
| SQL injection / XSS / CSRF | Parameterized statements, rigorous CSP, output encoding, CSRF protection, origin checking, strict session cookies, dependency scanning |
| Supply chain risk | Signed CI releases, SBOM, dependency pinning, SAST/DAST, container scans, contract audits and patch lifecycle |
| Privacy breach | Ephemeral media, encryption, segregated protected references, per-purpose retention, user deletion/appeals, no PII on immutable ledger |
| Governance compromise | Segregated investigator/approver/executor roles, threshold signatures, independent audit, timelocks and carefully scoped emergency pause |

**User Security Center (inside popupWallet.php and standalone mobile portal):** show linked wallets and devices, recently granted application permissions, biometric re-enrollment status, outstanding verification/attestor decisions, account-login history, suspicious-activity notifications, wallet transaction history, pending dispute/appeal status and a clear privacy disclosure log. Let users revoke sessions, disconnect a wallet, disable a compromised device, lock platform-controlled permissions, challenge duplicate identity claims, export their credential and review/delete legally erasable off-chain data. These platform locks must never be represented as freezing unrelated self-custodial assets.

**Security program:** OWASP ASVS 5.0 Level 2 as a platform baseline (higher assurance for custody), OWASP API Security Top 10, secure threat modeling/abuse cases, cryptographic and smart-contract audits, incident response playbooks, signed audit event chains, SOC telemetry, fraud triage, backup/restore exercises and periodic adversarial testing.

## 12. Plug-and-play service for outside organizations

**Modes:**

1. **Hosted Redirect:** easiest for phone browsers. Organization requests an identity presentation, redirects participant to the CGTN hosted flow, receives a signed and audience-bound result at its verified callback. Avoid relying on third-party cookies or camera access from deeply embedded iframes.
2. **JavaScript / TypeScript SDK:** renders a CGTN approval launcher and verifies returned proofs; business code remains in the organization's application.
3. **PHP SDK + REST API + Webhooks:** suited to Coxygen's shared cPanel projects, LMS and external PHP sites. Provide a signed, short-lived API request rather than giving a backend long-lived access to wallet keys.
4. **Enterprise / federation:** independently hosted verifiers and attestor pools can join under transparent common credential policies; do not require central access to every organization's personal records.

**Example endpoints (API specification, not yet deployed):**

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/organizations` | Onboard verified tenant with domain, roles, billing and data policy |
| POST | `/v1/enrollment-sessions` | Begin consent-bound phone enrollment; returns nonce and short-lived URL |
| POST | `/v1/attestors/applications` | Apply and verify operator prerequisites |
| POST | `/v1/attestors/bonds/verify` | Verify bonded escrow output on Cardano |
| POST | `/v1/attestations/submit` | Attestor-signed claim with challenge and conflict checks |
| POST | `/v1/credentials/issue` | Issue personhood credential after quorum |
| POST | `/v1/presentations/requests` | Request a specific minimum attribute/proof |
| POST | `/v1/proofs/verify` | Verify actual cryptographic proof and current policy status |
| POST | `/v1/votes/authorize` | Return one-time contest-specific nullifier approval |
| POST | `/v1/wallet-links/challenge` | Begin two-sided identity + wallet authorization |
| POST | `/v1/incidents/report` | Allow users or tenants to report abuse |
| POST | `/v1/appeals` | Start review of disputed identity or sanction |
| POST | `/v1/asset-cases` | Submit scoped freeze/unfreeze/seizure case requiring evidence and authorization |
| POST | `/v1/webhooks/subscriptions` | Manage signed, retryable, idempotent events |

**Example signed eligibility result:**

```json
{
  "tenant_id": "org_example",
  "audience": "https://app.example.org",
  "purpose": "contest_vote",
  "resource_id": "contest_2026Q4_17",
  "eligible": true,
  "assurance_level": "community_high",
  "nullifier": "opaque_scope_specific_value",
  "policy_version": "pop-v1",
  "proof_type": "midnight_verified",
  "issued_at": "2026-10-12T08:00:00Z",
  "expires_at": "2026-10-12T08:02:00Z",
  "nonce": "one_time_challenge_identifier",
  "signature": "detached_signed_response"
}
```

This response is an **interface example**, not a cryptographic proof; the server must independently verify the actual ZK proof and signing key before producing it. Bind signed callbacks to registered domains and validate audience, nonce, scope and expiry. Deny-by-default scopes, idempotency keys and versioned API schemas are mandatory.

**Tenant policy:** each organization selects an assurance tier appropriate to its risk. A low-value competition may require community attestation and liveness; an automated real-money payment may require a stronger independent quorum. Never offer tenants downloadable raw biometric records or cross-tenant universal identifiers.

## 13. Data model (logical, not finished SQL)

- `tenants(tenant_id, verified_domains, security_policy_version, encryption_domain, status)`
- `person_roots(root_id_internal, owner_key_commitment, enrollment_policy_version, state)`
- `personhood_evidence(evidence_ref, root_id_internal, evidence_type, encrypted_ref, retention_until, provenance)`
- `identity_credentials(credential_id, issuer_id, root_commitment, status_list_ref, valid_until, status)`
- `wallet_links(root_id_internal, chain_id, address_digest, wallet_proof_ref, verified_at, state)`
- `attestors(attestor_id, issuer_aid, role, reputation_summary, status)`
- `attestor_bonds(attestor_id, chain, policy_id, utxo_ref, amount, locked_until, state)`
- `attestation_cases(case_id, applicant_commitment, assigned_attestor_set, policy, decisions, state)`
- `disputes(case_id, evidence_commitments, roles, appeals, outcome, state)`
- `proof_requests(request_id, tenant_id, audience, purpose, scope, nonce_digest, expires_at)`
- `used_nullifiers(tenant_id, resource_id, action_type, nullifier, created_at)` with UNIQUE(tenant_id, resource_id, action_type, nullifier)
- `security_events(event_id, pseudonymous_actor, tenant_id, category, evidence_commitment, audit_signature)`
- `asset_cases(asset_case_id, issuer_policy_id, affected_asset, legal_basis_ref, review_state, authorization_set, audit_ref)`

Sensitive off-chain records use envelope encryption, tenant-appropriate partitions and tightly constrained retention. Immutable ledgers store only commitments or non-personal event identifiers; do not store direct contact data, biometrics, user tracking IDs or detailed allegations on-chain.

## 14. Incremental implementation plan with explicit release gates

| Version | Deliverable | Acceptance criteria |
|---|---|---|
| `v1.1.1` | Fix Escrow Lucid v6 DID hijack, reviewer signature binding, development-ZK bypass, wallet-link authorization, credential logging and unsafe collateral assertions | Existing applications regressions green; fake signature and fake ZK always fail |
| `v1.1.2` | Native enrollment consent, optional liveness/voice/palms, protected duplicate-screen design and non-biometric alternative | Raw media not retained; bias/accessibility and spoof test plans independently reviewed |
| `v1.1.3` | Attestor operator AIDs, independence/quorum, Cardano Preprod bond escrow, rewards, audits and appeals | Invalid bond TX, self-attestation, collusion and nonfinalized disputes rejected |
| `v1.1.4` | W3C credential issuer/status, KERI ACDC chain verification and CIP-0170 Cardano metadata pilot | Invalid KEL, unauthorized issuer and tampered transaction metadata rejected |
| `v1.1.5` | **Real Midnight Compact** personhood proof, revocation and contest-specific nullifier on Preprod | Reject proof forgery, duplicate vote, expiry, revoked member and replay; demonstrate user-consented narrow disclosure |
| `v1.1.6` | **CIP-0113** prototype issuance with audited freeze/unfreeze/seizure policy on Cardano Preprod | Unauthorized seizure impossible; unrelated assets unaffected; expired freeze resolves; appeal and evidence logging audited |
| `v1.1.7` | Hosted flow, PHP/JS SDK, API gateway, tenant management, incident center and signed webhooks | Two independent external organizations integrate without shared secrets or data bleed |
| `v1.2.0` | CoxyT Preprod collateral/reward integration where legally and technically suitable | Accounting/escrow supply reconciles; mint/burn/payout tests pass |
| `v1.3.0` | Multi-tenant production readiness, independent audits, monitoring, staged rollout and rollback | All critical/high findings closed, users recover accounts and live-money functionality isolated behind approval gates |

**Compatibility strategy:** feature flags default OFF; copy-first data migrations; immutable backup before migration; isolated testnet contract addresses; pinned SDKs; independent session support for LMS; no change to existing marketplace purchases, DEX quotes, contest reward shares, Coxy Wallet PIN UX, signer keys, transaction fees or current eligible contests until migration tests pass.

## 15. Red-team and user-acceptance tests

1. A person with five wallets and three email accounts is detected as one enrolled person to the extent the selected assurance model can establish, and a second vote is rejected across all wallet paths.
2. Two different people wrongly flagged as duplicates can appeal without losing assets, vote eligibility restored only after review.
3. Replay of face movements, static photos, deepfake video injection and voice cloning are challenged; failure modes documented rather than silently accepted.
4. An organizer cannot attest themselves or their own financed contest entries; a malicious reviewer cannot claim a different reviewer's address.
5. Fake `dev_hash_verifier` output never grants a vote; only validated Midnight proofs are accepted in the strict mode.
6. The same credential proves attendance and personhood to two organizations without exposing a linkable global user identifier or unrelated financial history.
7. A valid credential becomes suspended; proof verification fails at the required freshness epoch; successful appeal allows a fresh credential.
8. An unsigned or incorrect KERI ACDC credential chain fails CIP-0170 verification; normalized-JSON metadata cannot replace raw-CBOR attestation checks.
9. An unauthorized administrator cannot freeze or seize a CIP-0113-controlled token. Nor can any Coxy operator freeze ordinary ADA/BTC.
10. An authorized, properly reviewed asset case changes only the stated programmable token scope; all approvals are recorded and contest/attestor state is unaffected.
11. Tampered cross-chain attestation, mismatched Cardano network or a replayed expiry/nonce fails.
12. Browser and phone tests pass for Chrome/Firefox/Safari on supported Android/iOS without extension assumptions, including degraded camera support and poor connectivity.
13. Audit all 11 Coxygen app integrations; exercises include compromised PHP sessions, origin spoofing, malicious iframe messages, SQL injection, CSRF, XSS, broken object authorization and hostile wallet signing requests.
14. No raw images, voice recordings, hand photos, mnemonic material, PINs or private signing keys are written to logs, telemetry, client analytics, archive packages or immutable chain storage.
15. An outside organization can sign up, complete domain and policy registration, install the PHP SDK, verify a selective proof and respond to a revocation webhook without seeing identity-vault internals.

## 16. Hosting, operations and safety

- Shared cPanel PHP can retain *existing* application entry points and host a light integration SDK. Do not host a custodial signer, attestor authority keys or remote Midnight proof server inside the public shared account.
- Run isolated TypeScript services for Compact/Midnight, privacy accumulators, Cardano chain indexer, proof verification and blockchain contract orchestration with strict network policy, secrets management and audit trails.
- Treat proof construction servers as sensitive: if they receive a user's witness, they may see sensitive private material. Prefer locally controlled proof generation when device capability allows, or privacy-reviewed opt-in processing with explicit threat assumptions.
- Enforce HTTPS, authenticated signed webhooks, scoped API tokens, key rotation, backups, secure startup checks, rollback, rate limits, monitoring and staged deployment.
- South African POPIA and local laws applicable to user data and programmable payment instruments require formal legal/privacy review. Give users meaningful choices and appeal rights; do not treat biometric results or opaque risk scores as conclusive evidence of wrongdoing.

## 17. Architecture decisions requiring stakeholder approval

1. Default: no external commercial KYC for contests. Higher-value financial services may require supplementary checks by law.
2. Default: ordinary users are not charged to establish baseline personhood; participating organizations fund verification and attestor rewards.
3. Pick privacy mode per assurance tier: no persistent biometrics with weaker automatic deduplication, or consent-based protected representations with higher repeat-enrollment assurance. No raw recordings retained in either.
4. Confirm governance limits for freezes and seizures (approved programmable token only, lawful/contractual basis, threshold authority and independent appeals).
5. Choose a trust-minimized bridge/attestation gateway for Cardano integration and document its current trust assumptions.
6. Commit to an independent security and privacy audit before any mainnet attestor stakes, user funds, freeze operations or financial payouts are placed at risk.

## References (verified official sources, accessed October 2026)

- CIP-0170 KERI-backed metadata attestations: https://cips.cardano.org/cip/CIP-0170
- CIP-0113 programmable token-like assets: https://cips.cardano.org/cip/CIP-0113
- Cardano October 2026 mainnet launch update: https://cardano.org/news/2026-10-07-programmable-tokens-cardano-mainnet/
- Cardano Foundation implementation: https://github.com/cardano-foundation/cip113-programmable-tokens
- Midnight private contract guide: https://docs.midnight.network/guides/build-a-private-smart-contract
- Midnight local private state and witnesses: https://docs.midnight.network/guides/private-state-witnesses
- Midnight contract deployment guide: https://docs.midnight.network/guides/deploy-and-operate
- W3C Verifiable Credentials 2.0: https://www.w3.org/TR/vc-data-model-2.0/
- W3C Bitstring Status List 1.0: https://www.w3.org/TR/vc-bitstring-status-list/
- OWASP ASVS v5.0: https://github.com/OWASP/ASVS
- OWASP API Security Top 10: https://api-security.owasp.org/editions/2023/en/0x11-t10/

**End of architecture document.**