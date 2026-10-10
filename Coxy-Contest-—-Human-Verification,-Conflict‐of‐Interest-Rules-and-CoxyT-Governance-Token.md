**Technical blueprint and security review**  
**Proposed releases:** Identity & human-verification v1.1.0; CoxyT testnet v1.2.0; new on-chain contest validator v2.0.0  
**Status:** Design only. Do not deploy this document as code; do not modify live pools or existing settlement contracts without migration and independent audits.

## 1. Source scope and findings

Reviewed the supplied Coxy project snapshot (`coxy(1).zip`), including `digital-contest/api/bootstrap.php`, `api/state-v2-actions.php`, `contracts/source/CoxyDigitalContestPoolV2.hs` and `sql/install.sql`, with the recent Coxy Contest UI upgrade packages through v1.0.3.5. The snapshots cannot prove which backend files or validator are currently deployed to your server or blockchain.

| Rule | Current uploaded State V2 design | Desired next-state design |
| --- | --- | --- |
| Pool creator cannot enter their own pool | Enforced by `dc_v2_action_join_preflight()` and Haskell `validateJoin` | Keep in server **and** validator |
| Pool creator cannot vote in their own pool | Enforced by `dc_v2_action_vote_preflight()` and Haskell `validateVote` | Keep in server **and** validator |
| Contestant cannot vote for own entry | Currently blocks contestant from voting for **any entry in the pool** | Allow one vote for another person's entry, never own entry |
| One vote per person per pool | Unique `(pool_id,voter_identity_id)` and `(pool_id,vote_nullifier)` database keys; contract tracks used voter DID values | Keep, but bind identity to independent verification so wallet switches do not reset a vote |
| Voter identity | Verified Coxygen accounts, or a training self-attestation path that does not necessarily require email/phone OTP | High-assurance identity: verified primary email and phone, ownership-verified social account and trusted attestor credential |
| Creator/entry email 2FA | No separate mandatory email OTP gate was found in the inspected State V2 creation and joining actions | Add action-bound primary-email OTP before pool creation and entry joining |
| Voter reward | Content-download licence already exists | Keep licence and award exactly 1 CoxyT after a valid, confirmed, non-revoked vote |
| CoxyT balance, escrow and payout | No such on-chain integration established in reviewed code | Introduce separate reward treasury/escrow and policy |

**Critical compatibility warning:** `voterIsIndependent` in the V2 Haskell script compares a voter's DID and payment key against **every contestant**. Removing only the backend/frontend guard would not make the new contestant-cross-vote rule work. Introduce a new validator version for new pools, retain deployed V1/V2 rules for existing pools and migrate only by permitted on-chain actions.

## 2. Definitive conflict-of-interest policy

A **pool** is one contest project. An **entry** is one contestant's submission. A **vote** chooses precisely one entry in precisely one pool. The **unique human identity**, not the wallet address, is the voting principal.

1. **Creator:** A verified person may create several different pools. They cannot submit an entry or cast a vote in a pool they created, through any wallet. They may enter and vote in other people's pools, subject to the rules below.
2. **Contestant:** A verified person may submit an entry to another person's pool. They cannot vote for their own entry, but they may use their one vote in that pool for another contestant's entry. To avoid hidden self-votes, identity aliases and wallets must resolve to the same attested human ID.
3. **Ordinary voter:** A verified person may cast **one vote total per pool**, assigned to one entry. They may vote again in a different pool using the same wallet or a different wallet linked to their identity. A wallet change never restores a vote already cast.
4. **No second vote:** Confirmed votes cannot be replaced or retargeted to a second entry. Retrying the identical pending transaction must be idempotent, not count as an additional vote.
5. **No privilege loopholes:** Creator and entry restrictions must be validated using attested identity, not only wallet address, email string, session ID or client-side button status.
6. **Cross-voting and collusion:** Allowing contestants to vote for competitors still permits vote-exchange agreements. Detect organized voting rings and require independent verifiers to resolve fraudulent identities. Mere participation in the same university, household or shared network is not evidence of fraud.

### Decision matrix

