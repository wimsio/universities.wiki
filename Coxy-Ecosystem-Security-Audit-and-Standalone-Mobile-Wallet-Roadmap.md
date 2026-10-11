**Review date:** 2026-10-11  
**Scope:** 11 Coxy ecosystem projects with source-level inspection of three uploaded archives.  
**Status:** Static source review, not a live penetration test, vulnerability exploit, deployed-configuration inspection or assertion of compromise.  
**Handling:** No session-file contents, signing-key contents, private phrases, PIN values, credential values or database usernames were inspected, copied or reproduced.

## A. Purpose and non-regression contract

Secure the Universities portal, Coxy Market, AI Digital Contest, DEX, LMS, Zonke, Coxy Wallet, Coxy Events, Explorer, converters/tools and asset mint/send while preserving working features, URLs, user accounts, economic rules, database records, blockchain scripts and the unified mobile-first `popupWallet.php` interface. Mobile browsers without extensions are the primary clients.

**Absolute functional constraints:**

1. Keep `popupWallet.php` accessible as the unified Coxy launcher, whether directly or via a backward-compatible adapter.
2. Preserve one-screen PIN-oriented access for ordinary wallet users. Improve its cryptographic protection; do not pretend that a short PIN alone is a high-entropy secret.
3. Preserve and test established Cardano transaction builders, marketplace and contest bridges, existing confirmation and retry logic, and external-provider payment workflows.
4. Preserve independent LMS username/password signup and sign-in. Integrate optional identity linking without forcing Coxy Wallet login as the only route.
5. Preserve all existing on-chain contract addresses/script hashes and transaction semantics unless a separately reviewed migration is expressly approved.
6. Preserve current transaction outcomes: only consider a purchase/reward paid when verified by the appropriate ledger/provider, never only from a browser callback.
7. Do not put unencrypted mnemonic, seed, private key, PIN or passphrase values into PHP, MySQL, logs, URL parameters, analytics, `postMessage` messages or app data.
8. Do not change contest eligibility or payout rules while implementing the security layer. One verified person, one vote per contest; creators do not enter or vote in their own contests; entrants cannot vote on their own entries, subject to the existing app rules.

## B. Archive inventory and confidence

| Archive | Files | Important security-relevant contents |
|---|---:|---|
| `universities.zip` | 6,811 | Universities root, Coxy Wallet, LMS, DEX, Coxy Market, Digital Contest, Explorer and tools. Includes 3,448 PHP session files under `lms/storage/sessions/`. |
| `zonke.zip` | 15,850 | Dev/jobs PHP services, escrow builders and dependencies. Includes a `.skey` file at `zonke/jobs/escrow-lucid-v4/escrow-ref-wallet/keys/ref-payment.skey`. |
| `coxy-event-saas(20261011-074936).zip` | 688 | Organizer/participant, SSO, media, payments and community commerce. Includes 9 PHP session files and historical `.phpv1` copies. |

The Universities LMS contains `lms/storage/.htaccess` with an Apache deny rule and Coxy Events contains `.sessions/.htaccess` with an Apache deny rule. Those existing defenses are useful but do not justify including live session artifacts in deployments or backups made available to others. Actual webserver access must be verified. No content of the session/key files was opened during this review.

## C. Findings register: evidence, significance and low-regression remediation

### C1. Critical: wallet passphrase and PIN in URLs and legacy logs

**Evidence:** `universities/popupWallet.php:10695-10714` constructs a URL query with a passphrase, email and PIN. `universities/savePassword.php:30-55` reads these from GET parameters and includes secret-bearing tracing calls. `universities/savePassword.php:121-131` constructs an email using the PIN. `universities/sendAssetsAPI.php:11-33` also reads PIN-related values using GET and traces them.

**Why it matters:** URL parameters can enter HTTP access logs, tracing tools and request-history systems, while emails and debug logs expand the number of places where sensitive information persists.

**Low-regression remediation:** First disable secret-bearing traces and PIN email content, mask legacy endpoints at the logging/proxy layer, add `no-store` and `no-referrer` policies and deny public access to logs. Update callers and endpoints together to accept credential operations only through authenticated JSON POST with a CSRF token and verified account ownership. During a short monitored transition the old route may return a generic migration response rather than process secrets; do not keep GET credential processing indefinitely. Retire legacy functions after regression tests. Independently assess whether previously exposed wallet recovery material requires generating new addresses and moving assets; re-encryption alone cannot undo prior compromise.

