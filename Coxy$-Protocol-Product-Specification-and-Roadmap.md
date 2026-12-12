# Coxy$ Protocol Product Specification and Roadmap

**Document version:** 2026.12 / Product baseline v0.3.1  
**Current protocol release:** CoxyUSD v0.3.1 (`wspace` 0.3.1.0)  
**Primary user-facing assets:** Coxy$ and CoxyR  
**Canonical API codes:** `COXYUSD`, `COXYR`  
**Current network:** Cardano Preprod  
**Current script language:** Plutus V2  
**Current active development baseline:** GHC 9.6.7 migration tree  
**Mainnet:** Disabled  
**Specification date:** 11 December 2026

## 1. Executive Summary

Coxy$ is a decentralized, overcollateralized stable-value protocol being developed in the Coxy Wallet ecosystem. The current v0.3.1 core runs on Cardano and uses ADA as the only minting collateral. It combines a Coxy$ stable asset, a CoxyR reserve-equity asset, a protected protocol state UTxO, three independently identified ADA/USD oracle UTxOs, a 2-of-3 oracle quorum, bounded governance parameters, and build-review-submit-verify off-chain tooling.

The current engineering baseline has reached an important point: the GHC 9.6.7 development tree compiles and the complete local test suite reports **55 tests passed**. The remaining v0.3.1 Preprod acceptance work is operational rather than conceptual: populate a valid public deployment configuration, regenerate the 10 parameterized Plutus V2 scripts, bootstrap on Preprod, operate the oracle quorum, activate the protocol, execute the required repeated Coxy$/CoxyR transaction sequence, run fail-closed adversarial checks, and prove clean state recovery from Cardano.

The roadmap deliberately separates **what is working now** from major additions:

- **Multi-chain collateral:** evolve from ADA-only collateral to bounded, risk-weighted, cryptographically verifiable collateral adapters for selected Coxy Wallet chains. External-chain balances must not count toward minting until the protocol can verify them with an acceptable proof model.
- **Midnight privacy:** keep public proof of reserves and solvency on Cardano, while adding a shielded Coxy$ representation on Midnight for hidden balances, hidden counterparties, hidden amounts, zero-knowledge validity, selective disclosure and privacy-preserving compliance predicates.
- **Liquidity mesh:** integrate USDCx and USDrf as optional liquidity and settlement rails, not as hidden dependencies of Coxy$ solvency.
- **Assurance:** economic stress simulation, bridge/adaptor adversarial testing, formal review and independent security audits are mandatory before any mainnet release.

The long-term product principle is:

> Every Coxy$ must be backed by verifiable overcollateralized reserves. Cardano remains the canonical accounting and solvency layer; remote collateral is admitted only through explicitly governed proof adapters; Midnight provides privacy without hiding aggregate solvency.

## 2. Product Identity

| Economic role | Display name | Display ticker | Canonical API code | Cardano asset name | Decimals |
|---|---|---|---|---|---:|
| Stable asset | Coxy Dollar | Coxy$ | `COXYUSD` | `Coxy$` | 6 |
| Reserve asset | Coxy Reserve | CoxyR | `COXYR` | `CoxyR` | 6 |

Expected UTF-8 token-name bytes:

```text
Coxy$ = 436f787924
CoxyR = 436f787952
```

`CUSD` and `CXR` are legacy development identifiers only and must not be presented as the current Coxy$/CoxyR asset identity.

## 3. Product Objectives

### 3.1 Current objectives

1. Maintain a single authoritative Cardano protocol state identified by a unique State NFT.
2. Issue Coxy$ only when the protocol validator's collateral and accounting invariants are satisfied.
3. Use CoxyR as the reserve-equity and recapitalization layer.
4. Require a fresh, coherent 2-of-3 oracle quorum for price-sensitive financial actions.
5. Keep a protected minimum ADA balance in the state UTxO.
6. Keep actual state ADA synchronized with `ProtocolDatum.pdReserveLovelace`.
7. Support Coxy$ mint/redeem and CoxyR mint/redeem operations.
8. Use explicit build -> review -> submit -> post-submit verification for operational transactions.
9. Make Cardano the authoritative source of state, not a local database.
10. Keep Mainnet disabled until Preprod, economic and security gates pass.