| Actor | Own pool | Other person's pool | Votes for their own entry |
| --- | --- | --- | --- |
| Pool creator | Cannot enter; cannot vote | May enter or vote if verified | Never |
| Contestant | Creator rule still applies | May cast their single vote for **someone else's** entry | Never |
| Independent voter | May vote only if they are not pool creator | One vote per pool | Not applicable unless contestant |

## 3. Human verification and privacy design

### Identity proofing

**Level 1: Account security.** Verified primary email, email OTP challenge (5–10 minute expiry), phone OTP, rate limiting, cooldown and a human-abuse control. Social handles typed into a form are declarations, not verified ownership.

**Level 2: Identity ownership.** Verify the selected social account using provider OAuth or a proof challenge. Link the verified email, verified phone, social-provider subject and wallet ownership signature to a DID or pseudonymous person record. Wallet ownership must be proved by a domain- and nonce-bound signed message. A self-attested DID is useful for user control but is not evidence that the issuer represents a unique human.

**Level 3: Trusted attestation.** Require at least one approved human/organization verifier to verify identity uniqueness. Issue a signed credential recording the pseudonymous subject, verifier, assurance level, issuance/expiry and revocation status. The issuer registry needs rotation and revocation. Use W3C Verifiable Credentials Data Model v2.0 when appropriate; support a privacy-preserving presentation instead of making phone, email and social profile public. A pool creator or contestant must not act as the sole trusted verifier for identities voting in their own pool; verifiers cannot attest themselves. Maintain an independent verifier registry, audit trail, conflict declarations, revocation and appeals process.

**Identity anti-replay and uniqueness.** Maintain an internal stable person reference and a pool-scoped `vote_nullifier` derived from that reference by a secure domain-separated construction. Enforce unique `(pool_id, person_id)` and `(pool_id, nullifier)`. New wallets linked to the same person share the same nullifier. The contract should verify the authorized issuer's attestation or an issuer-authorized vote pass; otherwise an attacker interacting directly with the chain can invent new DIDs.

Store only what is needed to verify eligibility. Never publish email addresses, phone numbers, raw OAuth access tokens, identity documents, private keys, face embeddings or raw social accounts in transaction metadata. Keep a retention, access, appeal and account-recovery policy. Email, phone and social proofs alone cannot guarantee one globally unique human.

### Email OTP gates

- **Create pool:** Once the form is complete and before the irreversible on-chain activation/creation transaction is prepared, send an OTP to the already verified **primary email**. Validate the OTP server-side, consume it once and issue a short-lived authorization for the exact action, wallet, session and pool draft.
- **Make entry:** After entry data is selected, before `join-preflight`/wallet transaction submission, require a new action-specific email OTP, tied to pool code, upload, wallet and account identity. Reuse a valid pending authorization only for the same idempotent request.
- **Vote:** Do not ask for email OTP on every swipe. Require the stronger verified-person credential and email/phone verification during enrollment, then risk-triggered re-verification for suspicious changes. Confirm the wallet signature and voter credential for each vote.

Generate OTP challenges from a cryptographically secure random source, store only a keyed digest, expire after 5 minutes, allow a small number of attempts, limit sends and retries per account/identity/device/network and invalidate on use. Do not consume an OTP after a Cardano wallet transaction has already been broadcast. Use the existing trusted mail delivery service if available and test actual mail delivery before enforcing the gate in production.

## 4. CoxyT tokenomics

| Field | Proposed value |
| --- | --- |
| Name | CoxyT |
| Display ticker | CoxyT (check symbol/name collisions before launch) |
| Total fixed supply | **80,000,000,000 CoxyT** |
| Base denomination | **1 CoxyT = 1,000,000 Oxy** |
| Decimal precision | 6 display decimals |
| Total on-chain integer units | **80,000,000,000,000,000 Oxy** |
| Chain | Cardano native fungible asset, testnet first |
| Initial USD exchange rate | **Undefined**; no guaranteed market price or redemption promise |
| Reward for an eligible confirmed vote | **1 CoxyT (1,000,000 Oxy)** |

Cardano native tokens use integer on-chain quantities and token identification by Policy ID and asset name. Decimal places are wallet/token-registry display metadata, not ledger fractions. Policy design must enforce the 80 billion CoxyT supply cap/fixed mint amount, restrict minting and burning authority and protect administrative credentials with threshold governance or audited custody. Native token UTxOs require minimum ADA and fees in ADA, so rewarding 1 CoxyT is not free of network costs. Do not hardcode a minimum ADA estimate; calculate from current protocol parameters and actual outputs.