### C2. Critical: wallet secret-bearing browser debugging

**Evidence:** `universities/js/coxylib110.js:432-460` contains debug calls for cryptographic intermediates and decrypted mnemonic data.

**Remediation:** Remove debug calls involving secret-bearing values and disable network/console diagnostics for signing-key material. Add a source-level CI scanner that rejects use of sensitive variables in `console.*`, application loggers, exception messages, analytics and telemetry. Logs should use fixed event IDs and redacted non-sensitive metadata only.

### C3. Critical: server-managed wallet secret rendered into page JavaScript

**Evidence:** `universities/popupWallet.php:8891-8896` inserts a session passphrase into a JavaScript object. `:10537-10692` shows legacy decryption and key derivation depend on that value and on authenticated server retrieval of ciphertext.

**Remediation:** Create a client-only wallet vault and a copy-first migration. Decrypt legacy wallet material only during an explicitly authorized migration, wrap it locally under an independent high-entropy vault key and store only authenticated ciphertext in IndexedDB. Do not render a server session passphrase into HTML after migration. Validate the derived address and network exactly before enabling the new vault; retain the old address and the original account until the user verifies backup and recovery. If legacy key material is considered compromised, perform a separate address/asset-transfer migration.

### C4. High: client-only lockout is not an enforcement boundary

**Evidence:** `universities/popupWallet.php:9581-9601` initializes locked state and attempt counters from localStorage; `:10406-10445` uses this state to count failed attempts. Auto-lock and watch-only checks are present at `:9612-9658` and should remain.

**Remediation:** Keep auto-lock for usability and memory protection. Move account login throttling to a server-side, durable limiter bound to account and credential/verified device. For offline wallet decryption, a short PIN cannot resist ciphertext theft or attempts outside the browser: combine convenience PIN with a high-entropy locally protected vault key, passkey-supported wrapping where available or a stronger recovery passphrase. Do not represent editable localStorage counters as a cryptographic limit.

### C5. Critical to investigate: Zonke packaged signing key

**Evidence:** `zonke/jobs/escrow-lucid-v4/escrow-ref-wallet/keys/ref-payment.skey` exists in the archive; content was not accessed.

**Remediation:** Identify owner, role, network and whether the key is a disposable test key through an authorized human process. If the key is live and the archive was shared, evaluate incident response, authority/key rotation and moving controlled assets. Do not log or send the key for audit. Exclude all key material from future source archives and add blocking packaging rules. Deploy server-side signers only in separately isolated infrastructure, never inside public web directories.

### C6. High: Zonke credential logging and wallet ownership checks

**Evidence:** `zonke/jobs/api/pin.php:30-46,94-100` traces PIN-related and decrypted information. `zonke/jobs/api/login.php:59-65,177-183` traces related authentication material. `zonke/jobs/api/get_wallet.php:18-25` traces a session token. `zonke/jobs/api/save_wallet.php:20-75` accepts wallet metadata and ciphertext from a JSON request but has no explicit authenticated-account ownership check visible in that endpoint. The relevant files import shared session code, so any central controls must be verified before assigning exploitability.

**Remediation:** Remove sensitive logging; enforce server-derived account identity, CSRF, ownership and row-level access controls on every wallet read/write. Replace legacy direct string-built SQL with prepared statements; retain compatible data formats while migrating historical credential hashes. Audit dev/jobs route exposure, escrow witness authorization and the signer queue. Verify that the shared imports cannot be bypassed.

### C7. High: untrusted app and wallet sharing an origin

**Evidence:** Wallet bridge listeners at `universities/popupWallet.php:15565-15581,16439-16460,17663-17718` check both `event.origin` and iframe `event.source`, which is good. However, multiple applications run under the Universities origin and can share origin-scoped browser storage and page-level script authority.

**Remediation:** Keep existing source/origin checks and add exact app-ID, operation scope, request ID, nonce, expected chain/network, amount, recipient, expiry, replay tracking and one-time user approval. Never put keys or PINs in messages. Introduce an isolated wallet-owned origin after proving cross-origin mobile compatibility. On `zonke.me` and browsers that block iframe storage/cookies, use a top-level wallet redirect and short-lived handoff instead of depending on a third-party iframe.

### C8. High: third-party script supply chain inside wallet surface

**Evidence:** `universities/popupWallet.php` imports scripts from `cdnjs.cloudflare.com`, `cdn.jsdelivr.net` and `unpkg.com` alongside local scripts. The large page includes inline scripting.