### 3.2 Long-term objectives

1. Diversify reserves across selected Coxy Wallet blockchains without weakening the proof model.
2. Keep ADA as the native, directly verifiable Tier-A collateral.
3. Add risk weights, exposure caps, per-chain circuit breakers and proof-age requirements.
4. Add private Coxy$ settlement on Midnight while preserving public aggregate solvency.
5. Add selective disclosure and privacy-preserving compliance predicates.
6. Add USDCx/USDrf liquidity routes without making either asset necessary for core redemption.
7. Build protocol-owned liquidity from real protocol fees rather than relying only on temporary farming incentives.

## 4. Scope and Current Status

### 4.1 Verified now

| Capability | Status | Evidence / note |
|---|---|---|
| GHC 9.6.7 build migration | PASS | Current development tree builds successfully. |
| Haskell/Tasty/QuickCheck suite | PASS | 55 tests passed; 1/1 test suite passed. |
| Coxy$/CoxyR asset identity | IMPLEMENTED | Frozen display/API identities exist in v0.3.1. |
| Plutus V2 core modules | IMPLEMENTED | Math, Types, Oracle, Protocol, policies, oracle validator, script constructors. |
| Bootstrap tooling | IMPLEMENTED | Build/sign/submit/verify workflow exists. |
| Oracle publisher and health monitor | IMPLEMENTED | Three-oracle status/update tooling exists. |
| Financial transaction engine | IMPLEMENTED | Coxy$/CoxyR mint/redeem transaction construction exists. |
| Acceptance/adversarial/recovery framework | IMPLEMENTED | v0.3.1 scripts exist. |

### 4.2 Not yet accepted live in the current GHC 9.6.7 tree

| Gate | Current state |
|---|---|
| `preprod/config.json` public deployment values | BLOCKED: example placeholders are still present / invalid. |
| Generate 10 non-empty `.plutus` files in the current tree | PENDING valid configuration. |
| Verify current generated manifest/checksums | PENDING generation. |
| Fresh Coxy$/CoxyR Preprod bootstrap | PENDING. |
| Live 2-of-3 oracle quorum | PENDING current deployment. |
| Activation | PENDING bootstrap/oracle acceptance. |
| Required eight sequential financial actions | PENDING. |
| Live adversarial acceptance | PENDING. |
| Clean public-only state recovery | PENDING. |
| `release-gate.json passed=true` | PENDING. |

### 4.3 Important environment boundary

Script generation is offline once the public deployment parameters are known. Live UTxO queries, submission and on-chain verification in current v0.3.1 tooling require Cardano Preprod connectivity through `cardano-cli` and a node/socket environment. A node-free public-indexer/Coxy Wallet provider adapter is a planned v0.3.1.1 improvement.

## 5. Current Cardano Architecture

The v0.3.1 protocol is intentionally conservative: ADA is the only minting collateral. External assets are not counted toward core solvency.

**Figure 1. Current v0.3.1 Cardano architecture**

![Current v0.3.1 Cardano Architecture](coxy_spec_work/diagram-current-architecture.png)

### 5.1 Core modules

| Module | Responsibility |
|---|---|
| `CoxyUSD.Math` | Integer-only fees, collateral ratio, reserve valuation and redemption calculations. |
| `CoxyUSD.Types` | Protocol parameters, risk parameters, datums and redeemers. |
| `CoxyUSD.Oracle` | Oracle lookup, freshness, deviation and quorum price selection. |
| `CoxyUSD.Protocol` | Main state-machine validator. |
| `CoxyUSD.TokenPolicy` | Coxy$/CoxyR mint and burn policy enforcement. |
| `CoxyUSD.OneShotPolicy` | One-shot State NFT and oracle marker NFT policies. |
| `CoxyUSD.OracleValidator` | Oracle update authorization and marker preservation. |
| `CoxyUSD.Scripts` | Parameterized policy/validator construction and serialization. |

### 5.2 Generated deployment artifacts

A complete deployment should generate exactly 10 non-empty `PlutusScriptV2` envelopes:

```text
state-nft-policy.plutus
oracle-1-marker-policy.plutus
oracle-2-marker-policy.plutus
oracle-3-marker-policy.plutus
coxy-dollar-policy.plutus
coxy-reserve-policy.plutus
oracle-1-validator.plutus
oracle-2-validator.plutus
oracle-3-validator.plutus
protocol-validator.plutus
```

It also generates `manifest.json` and `checksums.sha256`.

## 6. Core Data and Economic Model

### 6.1 Protocol state

The authoritative protocol state contains at least:

```text
ProtocolDatum
  stableSupply        -> total Coxy$ micro-units
  reserveSupply       -> total CoxyR micro-units
  reserveLovelace     -> actual ADA reserve accounting
  risk                -> bounded RiskParams
  paused              -> protocol financial-action gate
```

### 6.2 Risk parameters

```text
RiskParams
  targetRatioBps
  stableMintFeeBps
  stableRedeemFeeBps
  reserveMintFeeBps
  reserveRedeemFeeBps
  maxOracleAge
  maxOracleDeviationBps
```

Current hard bounds include a 400%-1,000% target collateral range, bounded fees, bounded oracle age and bounded oracle deviation. Governance may adjust values only inside validator-enforced limits.

### 6.3 Current collateral invariant

For v0.3.1:

```text
core eligible collateral = ADA locked in the protocol state
```

External-chain reserves, USDCx and USDrf are not included in the core collateral ratio in v0.3.1.

### 6.4 CoxyR role

CoxyR represents reserve equity and recapitalization exposure. Its economic role expands in the roadmap: as verified multi-chain collateral is admitted, CoxyR becomes the reserve-equity/risk layer across the risk-adjusted collateral pool rather than only an ADA reserve share.

## 7. Oracle Model

Three independent oracle UTxOs are identified by unique marker NFTs. Financial actions require a fresh coherent pair. The host tooling and on-chain logic are designed around:

- marker identity;
- freshness against `rpMaxOracleAge`;
- deviation against `rpMaxOracleDeviationBps`;
- 2-of-3 availability;
- deterministic pair/price selection.

Failure of one oracle must not stop the protocol if the remaining two feeds are valid and coherent. Stale or excessive-deviation data must fail closed.

## 8. Current Operational Lifecycle

**Figure 2. v0.3.1 build, deployment and acceptance lifecycle**

![v0.3.1 Build, Deployment and Acceptance Lifecycle](coxy_spec_work/diagram-acceptance-lifecycle.png)

### 8.1 Bootstrap

The bootstrap consumes four reserved one-shot UTxOs and creates:

- one State NFT;
- three oracle marker NFTs;
- one paused protocol-state UTxO;
- three oracle UTxOs with inline datums;
- zero initial Coxy$ supply;
- zero initial CoxyR supply.

The bootstrap is build/sign first and submit only after explicit review.

### 8.2 Activation

After fresh oracle quorum verification, the governor uses `SetPaused False` to activate financial actions. Activation must preserve the state NFT, accounting and risk parameters except for the pause state transition.

### 8.3 Financial actions

Supported actions:

```text
mint-coxyusd
redeem-coxyusd
mint-coxyr
redeem-coxyr
```

Transactions are constructed, quoted, signed, reviewed, explicitly submitted and independently reconciled after confirmation.

## 9. Installation and Build

### 9.1 Current development baseline

The active development tree has been migrated to GHC 9.6.7 and the 55-test suite passes. The repository should be entered through its pinned Nix environment.

```bash
cd /path/to/coxy-usd-plutus-nix-v0.3.1-ghc967
nix develop
cd code
rm -rf dist-newstyle
cabal build all
cabal test all --test-show-details=direct
```

Expected current result:

```text
All 55 tests passed
Test suite wspace-tests: PASS
1 of 1 test suites (1 of 1 test cases) passed
```

Do not update Nix dependencies merely to suppress organization-move or deprecation warnings while stabilizing the release. Dependency modernization should be a separate maintenance change.

### 9.2 Public Preprod configuration

`preprod/config.json` must contain real public identifiers rather than example placeholders:

- governor payment key hash: exactly 56 hexadecimal characters;
- three distinct oracle operator payment key hashes: 56 hexadecimal characters each;
- four distinct seed UTxO references;
- each transaction ID: 64 hexadecimal characters;
- each output index: non-negative integer;
- minimum state lovelace: currently 5,000,000 in the example configuration.