**Numeric safety:** The total of 80,000,000,000,000,000 Oxy exceeds JavaScript's `Number.MAX_SAFE_INTEGER`. Handle all token supply, token transfers, escrow balances and rewards as exact decimal strings or `BigInt` end-to-end; never pass these totals through JavaScript floating-point numbers or JSON numeric values.

### Membership

A CoxyT wallet balance is an **economic membership signal** but not proof of a unique human. Define Coxygen Global membership as **verified DID + linked wallet + at least 1 CoxyT**, with suitable rules for delegated/custodial wallets. New verified voters without tokens may vote and earn the first 1 CoxyT, then become members. New entrants need a route to acquire their initial CoxyT (verified onboarding grant, community sponsor, reward or secondary market) so that token gating does not exclude students.

Separate contest voting rights (one verified human per pool) from CoxyT governance voting rights (to be specified: one verified member, capped token weighting or delegated token weighting). A transferable governance token by itself cannot guarantee one-person-one-vote.

### Entrant-funded voter rewards

Each entrant must hold CoxyT **and lock the same published contribution of CoxyT into a shared contest reward escrow** before joining successfully. Every eligible human who casts one confirmed vote for **any entry in that contest** receives exactly 1 CoxyT from the common escrow, independently of the chosen contestant. This common funding model avoids richer entrants attracting more votes merely by funding larger private reward pools. Reward contributions do not buy votes or vote weight.

Set `entry_reward_contribution_coxyt` before activation and show `total_reward_capacity = confirmed_entrants * contribution + optional treasury_sponsor_topups`. Since the total number of future voters is unknown, show a live `rewards_remaining` count and define a published policy for exhaustion. Prefer sponsor/treasury top-ups available to all entries equally; do not silently allow a successful vote while failing to pay the advertised reward. A controlled global pause at exhaustion is safer than restricting votes only for an unfunded entry, but needs a clear fairness/deadline policy.

Reward claims should be one-time and idempotent. Release tokens only after a valid on-chain vote is confirmed and a fraud/challenge window has passed; preserve the content-download licence under the existing flow. Refund unused shared escrow to contributors pro-rata on contest cancellation/closure according to a published contract rule. Distinguish prize stake ADA from token voter rewards and do not change V2 payout arithmetic retroactively.

### Governance and launch safety

Do not assume a future USD price, investment return, or ability to exchange. Publish a supply allocation, treasury vesting, voter rewards reserve, distribution vesting, supply audits and governance charter before production minting. Review token issuance, incentives, consumer protection, tax and privacy obligations in each launch jurisdiction, especially where students or minors participate.

## 5. Backend and on-chain architecture