**Remediation:** Lock versions, vendor/serve audited crypto/signing code from a controlled origin with integrity checks and inventory, disallow unreviewed dynamic script changes and move all third-party content out of the high-trust signing origin. Deploy CSP in report-only mode before enabling enforce mode; migrate inline scripts to nonce- or hash-authorized modules in smaller releases.

### C9. Medium: wallet's built-in CIP-30 provider is not yet a full external dApp implementation

**Evidence:** `universities/popupWallet.php:14640-14668` includes a provider whose `getUtxos` returns null and whose `signTx`/`signData` throw. This may be deliberate because marketplace and contest operations use custom internal bridges.

**Remediation:** Keep the working custom bridges. Do not promise generic CIP-30 functionality until UTxO reads, address/network reporting, signTx/signData, permissions, user review and errors pass conformant tests. The new per-app broker should translate supported requests to trusted chain-specific signing adapters.

### C10. Medium: events, LMS and DEX already have valuable security primitives

**Evidence:** LMS `includes/bootstrap.php:49-121`, `includes/auth.php:77-108` and `includes/security.php:23-89,150-171` implement protected session handling, CSRF integration, login rotation and rate limits. Events `shared/helpers.php:765-875,1255-1306,1320-1365` uses signed account cookies, auth checks and CSRF. Events `addons/community-commerce/webhook-nowpayments.php:5-11` authenticates and deduplicates notifications. DEX `dex/api/cardano-build.php:20-47` checks quote expiry, a quote seal and deterioration before building.

**Remediation:** Reuse, harmonize and test the existing controls rather than replacing them. Make server-side rate-limiting fail safely when backing storage is unavailable. Enforce session-bound CSRF and strict tenant/owner authorization. Reconfirm quote fields against full signed transaction outputs. For payment webhooks, return a retryable failure on transient verified-processing errors rather than always acknowledging 200 after an exception, and persist events idempotently.

### C11. Medium: session files and historical versions shipped in source archives

**Evidence:** 3,448 LMS and 9 Events PHP session files plus several historical wallet and PHP copies appear in the uploaded archives.

**Remediation:** Remove runtime state from release archives and version control, store sessions outside docroot where possible, apply both webserver and filesystem restrictions, invalidate session files when rebuilding non-production packages, and prevent archival PHP copies from being invoked as independent live authentication routes. Do not delete the established active route without a redirect and compatibility check.

### C12. Pending validation

The static review does not prove live exploitability or verify production server headers, access controls, signers, the complete 11-app transaction flow, dependency provenance, device-specific browser behavior or databases. A controlled preproduction assessment is required. No customer data, runtime secrets or actual signing-key contents were used.

## D. Target architecture: standalone wallet and cross-app Coxy Security Core

```text
Mobile Browser / PWA / Desktop Browser
        |
        v
  Coxy Wallet UI (retain popupWallet.php user experience)
        |
        +-- Wallet identity/session: PIN UX, passkey, email verification
        |       (account authentication, device registration, revocation)
        |
        +-- Local encrypted vault (wallet origin only)
        |       independent high-entropy key; encrypted IndexedDB records
        |       copy-first import; address proof; secure backup/recovery
        |
        +-- Trusted transaction firewall
        |       exact transaction inspection + explicit user approval
        |       chain/network/asset/recipient/fees/contract checks
        |
        +-- Permission broker and one-time request registry
        |       verified caller app, nonce, expiry, scopes, replay blocking
        |
        +-- Chain-specific signers (Cardano, EVM, BTC-like, Solana,
        |       XRP, TRON and additional supported integrations)
        |       adapters declare READ / BUILD / SIGN / SUBMIT capability
        |
        +-- Auditable transaction network clients and confirmations
        |
        +-- App launcher with existing project tabs/iframes
                 |
                 +-- Universities / LMS / Coxy Market / Contest / DEX
                 +-- Zonke / Events / Explorer / Tools / Mint and Send
```

**Trust boundaries:** App services never receive private key material; the browser wallet origin never trusts application-supplied transaction descriptions without decoding and validating the actual binary transaction. The backend enforces account and business authorization independently; browser UI gating is never the sole control. Signing grants are short-lived and bound to one intent or an explicitly bounded collection of intents. A passkey authenticates an account; it does not automatically function as a Cardano/EVM/BTC spending key.

### Wallet custody and PIN model