No private signing-key contents belong in this file.

### 9.3 Offline vs online requirements

Offline / no Cardano node required:

- compile;
- run 55 tests;
- derive payment key hashes from existing public `.vkey` files using `cardano-cli address key-hash`;
- generate scripts after all public configuration values are known.

Online Preprod connectivity required by current operational scripts:

- discover/confirm unspent seed UTxOs;
- query protocol/oracle state;
- build transactions using current chain context;
- submit transactions;
- verify confirmations and replacement state.

## 10. How to Test What Is Already Working

### 10.1 Test A - source build

```bash
nix develop
cd code
cabal build all
```

Pass condition: build exits successfully.

### 10.2 Test B - unit/property/acceptance math suite

```bash
cabal test all --test-show-details=direct
```

Pass condition: all 55 tests pass.

### 10.3 Test C - public configuration validation

Before script generation, confirm the configuration has no placeholders and each public identifier has the required length. A simple pre-check is:

```bash
jq empty preprod/config.json

grep -n 'FILL_' preprod/config.json
```

Pass condition: valid JSON and no `FILL_` placeholders. Then check 56-character payment key hashes, 64-character transaction IDs, distinct oracle operators and four distinct `txId#index` seed references.

### 10.4 Test D - generate 10 Plutus scripts

From `code/wspace`:

```bash
./scripts/generate-preprod-scripts.sh
```

Count non-empty artifacts:

```bash
find preprod/generated \
  -maxdepth 1 \
  -name '*.plutus' \
  -type f \
  -size +0c | wc -l
```

Expected: `10`.

### 10.5 Test E - verify identity and deployment artifacts

```bash
./scripts/verify-preprod-scripts.sh
```

Pass conditions include:

- 10 non-empty Plutus V2 envelopes;
- manifest/checksum integrity;
- Coxy$ / `COXYUSD` identity;
- CoxyR / `COXYR` identity;
- expected token-name hex.

### 10.6 Test F - initialize acceptance evidence

```bash
./scripts/acceptance-preprod.sh init
RUN="$(cat preprod/acceptance/latest-run.txt)"
./scripts/acceptance-preprod.sh build-test "$RUN"
./scripts/acceptance-preprod.sh preflight "$RUN"
```

### 10.7 Test G - bootstrap and verify

Requires Preprod connectivity and funded transaction inputs.

```bash
./scripts/bootstrap-preprod.sh
./scripts/bootstrap-preprod.sh --submit "$(cat preprod/bootstrap/latest-build.txt)"
./scripts/verify-bootstrap-preprod.sh
./scripts/acceptance-preprod.sh record-bootstrap "$RUN"
```

Pass conditions:

- exactly one State NFT at the protocol state;
- exactly one marker NFT at each oracle validator;
- protocol paused;
- Coxy$ supply = 0;
- CoxyR supply = 0;
- four one-shot seeds consumed;
- collateral input preserved as required.

### 10.8 Test H - oracle quorum and activation

```bash
./scripts/oracle-status-preprod.sh --require-quorum
./scripts/activate-preprod.sh
./scripts/activate-preprod.sh --submit "$(cat preprod/bootstrap/latest-activation-build.txt)"
./scripts/acceptance-preprod.sh record-activation "$RUN"
```

### 10.9 Test I - required repeated financial sequence

The release gate requires this order:

```text
1 mint-coxyr
2 mint-coxyusd
3 mint-coxyusd
4 redeem-coxyusd
5 mint-coxyr
6 redeem-coxyr
7 mint-coxyusd
8 redeem-coxyusd
```

Each step is built, reviewed, submitted and recorded. After every step the recorder must prove state continuity and accounting equality.

### 10.10 Test J - adversarial fail-closed suite

```bash
./scripts/acceptance-preprod.sh adversarial "$RUN"
```

The suite should exercise stale oracle conditions, insufficient quorum, excessive deviation, legacy/tampered identity, wrong state continuity, expired/tampered transactions and other invalid conditions without deliberately broadcasting an invalid transaction.

### 10.11 Test K - public-only state recovery

```bash
./scripts/acceptance-preprod.sh recovery "$RUN"
```

