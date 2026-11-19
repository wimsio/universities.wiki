## Evidence-Based Research and Product Blueprint for Secure, Accessible Multichain Wallets

> **Publication edition:** 19 November 2026  
> **Audience:** Wallet developers, researchers, cybersecurity practitioners, blockchain educators, website owners, and product teams.  
> **Scope:** Non-custodial, browser-accessible, mobile-first, and optionally self-hosted wallet applications.  
> **Research status:** This is a research synthesis and recommended development blueprint. It is not a claim that the described features have been implemented, independently audited, or certified.


### Abstract

A next-generation multichain wallet should make secure asset management, payments, application connectivity, recovery, governance, and digital identity easier to understand and use. This report synthesizes current adoption estimates, wallet-security literature, relevant technical standards, and practical product-design principles. It distinguishes user needs supported by external research from proposed product hypotheses that require testing. The resulting architecture places local key protection, explicit authorization, verifiable transaction outcomes, network-specific capabilities, and trustworthy recovery ahead of more speculative features. Artificial intelligence, advanced DeFi services, programmable assets, digital credentials, and privacy controls remain valuable optional layers, but they must not weaken the security of everyday transactions.

### Keywords

Blockchain wallets; multichain interoperability; non-custodial custody; account recovery; wallet security; dApp permissions; Cardano; EVM; transaction simulation; WebAuthn; artificial intelligence; verifiable credentials; governance; self-hosted deployment.


<a id="table-of-contents"></a>

## 📑 Table of Contents