- **Legacy mode (temporary):** Existing server-assisted encrypted wallet, unchanged during initial hotfix. Remove unsafe transport and logging immediately.
- **Secure browser mode (new default after testing):** Independent local vault with a randomly generated high-entropy secret; AES-256-GCM encrypted material stored in IndexedDB; device- or passkey-assisted wrapping when supported; PIN as an easy UI unlock factor rather than the only source of cryptographic entropy. Never export raw material to another app.
- **Recovery mode:** User-controlled offline backup and test restore; never email a wallet secret. Users without supported device-bound protection must be offered a stronger recovery secret rather than an insecure PIN-only claim.
- **Watch-only mode:** Allowed public addresses, balances and histories, permanently prohibited from signing.
- **High-value mode:** Require stronger transaction authorization and optionally external hardware/native secure-key protection. A pure web app cannot guarantee the isolation properties of a hardware wallet or operating-system keystore against malicious scripts in the wallet origin.

### Mobile and cross-site requirements

The wallet must work without Chrome, Firefox or Safari wallet extensions. Browser first, installable PWA second, native wrapper optional. Android Chrome, Samsung Internet, Android Firefox, iOS Safari and iOS Chrome require explicit test coverage. Prefer a direct in-page wallet interface when already on Universities; support full-page redirect and return on separate origins such as Zonke, where embedded storage or popups can fail. Do not put authentication or signing into URL query parameters.

To preserve continuity, deploy the new engine behind the existing `popupWallet.php` navigation. Gradually migrate the signer into an isolated wallet origin; leave legacy URLs alive as launchers. Keep a tested redirect/return fallback for phones without reliable cross-origin iframe state.

### One-time wallet request envelope (conceptual; no credentials)

```json
{
  "version": "1",
  "request_id": "random-single-use-id",
  "app_id": "registered-app-id",
  "origin": "exact-origin",
  "action": "cardano.sign_transaction",
  "network": "preprod",
  "transaction_digest": "hash-of-exact-unsigned-transaction",
  "intent_digest": "hash-of-reviewed-intent",
  "expires_at": "short-expiry",
  "nonce": "random-single-use-nonce"
}
```

The wallet must correlate this envelope with the verified browser caller and its server-side app registration. It must decode and compare the *real transaction bytes* to the human-readable preview before approval. A request signature or capability is not a blanket entitlement to spend. The response returns only a narrow result such as a witness or a confirmed transaction hash, never a key or PIN.

### Signing policy examples

- Cardano: correct mainnet/preprod network ID, input ownership, decoded outputs, address and native assets, policy/script hashes, mint/burn amounts, deposits, fee, validity interval, change and collateral; integer lovelace.
- EVM/BNB: chain ID, nonce, max fee, destination, native-token value, method selector, decoded ERC-20 approvals/allowances and contract simulation where possible.
- Bitcoin/Dogecoin: PSBT inputs, output addresses, fee, change, script types and dust; detect unapproved extra outputs.
- Solana: cluster, recent blockhash, program IDs, account metas, lamport/token deltas and delegate approvals.
- XRP/TRON: destination details, destination tag where required, token trust-line or contract consequences, fees and anti-replay fields.
- Midnight: rely only on supported official wallet/SDK signing integrations. The inspected wallet UI says Midnight remains on an external connector; a browser-only standalone replacement is a separate compatibility milestone and must not be falsely advertised as ready.

## E. Application-specific hardening objectives

| App | Controls to add or verify without changing business logic |
|---|---|
| Universities | Credential-safe legacy endpoint migration, account recovery, passkey registration, consent-based SSO tickets, role-based API access, secure media. |
| Coxy Market | Per-action wallet capabilities, NFT ownership verification, escrow/listing status, purchases only after chain confirmations, secure paid-download entitlements, safe rich-text rendering, upload scanning. |
| AI Digital Contest | One verified human ID per contest voter, creator/entrant conflict exclusions, signer-bound eligibility, rate limits, reviewable audits, immutable reward calculations, confirmation/finality and dispute paths. |
| DEX | Quote/tx-binding, provider webhook authenticity, stale quotes, proper chain routing, signed transaction review, slippage, refund state machines, idempotent submissions and status polling. |
| LMS | Keep local account login, session and vendor privileges; enforce row-level school boundaries on users, courses, payments, assessments and files; PayFast/NOWPayments webhook validation; privacy of student/peer assessments. |
| Zonke | Secure session, account-bound encrypted wallet store, remove traces of sensitive information, isolate escrow signing, check required signers/on-chain state, validated file uploads and dispute transition authorization. |
| Coxy Wallet | Trusted local vault, PIN UX plus stronger key material, passkeys and backups, no plaintext secrets outside wallet memory, app grants, transaction firewall, per-chain capability declaration, auto-lock. |
| Coxy Events | Reuse signed cookies and roles, secure Coxy account linking, CSRF protection, attachment safety, organizer ownership, webhook retry behavior and ticket/check-in anti-replay. |
| Explorer | Read-only public API, allowlisted routes, bound parameters, caching, abuse throttling, no script privileges into signer. |
| Converters/tools | Stateless read-only operation by default, input-size/CPU limits, sanitization, no wallet/session secrets or accidental `postMessage` signing permissions. |
| Mint/send assets | Same trusted transaction preview and signing policy for send, mint, burn and policy actions; guard metadata uploads and calculate fees in exact integers. |