Pass condition: a clean workspace using only public deployment data rediscovers the authoritative protocol/oracle state and matches the final accepted transaction state.

### 10.12 Test L - final release gate

```bash
./scripts/acceptance-preprod.sh gate "$RUN"
```

Required final result:

```json
{
  "release": "0.3.1",
  "gate": "FULL_PREPROD_ACCEPTANCE",
  "passed": true,
  "errorCount": 0
}
```

## 11. Planned Improvement 1 - Node-Free Preprod Configuration

### Target: v0.3.1.1

The current operator flow is too dependent on manual Cardano CLI/node knowledge. Add:

- configuration wizard;
- offline PKH derivation from public verification keys;
- public indexer/provider adapter for UTxO discovery;
- optional Coxy Wallet provider for bootstrap UTxO discovery;
- config schema validation before generator execution;
- explicit provider abstraction: local node, Koios/public indexer, self-hosted Cardano service;
- no requirement to expose signing keys to the provider.

This release should not modify the on-chain economics or script identities.

## 12. Planned Improvement 2 - Risk-Weighted Multi-Chain Collateral

### Target: v0.4.x

The long-term design should not permanently limit Coxy$ to ADA-only collateral. However, remote-chain balances cannot be trusted merely because an API reports them.

**Figure 3. Planned multi-chain collateral architecture**

![Planned Risk-Weighted Multi-Chain Collateral Architecture](coxy_spec_work/diagram-multichain-collateral.png)

### 12.1 Collateral tiers

- **Tier A - native:** ADA directly locked and verified by Cardano Plutus.
- **Tier B - proof-backed remote collateral:** BTC/ETH/etc. admitted only when the protocol can verify an approved lock/finality proof or equivalent trust-minimized mechanism.
- **Tier C - observed/supplemental reserve:** balances monitored for liquidity/insurance but not permitted to authorize Coxy$ issuance.

### 12.2 Required adapter fields

Each chain adapter must publish or prove:

```text
chain
asset
locked amount
USD value
proof type
proof age
finality / confirmations
risk haircut
maximum exposure
status / circuit-breaker state
```

### 12.3 Risk-adjusted collateral

Future Coxy$ minting should use eligible collateral after haircuts and concentration caps, not nominal market value.

Example concept only:

```text
eligible collateral = SUM(verified USD value × chain risk weight)
```

Actual weights and caps require simulation, audit and governance bounds before activation.

### 12.4 Coxy Wallet chain set

The Coxy Wallet multi-chain program currently includes/targets Cardano plus Bitcoin, Ethereum, Solana, XRP Ledger, BNB Chain, Dogecoin, TRON, Ethereum Classic and Midnight-related integration. Presence in the wallet does **not** automatically make an asset eligible collateral. Each chain must independently pass its proof, oracle, finality, liquidity, legal and operational-risk gate.

## 13. Planned Improvement 3 - Midnight Private and Compliant Coxy$

### Target: v0.5.x

Cardano should remain the public reserve/accounting truth. Midnight should become the private transaction layer.

**Figure 4. Planned Cardano + Midnight architecture**

![Planned Cardano + Midnight Private Coxy$ Architecture](coxy_spec_work/diagram-midnight-privacy.png)

### 13.1 Core design rule

```text
Midnight shielded Coxy$ outstanding <= Coxy$ locked / authorized by the Cardano core
```

Midnight must not independently create economic Coxy$.

### 13.2 Privacy goals

- hidden balances;
- hidden sender/recipient relationships;
- hidden transfer amounts;
- zero-knowledge transfer validity;
- replay/nullifier protection;
- private wallet state;
- local/self-hosted proof generation where practical.

### 13.3 Compliance-capable privacy

The protocol should be described as **compliance-capable**, not automatically legally compliant. Planned predicates include:

- valid credential from an accepted issuer;
- jurisdiction eligibility;
- sanctions/deny-list predicate;
- age or business-status threshold;
- credential expiry/revocation state;
- selective disclosure of only the required claim;
- scoped auditor/regulator disclosure without spend authority.

### 13.4 Current Midnight implementation baseline