1. [🧭 Executive Summary](#section-1)
2. [🎯 Aim and Research Questions](#section-2)
3. [📊 Research Findings and Evidence Quality](#section-3)
4. [👥 Target Users and Unmet Needs](#section-4)
5. [🧩 Recommended Feature Hierarchy](#section-5)
6. [🏛️ Architecture and Independent Trust Boundaries](#section-6)
7. [🌐 Multichain Compatibility and Capability Management](#section-7)
8. [🔐 Key Protection, Authentication and Recovery](#section-8)
9. [🛡️ Live Cybersecurity Protection](#section-9)
10. [🤖 Responsible AI Wallet Copilot](#section-10)
11. [🪪 Digital Identity, Governance and Privacy](#section-11)
12. [🖥️ Self-Hosted Website Deployment](#section-12)
13. [⚖️ Regulation, Governance and User Protection](#section-13)
14. [🗺️ Phased Development Roadmap and Release Gates](#section-14)
15. [📈 User Research, Metrics and Testable Hypotheses](#section-15)
16. [📚 Glossary of Blockchain and Wallet Terms](#section-16)
17. [✅ Conclusion](#section-17)
18. [📋 Implementation and Acceptance Checklist](#section-18)
19. [🔗 References and Further Reading](#section-19)

**Detailed navigation:** [Feature tiers](#section-5) · [Architecture](#section-6) · [Blockchain compatibility](#section-7) · [Recovery](#section-8) · [Cybersecurity](#section-9) · [AI](#section-10) · [Identity and governance](#section-11) · [Roadmap](#section-14) · [Glossary](#section-16) · [Release checklist](#section-18).


<a id="section-1"></a>

## 1. 🧭 Executive Summary

A successful next-generation wallet must make everyday transactions easy **without turning key custody, recovery or signing into an opaque process**. The most durable user needs are (1) safe access and recovery, (2) understandable payments, (3) reliable network-specific transactions, (4) clear dApp permissions, (5) timely fraud warnings, and (6) trustworthy support and education. Multichain aggregation, AI, digital identity, bridging and programmable assets can differentiate a wallet, but should build on these foundations rather than obscure them.

This blueprint recommends a **security-first, capability-based architecture**: one consistent user interface; distinct signing and dApp trust boundaries; independent blockchain adapters; explicit consent; verifiable transaction previews; and measurable launch gates. It also treats claims of feature demand as hypotheses to test with users rather than as facts proved solely by market growth.

<a id="section-2"></a>

## 2. 🎯 Aim and Research Questions

### 2.1. Aim

**Aim:** To define an evidence-informed, testable product strategy for a non-custodial multichain wallet that balances accessibility, asset protection, interoperability, privacy and practical deployment constraints.

### 2.2. Research Questions

**Research questions:**
1. Which wallet problems recur across beginners, everyday users, developers and organizations?
2. Which protections reduce plausible losses before a signature is issued or a transaction is broadcast?
3. Which functions can be unified across chains, and which must remain network-specific?
4. How can AI improve comprehension and risk detection without becoming a custodian or autonomous signer?
5. What architectural, legal and operational constraints affect adoption on self-hosted websites?
6. Which tests and outcome metrics would validate demand and readiness for a production release?

### 2.3. Methodology and Limitations

**Method and limitation:** This is a targeted synthesis of primary market research, security studies, standards and regulator documentation available by 19 November 2026. It is **not** a new systematic literature review, independent security audit, user survey or claim that every feature has verified customer demand. Product priorities and targets below are proposed hypotheses.

### 2.4. Scope of Claims and Evidence Categories

This report distinguishes **external evidence** (market estimates, published research, official specifications, and regulator guidance) from **product recommendations** (architecture and features proposed for future implementation). It also distinguishes **implemented behavior** from **proposed acceptance criteria**. No proposed safeguard should be advertised as operational until tests and deployment evidence confirm it.

<a id="section-3"></a>

## 3. 📊 Research Findings and Evidence Quality

### 3.1. Evidence Matrix

| Finding | Evidence and interpretation | Confidence |
|---|---|---|
| Crypto ownership is sizable and growing. | Crypto.com estimated 741 million owners in December 2025 and 774 million in June 2026. These are modeled ownership estimates, not wallet-install counts. [[1]](#ref-1) | High confidence in reported estimate; modeling uncertainty remains |
| Active participation is much smaller than ownership. | a16z estimated 40-70 million monthly active *crypto users* in its 2025 report; this must not be relabeled as monthly mobile-wallet users. Dates and methods differ from Crypto.com's figures. [[2]](#ref-2) | Moderate: modeled, non-identical populations |
| Personal-key compromise is economically material. | Chainalysis estimated 158,000 personal-wallet compromise incidents, at least 80,000 victims and $713 million stolen in 2025. Estimates are a lower bound. [[3]](#ref-3) | High confidence in what the source reported, not exhaustive coverage |
| Consumer wallets expose metadata as well as funds. | A 2026 study of 85 browser-extension wallets identified address linkage, inconsistent revocation and cross-origin tracking risks. Results should not be generalized mechanically to every tab-based wallet. [[4]](#ref-4) | Strong for studied extensions |
| Wallet security risks span multiple layers. | A 2023 ACM Computing Surveys review organized wallet threats across memory/storage, OS, software, network, protocol and other layers, identifying a countermeasure adoption gap. [[5]](#ref-5) | Strong literature synthesis; older than recent product standards |
| User acceptance depends on trust and usability, but effects vary. | A 2024 study of 423 respondents investigated security, privacy and technology awareness; some measures and interpretations are mixed. It does not establish that privacy always drives adoption. [[6]](#ref-6) | Limited external validity |

### 3.2. Interpretation

**Interpretation:** Ownership growth and theft statistics justify research investment; they do **not** demonstrate that any single proposed feature will improve retention or eliminate risk. That requires user and product testing.

<a id="section-4"></a>

## 4. 👥 Target Users and Unmet Needs

### 4.1. Core Audience Segments

| Segment | Primary job to be done | Design response |
|---|---|---|
| First-time and mobile-first users | Create, fund, recover and use a wallet without getting lost | Guided onboarding; clear network labels; plain-language send/receive; accessible recovery education |
| Everyday payment users | Pay merchants and contacts confidently | Address verification; fee and finality display; invoice status; payment history; stablecoin support where available |
| DeFi, staking and NFT users | Interact with protocols without unexpected asset movement | Simulated transaction effects, approvals management on applicable chains, risk warnings, staking and asset metadata |
| Developers and website owners | Integrate a wallet without handling user keys | Stable SDKs, documented origin permissions, explicit error codes, testnets and reproducible installer |
| Educational, community and governance users | Issue credentials, verify participation, vote and learn | Selective-disclosure credentials, governance interfaces, anti-Sybil integrations and embedded tutorials |

### 4.2. Accessibility and Local Context

Research should separately test novice and expert flows, low-bandwidth mobile devices, accessibility needs, and local payment preferences. A feature attractive to experienced DeFi users may increase cognitive load for beginners.

<a id="section-5"></a>

## 5. 🧩 Recommended Feature Hierarchy

### 5.1. Tier 0 — Essential Security and Reliability

- **Custody and recovery clarity:** Explicitly state who controls signing keys. No server-held plaintext wallet seeds. Support verified, encrypted backups and tested device-loss recovery paths. Email can recover an *account login*, but cannot by itself reconstruct an unrecoverable non-custodial signing key.
- **Safe transaction lifecycle:** Validate chain, recipient, token identity, amount, fees, change, destination tags/memos where applicable, signing request and broadcast status. Separate build, review, sign, submit and confirm steps.
- **Granular dApp permissions:** Default-deny access; isolate site origins; grant by dApp, account, chain and capability; revoke on demand; confirm each signature. Disconnect must revoke server-side authorization when a server-issued grant exists.
- **Operational resilience:** Network/provider fallbacks, idempotent submission, reliable confirmation tracking, recovery from partial failures, understandable error messages and security patch delivery.
- **Accessible UX:** Mobile-first design, keyboard/screen-reader support, transparent pending states, plain-language security guidance and easy address verification.

### 5.2. Tier 1 — Everyday Utility and Protection

- **Unified portfolio:** The wallet should present per-chain balances, asset provenance, historical pricing caveats, and independently verified token metadata in one understandable view.
- **Native assets and stablecoins:** The wallet should allow native-token and stablecoin transfers on supported networks and should offer an address book that requires explicit confirmation of resolved recipient names.
- **Transaction preflight:** The wallet should simulate or semantically evaluate a transaction where chain rules and tooling permit, while explicitly showing uncertainty rather than promising exact outcomes.
- **Threat intelligence:** The wallet should consult maintained fraud-domain and suspicious-contract information with clear source provenance, update schedules, and a process for reviewing false-positive classifications.
- **Merchant checkout:** A merchant integration should independently validate the network, recipient, amount, transaction confirmation status, and duplicate-order handling before accepting payment.
- **Staking and governance:** The wallet should expose native staking and governance capabilities where supported, with clear explanations of delegation, rewards, lockups, voting eligibility, and risks.

### 5.3. Tier 2 — Advanced and Differentiating Capabilities

- **DEX and bridging:** Advanced users may compare DEX routes and optional cross-chain bridges only after receiving clear fee, liquidity, contract, counterparty, and settlement-risk disclosures.
- **Account abstraction:** The wallet may support programmable accounts and gas sponsorship on compatible EVM deployments. It must not promise gasless execution on every blockchain because underlying execution costs always exist and are paid by somebody.
- **Approval management:** The wallet should help users inspect and revoke EVM allowances or permits where applicable, while providing different, chain-specific permission mechanisms on non-EVM networks.
- **Digital identity:** The wallet may support encrypted verifiable credentials, proof-based eligibility checks, and optional identity integrations without assuming that credentials automatically prove unique personhood.
- **AI assistance:** The wallet may provide plain-language explanations, risk prioritization, and route comparisons, but deterministic transaction authorization must remain authoritative.
- **External signing:** Advanced deployments may integrate Ledger or Trezor hardware devices, or independently reviewed threshold-signing arrangements, while clearly documenting compatibility, recovery and trust assumptions.

**Priority rule:** Do not expose a Tier 2 transaction path until its Tier 0 signing, permission, recovery and failure-handling controls are demonstrably reliable.

### 5.4. Feature Prioritization Principle

The priority tiers are intended to limit deployment risk, not to exclude innovation. A feature can be promoted to an earlier phase when user research, network support, and security evidence justify that change. Conversely, any capability that handles more sensitive funds, requests broader permissions, or adds third-party trust should undergo a proportionately stronger review.

<a id="section-6"></a>

## 6. 🏛️ Architecture and Independent Trust Boundaries

### 6.1. Reference Trust-Boundary Architecture

```text
Website / dApp (untrusted origin)
    |
    | explicit connection request; origin, chain and capability checks
    v
Permission and session service (no plaintext signing keys)
    |
    | short-lived, scoped authorization; replay protection
    v
Dedicated wallet application (separate HTTPS browser origin)
    |-- Authentication and trusted-device control
    |-- Encrypted local key vault and backup/recovery module
    |-- Transaction interpreter and human approval screen
    |-- Policy/risk engine (rules first, AI advisory)
    |-- Chain-specific transaction and signing adapters
    |
    v
Independent RPC/indexer providers -> blockchain networks
```

### 6.2. Threat and Trust Model

**Trust model:** Website JavaScript and dApp input are adversarial. The wallet's signing origin validates each request independently. The application server can manage permissions, configurations and public transaction data but must not become an unintended key custodian. A separate subdomain provides a browser same-origin boundary, **not** independent operating-system isolation when both apps share a hosting account. A compromised wallet web server can still deliver malicious signing code; therefore deploy integrity, strict CSP, dependency review and change control are essential.

### 6.3. Modular Service Boundaries

**Recommended modules:** `vault`, `device_auth`, `recovery`, `permissions`, `transaction_intents`, `chain_adapters`, `risk_rules`, `simulation`, `portfolio`, `merchant_receipts`, `identity`, `audit_and_diagnostics`, and optional `ai_assistant`. Modules should communicate through versioned, validated interfaces and fail closed for signing.

<a id="section-7"></a>

## 7. 🌐 Multichain Compatibility and Capability Management

### 7.1. Network Capability Matrix

| Blockchain family | Core implementation concerns | Optional features or standards |
|---|---|---|
| Cardano | eUTxO selection; multi-assets; minimum ADA; change; collateral; staking keys; certificates; Preprod/Mainnet separation | CIP-30 dApp bridge; CIP-95 governance extension; CIP-113 programmable assets subject to implementation support [[10]](#ref-10) [[11]](#ref-11) |
| Ethereum and other EVM networks | Nonces, gas estimation, EIP-155 chain IDs, ERC-20/NFT allowances, typed-data signing, token decimals | EIP-1193 provider; EIP-6963 discovery; ERC-4337 and EIP-7702 where available [[8]](#ref-8)[[9]](#ref-9) |
| Bitcoin and related UTxO networks | Coin selection, change, fee rates, address formats, confirmation/reorg policy; chain-specific signing formats | PSBT where supported; hardware signers [[16]](#ref-16) |
| Solana | Versioned transactions, recent blockhash expiry, compute budgets, SPL-token account and program interactions | Transaction simulation and wallet-standard compatibility [[17]](#ref-17) |
| XRP Ledger | Sequence numbers, account reserves, destination tags, issued assets and trust lines | Payment and token flows under XRPL rules [[18]](#ref-18) |
| TRON | Resource/bandwidth/energy accounting, TRC-20 contracts and address checks | Chain-specific staking and delegation [[19]](#ref-19) |
| Privacy-focused networks, including Midnight | Proof-generation dependencies, network support, viewing/disclosure keys, metadata controls and wallet compatibility | Selective disclosure and private contract interactions only where supported |

### 7.2. Capability Manifests and Explicit Consent

Each adapter should expose a **capability manifest** rather than a universal promise: `read_balance`, `send_native`, `send_token`, `sign_message`, `stake`, `mint`, `simulate`, `bridge`, `smart_account`, `governance`, `private_transfer`. The interface must surface `unsupported`, `testnet_only`, `experimental` and `production_verified` distinctly. A 10-network menu is a navigation feature, not proof of ten fully secure transaction implementations.

Automatic network detection can suggest the correct chain, but **network changes and high-impact signing must be visible and consented to**. Cross-chain bridging is never simply a native same-chain transfer.

### 7.3. Interoperability Standards and Realistic Claims

Where available, the wallet should adopt established standards rather than inventing incompatible connection APIs. For example, Cardano supports web wallet interaction through CIP-30 and governance-oriented extension interfaces through CIP-95, whereas Ethereum applications commonly use EIP-1193 providers and EIP-6963 discovery. Standards must be assessed per chain and per wallet implementation because naming a standard does not establish complete compatibility. [[8]](#ref-8) [[9]](#ref-9) [[10]](#ref-10)

<a id="section-8"></a>

## 8. 🔐 Key Protection, Authentication and Recovery

### 8.1. Local Unlock and PIN Protection

**Seven-character PIN or similar local unlock:** A short secret may be a usability feature when used to activate a device-bound authenticator with retry limits. It should not be the only defense for an encrypted seed that an attacker can copy and brute-force offline. Prefer a layered design: dedicated origin; secure device key when available; strong, memory-hard encryption/KDF parameters; rate limiting; session expiration; and step-up approval for sensitive actions. Never assume browser Web Crypto keys are guaranteed hardware-backed. NIST provides distinct guidance for local activation secrets and ordinary passwords. [[7]](#ref-7)

### 8.2. Passkeys and Phishing-Resistant Authentication

**Passkeys:** Use WebAuthn for phishing-resistant account authentication where possible, but do not equate a WebAuthn login assertion with a blockchain transaction signature or backup of a blockchain secret. Provide accessible non-passkey fallback paths that do not silently lower security. [[12]](#ref-12)

### 8.3. Recovery Models

**Recovery choices must disclose trade-offs:**
1. **Offline recovery phrase:** The user retains independent recovery control, but losing or exposing the phrase can permanently lose or compromise the wallet.
2. **Encrypted recovery backup:** An encrypted backup can support restoration when protected by a sufficiently strong recovery factor, durable storage, and an independently validated restore process.
3. **Multi-device or threshold recovery:** Multiple devices or approved recovery participants can share recovery authority where the mechanism has been independently reviewed and the reliance on helpers and providers is disclosed.

A recovery flow needs a **clean-device restore acceptance test** before it is represented as reliable. Do not request or log PINs, seed phrases, private keys, recovery codes or decrypted backups in customer support, diagnostic endpoints or analytics.

<a id="section-9"></a>

## 9. 🛡️ Live Cybersecurity Protection

### 9.1. Principal Threats

**Threat model:** phishing websites; malicious dApps and token contracts; misleading approvals; browser XSS; server and supply-chain compromise; clipboard/address substitution; malicious RPCs; fake balances; replayed requests; session theft; device loss; weak recovery; and bridge/operator failure.

### 9.2. Prevention, Signing and Reconciliation Controls

**Layered controls:**
- **Before connecting:** validate HTTPS origins and redirects; display the exact relying dApp; ask permission only for necessary accounts and capabilities.
- **Before signing:** decode known transaction formats; show net asset movements, recipients, approvals, fees, network and contract interactions; identify unknown/unverified details; prevent blind-signing where possible.
- **During policy evaluation:** run deterministic allow/deny rules first, then simulation and risk feeds as advisory evidence. A missing simulator or stale feed must not be displayed as a clean result.
- **Before broadcast:** confirm signing intent and network; prevent duplicate submissions with idempotency tokens and transaction hash reconciliation.
- **After broadcast:** independently monitor confirmation, reorgs, failure and merchant acceptance; make pending/final states explicit.
- **Ongoing:** permissions inventory, approval revocation where supported, dependency vulnerability scanning, audit logs without secrets and incident-response procedures.

### 9.3. Limits of Transaction Simulation

**Simulation limitation:** EVM call simulation, Cardano transaction evaluation and other preflight tools can fail to predict changes in mempool ordering, on-chain state, external contracts or MEV. Product language should say **"estimated effects"**, **"simulation unavailable"** or **"unable to verify"**, not promise exact future balance changes.

<a id="section-10"></a>

## 10. 🤖 Responsible AI Wallet Copilot

AI is valuable for *explanation and prioritization*, not for custody or unchecked execution.

### 10.1. Allowed Advisory Functions

**Approved functions:** explain transactions in plain language; explain fees, outputs and permissions; answer educational questions; compare explicitly supplied swap routes; summarize warnings; and suggest manual checks when risk is ambiguous.

### 10.2. Safety, Privacy and Execution Boundaries

**Boundaries:** AI must not autonomously sign, broadcast, approve token allowances, recover secrets or change the target recipient. It may not override deterministic security policy. Model inputs should minimize addresses and behavioral history; user-sensitive information must not be sent to third-party models without meaningful consent. Treat dApp text, NFT metadata and websites as untrusted prompt-injection sources, consistent with OWASP guidance for LLM applications. [[21]](#ref-21) All generated summaries must be grounded in decoded transaction facts, with a "can't determine" state when decoding fails.

### 10.3. Evaluation and Quality Assurance

**Evaluation:** measure false negatives/positives against labeled malicious and benign requests, hallucinated transaction claims, latency on low-end mobile devices, privacy exposure and the user's comprehension after reviewing a warning.

<a id="section-11"></a>

## 11. 🪪 Digital Identity, Governance and Privacy

Use **W3C Verifiable Credentials Data Model 2.0** for interoperable issuer-holder-verifier credentials and DID standards when appropriate. Credentials may be held encrypted off-chain; an issuer's signature proves an assertion originated with that issuer, **not** that the underlying claim is true. [[13]](#ref-13)

Selective disclosure can reduce data shared for age, education, membership or eligibility verification, but zero-knowledge proof systems require compatible credential formats, trusted issuer policy and audited proving/verifying circuits. DIDs and non-transferable/Soulbound tokens do **not** by themselves establish one-person-one-vote. Anti-Sybil protection may require independent attestations, issuer uniqueness policies, privacy-aware deduplication, eligibility rules and a documented dispute process.

Privacy defaults should minimize address exposure, avoid unnecessary cross-site identifiers, enforce real permission revocation and separate receiving addresses/accounts where useful. Privacy-preserving RPC services and relays can reduce some IP correlation, but do not create guaranteed anonymity.

### 11.1. Credential Issuance and Verification

A useful digital identity flow should identify the issuer, holder, verifier, claim, expiration, revocation status, and disclosure policy. Wallet interfaces should let users review exactly which information will be shared and should avoid writing sensitive credential content directly onto public ledgers. W3C Verifiable Credentials Data Model 2.0 offers a standard vocabulary for interoperable claims, while the DID Core specification defines applicable identifier concepts. [[13]](#ref-13) [[22]](#ref-22)

### 11.2. Governance and Non-Transferable Credentials

Where the network supports it, a governance module can display proposals, verify participation eligibility, enable vote submission, and track confirmation of votes or delegation actions. Cardano DRep delegation should be represented separately from stake-pool delegation because their purposes and consequences differ. In every case, the interface must explain whether delegation transfers voting power, whether the user retains control of funds, and what on-chain certificates or fees apply.

<a id="section-12"></a>

## 12. 🖥️ Self-Hosted Website Deployment

For a shared-hosting target such as cPanel with PHP, JavaScript and MySQL, prefer a **reproducible browser installer** with no shell requirement for end users. Perform preflight checks on HTTPS, cryptography, secure random generation, directory permissions, session isolation, database configuration, required PHP features and outbound RPC connectivity. When native extensions are absent, only use independently reviewed compatibility libraries and documented fallbacks.

Require one-time installation activation, a dedicated wallet origin, per-site domain registration, origin-bound short-lived grants, locked-down private files and clearly scoped administration. Package pinned dependencies, a manifest/checksums, upgrade migrations, rollback procedure, diagnostics and a reproducible source archive.

**Critical limitation:** shared hosting may not provide security against a compromised hosting account, control-panel administrator or the wallet web origin. Do not describe such deployments as equivalent to hardware or OS-isolated signing. Higher-value deployments should offer external hardware signing or stronger isolation and transparent risk notices.

### 12.1. Minimum Installer Security Requirements

A deployment wizard should check server runtime versions, HTTPS configuration, secure random number generation, cryptographic backends, directory protections, database access boundaries, and availability of required network providers before enabling wallet functions. It should write diagnostic results without displaying sensitive secrets. An installation should refuse to enable signing when essential cryptographic or origin-isolation prerequisites are missing.

<a id="section-13"></a>

## 13. ⚖️ Regulation, Governance and User Protection

Being non-custodial does not automatically resolve all regulatory questions. Obligations depend on actual activities, counterparties, jurisdiction and whether the operator provides custody, exchange, financial advice, intermediary services or fiat rails. In South Africa, the FSCA regulates specified crypto-asset services; the FIC Travel Rule entered into force for relevant crypto-asset service providers on 30 April 2025. These requirements must be assessed for relevant services, without assuming that a purely self-hosted software publisher is automatically a CASP. [[14]](#ref-14)

Separate the baseline wallet product from regulated third-party ramps and high-risk financial products. Require provider due diligence, fee disclosures, incident handling, privacy notices, consumer redress paths, and a jurisdiction-by-jurisdiction legal review before enabling such services. Do not represent staking yield as guaranteed, a stablecoin peg as risk-free, or wallet balances as deposit-insured.

### 13.1. Regulatory Assessment Must Follow Actual Service Activities

Different operators may have different obligations depending on whether they merely publish self-hostable wallet software, handle customer assets, provide intermediary services, or operate exchange and fiat-payment functions. A regulatory review should therefore identify the legal entity, jurisdiction, actual data flows, custody model, and outsourced service providers before drawing conclusions.

<a id="section-14"></a>

## 14. 🗺️ Phased Development Roadmap and Release Gates

### 14.1. Implementation Phases

The following milestones are recommended development stages rather than claims that the corresponding features have already passed testing.

| Phase | Deliverables | Exit criteria (proposed, not achieved) |
|---|---|---|
| P0 - Security foundation | Vault, unlock, backup/restore, origin isolation, permissions, safe installer | Clean-device recovery test passes; no secrets appear in server logs; replay/CSRF/XSS and signing-policy tests pass; key storage reviewed |
| P1 - Everyday wallet | Read balances, native/token sends, contacts, accurate fees, transaction history and confirmation | Testnet end-to-end payment cases, insufficient-funds and failure recovery pass; per-chain capability documentation complete |
| P2 - dApp and merchant integration | SDK, consent/revocation, secure redirects, merchant receipts | Two independent apps/tenants demonstrate isolation; wrong-origin signing blocked; disconnect revokes grants; merchant independently validates recipient, amount and finality |
| P3 - Network depth | Cardano staking/governance/native assets; selected EVM, BTC, Solana, XRP and TRON adapters | Each advertised action has testnet success, negative tests, transaction verification and rollback/reconciliation behavior; no unsupported features mislabeled |
| P4 - Defensive intelligence | Transaction interpreters, preflight simulation, blocklists, approval visibility | Documented failure modes and simulation coverage; independently curated abuse-case tests; false-positive and false-negative benchmarks |
| P5 - Advanced services | DEX/bridges, account abstraction, programmable tokens, identity and optional privacy integrations | Independent protocol risk review, vendor/service due diligence, user consent, chain-specific audits, staged mainnet governance |
| P6 - AI and optimization | Explain-only AI first; route comparisons and anomaly alerts next | No autonomous signing; security tests for prompt injection; measurement of comprehension, privacy and harmful errors |

### 14.2. Mainnet Release Requirements

**Mainnet gate:** testnet success is necessary but not sufficient. Require security review appropriate to funds at risk, threat-model signoff, production deployment integrity, recovery validation, incident response, observability, explicit chain enablement, spending limits during rollout and a documented rollback/disable plan.

<a id="section-15"></a>

## 15. 📈 User Research, Metrics and Testable Hypotheses

A stronger study should validate demand instead of inferring it from overall crypto adoption.

### 15.1. Proposed Research Design

**Research design:** conduct moderated usability interviews across novice, active crypto, developer and merchant groups; recruit on low-cost Android and desktop browsers; run task-based tests of onboarding, backup, safe payment, malicious approval recognition and recovery. Follow with privacy-preserving instrumented pilots and controlled comparisons of different warning and onboarding designs. Report sample sizes, recruitment bias and confidence intervals where applicable.

### 15.2. Falsifiable Product Hypotheses

**Testable hypotheses:**
- Guided onboarding lowers median time to first verified testnet transaction **without** lowering recovery success or increasing errors.
- Decoded signing previews improve detection of suspicious authorizations compared with raw hexadecimal requests.
- Explicit permission revocation reduces unintended cross-app address exposure.
- AI explanations improve comprehension when evaluated against deterministic transaction facts; a faster interaction alone does not mean it is safer.
- A modular SDK reduces integration errors compared with custom, undocumented cross-origin redirects.

### 15.3. Proposed Success Metrics

**Proposed metrics:** onboarding completion; first verified transaction conversion; clean-device restore success; task time; user-recognized malicious approvals; accidental wrong-chain sends; per-chain transaction success and reconciliation; support contacts per 100 active users; permission revocation correctness; zero critical secret leaks; patch turnaround; 30-day retention; and accessible-task success rates. Segment results by network, browser, device and experience level. Set quantitative targets after a baseline pilot rather than inventing industry benchmarks.

<a id="section-16"></a>

## 16. 📚 Glossary of Blockchain and Wallet Terms

A wallet glossary should explain both the terms a user sees on screen and the concepts developers must implement correctly. The definitions below distinguish wallet conveniences from blockchain guarantees, particularly where a misleading simplification could create financial risk.

### 16.1. A–G

- **Account abstraction:** Account abstraction is a family of techniques that gives blockchain accounts programmable rules for authorizing and executing transactions. ERC-4337 and EIP-7702 are Ethereum/EVM-related mechanisms and should not be described as universal standards for every network.
- **Address:** A public address is a network-specific identifier used to receive assets or participate in a blockchain transaction. Users can normally share receiving addresses, but doing so may reveal transaction histories and associations.
- **Allowance:** An allowance is permission, typically granted by an ERC-20 token holder, that lets another address or contract spend a defined quantity of tokens under the token contract's rules.
- **Anti-Sybil protection:** Anti-Sybil protection is a set of mechanisms designed to limit one person or entity from gaining disproportionate influence by creating many identities or accounts. It usually requires more than owning a DID, a wallet address, or a non-transferable token.
- **Blockchain:** A blockchain is a distributed ledger whose participants validate and record transactions according to a defined consensus and protocol rule set. Its data and transaction finality properties depend on the particular network.
- **Bridge:** A blockchain bridge is a protocol or service that transfers or represents value or messages across separate chains. Bridges can introduce additional smart-contract, operator, validator, and liquidity risks.
- **Cardano Improvement Proposal (CIP):** A CIP is a public proposal describing a Cardano protocol, standard, or ecosystem improvement. A published CIP does not imply that every wallet implements it.
- **Cold wallet:** A cold wallet keeps signing secrets offline during ordinary operation, typically through a dedicated hardware signer or air-gapped arrangement. Offline storage reduces certain attack surfaces but does not eliminate user error or supply-chain risk.
- **Collateral:** In Cardano, collateral is an additional UTxO used under specified script-execution failure conditions in Plutus transactions. It is not a universal requirement for ordinary ADA transfers.
- **Confirmation:** A confirmation indicates that a transaction has been included in a block or reached an analogous network-specific status. The level of settlement assurance depends on network design, finality rules, and potential reorganization.
- **Content Security Policy (CSP):** CSP is a browser security mechanism that restricts which scripts and other resources a website may load or execute. It can reduce cross-site scripting risk when properly configured but is not a substitute for secure application design.
- **Custodial wallet:** A custodial wallet is a service in which an operator or other party controls the signing keys or can independently authorize transactions. Users consequently depend on that custodian's operational and legal protections.
- **Decentralized application (dApp):** A dApp is an application that interacts with one or more decentralized networks or smart contracts. Its website, backend, and infrastructure may nevertheless be centrally hosted and should not automatically be trusted.
- **Decentralized exchange (DEX):** A DEX is a trading mechanism that allows assets to be exchanged through blockchain protocols or smart contracts. Users should evaluate slippage, liquidity, pricing, execution, and contract risks.
- **Decentralized identifier (DID):** A DID is an identifier designed to support decentralized identity and cryptographic verification of associated data. A DID does not inherently prove unique human identity or the truth of associated credentials.
- **Delegated Representative (DRep):** On Cardano, a DRep is a governance participant to whom eligible holders can delegate voting power under the network's governance framework. Voting delegation is distinct from ordinary stake-pool delegation.
- **Digital signature:** A digital signature is a cryptographic proof generated with a signing secret and verified using the corresponding public key. Signing a message or transaction proves authorization by the key, not necessarily informed human consent.
- **Extended UTxO (eUTxO):** The eUTxO model builds upon unspent transaction outputs by supporting richer validation conditions and data. Cardano uses this model for transactions involving native assets and Plutus scripts.
- **Fiat on-ramp and off-ramp:** An on-ramp converts conventional currency into crypto assets, whereas an off-ramp converts crypto assets into conventional currency. Such services may require identity verification and operate under jurisdiction-specific financial rules.
- **Gas fee:** A gas fee is a payment for network execution resources on chains that use a gas accounting model. A transaction advertised as gasless still consumes resources, and another party or asset may cover the cost.
- **Governance proposal:** A governance proposal is a formal action put forward for review, voting, or authorization under a network or organization's governing rules. Wallet support must respect the relevant eligibility and voting requirements.

### 16.2. H–P

- **Hardware wallet:** A hardware wallet is a purpose-built device designed to store or use signing keys within a more isolated environment. The user must still review transaction details and protect recovery material.
- **Hot wallet:** A hot wallet operates through a device or application that can connect to the internet. It is convenient for daily transactions but is more exposed to online software and network threats.
- **Identity attestation:** An identity attestation is a statement issued by a person, institution, or system about an identity or attribute. Its trustworthiness depends on the issuer, verification method, evidence, and possible revocation.
- **Idempotency:** Idempotency is the property that retrying the same logical operation does not unintentionally create additional effects. Wallet payment systems use idempotency keys and transaction reconciliation to reduce duplicate payments.
- **InterPlanetary File System (IPFS):** IPFS is a content-addressed storage and distribution network commonly used for token or NFT metadata. A content identifier does not itself ensure that an external pinning service will keep content available.
- **Key derivation function (KDF):** A KDF transforms secret input into cryptographic key material. Password-based wallet encryption requires appropriately costly and reviewed KDF parameters to resist offline guessing attacks.
- **Mainnet:** Mainnet is a production blockchain network where transactions may involve assets of real financial value. Testnet success alone is not sufficient evidence of readiness for mainnet funds.
- **Metadata leakage:** Metadata leakage occurs when information such as IP addresses, request timing, connected accounts, or website usage reveals relationships even if private keys remain protected.
- **Multi-Party Computation (MPC):** MPC enables parties to compute an outcome, potentially including a digital signature, without placing all secret material under a single party's control. Its security depends on protocol design, participant assumptions, and implementation quality.
- **Multichain wallet:** A multichain wallet is an interface that supports asset management or transactions on more than one blockchain. The exact capabilities may differ substantially among supported networks.
- **Native asset:** A native asset is a coin or token represented directly under a blockchain's asset model. Its handling differs from a token implemented through a smart contract on another network.
- **Non-custodial wallet:** A non-custodial wallet is intended to give users, rather than the application operator, control over the keys required to authorize transactions. Its actual trust model depends on signing, backup, hosting, and recovery architecture.
- **Nonce:** A nonce is a sequence or uniqueness value used in certain blockchain transaction models to control ordering or prevent replay. Its interpretation is chain-specific.
- **Non-fungible token (NFT):** An NFT is a uniquely distinguishable token or asset identifier recorded under a blockchain's rules. Ownership of a token does not automatically convey copyright or other legal rights.
- **Passkey:** A passkey is a FIDO-based cryptographic credential that can provide phishing-resistant authentication to an application or website. A passkey login does not itself replace the blockchain transaction signature or a wallet's recovery method.
- **Paymaster:** A paymaster is a component in certain smart-account systems that can sponsor or alter how transaction execution fees are covered. Its availability and rules are specific to the network and account implementation.
- **Permission revocation:** Permission revocation withdraws an earlier authorization granted to a dApp, contract, or session. Revoking website connections and revoking on-chain token allowances are different operations and may both be necessary.
- **Phishing:** Phishing is a deception technique that tricks a user into entering sensitive information or authorizing an unintended action. Blockchain phishing frequently targets signature prompts, wallet recovery material, or malicious contract approvals.
- **Private key:** A private key is cryptographic material that allows a signer to authorize actions associated with an account. It is not a PIN, login password, or ordinary account identifier and must never be disclosed.
- **Programmable token:** A programmable token is an asset whose movement or other operations are subject to additional machine-enforced rules. On Cardano, CIP-0113 provides a specific architecture for issuer-defined compliance rules around native assets.
- **Proof of stake:** Proof of stake is a family of blockchain consensus mechanisms in which a participant's stake influences protocol participation or validator selection. Reward and delegation mechanics differ between networks.
- **Public key:** A public key is cryptographic material used to verify signatures or derive certain addresses. Its disclosure does not ordinarily reveal the associated private key.

### 16.3. R–Z

- **Recovery phrase or seed phrase:** A recovery phrase is a sequence of words encoding or deriving wallet-recovery material under a specific standard. Anyone who obtains a valid recovery phrase may be able to access the corresponding funds.
- **Remote procedure call (RPC):** An RPC interface lets wallet software query blockchain nodes or submit transactions. RPC providers may observe metadata and can return incorrect or incomplete information if compromised or unreliable.
- **Replay attack:** A replay attack reuses a valid message or authorization outside its intended context. Domain separation, nonces, network identifiers, expiry, and one-time request handling help prevent replay.
- **Self-sovereign identity (SSI):** SSI is an identity approach in which people or organizations have greater control over the credentials and identifiers they present. Actual independence varies with issuer, wallet, verifier, and recovery requirements.
- **Session grant:** A session grant is a time- and scope-limited permission enabling a connected application to access defined wallet capabilities. It should be bound to the correct origin, user, chain, and intended action.
- **Slippage:** Slippage is the difference between an expected trade price and the price at which the trade executes. DEX interfaces should disclose tolerances and minimum received amounts.
- **Smart account:** A smart account is an account whose authorization or execution behavior is programmable, often using contracts on EVM networks. It can support advanced validation or sponsorship but creates additional protocol and contract dependencies.
- **Smart contract:** A smart contract is code executed and enforced by a blockchain's rules. Contracts can contain bugs, malicious permissions, or external dependencies, so an interface should not assume execution is safe.
- **Soulbound token:** A soulbound token is a token designed to be non-transferable or transfer-restricted. It cannot independently prove personhood, prevent duplicate identities, or establish voting eligibility.
- **Stablecoin:** A stablecoin is a digital asset intended to track a reference value, such as a currency. Its price, liquidity, redemption, reserve, and smart-contract risks depend on the issuer and mechanism.
- **Staking delegation:** Staking delegation is a blockchain-specific process that assigns staking rights or participation to a pool or validator without necessarily transferring ownership of funds. Its relationship to rewards and governance varies by protocol.
- **Testnet:** A testnet is a testing network used to assess wallet behavior without using the corresponding mainnet assets. Testnet transactions can demonstrate functionality but cannot prove production security by themselves.
- **Threshold signature:** A threshold signature is generated through a protocol that requires a designated subset of independent key holders or shares. It requires careful analysis of who can authorize actions or recover control.
- **Token approval:** A token approval is an authorization that can permit another address or contract to transfer a user's tokens under the relevant smart-contract rules. Some approvals remain valid until revoked or their allowances are exhausted.
- **Transaction simulation:** Transaction simulation evaluates potential effects under an assumed state before broadcast. It is not a guarantee of the final effect of a confirmed transaction.
- **Unspent Transaction Output (UTxO):** A UTxO is an unspent output from an earlier transaction that can serve as an input to a later transaction. Bitcoin and Cardano use UTxO-derived transaction models with network-specific rules.
- **Verifiable credential (VC):** A VC is a standardized, cryptographically verifiable statement issued to a holder for presentation to a verifier. Verification establishes credential integrity and provenance but not automatically the truth of an issuer's assertion.
- **Wallet drainer:** A wallet drainer is malicious software or a fraudulent interaction designed to induce transfers, broad approvals, or other actions that remove assets from a wallet.
- **WebAuthn:** WebAuthn is a W3C standard that enables scoped public-key authentication through browsers and authenticators. It is designed for authentication and does not automatically provide arbitrary blockchain transaction signing.
- **Zero-knowledge proof (ZKP):** A zero-knowledge proof is a cryptographic technique that can demonstrate a claim without revealing the information used to prove it beyond the permitted output. Its privacy properties depend on the precise protocol, public inputs, and surrounding system.

<a id="section-17"></a>

## 17. ✅ Conclusion

The competitive opportunity is **not** to bundle every emerging Web3 feature into a single menu. It is to make a small set of important actions measurably safer and easier, then extend that trusted foundation across networks. The most defensible product strategy combines local key control, independently enforced permissions, understandable transaction intent, reliable recovery, transparent chain-specific capabilities and credible deployment/audit practices. AI, identity and DeFi features should remain optional, evidence-tested layers rather than prerequisites for basic payments.

<a id="section-18"></a>

## 18. 📋 Implementation and Acceptance Checklist

The checklist provides a reproducible release discipline for a website-hosted wallet. An item should be marked complete only after supporting test evidence is available; completing the checklist does not replace an independent security audit.

### 18.1. Key Custody and Recovery

- [ ] Key generation, encryption, access, memory handling, and signing boundaries have been independently reviewed.
- [ ] A fresh browser or replacement device can restore a supported backup without exposing secrets to a server.
- [ ] Local PIN retry controls, device binding, session expiry, and reauthorization are tested against realistic attack scenarios.
- [ ] Backup and recovery documentation explains what will be permanently lost if recovery factors are unavailable.

### 18.2. dApp Trust and Transaction Authorization

- [ ] Connection attempts from an unauthorized or lookalike origin are rejected.
- [ ] Every signature request shows the verified network, intended recipient, expected asset movement, and material permissions.
- [ ] Disconnecting a dApp revokes all relevant browser and server-side grants.
- [ ] Replay, duplicate submission, expired permission, wrong-chain, and tampered-request tests pass.

### 18.3. Network and Merchant Acceptance

- [ ] Every advertised blockchain operation has a capability status and a documented negative test.
- [ ] Transaction histories distinguish prepared, signed, submitted, confirmed, failed, and uncertain states.
- [ ] A merchant verifies the correct destination, amount, network, confirmation threshold, and order identity independently.
- [ ] Network-provider outages, delayed settlement, reorganization, and retry paths are exercised.

### 18.4. Deployment Integrity and Operations

- [ ] Installation verifies HTTPS, origin separation, cryptographic prerequisites, required permissions, and private-file protections.
- [ ] Release archives include pinned dependencies, checksums, migration notes, and rollback instructions.
- [ ] An incident response runbook covers service suspension, revocation, user notices, and recovery testing.
- [ ] Security diagnostics, audit trails, and analytics do not capture passwords, PINs, recovery material, or private keys.

### 18.5. User Research and Accessibility

- [ ] Novice users can complete a testnet payment, identify its recipient and fee, and interpret confirmation status.
- [ ] Participants can distinguish a wallet connection request from a transaction-signing request.
- [ ] Scam warnings improve recognition without creating unacceptable false positives or warning fatigue.
- [ ] Essential operations work on supported mobile browsers and have keyboard and assistive-technology coverage.

<a id="section-19"></a>

## 19. 🔗 References and Further Reading

The references below favor primary industry research, peer-reviewed literature, standards bodies, protocol documents, and official regulatory sources. Market estimates are not presented as audited population counts, and technical standards are not evidence that any given wallet has implemented them securely. All sources were reviewed or carried forward from the original research as of **19 November 2026**.

<a id="ref-1"></a>
**[1]** Crypto.com Research. (2026, August 10). *Crypto Market Sizing H1 2026*. [Official report](https://crypto.com/eea/research/crypto-market-sizing-report-h1-2026). See also Crypto.com Research, *Crypto Market Sizing 2025* (January 2026), [official report](https://crypto.com/en/research/crypto-market-sizing-report-2025).

<a id="ref-2"></a>
**[2]** a16z crypto. (2025). *State of Crypto 2025: The Year Crypto Went Mainstream*. [Research report](https://a16zfrontier.com/posts/article/state-of-crypto-report-2025/).

<a id="ref-3"></a>
**[3]** Chainalysis. (2025, December 18). *2025 Crypto Theft Reaches $3.4 Billion*. [Research briefing](https://www.chainalysis.com/blog/crypto-hacking-stolen-funds-2026/).

<a id="ref-4"></a>
**[4]** Wang, W., Dimova, Y., Vansteenkiste, V., Van Goethem, T., & Van Cutsem, T. (2026). *The Masks We (Think We) Wear: Privacy Threats of Browser-Extension Wallets in the Web3 Ecosystem*. [arXiv:2607.06141](https://arxiv.org/abs/2607.06141).

<a id="ref-5"></a>
**[5]** Houy, S., Schmid, P., & Bartel, A. (2023). *Security Aspects of Cryptocurrency Wallets—A Systematic Literature Review*. ACM Computing Surveys, 56(1), Article 4. [DOI:10.1145/3596906](https://doi.org/10.1145/3596906).

<a id="ref-6"></a>
**[6]** Tse and colleagues. (2024). *User Acceptance of Blockchain Technology in Financial Applications: Information Security, Technology Awareness and Privacy Aspects*. *Blockchains*. [DOI:10.3390/blockchains2030014](https://doi.org/10.3390/blockchains2030014). Interpret reported relationships in the context of its research design and sample.

<a id="ref-7"></a>
**[7]** National Institute of Standards and Technology. (2025). *NIST SP 800-63B-4: Digital Identity Guidelines—Authentication and Authenticator Management*. [Official guidance](https://pages.nist.gov/800-63-4/sp800-63b.html).

<a id="ref-8"></a>
**[8]** Ethereum Foundation and Ethereum community. *Account Abstraction*. [Ethereum documentation](https://ethereum.org/roadmap/account-abstraction/). See also *EIP-1193: Ethereum Provider JavaScript API*, [EIP](https://eips.ethereum.org/EIPS/eip-1193), and *EIP-7702: Set Code for EOAs*, [EIP](https://eips.ethereum.org/EIPS/eip-7702).

<a id="ref-9"></a>
**[9]** Ethereum community. *EIP-6963: Multi Injected Provider Discovery*. [Ethereum Improvement Proposal](https://eips.ethereum.org/EIPS/eip-6963).

<a id="ref-10"></a>
**[10]** Cardano Improvement Proposals. *CIP-0030: Cardano dApp-Wallet Web Bridge* and *CIP-0095: Conway Wallet Extension*. [CIP-30](https://cips.cardano.org/cip/CIP-30) · [CIP-95](https://cips.cardano.org/cip/CIP-95).

<a id="ref-11"></a>
**[11]** Cardano Foundation. (2026, October 7). *CIP-0113 Programmable Tokens Go Live on Cardano Mainnet*. [Cardano announcement](https://cardano.org/news/2026-10-07-programmable-tokens-cardano-mainnet/) and [technical overview](https://cardano.org/programmable-tokens/).

<a id="ref-12"></a>
**[12]** World Wide Web Consortium. (2026, August 25). *Web Authentication: An API for Accessing Public Key Credentials—Level 3*. W3C Recommendation. [Specification](https://www.w3.org/TR/webauthn-3/).

<a id="ref-13"></a>
**[13]** World Wide Web Consortium. (2025, May 15). *Verifiable Credentials Data Model v2.0*. W3C Recommendation. [Specification](https://www.w3.org/TR/vc-data-model/).

<a id="ref-14"></a>
**[14]** Financial Sector Conduct Authority (South Africa). *Financial Service Provider Licensing Information*. [Official website](https://www.fsca.co.za/New-Financial-Service-Provider/). Financial Intelligence Centre (South Africa). (2024–2025). *Directive 9: Travel Rule Relating to Crypto Asset Transfers*. [Official directive](https://www.fic.gov.za/document/directive-9-travel-rule-relating-to-crypto-asset-transfers/).

<a id="ref-15"></a>
**[15]** OWASP Foundation. *Web Security Testing Guide*. [Guide](https://owasp.github.io/www-project-web-security-testing-guide/). See also the [OWASP Smart Contract Top 10 (2025)](https://scs.owasp.org/sctop10/archive/2025/Top10%3A2025/).

<a id="ref-16"></a>
**[16]** Bitcoin Improvement Proposals. *BIP-0174: Partially Signed Bitcoin Transaction Format*. [Specification](https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki).

<a id="ref-17"></a>
**[17]** Solana Foundation. *Transactions—Core Concepts*. [Developer documentation](https://solana.com/docs/core/transactions).

<a id="ref-18"></a>
**[18]** XRP Ledger. *Accounts, Reserves, and Trust Lines*. [Developer documentation](https://xrpl.org/docs/concepts/accounts).

<a id="ref-19"></a>
**[19]** TRON Developer Hub. *Resource Model*. [Developer documentation](https://developers.tron.network/docs/resource-model).

<a id="ref-20"></a>
**[20]** Ethereum community. *ERC-4337: Account Abstraction Using Alt Mempool*. [EIP-4337 specification](https://eips.ethereum.org/EIPS/eip-4337).

<a id="ref-21"></a>
**[21]** OWASP Foundation. *LLM01: Prompt Injection*. [Generative AI Security Project](https://genai.owasp.org/llmrisk/llm01-prompt-injection/).

<a id="ref-22"></a>
**[22]** World Wide Web Consortium. (2022). *Decentralized Identifiers (DIDs) v1.0*. W3C Recommendation. [Specification](https://www.w3.org/TR/did-core/).


*Document status: AI-Researched. Research and design guidance. It does not certify a wallet implementation, guarantee financial returns, establish legal compliance, or replace professional security assessment.*