## F. Incremental releases with gates

### S0 - Immediate containment / hotfix (no visible UX change)

**Deliverables:** Eliminate PIN/passphrase/mnemonic logging and email exposure; remove GET credential transport; make log and session artifacts inaccessible; review Zonke signing key handling; retain wallet/navigation/PIN semantics. Use a targeted patch, not an entire project repackage.  
**Gate:** Sensitive-value static checks find zero forbidden traces. Current PIN login and all 11 navigation paths pass smoke tests. No secret-bearing request URL is emitted; correct login and failed login continue to work.

### S1 - Shared security baseline, inventory and observability

**Deliverables:** `coxy-security-core/` PHP-compatible shared library for secure bootstrap, session, CSRF, account/tenant roles, rate limiting, audit event classification, unified response errors and feature flags. Security event logs never contain keys or PINs. Establish production file manifests, baseline dependency bill of materials and tests.  
**Gate:** Existing LMS and Events security modules remain working; no duplicate cookie collision and no cross-tenant authorization bypass. Rollback configuration is tested.

### S2 - Wallet identity and device registration

**Deliverables:** Optional platform passkeys for account authentication, email/phone verification as appropriate, device list/revocation, durable login lockouts, anti-CSRF login flows and narrowly scoped SSO handoffs. Preserve local LMS login.  
**Gate:** PIN-based usage remains simple on supported mobile devices. Failed PIN attempts cannot be reset merely by clearing localStorage for online account auth. Lost-device and recovery flows tested without disclosing wallet secrets.

### S3 - Standalone local encrypted wallet vault

**Deliverables:** Secure browser vault, copy-first account migration, versioned encryption format, restore test and watch-only mode, wallet-local key derivation, source-secret removal from session-rendered JavaScript. Cardano first, configured chains next.  
**Gate:** Existing derived addresses match, correct network on every migration, legacy account untouched until verified, offline storage clearing produces an intelligible recovery flow and signing works without the Universities credential session after migration.

### S4 - Trusted signer, app permissions and transaction firewall

**Deliverables:** One signer broker, exact app binding, user-approved operations, transaction decoding, nonce/expiry/replay protection, full review cards and audit trails without secrets. Retain old marketplace/contest message formats through adapter wrappers.  
**Gate:** Tampered recipient, chain, amount, fee, mint policy or calldata fails closed; signing cannot be silently triggered by iframe messages; legitimate legacy operations still pass.

### S5 - Independent wallet PWA and cross-origin mobile handoff

**Deliverables:** Stable standalone wallet route/origin, installable manifest and limited static caching, tested redirect/return fallback, app link/deep link and mobile transaction-approval UX. Avoid caching account, secret, transaction approval and API responses.  
**Gate:** No extension needed on supported phone browsers; works with third-party cookies blocked. A failed popup/iframe still permits a top-level signing round trip; wallets do not leak credentials to URLs.

### S6 - 11-app incremental hardening and chain adapters

**Deliverables:** Migrate each app to security-core middleware, add row/tenant ownership controls, event/payment confirmation states, policy-driven chain adapters, signed payloads, DID-based contest rules and project-specific regression suites.  
**Gate:** Each app passes old feature tests AND its new security tests before the next app is changed. Midnight mobile compatibility stays gated until official signing support has been proven.

### S7 - Independent preproduction verification and production rollout