As of 11 December 2026, Midnight public networks run Ledger 9. Official installation guidance lists a tested stack including Compact toolchain 0.37.0, language version 0.29.0, Midnight.js 6.0.0 and proof server 9.0.2. Because official release-note pages can lag the installation matrix, the implementation rule is to **pin the exact versions in the current target-network compatibility matrix and never use floating `latest` for production builds**.

Midnight supports shielded custom tokens and private balances. Identity/selective-disclosure tooling is still evolving; application-specific trust in issuers, credential status, replay protection and trusted time remains the application's responsibility.

## 14. Planned Improvement 4 - Cross-Chain Bridge / Proof Layer

### Target: v0.5.1-v0.5.2

The bridge must enforce:

```text
one Cardano lock -> at most one Midnight mint
one Midnight burn -> at most one Cardano unlock
```

Required controls:

- unique deposit/burn identifiers;
- replay/nullifier protection;
- finality threshold;
- bridge supply invariant;
- emergency pause isolated from the Cardano core;
- explicit federated-test status if a trustless proof is not yet available;
- no single Coxy server as the sole bridge authority;
- eventual migration to cryptographically verified cross-chain proofs where feasible.

## 15. Planned Improvement 5 - Liquidity Mesh

### Target: v0.6.0

USDCx and USDrf are planned as optional liquidity rails.

### 15.1 USDCx role

USDCx is available on Cardano via Circle xReserve and provides a Cardano-native route to USDC-backed liquidity. Planned uses:

- Coxy$/USDCx DEX liquidity;
- arbitrage reference market;
- cross-chain stable liquidity access;
- merchant settlement option.

USDCx must not become a hidden requirement for Coxy$ core solvency.

### 15.2 USDrf role

USDrf is available on Cardano as an RWA-backed stablecoin designed to track USD. Planned uses:

- optional Coxy$/USDrf liquidity;
- RWA ecosystem integration;
- optional user routing.

Its liquidity, credit, market and jurisdiction risks must be isolated from core Coxy$ solvency.

### 15.3 Protocol-owned liquidity

A portion of real protocol fees may later be directed under governed rules toward protocol-owned liquidity, for example Coxy$/ADA and Coxy$/USDCx, subject to treasury and security review.

## 16. Planned Improvement 6 - Risk Dashboard and Circuit Breakers

Future dashboards should separate:

### Core solvency

- eligible collateral by chain;
- Coxy$ liabilities;
- CoxyR supply/equity;
- risk-adjusted collateral ratio;
- oracle health.

### Cross-chain reserve health

- proof age;
- chain finality;
- collateral cap utilization;
- haircut;
- adapter status;
- emergency exclusion status.

### Market liquidity

- Coxy$/ADA depth;
- Coxy$/USDCx depth;
- Coxy$/USDrf depth;
- slippage at defined trade sizes;
- deviation from USD target.

Each chain and liquidity route requires an independently triggerable circuit breaker. Failure of one route must not force failure of the core if the remaining eligible collateral remains sufficient.

## 17. Roadmap

**Figure 5. Development roadmap**

![Coxy$ Development Roadmap](coxy_spec_work/diagram-roadmap.png)

| Release | Primary objective | Exit gate |
|---|---|---|
| **v0.3.1** | Cardano ADA-only acceptance baseline | 55 tests + 10 scripts + live bootstrap + 8 actions + adversarial + recovery + release gate PASS |
| **v0.3.1.1** | Node-free setup/provider abstraction | Config can be created and chain state discovered without a locally managed Cardano node; signing remains local |
| **v0.4.0** | Multi-chain collateral adapter framework | Adapter schema, proof classes, risk weights, caps and breakers tested without enabling unsafe remote minting |
| **v0.4.1** | BTC + ETH proof-backed collateral pilot | Preprod proof/finality/oracle integration and stress tests PASS |
| **v0.4.2** | Additional eligible Coxy Wallet chains | Each added chain independently passes adapter and risk gate |
| **v0.5.0** | Midnight shielded Coxy$ foundation | Shielded representation and private transfer invariants PASS on Midnight test network |
| **v0.5.1** | Privacy-preserving compliance | Credential/predicate/selective-disclosure tests PASS |
| **v0.5.2** | Cardano-Midnight bridge hardening | Supply conservation, replay protection, failure recovery and authority model PASS |
| **v0.6.0** | Liquidity mesh | USDCx/USDrf routes isolated from solvency; liquidity metrics and depeg breakers PASS |
| **v0.7.0** | Economic/security assurance | stress simulation, invariant review, independent audits and remediation complete |
| **v1.0** | Mainnet release candidate | all protocol, bridge, privacy, liquidity, governance and security gates approved |

