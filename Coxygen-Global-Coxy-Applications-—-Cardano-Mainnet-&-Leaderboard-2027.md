## Technical Specification and Strategic Implementation Roadmap 2027

<img alt="image" src="https://github.com/user-attachments/assets/f47c541b-99e2-46fd-a6ce-54ade650dc5a" />


**Document ID:** COXY-CARDANO-2027-LEADERBOARD SPEC AND ROADMAP  
**Version:** 1.0 — Proposed baseline  
**Prepared:** 26 November 2026  
**Planning period:** 1 January–31 December 2027  
**Target network:** Cardano Mainnet  
**Programme:** Coxy Applications Ecosystem  
**Audience:** Product owners, developers, security reviewers, operations teams and ecosystem partners

> **Mission:** Build useful, secure, accessible Cardano applications that solve real problems, especially for underserved communities and businesses in Africa, and make their genuine on-chain activity discoverable through the official Cardano Applications Directory and Transaction Leaderboard.

> **Status:** This is a forward-looking specification, not a certification of production readiness. Proposed product names, identifiers, launch dates, ownership roles and performance targets require programme approval. Mainnet deployment is contingent on security, operational and applicable legal acceptance.


## Table of contents

- [1. Executive summary](#1-executive-summary)
- [2. Programme objectives and scope](#2-programme-objectives-and-scope)
- [3. Cardano listing and attribution requirements](#3-cardano-listing-and-attribution-requirements)
- [4. Application portfolio and registration strategy](#4-application-portfolio-and-registration-strategy)
- [5. Application functional specifications](#5-application-functional-specifications)
- [6. Shared Coxy architecture](#6-shared-coxy-architecture)
- [7. Transaction attribution specification](#7-transaction-attribution-specification)
- [8. Mainnet security and compliance specification](#8-mainnet-security-and-compliance-specification)
- [9. Testing and acceptance criteria](#9-testing-and-acceptance-criteria)
- [10. Phased 2027 roadmap](#10-phased-2027-roadmap)
- [11. Official registration and submission procedure](#11-official-registration-and-submission-procedure)
- [12. Analytics, KPIs and genuine adoption](#12-analytics-kpis-and-genuine-adoption)
- [13. Governance, resourcing and responsibilities](#13-governance-resourcing-and-responsibilities)
- [14. Risks and dependencies](#14-risks-and-dependencies)
- [15. Release gates and definition of done](#15-release-gates-and-definition-of-done)
- [16. Initial implementation backlog](#16-initial-implementation-backlog)
- [17. Glossary of terms](#17-glossary-of-terms)
- [18. References](#18-references)


## 1. Executive summary

🎯 **Strategic outcome**

By the end of 2027, the Coxy ecosystem should aim to operate a portfolio of independently useful, secure Cardano Mainnet applications, each with an appropriate public listing or protocol entry and independently verifiable transaction attribution wherever the official leaderboard supports it.

<img alt="image" src="https://github.com/user-attachments/assets/582f0bd4-3692-437d-b3b0-ebbdbe2db51c" />


The programme has four connected workstreams:

| Workstream | Deliverable | Outcome |
|---|---|---|
| Product readiness | Working Mainnet products and documented user journeys | Real utility and repeat usage |
| Shared infrastructure | Coxy Wallet Engine, CoxyLib, smart-contract tooling, merchant and attribution SDKs | Faster and more consistent development |
| On-chain accountability | Canonical script, policy, metadata and address mappings; resilient reconciliation | Auditable activity and correct attribution |
| Ecosystem participation | Registry contributions, directory submissions, public documentation and support | Discoverable applications with credible community presence |

The 2027 plan prioritizes lower-complexity payments, donations and practical commerce before applications that hold funds in escrow, distribute tokens, or operate complex financial protocols. A public listing is a result of readiness and real adoption, not a substitute for either.

**Critical CoxyUSD-Djed dependency:** COTI announced in November 2026 that its DJED and SHEN services are scheduled to wind down on **31 December 2026 at 23:59 UTC**, with redemptions subject to protocol conditions [R15]. Therefore the 2027 CoxyUSD-Djed plan must not assume continued availability of the legacy COTI deployment. CoxyUSD-Djed remains in scope as a conditional research and implementation workstream, using the Djed research design [R16] or a separately verified, maintained deployment. No new asset issuance or public financial commitment is authorized merely by this roadmap.

### 1.1 Starting point

Prior Coxy development has reported Preprod success in ADA transfers, merchant checkout, staking, DRep delegation and token minting/burning. The shared engine also has work on dApp authorization, wallet recovery, tenant isolation, invoice reconciliation and MORF on-chain credits. These are useful starting points, but not evidence of independent Mainnet security acceptance. The current production status of each application, its repository, final domain, deployed Mainnet scripts and commercial readiness have not been independently verified for this document.

### 1.2 Success states

| State | Meaning |
|---|---|
| S0 — Proposed | Product scope and owner identified |
| S1 — Preprod accepted | Functional, security and reconciliation tests pass on testnet |
| S2 — Mainnet pilot | Limited production rollout after risk approval |
| S3 — Public Mainnet | Stable public application with real use |
| S4 — Submitted | Applicable registry and directory PRs opened with evidence |
| S5 — Listed | Relevant Cardano maintainers have accepted the entry |
| S6 — Tracked | Official reporting data contains correct project attribution |
| S7 — Sustained | Product remains operational and demonstrates ongoing genuine activity |

Listing and tracking may occur in either order. For a read-only product, S6 may be marked not applicable with justification. An external PR merge or leaderboard position is not under Coxy's sole control.

## 2. Programme objectives and scope

🧭 **Build once, integrate many applications**

### 2.1 Business and ecosystem objectives

- Make Cardano usable for payments, education, freelance work, bounties, donations, merchant commerce, governance and digital services.
- Enable mobile-first, low-bandwidth user journeys and clear fee displays; prioritize accessibility for users new to blockchain.
- Support self-hosted installations, including shared cPanel hosting where appropriate, without assuming SSH or CLI on the production host.
- Preserve user control of assets and avoid unnecessary dependence on centralized account databases.
- Use on-chain records to verify settlement and reconstruct supported blockchain-derived state.
- Publish credible evidence of use, maintain public support channels and contribute accurate attribution mappings.
- Reduce development duplication through shared wallet, transaction-building, testing and deployment tooling.

### 2.2 Scope boundaries

**In scope:** the fourteen candidate applications in Section 4; Cardano Mainnet deployment; Preprod acceptance; scripts, minting policies and metadata; approved address tracking; Cardano.org listing; leaderboard reconciliation; security operations and genuine adoption.

**Out of scope for the 2027 leaderboard programme:** non-Cardano chain activity as Cardano transactions, artificial transaction generation, automatic listing without maintainers' review, migration of testnet balances into real assets, guaranteed leaderboard rank, guaranteed stablecoin peg, and duplicate listings for mere screens or features of the same product.

Supporting wallet features (accounts, staking, governance, token views) should stay within Coxy Wallet unless a distinct, independently useful public application exists. A project may be consolidated into another listing rather than seeking a separate entry.

### 2.3 Requirement language

- **MUST** means a mandatory programme requirement.
- **SHOULD** means a recommended requirement, with exceptions documented.
- **MAY** means optional.
- **Proposed** means subject to owner approval and implementation verification.

## 3. Cardano listing and attribution requirements

📋 **Two independent deliverables**

### 3.1 Cardano Applications Directory

The current Cardano.org contribution guide requires a working Mainnet product, stable URL, distinct utility, credible community presence, and adequate user experience [R1]. The directory is curated and periodically reviewed [R3].

Coxy MUST prepare a working public product and an accurate entry. A Preprod-only demo, unfinished landing page or proposed roadmap is not a qualifying Mainnet application.

### 3.2 Transaction Leaderboard

The leaderboard uses completed Cardano epochs and combines transaction records with curated attribution mappings. It provides approximately 30-day (six-epoch) and one-year (73-epoch) views [R2, R4]. It is not a live transaction feed or a security endorsement.

The implementation supports the following routes:

| Route | Use when | Submission destination |
|---|---|---|
| A — Script or minting policy | A project controls or legitimately operates identifiable contracts/policies | CRFA, StricaHQ or Eternl registry [R8–R10] |
| B — CIP-20 messages | An eligible contract-less app emits its distinctive transaction message | `data/cip20_apps.json` in the ranking repository [R4] |
| C — CIP-10 registered metadata | A genuine metadata standard has a valid registered label | CIP-10 registry; coordinate app linkage with maintainers [R5] |
| D — Dedicated payment credential | An eligible project uses exclusive project-controlled addresses without a registered script or distinctive CIP-20 tag | `data/address_apps.json` in the ranking repository [R4] |
| E — Directory only | A read-only application is useful but does not generate eligible on-chain transactions | Cardano.org Apps Directory |
| F — Unlisted protocol | A tracked protocol does not qualify as a public directory app | `src/data/leaderboard-unlisted.js` on Cardano.org, after attribution exists [R2] |

Route F is a presentation option, not a way to create tracking by itself. Route D is documented in the ranking script repository as of the reference date; its acceptance and production ingestion MUST be rechecked in 2027. Do not register shared custodial, exchange or user addresses as project-controlled credentials.

### 3.3 Rules for selecting a route

1. Prefer the contract/policy route for script-based applications, including native minting policies as applicable. Do not use the contract-less CIP-20 allowlist to bypass script registration.
2. Use a distinctive CIP-20 pattern for a genuinely contract-less product if approved.
3. Use a CIP-10 label only for a properly specified, registered metadata use case; do not invent a label or assume that a generic standard's entire usage belongs to Coxy.
4. Use exclusive project credentials only when eligible, with control evidence and clearly understood attribution scope.
5. Verify actual matches in the upstream statistics and use the exact upstream `statsLabel`, not a guessed slug.
6. If an application invokes another protocol's contracts, do not claim ownership of those hashes or assume that the transaction will be separately ranked under Coxy.
7. Do not treat directory eligibility, registry inclusion, or PR submission as a guarantee of leaderboard ranking.

## 4. Application portfolio and registration strategy

<img alt="image" src="https://github.com/user-attachments/assets/1628e173-ee24-4fe8-a07f-ee081a993fec" />


🗂️ **Fourteen candidate applications**

All IDs, categories and launch waves below are proposed. Actual production scripts, token identities, domains and accepted upstream labels will be recorded after verification. “Q4 conditional” means Mainnet launch may be deferred beyond 2027.

| # | Application | Proposed canonical ID | Category | Preferred attribution | Target |
|---:|---|---|---|---|---|
| 1 | Coxy Wallet | `coxy-wallet` | `wallet` | B for eligible wallet-originated direct actions; E otherwise | Q2 |
| 2 | MORF Credits | `morf-credits` | `other` | A: dedicated mint/burn policy and any credit validators | Q2 |
| 3 | MORF Contest | `morf-contest` | `game` | B if contract-less; A for dedicated settlement contracts | Q2 |
| 4 | Coxy LMS | `coxy-lms` | `education` | B for direct course payments; A if scripts introduced | Q2 |
| 5 | Coxy Marketplace | `coxy-marketplace` | `marketplace` | A for dedicated settlement/escrow; B for direct-pay MVP | Q3 |
| 6 | Coxy Events | `coxy-events` | `other` | B for direct ticket payments; A for ticket mint policies | Q3 |
| 7 | Coxy DEX | `coxy-dex` | `dex` | A for own contracts; E if interface-only and untrackable | Q4 conditional |
| 8 | Coxy Digital Identity | `coxy-identity` | `identity` | A for dedicated proof/issuance scripts; C for accepted standard | Q4 conditional |
| 9 | Coxy Token Minting | `coxy-minting` | `minting` | A where attributable to a legitimate app policy/contract | Q3 |
| 10 | Coxy Explorer | `coxy-explorer` | `explorer` | E: read-only by default | Q2–Q3 |
| 11 | Zonke Freelance & Bounty | `zonke-freelance` | `marketplace` | A: escrow, payout and dispute validators | Q3 |
| 12 | CoxyUSD-Djed | `coxyusd-djed` | `other` | A for a separately approved protocol deployment; E/F as appropriate | Q4 conditional |
| 13 | Pepetokids Meme | `pepetokids` | `distribution` | A for own policy/distribution contract | Q3 conditional |
| 14 | Donation DApp | `coxy-donations` | `other` | B direct payments or D exclusive eligible credentials; A if escrow | Q2 |

**Portfolio rule:** A candidate is not automatically a separate directory entry. If MORF Credits, Token Minting, DEX, Explorer or Identity is only a feature within Coxy Wallet, consolidate it or use an eligible protocol entry rather than submit a duplicate public app.

## 5. Application functional specifications

🛠️ **Product-level requirements**

### 5.1 Coxy Wallet

**Purpose:** Self-hosted, browser-based wallet for Cardano assets and connected applications.

**MVP:** Secure wallet creation and recovery; ADA/native-asset send and receive; balances and transaction history; QR payments; explicit transaction preview; dApp grant authorization, suspension and revocation; staking and governance features only as verified.

**Mainnet acceptance:** Independent review of wallet key handling, unlock/recovery and signing; hostile dApp and cross-tenant tests; reliable network separation; no silent signing; clean installation and rollback. Demonstrate compatibility with supported Cardano wallet interfaces [R7]. Do not advertise CIP-30 interoperability until actually implemented and tested.

**Attribution:** Attribute eligible standalone wallet operations only if the upstream maintainers approve. A wallet must not add its own attribution to every connected dApp payment or use a shared tag for third-party activity.

### 5.2 MORF Credits

**Purpose:** Reusable blockchain-backed service credits across applications.

**MVP:** Canonical asset identity, authorized issuance and burning, verified balances, service quotations, immutable invoices, lifecycle management and independently verifiable payment fulfillment.

**Critical design:** Use full policy ID plus asset-name bytes, not ticker alone. Define whether credit entitlement is freely transferable, burn-based, or bound to an application-specific on-chain contract state. Avoid relying on a database-only consumed flag if the requirement is to recover entitlement after loss of the database. Prevent duplicate fulfillment; a transaction cannot buy the same service twice unless explicitly designed to do so.

**Acceptance:** Mint, transfer, consume/burn, reconcile and reconstruct supported balances and consumption events from chain data. Demonstrate policy authorization, supply invariants, multi-app isolation and recovery after database loss. Register the verified Mainnet mint policy and any dedicated validators. Plain native-token transfers may not be identifiable by mint-policy registration alone; confirm upstream counting semantics.

### 5.3 MORF Contest

**Purpose:** Contest participation, payment for services, and transparent prize settlement where lawful.

**MVP:** Contest catalogue; eligibility; MORF or ADA payments; verified entry; cancellation and refund conditions; results and reward settlement.

**Acceptance:** Correct credit consumption, no replay or duplicate entries, fair rules, participant privacy, verifiable prize payments and approved contest legality. Distinguish skill-based contests from regulated chance-based activity; no deployment of restricted mechanics without jurisdiction-specific approval.

**Attribution:** Contract-less payments may use an approved CIP-20 tag. Dedicated contracts should use script registration. Do not duplicate MORF protocol attribution by claiming its policy as the contest's own.

### 5.4 Coxy LMS

**Purpose:** Affordable education, blockchain training and course payments.

**MVP:** Course discovery, learner accounts, enrollment, ADA/MORF checkout, access control, receipts and optional verifiable credentials.

**Acceptance:** Verified payment before course access, recovery of payment history, usable mobile UX and learner-data protection. Store educational records off-chain unless an appropriate non-identifying on-chain proof is approved.

**Attribution:** Count genuine course settlement; do not generate transactions for every lesson view or free enrollment. Use eligible metadata or dedicated issuance contracts as appropriate.

### 5.5 Coxy Marketplace

**Purpose:** Commerce between independent sellers and buyers.

**MVP:** Seller catalogues, order creation, immutable quotes, merchant checkout, receipt validation and documented refunds; optionally escrow.

**Acceptance:** Verify asset, recipient, amount and network; authenticate merchants; handle under/overpayment, expiry, partial fulfillment, fraud reports and returns. Custody and escrow introduce separate risk approvals.

**Attribution:** Direct checkout uses an eligible contract-less tag; register distinct marketplace validators if smart contracts are deployed.

### 5.6 Coxy Events

**Purpose:** Event registration, ticketing and organizer settlement.

**MVP:** Public event pages, ticket inventory, payment confirmation, check-in, cancellation and refunds.

**Acceptance:** Prevent overselling and duplicate ticket redemption. If ticket tokens are issued, verify mint authorization and ownership, and ensure that transfer/resale rules are documented. Store personal attendance details off-chain.

**Attribution:** Real ticket purchases or genuine minting. No transaction required for each check-in unless necessary for the product.

### 5.7 Coxy DEX

**Purpose:** Transparent token exchange with understandable quotes, slippage and fees.

**Recommended sequence:** Begin with an integration/aggregation interface to supported audited Cardano liquidity protocols. Only develop a separate Coxy exchange protocol after market demand, capital, liquidity sourcing and security review justify it.

**Acceptance:** Verify input/output assets, minimum received, maximum fee, transaction deadline and exact pool state. Test price manipulation, slippage, MEV-related execution risks, LP accounting and adversarial interactions as applicable. A new protocol requires separate smart-contract audit and operational controls.

**Attribution:** An interface routing through third-party pools may be credited to those protocols. Register only owned/authorized Coxy validators and seek explicit upstream guidance on legitimate router attribution. No self-trading or wash volume.

### 5.8 Coxy Digital Identity

**Purpose:** User-controlled identity and verifiable credentials with minimal personal-data exposure.

**MVP:** Wallet-based proofs of control, issuance and verification of credentials, expiry and revocation, consent and documented trust model.

**Acceptance:** No personally identifying documents or raw identity data on-chain. Threat-model correlation and credential replay, issuer compromise and revocation failure. Test proof verification with a second implementation.

**Attribution:** Only legitimate on-chain issuance or registry updates, not ordinary sign-ins or off-chain messages. Verify registration and standards before claiming coverage.

### 5.9 Coxy Token Minting

**Purpose:** Accessible Cardano native-asset creation with predictable fees and transparent supply rules.

**MVP:** Asset definition, policy selection, mint and burn, optional image/metadata, safe transaction preview and policy lifecycle documentation.

**Acceptance:** Verify mint authorization, full asset ID, quantities, minimum ADA and metadata. Test unrestricted versus capped supplies, unauthorized minting, policy expiration and adverse UTxO conditions.

**Attribution:** Register Coxy-operated policies or validators only where the attribution is accurate. User-owned independent policies cannot all be claimed as a single Coxy protocol. Standard-level CIP-25/CIP-26 visibility is not automatically app-specific ranking.

### 5.10 Coxy Explorer

**Purpose:** Accessible inspection of Cardano transactions, addresses, assets and script activity.

**MVP:** Search by public identifier; network selection; transaction status; asset and policy information; attribution dashboard; clear explanations for failed or pending transactions.

**Acceptance:** Cross-check chain results against independent sources, expose data freshness and pagination, handle rollbacks and invalid identifiers, and avoid leaking private application information.

**Attribution:** Read-only queries do not produce on-chain transactions. Seek directory listing if a distinct product; no artificial writes to qualify for rankings.

### 5.11 Zonke Freelance & Bounty

**Purpose:** Connect freelancers, employers and open-source contributors, with verifiable work payments and milestone-based bounties.

**MVP:** Job and bounty posting, proposals, award, funded escrow, milestone submission, acceptance, payout, refunds and time-bound disputes. Start with ADA settlement. Add supported stablecoins only after independent asset and legal approval.

**Required state machine:**

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Funded: Verified escrow deposit
    Funded --> InProgress: Award accepted
    Funded --> Refunded: Authorized cancellation
    InProgress --> Submitted: Work submitted
    Submitted --> Paid: Approval and valid payout
    Submitted --> Disputed: Authorized dispute
    InProgress --> Disputed: Deadline or dispute
    Disputed --> Paid: Valid resolution
    Disputed --> Refunded: Valid resolution
    Paid --> [*]
    Refunded --> [*]
```

An off-chain workflow state is not proof of the escrow state; on-chain authorization, deadlines and value-preservation rules MUST enforce monetary transitions. Milestone escrows MAY be independent UTxOs so completed payouts cannot be replayed.

**Contract acceptance:** Unauthorized payout and refund fail; wrong recipient and amount fail; disputes and timeouts resolve according to terms; fee caps hold; no funds can become indefinitely trapped because the website disappears; an independent recovery/claim procedure is documented. Private work evidence and disputes remain off-chain.

**Attribution:** Register escrow validator versions, dedicated payout/dispute scripts and any legitimate bounty policy. Each valid deposit, payout or refund may count as one transaction under the upstream methodology, not as multiple events within one transaction.

### 5.12 CoxyUSD-Djed Protocol

**Purpose:** Research and, if approved, deploy a robust USD-targeted Cardano payment asset or payment integration informed by Djed's overcollateralized design.

**2027 design decision gate — mandatory before development involving real funds:**

| Option | Description | Decision |
|---|---|---|
| A | Integrate a demonstrably maintained Djed deployment, if one is available and approved | Verify deployment, oracle, operator, redemption and legal status first |
| B | Implement an independent Djed-inspired protocol with separately identifiable CoxyUSD and reserve assets | Requires protocol research, formal analysis, licensing review, audits, capital and legal approval |
| C | Launch USD-denominated checkout using a verified supported third-party stablecoin; defer native CoxyUSD issuance | Safer fallback for payment applications; not a CoxyUSD issuance or Djed protocol launch |

**Do not assume legacy DJED/SHEN services will remain operational after 2026.** The scheduled COTI wind-down is a material dependency [R15]. The paper's formal results are conditional on its mathematical model; they do not certify any new implementation [R16].

**Research specification:**
- Define unit of account, collateral model, reserve coin, asset liabilities, issuance/redemption bounds, fees, rounding and insolvency handling.
- Specify oracle sources, update freshness, independent verification, fallback and safe shutdown.
- Model prolonged ADA drawdowns, depegs, oracle faults, redemption surges, reserve depletion, low liquidity and correlated market stress.
- Specify governance, restricted administrative authority, transparent parameters and migration; ensure recovery/redemption remains possible where contract rules permit.
- Publish protocol whitepaper, economic model, threat model, contract source or verifiable artifact, risk disclosures and independent audit findings.
- Establish liquidity/capital commitments and qualified legal opinions for target jurisdictions. Do not describe a crypto-backed asset as fiat-backed or imply guaranteed one-dollar redemption.
- Build reference model and differential/property tests before Mainnet funding. Reserve-ratio parameters must be derived from the selected model, not copied blindly from COTI's implementation.

**Mainnet launch:** Q4 earliest, contingent on all gates. If independent review or sustainable redemption is unresolved, remain on Preprod or choose Option C. No forced launch to reach the leaderboard.

**Attribution:** Register only verified CoxyUSD-owned validators and policies after an approved deployment. Integrations into an external stablecoin protocol are not ownership of that protocol. Use the `other` directory category or an appropriate protocol presentation route.

### 5.13 Pepetokids Meme

**Purpose:** A community-focused meme-token project with transparent distribution and optional genuine community utilities.

**MVP:** Clear project website, verified full asset identity, supply/distribution policy, transparent treasury and token claim or community participation feature.

**Acceptance:** Document mint authority, supply cap or issuance schedule, distribution, conflicts of interest and liquidity risks. Review branding and intellectual-property rights. Use no promises of returns or misleading price claims. Avoid targeting minors with speculative financial products; any youth-oriented branding or activity requires appropriate safeguards and legal review.

**Attribution:** Register dedicated minting policy and distribution scripts where legitimate. A token name or image alone is not a functional directory application. Do not fabricate token transfers, self-trade or repeatedly redistribute the same assets to inflate counts.

### 5.14 Donation DApp

**Purpose:** Direct, transparent donations to verified charities, community initiatives and public-interest projects.

**MVP:** Campaign creation, beneficiary verification, public funding goals, ADA donation checkout, receipts and independently verifiable aggregate funding. Stablecoin support is optional after approval.

**Acceptance:** Verify destination ownership, asset, amount and network before signing; prevent fake campaigns and address substitution; document fee policies and refunds. Support optional donor anonymity at the application layer while explaining the public nature of blockchain payments. No personal donor details in transaction metadata.

**Attribution:** Use an eligible distinctive CIP-20 tag for direct-pay donations or approved exclusive project credentials where appropriate. If restricted funds are held in escrow, use audited dedicated contracts and register their script hashes. Do not claim unrelated beneficiary or exchange transactions.

## 6. Shared Coxy architecture

🏗️ **Reusable infrastructure with separated trust boundaries**

```mermaid
flowchart TD
    U["Users and businesses"] --> APPS["Coxy and independent dApps"]
    APPS --> SDK["Coxy dApp SDK / CoxyLib"]
    SDK --> GATE["Authenticated app and tenant gateway"]
    GATE --> BUILD["Cardano transaction builder"]
    REG["Canonical attribution and asset registry"] --> GATE
    REG --> BUILD
    BUILD --> REVIEW["Independent wallet transaction review"]
    REVIEW --> SIGN["User-authorized wallet signing"]
    SIGN --> SUB["Cardano submission adapter"]
    SUB --> CHAIN["Cardano Mainnet"]
    CHAIN --> INDEX["Chain verification / indexer"]
    INDEX --> RECON["Reconciliation and fulfillment"]
    RECON --> APPS
    INDEX --> METRICS["Coxy transaction analytics"]
    CHAIN --> UP["Independent Cardano leaderboard data"]
    REG --> PKG["Public registry and listing package generator"]
    PKG -. "Reviewed pull requests" .-> UP
```

### 6.1 Components

| Component | Responsibility |
|---|---|
| Coxy Wallet Engine | User-controlled signing, key security, wallet connection, network and transaction authorization |
| CoxyLib / dApp SDK | Consistent app connection, quotes, transaction construction, merchant and contract APIs |
| Coxy Helios / Plutus toolchain | Reproducible smart-contract compilation, current ledger costing, UPLC evaluation, human-readable errors |
| Tenant gateway | Client registration, allowed origins/callbacks, scopes, session/grant checks, revocation |
| Canonical registry | Versioned application identities, permitted assets, approved scripts, addresses and attribution routes |
| Payment service | Immutable quotes/invoices, idempotent intent creation and explicit reconciliation |
| Indexer / chain adapter | Independent confirmation, transaction body inspection, rollback handling and historical replay |
| Analytics | Distinct confirmed transaction counts, matching rules, operational KPIs and attribution discrepancy reports |
| Submission generator | Public evidence bundles, proposed listing records, registry entries and validation results |

### 6.2 Environment separation

- Local/development, Preprod, and Mainnet MUST have distinct configuration, data stores, key material, app registration and identifiers.
- Mainnet MUST be explicitly enabled per application and network after approval. Testnet addresses, policies, receipts and balance records MUST NOT be treated as production assets.
- Wallet origins SHOULD be dedicated HTTPS origins with strict origin and callback checks. Separate document roots under a shared cPanel account do not constitute OS-level isolation.
- Provide a browser-based authenticated installer and diagnostics on shared hosting; CI builds, node-based test suites and indexer jobs can run in a controlled external environment. Production host CLI access is not mandatory.
- Release artifacts MUST be reproducible, versioned, integrity-checked and installable with documented rollback. Avoid copying independent dApp login database settings into wallet configuration.

### 6.3 Canonical application record (internal, proposed)

The registry is a Coxy data contract, not an upstream Cardano submission schema. This JSON example intentionally contains no operational secrets, real policy IDs, or invented production domains.

```json
{
  "schemaVersion": 1,
  "appId": "coxy-donations",
  "displayName": "Donation DApp",
  "category": "other",
  "releaseState": "preprod-accepted",
  "network": "cardano:preprod",
  "mainnetEnabled": false,
  "allowedOrigins": [],
  "attribution": {
    "route": "cip20",
    "proposedLabel": "coxy-donations",
    "approvedUpstreamLabel": null,
    "message": "[coxy:donations:v1]",
    "scriptHashes": [],
    "mintPolicyIds": [],
    "exclusiveAddresses": [],
    "metadataLabels": [],
    "registryStatus": "draft"
  },
  "releaseEvidence": {
    "auditReference": null,
    "verifiedAt": null,
    "publicWebsite": null
  }
}
```

Validate IDs, scope, network, uniqueness, approved origin, allowed route and version at startup and before transaction construction. Public export MUST be an allowlisted projection of non-sensitive fields; private infrastructure settings are never exported.

### 6.4 Chain-derived state and database recovery

The chain is authoritative for confirmed settlement, relevant asset balances and publicly encoded contract state. Off-chain data remains authoritative for private account/profile records, service descriptions and other non-chain information. A database cannot be reconstructed from the chain if its essential facts were never recorded there.

Coxy MUST define the recoverable fields for every application, document the replay process and maintain encrypted off-chain backups for private data. Rebuild derived payment/credit indexes using network-qualified asset IDs and transaction output references. Reconcile against independent chain data; retain rollback-aware checkpoints.

## 7. Transaction attribution specification

🔗 **Accurate, reproducible and non-spoofable within Coxy's trust boundary**

### 7.1 Script and mint policy mapping

For each script or policy version, record:

| Field | Requirement |
|---|---|
| `appId`, `network` | Canonical identifiers |
| Script hash / policy ID | Verified against deployed artifact; 28-byte hash represented by 56 hexadecimal characters where applicable |
| Script role | Validator, minting policy, staking/governance script or other applicable role |
| Language and version | Native script or supported Plutus version; compiler/build provenance |
| Artifact digest | Reproducible build reference |
| Activation / retirement | Deployment history, including still-spendable legacy UTxOs |
| Registry evidence | Upstream PR, accepted mapping, exact label |
| Example transactions | Public confirmed transaction hashes that illustrate the intended usage |

Do not discard old script mappings if real UTxOs remain active. Do not reuse another app's script hash as a Coxy identity. Record upstream counting limitations, including whether script output creation, spending, and mint/burn events are detected.

### 7.2 CIP-20 route

CIP-20 uses metadata label `674` and a `msg` array of text strings with a per-string limit of 64 UTF-8 bytes [R6]. Use a single fixed, distinctive tag for eligible contract-less application actions.

Example transaction auxiliary metadata:

```json
{
  "674": {
    "msg": ["[coxy:donations:v1]"]
  }
}
```

Proposed upstream allowlist record:

```json
{
  "label": "coxy-donations",
  "displayName": "Donation DApp",
  "match": ["[coxy:donations:v1]"],
  "matchType": "exact"
}
```

Use `exact` when the entire message matches the fixed tag; use `substring` only when deliberate approved text accompanies a distinctive tag. Confirm behavior against the current upstream implementation [R4]. The tag is public and can be copied by anyone: it is an attribution hint, not cryptographic proof of project origin.

**Mandatory rules:** inject metadata before calculating the auxiliary-data hash and signing; recompute fee and transaction size; reject unauthorized app identities, duplicate application tags and malformed or oversized metadata; do not overwrite existing legitimate user metadata silently. Never put names, email addresses, credentials, confidential invoice contents or private user identifiers into permanent public transaction data.

### 7.3 CIP-10 route

If Coxy needs a genuinely new reusable on-chain metadata format, specify semantics, encoding, versioning, examples, privacy considerations and collision avoidance. Follow the registration process in [R5]. The numeric label MUST be accepted in the CIP-10 registry before it is represented as a verified standard. Existing standard labels must not be appropriated as exclusive Coxy activity.

### 7.4 Dedicated-address route

For eligible projects that use an exclusive payment credential without a registered script or distinctive CIP-20 tag, the ranking repository describes an address-based registry [R4].

Illustrative draft, not a valid submission until an actual verified Mainnet address replaces the placeholder:

```json
{
  "label": "example-exclusive-project",
  "displayName": "Example Project",
  "addresses": ["REPLACE_WITH_VERIFIED_MAINNET_ADDRESS"]
}
```

Addresses sharing a payment credential can be counted together by the upstream method, including transactions spending from or paying to that credential. Register only dedicated project-controlled credentials. Provide proof of control if requested, using an approved message-signing procedure [R11]; never expose signing secrets. Do not route payments through a custodial address merely to create attribution.

### 7.5 Transaction lifecycle

```mermaid
flowchart LR
    A["Validate app, grant and network"] --> B["Create immutable intent"]
    B --> C["Build and attach approved metadata"]
    C --> D["Evaluate, validate and preview"]
    D --> E["User explicitly approves/signs"]
    E --> F["Submit exact authorized body"]
    F --> G["Observe chain and confirmations"]
    G --> H["Reconcile and fulfill once"]
    H --> I["Aggregate eligible confirmed tx"]
    G --> J["Handle failure / expiry / rollback"]
```

- The wallet MUST validate the actual transaction body presented for signing, not just a display supplied by a dApp.
- The intent MUST bind the app, network, recipient(s), exact asset quantities, fee bounds, expiry and idempotency key. Protocol-specific scripts and parameters must be validated where applicable.
- A changed transaction body or expired quote MUST require fresh authorization.
- Retries must not create a second economic payment accidentally; distinguish resubmission of the same signed transaction from building a new transaction.
- On-chain confirmation is verified independently; a browser callback or submitted hash is not enough to fulfill an order.
- Cancellation must never pretend to reverse a transaction already confirmed on-chain. Late settlement needs an explicit reconciliation/refund workflow.
- The application registry and signing gateway prevent unauthorized Coxy-generated attribution, but cannot prevent outsiders copying public tags on-chain.

### 7.6 Attribution ledger and reporting

Internal records SHOULD store public transaction hash, network, canonical app ID, action type, observed block/epoch, attribution method, verification result, and non-sensitive release reference. Any private correlation keys belong in protected off-chain storage.

Use `(network, tx_hash, app_id)` as a deduplication key for per-app counts, and `(network, tx_hash)` for ecosystem-unique counts. For transactions involving multiple legitimate protocols, preserve relationships without double-counting the ecosystem total. The external leaderboard may apply different matching and precedence rules. Report Coxy's own metric separately from the official upstream count and explain differences.

## 8. Mainnet security and compliance specification

🛡️ **No Mainnet promotion by configuration alone**

### 8.1 Wallet security

- Keys MUST remain under the declared custody model; explicitly document where key material is generated, encrypted, used and recoverable.
- A short convenience PIN, even when hashed on the server, MUST NOT be the sole protection against offline guessing of a copied wallet vault. Use reviewed key wrapping, device-bound protection where appropriate, strong authenticated encryption, and a recovery model that does not undermine these controls.
- Passkey/WebAuthn integration MUST be assessed for relying-party binding, user verification, device loss, fallback, revocation and recovery. Do not advertise passkeys as a substitute for transaction intent validation.
- Rate-limit authentication, rotate sessions, apply replay protection, and enforce lock lifetime and idle expiry. Re-authenticate sensitive signing actions according to threat model.
- Treat XSS, malicious dependencies and compromised shared hosting as material wallet threats. Apply strict CSP, dependency pinning, integrity checks, isolation and independent review.
- Do not log or export authentication secrets, private keys or recovery material. Logging MUST use public or redacted diagnostic context only.

### 8.2 Tenant and application security

Enforce tenant and client ownership, exact allowed origins/callbacks, scoped short-lived grants, revocation, CSRF defense, redirect validation and authorization at every privileged endpoint. Test cross-app invoice access, forged client IDs, privilege escalation, callback abuse and request replay.

### 8.3 Smart contracts and economic security

Use reproducible compiler/toolchain versions, verify against current Mainnet protocol parameters and cost models, and execute differential tests against an independent ledger-compatible evaluator. Never hard-code outdated cost-model lengths or assume a provider response is valid.

Test conservation of value, authorization, state transitions, timing, invalid datum/redeemer, double satisfaction, reference inputs, collateral handling, transaction-size limits and UTxO contention. Any material contract change requires renewed review. High-risk protocols, especially escrow, DEX and stablecoin issuance, require independent security assessment and no unresolved critical/high findings before production.

### 8.4 Operational safety

- Define a scoped emergency stop for new operations and deployment rollback; avoid blocking legitimate user withdrawals/recovery wherever protocol design permits.
- Publish an incident contact, escalation roles, user communications and remediation procedures.
- Maintain independent chain observation and provider fallback; test stale data, API timeout, missing UTxO, congestion and reorganizations.
- Keep administrative actions least-privilege, audited and subject to multisignature or dual control where justified.
- Maintain encrypted backups and prove restoration, including re-indexing from a checkpoint.

### 8.5 Regulatory and consumer safeguards

Before launch in each target jurisdiction, obtain qualified review for custody, payment services, stablecoin issuance, AML/CFT and sanctions obligations where applicable, privacy, consumer protection, fundraising, contests, employment and tax. For South African operations, assess applicable FSCA/FIC and privacy obligations with local counsel; international rollout requires separate assessment. This document does not determine licensing status or provide a legal opinion.

Disclose fees, volatility, irreversibility, settlement delays and material third-party dependencies. Protect users from deceptive branding and implied guarantees. Document privacy by design and avoid collecting unnecessary information.

## 9. Testing and acceptance criteria

✅ **Required evidence, not just a successful demo**

### 9.1 Test matrix

| ID | Test | Expected result |
|---|---|---|
| QA-01 | Fresh installation and upgrade on supported cPanel environment | Validated configuration; no CLI required on production host |
| QA-02 | Preprod vs Mainnet isolation | Wrong-network addresses, assets and configuration rejected |
| QA-03 | Two or more independent dApps/tenants | Correct grant and invoice separation; revoked app cannot initiate signing |
| QA-04 | Wallet creation, unlock and recovery | Valid recovery works; invalid and stolen-session scenarios fail safely |
| QA-05 | Transaction preview and signing | Signed body matches authorized intent exactly |
| QA-06 | CIP-20 metadata | Correct tag; UTF-8 byte limits; no collision or unauthorized app injection |
| QA-07 | Script/policy mapping | Reproducible hashes and verified chain deployment |
| QA-08 | Payment confirmation | Incorrect recipient/asset/amount rejected; legitimate settlement recognized |
| QA-09 | Replay, retry and concurrent settlement | One authorized economic effect and one fulfillment |
| QA-10 | Confirmation rollback and provider outage | Reversible pending state; reconciliation restored |
| QA-11 | Database recovery | Defined chain-derived state rebuilt; off-chain backups restored |
| QA-12 | Property-based / fuzz / differential evaluation | Safety invariants preserved; no unexplained evaluator discrepancy |
| QA-13 | Mobile, low-bandwidth, accessibility | Critical flow usable without avoidable network or UI failure |
| QA-14 | Security review and penetration test | No open critical/high findings for release scope |
| QA-15 | Mainnet canary | Capped genuine transactions; verified fees and receipts; operational approval |
| QA-16 | Attribution verification | Expected route visible in independent chain evidence and upstream data when available |
| QA-17 | Registry/directory package | Current upstream schema validated; no secrets in submission |
| QA-18 | Emergency response and recovery | Stop, rollback, communication and user recovery exercised |

### 9.2 Application-specific gates

Each product MUST pass applicable Section 5 requirements. Especially:

- Zonke: correct escrow payouts/refunds and dispute paths, including service outage.
- MORF: reconstruct supported on-chain credit consumption without relying exclusively on lost database state.
- CoxyUSD-Djed: economic stress testing, formal/reference-model conformance, independent audits, viable redemption and legal/capital gates.
- Pepetokids: verified supply and mint permissions, transparent distribution and responsible marketing.
- Donation DApp: beneficiary verification and exact-recipient settlement.

### 9.3 Evidence package

A release candidate MUST include a release ID, source/artifact checksums, test run IDs and results, audit sign-off, approved asset/script records, confirmed public sample transactions, deployment and rollback runbooks, known limitations, and owner acceptance. Publish only evidence suitable for public distribution.

## 10. Phased 2027 roadmap

📅 **Risk-based sequencing — proposed quarterly targets**

| Phase | Period | Focus | Exit gate |
|---|---|---|---|
| P0 | January | Inventory, upstream rules, architecture and risk decisions | G0 |
| P1 | February–March | Shared engine, attribution SDK, Preprod and audit readiness | G1–G2 |
| P2 | April–June | Lower-complexity Mainnet pilot and first submissions | G3–G5 |
| P3 | July–September | Marketplace, Zonke, events, minting and conditional meme distribution | G3–G5 per app |
| P4 | October–November | Conditional advanced DeFi and identity releases | G2–G5 per app |
| P5 | December | Reconciliation, maintenance, review and 2028 plan | G6 |

### 10.1 P0 — January: specification and inventory

- Establish product ownership and confirm which candidates are separate public applications.
- Inventory repositories, current Preprod evidence, planned production domains, dependencies and application-specific contracts.
- Create canonical attribution schema, route decision records and public application registry.
- Check current Cardano.org requirements and upstream ranking implementation, including address registry availability.
- Commission security and legal scoping; resolve CoxyUSD-Djed's design decision and contingency path.
- Approve quarterly resource allocations and Mainnet pilot risk limits.

**Deliverable:** Programme baseline v1.1, complete owner/route matrix and signed G0 decision.

### 10.2 P1 — February and March: shared foundation

| Month | Engineering activities | Acceptance |
|---|---|---|
| February | Engine stabilization, tenant and grant gates, immutable invoices, canonical assets, attribution SDK, independent chain verifier | Shared Preprod flows and negative tests pass |
| March | Recovery, reconciliation, property tests, compiler/UPLC conformance, packaging, security assessment, observability and cPanel acceptance | G1–G2 evidence, approved pilot plans |

Maintain Mainnet disabled until the applicable application passes its security gate. Preprod transactions are test evidence only; they are not leaderboard activity.

### 10.3 P2 — April to June: first production wave

| Month | Planned activity | Candidate output |
|---|---|---|
| April | Limited Mainnet rollout with capped risk; independent verification and incident drills | Coxy Wallet and Donation DApp, subject to approval |
| May | Enable verified credit and education/contest settlement; monitor recovery and reconciliation | MORF Credits, Coxy LMS, MORF Contest |
| June | Stabilize real-user journeys, publish documentation and open initial registry/directory PRs | First eligible public listings and attribution submissions; Explorer if ready |

The first production wave is selected because direct payments and service settlement can be smaller in scope than escrow and financial protocols. MORF issuance and any contest prize mechanism still need their own security/legal gates.

### 10.4 P3 — July to September: commerce and work

| Month | Planned activity | Candidate output |
|---|---|---|
| July | Direct-pay marketplace and ticketing; contract testing for escrow | Coxy Marketplace, Coxy Events |
| August | Funded milestone escrow pilot; minting policy review | Zonke Freelance & Bounty, Coxy Token Minting |
| September | Expand proven services; conditional transparent token distribution; submit next registry/listing packages | Pepetokids Meme, remaining wave-three candidates |

Prioritize real employers, freelancers, merchants, organizers and donors over speculative activity. If Zonke escrow is not approved, keep it on Preprod while other qualified products proceed.

### 10.5 P4 — October and November: advanced products

| Month | Planned activity | Candidate output |
|---|---|---|
| October | Approved DEX integration or independently audited Coxy protocol; verifiable identity pilot | Coxy DEX, Coxy Digital Identity if ready |
| November | CoxyUSD-Djed independent deployment gate or approved third-party stablecoin checkout fallback | Conditional financial protocol release; otherwise defer issuance |

CoxyUSD-Djed and any new Coxy DEX protocol are not required to launch at the expense of safety. Keep high-risk features in test environments until their evidence is complete. A third-party checkout integration is not equivalent to launching a CoxyUSD stablecoin.

### 10.6 P5 — December: verification and 2028 transition

- Compare official 30-day and annual datasets with independent Coxy transaction counts.
- Resolve label discrepancies and missing legitimate mappings with maintainers.
- Review uptime, directory eligibility, vulnerabilities, on-chain recovery and support.
- Publish a factual annual ecosystem report: what shipped, what was listed, what is tracked, and what remains conditional.
- Retire inactive or duplicative products responsibly; maintain user exits and legacy mappings.
- Approve the 2028 scale-up backlog.

### 10.7 Roadmap dependency chart

```mermaid
gantt
    title Coxy Cardano Mainnet and Leaderboard Roadmap 2027
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Shared foundation
    Inventory and architecture           :p0, 2027-01-01, 2027-01-31
    Engine and attribution SDK           :p1, 2027-02-01, 2027-03-31
    section Product waves
    First Mainnet products               :p2, 2027-04-01, 2027-06-30
    Commerce, Zonke and minting           :p3, 2027-07-01, 2027-09-30
    Conditional DeFi and identity        :p4, 2027-10-01, 2027-11-30
    section Ecosystem submissions
    Registry and directory submissions   :sub, 2027-05-01, 2027-11-30
    Reconciliation and annual review     :p5, 2027-12-01, 2027-12-31
```

Dates are planning targets, not promised approval dates. All production waves depend on applicable gates; registry and listing work may overlap product stabilization.

## 11. Official registration and submission procedure

📦 **Reproducible GitHub contribution packages**

### 11.1 Directory contribution

Revalidate the official guide [R1] at the time of submission. Current steps:

1. Confirm the app is a distinct working Mainnet product with permanent public URL and credible community evidence.
2. Fork `cardano-foundation/cardano-org` [R12], identify its current contribution branch and follow repository instructions.
3. Add a real app screenshot to `src/data/app-screenshots/` (WebP preferred, landscape, under 500 KB). Prepare a square SVG or compatible logo under `static/img/app-icons/` (recommended at least 128 × 128).
4. Append a record to `Showcases` in `src/data/apps.js`, choosing one valid category. Use verified production features only.
5. Add `statsLabel` only when it matches the actual upstream statistics label. Leave maintainer-managed fields such as `metadataLabel` and `statsNote` to maintainers.
6. Run the repository's current validation/build instructions and screenshot checks. Review the diff for accurate claims and secret leakage.
7. Open a pull request, provide publicly accessible evidence, and respond to review. Do not mark listed until merged and deployed.

**Illustrative draft listing** — replace the example domain and verify all fields before submitting:

```javascript
{
  title: "Donation DApp",
  description: "Donate to verified community campaigns using Cardano, view transparent funding records and confirm payments directly on the blockchain.",
  tagline: "Transparent Cardano donations",
  preview: require("./app-screenshots/coxy-donations.webp"),
  icon: "/img/app-icons/coxy-donations.svg",
  website: "https://donations.example.org",
  source: null,
  category: "other",
  properties: [],
  maintainerPick: false,
  // Add statsLabel only after confirming the exact upstream label.
}
```

For Coxy Wallet, include the required `walletFeatures` record with current valid values for platform, custody, type and actually shipped features. For example, `web`, `non-custodial`, `light` and approved values such as `staking` or `multi-asset` may be appropriate only after verification. The wallet-finder schema and CIP-30 claim must be validated at submission.

### 11.2 Contract, metadata and address contributions

- **Script/policy:** Select the appropriate maintained registry [R8–R10], follow its schema, add actual Mainnet hashes/policies with provenance and sample transactions. Avoid duplicate/conflicting project labels.
- **CIP-20:** Add the validated record to `data/cip20_apps.json` via PR to the ranking repository [R4], for an eligible contract-less app only.
- **CIP-10:** Follow the standard registration procedure [R5]; provide a real specification and coordinate the directory mapping with maintainers.
- **Address:** Follow `data/address_apps.json` procedures if supported; establish exclusive credential control and legitimate use.
- **Protocol-only display:** If an already tracked project is not a directory app, consider `src/data/leaderboard-unlisted.js` with the exact observed stats label, valid category, public website and logo [R2].

A script registry and a directory PR are separate changes. Only choose routes that faithfully represent the app's transaction flow.

### 11.3 Submission package layout (proposed Coxy tooling)

```text
coxy-cardano-submission/
  README.md
  manifest.json
  applications/
    coxy-donations/
      directory-entry.js
      screenshots/
      logo.svg
      attribution-route.md
      mainnet-evidence.json
      public-release-notes.md
    zonke-freelance/
      directory-entry.js
      contract-registry-draft.json
      mainnet-evidence.json
  validation/
    schema-validation.json
    evidence-checks.md
  registry-prs/
    README.md
```

The generator MUST produce drafts and validation reports; human reviewers authorize actual upstream PRs. Registry schemas differ, so generate destination-specific records rather than inventing a universal upstream format.

### 11.4 Verify publication and continued tracking

After upstream merge, inspect the public directory and statistics data, including `src/data/tx-stats.json` and `src/data/tx-stats-73epochs.json`. Verify app name, label, category, period and transaction coverage. If a recently submitted mapping is absent, wait for the next applicable completed-epoch report and investigate registry/ingestion mismatches; do not generate unnecessary transactions.

The current curation policy permits removal for inactive, unreachable or otherwise unsuitable apps [R3]. Maintain availability and accurate public content after listing.

## 12. Analytics, KPIs and genuine adoption

📊 **Measure utility, not manufactured volume**

### 12.1 Baseline

The public Cardano leaderboard displayed 546,764 identified transactions out of 943,844 total network transactions for 21 October–20 November 2026, approximately 57.9% coverage [R13]. This is a historical snapshot, not a 2027 forecast or Coxy's share.

### 12.2 Proposed internal KPI targets

Targets below are indicative planning objectives, not official requirements or guaranteed results. Establish baselines in the first pilot and adjust with product owners; never create artificial transactions to meet them.

| KPI | Q2 target | Q3 target | Q4 target |
|---|---:|---:|---:|
| Distinct eligible public Mainnet products | 3–5 | 6–9 | 8–12 |
| Eligible apps with reviewed submissions opened | 3 | 6 | 8+ |
| Eligible apps correctly attributed in upstream data | 1–3 | 3–6 | 5–8 |
| Confirmed legitimate ecosystem-unique tx per 30 days | 100–500 | 500–2,000 | 2,000–5,000 |
| Critical/high unresolved release vulnerabilities | 0 | 0 | 0 |
| Correctness of deterministic test reconciliation | 100% | 100% | 100% |
| Public app uptime target (excluding documented upstream outages only for internal SLA calculation) | 99.5% | 99.5% | 99.9% |

The target range intentionally does not demand that all fourteen candidates launch or be ranked. Read-only and feature-only products may not qualify for independent attribution. External maintainers determine listing and report timing.

### 12.3 Product indicators

| Product group | Meaningful measures |
|---|---|
| Wallet | Successful user-approved transfers, wallet recovery success, connected-app authorization reliability |
| MORF / LMS / Contest | Paid services delivered once, verified credit consumption, actual learner/participant usage |
| Marketplace / Events | Orders fulfilled, legitimate ticket sales, refunds resolved |
| Zonke | Funded jobs, completed milestones, payout reliability, dispute resolution time |
| Donation DApp | Verified campaigns, real donations, funds received by intended beneficiaries |
| Pepetokids | Eligible community distributions, real participation, transparent supply; not token price targets |
| CoxyUSD / DEX | Verified redemption/execution reliability, risk metrics, liquidity and oracle health |
| Explorer / Identity / Minting | Useful queries, proof verification or genuine asset creation, as applicable |

### 12.4 Anti-gaming controls

Prohibit self-payments used to inflate rank, wash trading, looped transfers, purposeless mint/burn cycles, duplicate labeling, microtransaction spam and ranking-driven splitting of one economic action. Batch legitimate actions when it benefits users. Distinguish QA canaries, treasury maintenance and customer transactions in internal reporting. The official metric may include some legitimate operational transactions; disclose differences rather than conceal them.

## 13. Governance, resourcing and responsibilities

👥 **Proposed accountable roles**

| Role | Responsibility |
|---|---|
| Programme lead | Scope, quarterly priorities, dependencies and go/no-go decisions |
| Product owners | User workflows, eligibility, adoption, support and acceptance per app |
| Wallet/security engineers | Custody, authorization, tenant isolation, signing and incident controls |
| Contract engineers | Plutus/Helios implementation, model invariants, deployment and provenance |
| QA / release engineering | Automated tests, reproducible builds, packaging and rollback |
| Chain/data engineer | Indexer, settlement verification, attribution mappings and analytics |
| Independent security reviewers | Threat models, audit and findings validation |
| Compliance/legal advisers | Risk-specific jurisdictional assessment |
| Ecosystem/community lead | Public docs, registry/directory PRs and maintainer communication |
| Operations lead | Monitoring, recovery, availability and user support |

Assign named owners and backups in January. Roles may be shared by a small team, but critical deployment approvals and independent audits require genuine separation of review.

### 13.1 Operating cadence

- Weekly engineering and security review.
- Monthly product, usage, cost and attribution review.
- Quarterly release gate and portfolio re-prioritization.
- Incident-driven stop/review when security, economics or correctness thresholds are breached.
- Quarterly review of upstream Cardano contribution rules and maintained registry availability.

### 13.2 Budget and resourcing

Budget separately for engineering, independent contract/wallet audits, hosting and chain-data infrastructure, Mainnet ADA for genuine fees and controlled canaries, legal review, support, documentation and adoption programmes. DEX liquidity and stablecoin collateral are separate risk-capital allocations, not normal engineering expenses.

No budget, staffing headcount or treasury capital has been supplied, so this roadmap does not invent committed amounts. Each phase requires a costed plan approved before proceeding.

## 14. Risks and dependencies

⚠️ **Portfolio risk register**

| Risk | Severity | Mitigation / decision |
|---|---|---|
| Legacy COTI DJED/SHEN wind-down | Critical | No reliance on legacy service after deadline; verify alternatives or defer issuance |
| Wallet key compromise / offline guessing | Critical | Independent audit, reviewed vault security, recovery and signing acceptance |
| Escrow or stablecoin contract flaw | Critical | Formal invariants, independent audit, capped pilot, emergency and recovery procedures |
| Incorrect token identity / forged ticker | High | Canonical policy plus asset-name identity; transaction verification |
| Oracle, collateral or liquidity failure | Critical | Economic stress tests, stale-data controls, independent analysis and approved risk limits |
| Shared-host compromise or cross-tenant leakage | High | Isolation and least privilege, scoped origins, explicit hosting threat model |
| Provider outages or chain rollback | High | Independent verification, checkpoints, fallback and tested recovery |
| Attribution misclassification or spoofed tags | High | Script-first mapping, collision tests, public-tag limitation and discrepancy reports |
| Incorrect duplicate listings | Medium | Distinct-product eligibility assessment; consolidate features |
| Upstream schema/rules change | Medium | Revalidate before PRs; avoid relying on stale examples |
| Low genuine adoption | High | Real customer pilots, feedback and product utility; never manufacture volume |
| Legal or consumer protection constraints | High | Qualified review per product and region before rollout |
| Resource constraints / overlapping projects | High | Shared foundation, phased priorities, defer high-risk launches |
| External PR rejection or delayed reporting | Medium | Accurate evidence, maintainer communication and realistic scheduling |

Severity is a planning assessment, not a measured probability. Update the register at each gate.

## 15. Release gates and definition of done

🚦 **Formal go/no-go framework**

| Gate | Mandatory exit criteria |
|---|---|
| G0 — Scope approved | Owner, product utility, route, dependencies, legal/security risk and budget recorded |
| G1 — Preprod accepted | Functional end-to-end, negative, property-based and recovery tests pass |
| G2 — Security approved | Applicable independent review, no unresolved critical/high findings, threat model, operating and legal approvals |
| G3 — Mainnet pilot accepted | Network controls validated, capped genuine transactions independently confirmed, rollback/incident plan exercised |
| G4 — Public submission ready | Stable domain, working real product, support/docs, verified evidence, accurate public listing package |
| G5 — Upstream tracking verified | Applicable mapping merged; matching statistics observed and reconciled, or documented directory-only status |
| G6 — Sustained operation | Availability, security, community support, reporting and maintenance cadence met |

G4 may be reached before G5 because public directory submission and attribution contributions proceed independently. For directory-only projects, G5 means documented non-applicability of tracking, not invented transactions. An approved G2 must precede any real-funds pilot.

### 15.1 Application release checklist

- [ ] Canonical application identity and responsible owner approved.
- [ ] Mainnet domain, network configuration and release package verified.
- [ ] Security, legal and application-specific gates accepted.
- [ ] Independent chain settlement and failure handling demonstrated.
- [ ] Genuine user workflows and support documentation operational.
- [ ] Eligible attribution route selected and verified.
- [ ] Actual Mainnet policy/script/address evidence captured where relevant.
- [ ] Public metadata contains no private or unnecessary personal data.
- [ ] Registry and directory submissions accurately reflect production features.
- [ ] Maintainer decisions recorded, including rejection or required corrections.
- [ ] Official statistics verified when applicable; discrepancies tracked.
- [ ] Maintenance and recovery ownership assigned.

**Definition of done:** A Mainnet application is secure within its approved scope, functional, supportable, and accurately discoverable. Leaderboard success means genuine eligible transactions are independently observed in the official data, not merely that a PR was opened.

## 16. Initial implementation backlog

⚙️ **Recommended first milestone: Coxy Mainnet Attribution Foundation v1.0**

The milestone name is a proposed programme label, not a claim that the existing wallet engine has changed version.

| Priority | ID | Deliverable | Acceptance |
|---|---|---|---|
| P0 | ATTR-001 | Application and network registry schema | Unique IDs, validated routes, no secret export |
| P0 | ATTR-002 | Authenticated tenant-to-app binding | Forged or revoked app cannot build attributed intent |
| P0 | ATTR-003 | CIP-20 encoder and validator | Byte limits, exact matching, signed metadata integrity |
| P0 | ATTR-004 | Script/policy provenance registry | Reproducible hashes; network-qualified records |
| P0 | PAY-001 | Immutable invoice and idempotent settlement | Replay and duplicate fulfillment fail |
| P0 | SEC-001 | Mainnet wallet security assessment | Independent findings closed for pilot scope |
| P0 | CHAIN-001 | Independent confirmation and rollback-aware reconciliation | Correct settlement, recovery and re-index tests |
| P0 | RISK-001 | CoxyUSD-Djed post-wind-down decision | Documented safe integration, independent research or deferral |
| P1 | ATTR-005 | Dedicated-address support where eligible | Exclusive control evidence; no shared address registration |
| P1 | QA-001 | Cross-app automated acceptance suite | Two or more isolated tenants, positive/negative cases |
| P1 | PACK-001 | GitHub contribution draft generator | Current upstream schema checks and public-only package |
| P1 | MET-001 | Analytics and attribution reconciliation | Distinct transaction counts and discrepancy reports |
| P1 | APP-001 | Donation and wallet Preprod integration | End-to-end payment and recovery evidence |
| P1 | APP-002 | MORF and education/contest integration | Verified credit consumption and fulfillment |
| P2 | APP-003 | Zonke escrow research and contract model | State machine, invariants and dispute design |
| P2 | APP-004 | Pepetokids distribution and supply specification | Verified token policy, utility and risk disclosures |
| P2 | APP-005 | Advanced DeFi/identity architecture | Risk decisions and independent review plan |

**Immediate action in January:** begin with ATTR-001, ATTR-002, SEC-001, PAY-001 and RISK-001. Do not implement a leaderboard tag before defining which application legitimately owns the associated activity.

## 17. Glossary of terms

📚 **Common terminology**

| Term | Meaning |
|---|---|
| ADA | Cardano's native currency, used for transfers and network fees |
| Asset ID | Native token identity derived from minting policy ID and asset-name bytes |
| Attribution | Mapping an on-chain transaction to a project or standard using supported evidence |
| Auxiliary data | Additional transaction data, including metadata, committed by the signed transaction body |
| Canonical registry | Authoritative versioned mapping of Coxy application identities and approved evidence |
| Cardano Apps Directory | Curated public collection of eligible Cardano applications |
| Cardano Transaction Leaderboard | Periodic public ranking of identifiable on-chain project and standard activity |
| CIP | Cardano Improvement Proposal |
| CIP-8 | Cardano message-signing specification |
| CIP-10 | Transaction metadata label registry |
| CIP-20 | Transaction message/comment metadata standard, using label 674 |
| CIP-30 | Browser dApp–wallet bridge specification |
| CIP-25 / CIP-26 | Standards relating to media-token and off-chain token metadata respectively |
| Collateral | Value at risk or committed for protocol obligations; in Plutus transactions, designated inputs cover script-validation failure under ledger rules |
| Confirmation | Observation of a transaction on-chain with subsequent blocks; not absolute finality |
| cPanel | Web-hosting administration environment |
| DApp | Decentralized application or application interacting with blockchain infrastructure |
| db-sync | Cardano component that indexes chain data into a relational database |
| DEX | Decentralized exchange |
| Djed | Crypto-backed, algorithmic stablecoin design; distinguish the design from any specific deployed service |
| DJED / SHEN | Stablecoin and reserve-coin assets associated with the legacy COTI Cardano implementation |
| DRep | Delegated representative in Cardano governance |
| EUTxO | Extended unspent transaction output model supporting programmable spending conditions |
| Epoch | Cardano reporting/consensus period, approximately five days under current Mainnet parameters |
| Escrow | Funds locked under agreed conditions until authorized settlement or refund |
| Idempotency | Property ensuring a repeated operation does not create additional unintended economic effects |
| Indexer | System deriving queryable records from blockchain data |
| Mainnet | Production Cardano network with real-value assets |
| Metadata label | Numeric key identifying a transaction metadata format |
| Minting policy | Rules controlling creation or destruction of a native asset |
| MORF | Proposed ecosystem service-credit asset; identity must be verified by network and full asset ID |
| Non-custodial | Custody arrangement in which the user, not a third party, controls signing keys |
| Oracle | Mechanism supplying external data, such as market prices, to a protocol |
| Passkey | Public-key authentication credential generally implemented using WebAuthn |
| Policy ID | Hash identifying a Cardano native-asset minting policy |
| Preprod | Cardano test network used for acceptance without production-value assets |
| PR | GitHub pull request proposing changes for review |
| Property-based testing | Automated generation of test cases to check general system invariants |
| Reconciliation | Verification and alignment of application state with authoritative settlement evidence |
| Reserve ratio | Relationship between reserve value and stablecoin liabilities, defined by a protocol's model |
| Rollback | Reversal of recent observed chain state or application release to an earlier valid state |
| Script hash | Identifier derived from a serialized Cardano script |
| `statsLabel` | Directory field mapping an app to the exact label in upstream statistics |
| Stablecoin | Asset designed to track a target value; stability and redemption are not guaranteed |
| Tenant | Isolated application, merchant or organization using shared Coxy infrastructure |
| UPLC | Untyped Plutus Core, evaluated by Cardano's script execution machinery |
| UTxO | Unspent transaction output available for spending subject to its conditions |
| Wallet grant | Authorized, scoped permission for a connected application; not blanket approval to sign |

## 18. References

🔍 **Primary documentation and implementation references**

Reference review date: **26 November 2026**. Recheck maintained sources, schemas, branches and policies before each 2027 submission. External documentation is cited to distinguish official requirements from proposed Coxy design.

| Ref | Resource | Purpose |
|---|---|---|
| R1 | [Cardano — Add your Application](https://cardano.org/docs/get-involved/add-app/) | Directory eligibility, submission paths, categories and wallet schema |
| R2 | [Cardano — Transaction Rankings](https://cardano.org/docs/get-involved/tx-rankings/) | Attribution methodology, reporting windows and presentation |
| R3 | [Cardano — Apps curation policy](https://cardano.org/docs/get-involved/apps-curation-policy/) | Continued listing eligibility |
| R4 | [Cardano Foundation — tx-leaderboard-script](https://github.com/cardano-foundation/tx-leaderboard-script) | Ranking implementation, contract sources, CIP-20 and exclusive-address registration |
| R5 | [CIP-10 — Transaction Metadata Label Registry](https://cips.cardano.org/cip/CIP-0010) and [registry file](https://github.com/cardano-foundation/CIPs/blob/master/CIP-0010/registry.json) | Registered metadata standards |
| R6 | [CIP-20 — Transaction message/comment metadata](https://cips.cardano.org/cip/CIP-0020) | Public message format and constraints |
| R7 | [CIP-30 — Cardano dApp-Wallet Web Bridge](https://cips.cardano.org/cip/CIP-0030) | Wallet interoperability |
| R8 | [CRFA off-chain data registry](https://github.com/mezuny/crfa-offchain-data-registry) | Contract attribution |
| R9 | [StricaHQ Cardano contracts registry](https://github.com/StricaHQ/cardano-contracts-registry) | Contract attribution |
| R10 | [Eternl Cardano registry](https://github.com/Tastenkunst/eternl-cardano-registry) | Contract attribution |
| R11 | [CIP-8 — Message Signing](https://cips.cardano.org/cip/CIP-0008) | Proof-of-control signing |
| R12 | [Cardano Foundation — cardano-org](https://github.com/cardano-foundation/cardano-org) | Directory data and contribution repository |
| R13 | [Cardano Transaction Leaderboard](https://cardano.org/apps/leaderboard/) | Official published usage data; November 2026 snapshot |
| R14 | [Cardano Applications Directory](https://cardano.org/apps/) | Public directory and examples |
| R15 | [COTI official announcement channel](https://t.me/s/cotichannel) and [COTI Official's wind-down announcement](https://www.binance.com/en/square/post/389606181045823) | November 2026 DJED/SHEN service wind-down scheduled for 31 December 2026 |
| R16 | [Zahnentferner et al., Djed: A Formally Verified Crypto-Backed Pegged Algorithmic Stablecoin](https://eprint.iacr.org/2021/1069) | Original Djed research design; not a deployment guarantee |
| R17 | [Cardano — Djed glossary](https://cardano.org/glossary/djed/) | General description of the Djed model |