**Proposed additive tables:** `dc_person_attestations` (person ref, assurance, issuer, expiry/revocation), `dc_wallet_links` (multiple verified wallets per person), `dc_email_otp_challenges` (digests and scoped nonce), `dc_action_authorizations` (one-use action gates), `dc_coxyt_escrows` (per-pool shared balance and each entrant's contribution), `dc_coxyt_rewards` (unique pool-voter reward and claim state), `dc_coxyt_audit_events` (accounting trail). Do not delete or rekey existing identity or vote tables until a migration strategy has been tested.

**New or extended actions:** `email-otp-request`, `email-otp-verify`, `attestation-submit`, `attestation-status`, `wallet-link-challenge`, `wallet-link-confirm`, `coxyt-balance`, `reward-escrow-preflight`, `reward-escrow-confirm`, `reward-claim-preflight`, `reward-claim-confirm` and administrative verification/revocation actions.

**Validator V3 required:** New minting policy for CoxyT; entrant reward escrow validator; verified-human vote authorization; creator exclusion; entry-target-only self-vote exclusion; pool-specific single-vote nullifier and verified-voter signature; precise token reward accounting; safe redemption and cancellation. Preserve V1/V2 validator hashes and support legacy settlement separately. Model abuse from direct contract transactions, not just the frontend.

**Scalability:** The reviewed State V2 contract updates a single pool-state UTxO for each vote. With attractive token rewards and high mobile traffic, concurrent votes will compete for that same UTxO. Design V3 with scalable vote receipts or a batch/aggregation mechanism, robust replay protection and independent auditing of final vote totals. Do not rely on rapidly growing on-chain DID arrays inside one datum for mass adoption.

## 6. Proposed release plan

**v1.1.0 — Human identity and 2FA (no payout changes):** Migrate to person-level wallet links and independently signed verifier credentials. Introduce primary-email OTP for pool creation and joining; configure human verification and appeals; add account-level rate limits. Keep the deployed V2 contestant-voting restriction until V3 is operational.

**v1.2.0 — CoxyT Preprod:** Publish draft token metadata and tokenomics, develop the fixed-supply minting policy, mint on Preprod, connect Coxy Wallet balance display, prepare multi-asset transaction builders, build reward escrow and claimant bookkeeping using mock/nonvaluable tokens, test cancellation/refunds/fee estimates and supply accounting.

**v2.0.0 — Contest V3 security and rewards:** Deploy audited V3 validator(s) on Preprod with contestant cross-voting, one-person-one-vote nullifiers, signed issuer credentials, on-chain escrow, token reward claims, content licences and complete failure recovery. Keep V1/V2 creation disabled only after a deliberate migration decision; historical rounds must remain settleable.

**v2.1.0 — Governance and production pilot:** Implement a transparent governance charter, propose/approve on-chain policy parameters, independently audit smart contracts and economics, test a limited number of verified creators/entrants/voters before production launch, and publish a post-launch monitoring and incident plan.

## 7. Minimum acceptance tests

1. Same creator cannot enter or vote in their own pool, even from a second linked wallet or after relogin.
2. A creator can enter or vote in an unrelated pool when their account satisfies the applicable role rules.
3. A contestant cannot vote for their own entry but can vote once for another entry in their pool using V3.
4. A person cannot vote twice in one pool using two wallets, two accounts or repeated transactions; the same verified person can vote once each in two separate pools.
5. A person cannot bypass the frontend by calling the V3 validator with a fabricated DID or unsigned/revoked attestation.
6. OTP is action-bound, single-use, expires, is rate-limited, and pool/join writes reject missing or expired authorizations.
7. Invalid social handles, unverified emails and unverified phone numbers alone never grant high-assurance identity status.
8. The shared reward escrow contains enough CoxyT and ADA before entry activation and before each funded vote; an exhausted escrow follows the published contest-wide policy.
9. A confirmed vote yields at most one download entitlement and one CoxyT reward; duplicate claims are rejected without hiding genuine chain confirmations.
10. Settlement, cancellation, tie-breaks, refunds, wallet disconnects and stale UTxO race conditions do not freeze escrow indefinitely.
11. A transfer of a membership token to another wallet does not establish a second verified human identity.
12. Historical V1/V2 contests remain governed by their original validator and settlement economics.

## 8. Decisions required before writing irreversible token contracts

1. **Reward budget:** How many CoxyT must **each entrant contribute to the shared contest reward escrow**, how can sponsors top it up for all entries equally, and what happens when the budget is exhausted?
2. **Supply allocation:** How many of the 80 billion tokens go to reward reserves, governance treasury, operations, ecosystem partners and grants? What is the vesting policy?
3. **Membership:** Is one CoxyT sufficient for membership, and what happens when all tokens are locked in escrow or transferred?
4. **Governance:** One verified member/one governance vote, token-weighted voting, or a hybrid?
5. **Verifiers:** Who can attest to a human, who approves verifiers, what evidence they may collect, and how disputes/revocation work?
6. **Legacy pools:** Should existing V2 pools always finish under old rules (recommended), with only new V3 pools supporting contestant cross-voting?

### Protocol references

- Cardano Docs — Native tokens: https://docs.cardano.org/developer-resources/native-tokens
- Cardano Developer Portal — Native tokens and token registry: https://developers.cardano.org/docs/developers/curriculum/native-tokens/overview/
- Cardano Docs — Mint a fungible token: https://docs.cardano.org/native-tokens/getting-started/
- W3C — Verifiable Credentials Data Model v2.0 recommendation announcement: https://www.w3.org/news/2025/the-verifiable-credentials-2-0-family-of-specifications-is-now-a-w3c-recommendation/