## 18. Security Invariants

The roadmap must preserve these invariants:

1. Exactly one valid protocol State NFT identifies the canonical state.
2. The protocol state preserves its State NFT through every transition.
3. Coxy$/CoxyR supply deltas equal the mint/burn values authorized by their policies.
4. The protocol state must not trap user Coxy$ or CoxyR balances.
5. Actual state ADA equals the datum reserve accounting.
6. Protected state ADA cannot be redeemed.
7. Price-sensitive actions require a fresh coherent quorum.
8. Governance cannot set risk parameters outside hard validator bounds.
9. Remote-chain collateral cannot authorize minting unless its proof class is explicitly eligible and verified.
10. A chain adapter failure is isolated and can be excluded without forging reserve value.
11. Midnight shielded supply cannot exceed its authorized/locked Coxy$ backing.
12. Private compliance proofs must reveal only the minimum required claims.
13. No operator should need to disclose private signing keys to an indexer, bridge watcher or proof service.
14. Mainnet remains disabled until independent security and economic assurance gates pass.

## 19. Non-Functional Requirements

### Reproducibility

- pin compiler and dependency versions;
- retain generated checksums and manifests;
- keep acceptance evidence immutable;
- separate dependency maintenance from protocol-logic changes.

### Privacy

- no private keys, seed phrases or signing-key contents in logs/config/reports;
- Midnight proof generation should be local or self-hosted where practical;
- compliance credentials should use selective disclosure/predicate proofs rather than public PII.

### Availability

- loss of one oracle should be tolerated if a coherent valid pair remains;
- failure of one future chain adapter should be isolatable;
- failure of USDCx/USDrf routing must not make the Cardano core insolvent;
- Midnight outage must not erase Cardano reserve/redemption truth.

### Observability

- machine-readable status JSON;
- protocol/oracle health reports;
- collateral and liquidity dashboards;
- explicit PASS/FAIL release gates.

## 20. Mainnet Readiness Requirements

Mainnet must remain disabled until all of the following are complete:

- v0.3.1 full Preprod release gate;
- reproducible GHC/Nix package baseline;
- economic simulation across ADA and future multi-chain stress scenarios;
- oracle manipulation analysis;
- reserve exhaustion and bank-run simulation;
- bridge/adaptor threat modeling;
- Midnight privacy/bridge audit where applicable;
- independent Plutus/security audit;
- governance/upgrade/maintenance-authority review;
- incident-response and emergency-pause procedures;
- legal/regulatory review for each intended jurisdiction and compliance profile;
- operational key-management and disaster-recovery procedures.

## 21. References and Current Ecosystem Inputs

External ecosystem facts in this specification were checked against official sources on 11 December 2026:

1. Midnight Docs, **Install the toolchain** - https://docs.midnight.network/getting-started/installation
2. Midnight Docs, **Ledger 9 upgrade** - https://docs.midnight.network/relnotes/ledger-9
3. Midnight Docs, **Tokens** - https://docs.midnight.network/tokens
4. Midnight Docs, **Identity on Midnight** - https://docs.midnight.network/concepts/identity
5. Circle, **USDCx on Cardano Now Available via Circle xReserve** - https://www.circle.com/blog/usdcx-on-cardano-now-available-via-circle-xreserve
6. RealFi, **USDrf / sUSDrf product information** - https://realfi.co/ and https://realfi.co/faq

## 22. Final Product Direction

The target product is not merely a Djed-style ADA stablecoin. The intended end state is:

> **Coxy$ - a decentralized, overcollateralized stablecoin with Cardano as the canonical public solvency layer, bounded risk-weighted collateral across cryptographically verifiable chains, Midnight shielded settlement with selective disclosure, and optional USDCx/USDrf liquidity rails.**

The protocol must prefer **provable solvency over nominal reserve size**, **privacy over unnecessary disclosure**, **compliance proofs over public PII**, and **failure isolation over tightly coupled dependencies**.