**Deliverables:** Automated security scans (SAST, dependency audit, secrets-pattern checks, CSRF/IDOR tests), professional manual review, backup recovery drill, production canary flags, incident runbook, monitoring and rollback. Target OWASP ASVS 5.0 Level 2 for web services and additional Level 3 controls for transaction custody/signing.  
**Gate:** No open critical/high findings for key custody or transaction signing. Canary users complete end-to-end transactions, monitored failure rates do not materially regress and restore/rollback has been rehearsed.

## G. Regression test catalogue

1. Universities: create account, verify email, PIN login, logout, profile, app navigation, mobile browser, session expiry and reset.
2. Wallet: receive/send native assets, balances, encryption self-test, address derivation and recovery, watch-only rejection, transaction review, autolock, chain switching and failed attempts.
3. Coxy Market: list, sell, buy, cancel, update, digital-media entitlement, resume pending transaction and verify confirmed order.
4. Digital Contest: create contest, join, submit media, creator cannot enter/vote own contest, contestant cannot vote own entry, one verified human one vote, settle/refund/claim, unchanged 67/20/13 fee split where applicable.
5. DEX: valid and expired quote, ADA swaps (including existing ADA->XRP success path where feasible), refusal on wrong network, fee/slippage review and provider callback retries.
6. LMS: independent signup/login, schools, vendor roles, enrolment, price rendering in ADA/USD/fiat, PayFast and NOWPayments checkout, course progress, peer assessments and certificates.
7. Zonke: new job, bids, escrow funding, milestone approval, dispute and witness signing, attempt to edit another user's wallet record, upload type enforcement and escrow on-chain confirmation.
8. Events: organizer and participant signup, SSO handoff, RSVP, check-in, photo/video access, paid resource purchase and payment callback replay.
9. Explorer: read-only queries, bounded parameters, rate limits, network modes, and no signing API calls.
10. Converters: correct outputs, malformed input, large-input limits and no wallet permission grants.
11. Assets: send/mint/claim and network fee preview, recipient change detection, unsigned request expiry and correct confirmation/recovery after navigation.

**Devices:** Android Chrome, Android Firefox, Samsung Internet, iOS Safari, iOS Chrome, desktop Chrome/Firefox. Repeat with cookies restricted and the wallet running as both a standard tab and installed PWA.

**Negative security tests:** No secret in URLs, HTML source, console or log; stale/duplicate signing requests rejected; untrusted iframe origins rejected; same-origin app lacks blanket wallet authority; CSRF, XSS and IDOR test cases fail safely; wrong-network and wrong-receiver transactions rejected; two concurrent requests cannot reuse one approval; backend rejects another school's records; no unsafe webhook retries or double settlement.

## H. Operational rules and source control

- Keep actual session data, user uploads, application environment files, signing keys and secret logs outside deployable web source packages. Do not collect them in development archives.
- Version source changes as focused upgrades; keep prechange checksums/manifests and restore points with appropriately protected backups.
- Add automated tests for *observable behaviour* before touching wallet internals; do not use broad search-and-replace across 18 historical wallet copies.
- All database schema changes should be additive at first, with dual-read or migration-version support and reversible deploy sequencing.
- Do not expose on-chain values or credentials in audit telemetry. Store opaque identifiers and hash-only transaction metadata as needed.
- Publish a per-chain capability manifest: tested network, READ, BUILD, SIGN, SUBMIT, backup and recovery, as appropriate.
- Encrypting old wallet data under a new envelope does not make already-disclosed seeds safe; a verified incident may require a fresh wallet and on-chain asset migration.

## I. Reference security specifications

- OWASP ASVS 5.0: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Authentication: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Session Management: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP Password Storage: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Passkey Security: https://cheatsheetseries.owasp.org/cheatsheets/Passkey_Security_Cheat_Sheet.html
- OWASP CSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Third Party JS: https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Javascript_Management_Cheat_Sheet.html
- W3C WebAuthn Level 3: https://www.w3.org/TR/webauthn-3/
- Cardano developer wallet integration: https://developers.cardano.org/docs/developers/curriculum/dapps/connect-a-wallet/

## J. Next executable milestone

**Coxy Security Core S0 - Credential Exposure Hotfix:** make the smallest supported fixes in `popupWallet.php`, `js/coxylib110.js`, `savePassword.php`, `sendAssetsAPI.php`, `pin.php` and their Zonke equivalents, plus packaging exclusions for logs/session/key files. Include exact file-level diffs and a backwards-compatibility checklist. Deploy only after verifying current login, signature, market, contest, course and payment flows in a staging copy. Follow with S1 only after this hotfix passes.