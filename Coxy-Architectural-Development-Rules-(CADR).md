# Coxy Architectural Development Rules (CADR)

**Version:** 1.0.0 — Initial engineering standard  
**Date:** 25 November 2026  
**Status:** Proposed for adoption as the normative Coxy engineering baseline  
**Scope:** Wallets, dApps, DEXs, DeFi protocols, payment and financial applications, credit engines, developer SDKs, APIs, smart contracts, installers and supporting infrastructure  
**Primary web runtime:** PHP 8.6, vanilla JavaScript (ES modules), semantic HTML, CSS and MySQL/MariaDB  
**Architecture:** Security-first, functional core / imperative shell, immutable values, explicit dependencies, modular and additive development  
**Deployment objective:** Affordable, portable, self-hosted web applications with cPanel/shared-hosting compatibility where the threat model permits it; stronger isolation where it does not.

> **Engineering constitution:** Make invalid states difficult to represent, unsafe operations difficult to invoke, errors easy to understand, and correct behaviour independently verifiable. Assume an attacker can read every line of the published source code. Security must come from verified authorization, well-designed boundaries, strong cryptography, isolation and operational controls — never from secrecy of the implementation.

This document defines requirements, recommended practices, measurable release gates and a migration plan. It is not a claim that any existing Coxy release already satisfies them, nor a certification, legal opinion or proof of end-to-end security. Existing systems require a source audit and deployment-specific acceptance tests.

## Table of contents

- [01. Purpose and scope](#01-purpose-and-scope)
- [02. Why vanilla PHP and JavaScript](#02-why-vanilla-php-and-javascript)
- [03. Security-first principles and risk classification](#03-security-first-principles-and-risk-classification)
- [04. Haskell-inspired immutability and pure functions](#04-haskell-inspired-immutability-and-pure-functions)
- [05. Architecture and dependency direction](#05-architecture-and-dependency-direction)
- [06. Directory structure, packaging and module boundaries](#06-directory-structure-packaging-and-module-boundaries)
- [07. PHP 8.6 server-side engineering](#07-php-86-server-side-engineering)
- [08. SQL, data integrity and independent database routing](#08-sql-data-integrity-and-independent-database-routing)
- [09. JavaScript, HTML, CSS and mobile-first user experience](#09-javascript-html-css-and-mobile-first-user-experience)
- [10. Identity, authentication and cryptography](#10-identity-authentication-and-cryptography)
- [11. Universal multi-dApp API, SDK and tenant isolation](#11-universal-multi-dapp-api-sdk-and-tenant-isolation)
- [12. On-chain development and smart-contract security](#12-on-chain-development-and-smart-contract-security)
- [13. Off-chain transaction building, signing and submission](#13-off-chain-transaction-building-signing-and-submission)
- [14. DeFi, DEX, payment and financial integrity](#14-defi-dex-payment-and-financial-integrity)
- [15. Formal methods and provable behaviour](#15-formal-methods-and-provable-behaviour)
- [16. Human-readable code and documentation inside code](#16-human-readable-code-and-documentation-inside-code)
- [17. Human-readable errors and PHPMyLog / MyLogPHP](#17-human-readable-errors-and-phpmylog--mylogphp)
- [18. Testing strategy: Jimba, unit, property and integration tests](#18-testing-strategy-jimba-unit-property-and-integration-tests)
- [19. Coverage, mutation testing and regression gates](#19-coverage-mutation-testing-and-regression-gates)
- [20. Static analysis, architecture linting and security tools](#20-static-analysis-architecture-linting-and-security-tools)
- [21. Scalability, efficiency and cross-platform portability](#21-scalability-efficiency-and-cross-platform-portability)
- [22. Shared hosting, cPanel and secure deployment](#22-shared-hosting-cpanel-and-secure-deployment)
- [23. Git, GitHub, peer review and collaborative development](#23-git-github-peer-review-and-collaborative-development)
- [24. CI/CD, secure supply chain and reproducible releases](#24-cicd-secure-supply-chain-and-reproducible-releases)
- [25. Open-source licensing and public-source threat model](#25-open-source-licensing-and-public-source-threat-model)
- [26. Operations, observability, resilience and incident response](#26-operations-observability-resilience-and-incident-response)
- [27. Technical documentation and developer experience](#27-technical-documentation-and-developer-experience)
- [28. Additive modular development and technical roadmap](#28-additive-modular-development-and-technical-roadmap)
- [29. Definition of done and release acceptance checklist](#29-definition-of-done-and-release-acceptance-checklist)
- [30. Glossary of terms](#30-glossary-of-terms)
- [31. Reference standards, documentation and tool resources](#31-reference-standards-documentation-and-tool-resources)
- [32. Adoption and maintenance of this standard](#32-adoption-and-maintenance-of-this-standard)

## 01. Purpose and scope

Coxy builds financial and blockchain applications intended to run across browsers, mobile devices and hosting providers, including environments without SSH, Node.js or persistent workers. The development standard must work for both small self-hosted projects and substantially larger deployments. A small application should not need enterprise infrastructure merely to install, but financial risk must not be hidden to preserve low hosting costs.

- **CADR-GOV-001 — MUST:** Apply this standard end to end: smart contracts, chain adapters, off-chain transaction builders, server-side PHP, SQL, JavaScript, HTML/CSS, identity, SDKs, deployment, operations and documentation.
- **CADR-GOV-002 — MUST:** Treat an on-chain transaction, an off-chain authorization and the corresponding application accounting as distinct operations with explicitly defined consistency guarantees.
- **CADR-GOV-003 — MUST:** Establish one canonical source tree and versioned public interfaces for each product. Never make a production installation the only copy of a fix.
- **CADR-GOV-004 — MUST:** Maintain compatibility and security acceptance baselines for known-working features. Changes to one module cannot silently disable or bypass another module's controls.
- **CADR-GOV-005 — MUST:** Document supported networks, environments, assets, trust boundaries, custody model and unsupported operations. A feature is not supported simply because a button, interface or adapter exists.

### 1.1 Normative language

| Term | Meaning |
| --- | --- |
| MUST / MUST NOT | Mandatory; a violation blocks release unless a narrowly scoped, permitted exception is approved. |
| SHOULD / SHOULD NOT | Default requirement; a documented rationale is required for deviation. |
| MAY | Optional, subject to all applicable security and compatibility requirements. |
| Release gate | A reproducible check with a recorded result, evidence and owner. |
| Evidence | Test output, review record, threat model, verified artifact hash, benchmark, proof result or deployment acceptance record. |

Each rule has a stable identifier. Pull requests, tests, audit findings and architecture decision records (ADRs) reference the relevant identifiers. Use a rule ID rather than relying on remembered conversational instructions. Never label a control implemented solely because a rule appears in this document.

## 02. Why vanilla PHP and JavaScript

### 2.1 Technology decision

Coxy chooses a framework-free production application architecture by default. The motivation is widespread PHP hosting support, inexpensive entry-level deployment, direct access to browser standards, small runtime dependencies, straightforward debugging and code that people and AI-assisted tools can readily inspect. Keeping business logic independent of presentation and transport also allows later adoption of React, Vue or a server framework without replacing the financial domain core.

PHP 8.6.0 became generally available on 19 November 2026, according to the PHP release announcement [R01]. PHP's support table lists active support for 8.6 through 31 December 2028 and security support through 31 December 2030 [R02]. W3Techs reported PHP on 67.9% of surveyed websites whose server-side language was known on 24 November 2026 [R03]. This is a website-technology survey, not a measurement of all server workloads, transactions or application code.

Vanilla code is not automatically more secure or faster than a framework. A framework may supply valuable, reviewed security controls; removing it transfers responsibility to Coxy. Similarly, cPanel/shared hosting can reduce entry cost and deployment friction, but is not universally the cheapest, fastest or safest option under every workload. Performance and total cost must be measured.

### 2.2 Technology baseline

| Layer | Default | Constraints |
| --- | --- | --- |
| PHP | PHP 8.6.x, latest approved stable security patch | PHP 8.5.x compatibility is a separately tested temporary hosting profile, not an automatic downgrade. |
| JavaScript | Standard ES modules, modern browser APIs, optional JSDoc type checking | No mandatory frontend build step or browser extension. |
| HTML/CSS | Semantic HTML, responsive CSS, progressive enhancement | No compulsory UI framework. |
| SQL | Supported MySQL or MariaDB with InnoDB-compatible transactional tables | Test each declared engine/version separately; dialects are not interchangeable in all cases. |
| On-chain | Chain-native, maintained languages and toolchains | Cardano Plinth/Aiken/Helios, Solidity, or other chain-native tools only where supported and verified. |
| Crypto | Audited libraries and standard primitives | No custom cryptography or fallback that weakens security. |
| Packaging | Composer autoload and pinned dependencies where needed; release ZIP | Development tools stay outside public roots and production bundles. |
| Source | Git and GitHub (or equivalent controlled Git remote) | Protected branches, reviewed releases, reproducibility and license tracking. |

- **CADR-STACK-001 — MUST:** Develop and run CI against PHP 8.6; declare the exact minimum PHP version in the package manifest and installer. If a PHP 8.5 compatibility profile is promised, use syntax/APIs compatible with 8.5 or separately package compatible code, and pass the same security gates on it. Never use unsupported PHP in production.
- **CADR-STACK-002 — MUST:** Avoid prerelease runtimes for production and monitor official security notices. PHP 8.6 compatibility must be verified against the actual host, extensions, dependencies and migration notes.
- **CADR-STACK-003 — MUST:** Distinguish framework-free runtime code from dependency-free code. Use well-maintained libraries for cryptography, WebAuthn, chain serialization and other specialist capabilities where writing them internally creates unnecessary risk.
- **CADR-STACK-004 — SHOULD:** Prefer simple modules, PSR-4 autoloading, standard PHP interfaces, plain HTTP contracts and portable SQL. Do not invent a large general-purpose internal framework under the name of vanilla development.
- **CADR-STACK-005 — MUST:** Require an ADR, performance evidence, migration strategy and security impact assessment before adopting a framework or major runtime dependency. A future framework may replace a UI or transport adapter, not the meaning of a domain invariant.

## 03. Security-first principles and risk classification

### 3.1 Non-negotiable principles

- **CADR-SEC-001 — MUST:** Deny by default; authorize each operation server-side or on-chain at its authoritative boundary. UI visibility is never an authorization control.
- **CADR-SEC-002 — MUST:** Apply least privilege, separation of duties, minimization of exposed functionality, defense in depth, secure defaults and complete mediation. Restrict permissions by action, tenant, account, network and resource.
- **CADR-SEC-003 — MUST:** Assume public source, hostile browser input, malicious dApps, compromised third-party scripts, replay, stolen sessions, malicious RPC responses, supply-chain compromise and operator mistakes.
- **CADR-SEC-004 — MUST:** Fail closed for signing, authentication, grant validation, spending, settlement and credit issuance. An unavailable authority must produce an unavailable result, not an approved or zero-balance result.
- **CADR-SEC-005 — MUST:** Separate testnet, staging and mainnet by identity, configuration, credentials, database, origin, provider endpoint and release approval. Mainnet financial writes are disabled by default until explicitly authorized.
- **CADR-SEC-006 — MUST:** Reduce the trusted computing base (TCB). Keep signing, authorization, settlement and value-accounting code small, reviewed and isolated from UI, logging and optional integrations.
- **CADR-SEC-007 — MUST:** Model privacy and availability as security properties. A public blockchain is not a place to store passwords, personal data, private credit metadata, recovery material or confidential business records.
- **CADR-SEC-008 — MUST:** Maintain a threat model and data-flow diagram per product and per material architecture change; include assets, trust boundaries, abuse cases, attacker capabilities, mitigations, residual risk and owners.
- **CADR-SEC-009 — MUST:** Maintain a control-to-evidence matrix against the applicable stable OWASP ASVS requirements [R05], with API-specific risks from [R13] and implementation guidance from [R14]. Target ASVS Level 2 as the default for authenticated applications and Level 3 for high-assurance financial surfaces where applicable. Record the selected requirements and justified non-applicability; do not claim ASVS compliance from the target alone.

### 3.2 Risk levels

| Level | Examples | Minimum assurance profile |
| --- | --- | --- |
| R0 — Public/read-only | Documentation, public explorer view | Input/output security, dependencies, automated tests, review. |
| R1 — Application data | Profiles, public registration, nonfinancial content | Auth, tenant isolation, privacy, DB integrity, web security review. |
| R2 — Financial/testnet | Testnet signing, payment intent, grants, test credit engine | R1 plus property tests, negative security tests, integration and chain conformance, rollback/recovery tests. |
| R3 — High-value/mainnet | Custody, private-key handling, smart-contract funds, DeFi settlement, bridge, admin upgrade authority | R2 plus independent security review, formal assurance where applicable, external audit for novel/high-risk code, incident controls, stronger hosting isolation and explicit launch approval. |

Classify each component at its highest credible impact; a read-only grant API that controls access to spending is not R0. Risk levels are Coxy policy classifications, not regulatory designations.

## 04. Haskell-inspired immutability and pure functions

The goal is to make computation deterministic and dependencies visible, borrowing the discipline of Haskell without pretending PHP provides the same type system or effect guarantees.

- **CADR-IMM-001 — MUST NOT:** Introduce mutable global configuration, `$GLOBALS`-based domain dependencies, `global $cfg`, or shared top-level variables for application logic. A public entrypoint may perform minimal bootstrapping; it must not leave application data in a shared include scope.
- **CADR-IMM-002 — MUST:** Use `const` or class constants for compile-time invariants; use a narrowly scoped `define()` only for genuine process-wide runtime invariants when necessary (for example, a legacy installation path). Constants must never hold passwords, PINs, seed phrases, private keys, database usernames or other secret credentials.
- **CADR-IMM-003 — MUST:** Represent validated runtime configuration and domain data with `final readonly` classes, enums, typed parameters and return values. Avoid mixing security flags and untrusted input in mutable generic arrays.
- **CADR-IMM-004 — MUST:** Do not expose mutable nested objects, shared references, mutable caches or mutable resources as if they were deeply immutable. PHP `readonly` prevents reassignment of a property, not mutation of an object it references [R04]. A readonly PDO reference is still a mutable resource.
- **CADR-IMM-005 — MUST:** Use functional updates: construct a new value from an old one rather than modifying an approved value in place. Make transaction drafts and policy decisions immutable after validation.
- **CADR-IMM-006 — MUST:** Pure domain functions take all decision inputs explicitly, including time, exchange-rate snapshots, protocol parameters, network identity and random inputs. They must not read sessions, query SQL, perform HTTP, call `time()`, generate randomness or log.
- **CADR-IMM-007 — MUST:** Keep randomness, cryptographic signing, DB writes, network calls and filesystem access in controlled adapters. Use a cryptographically secure RNG for production security values; deterministic seeded RNGs are only for tests.
- **CADR-IMM-008 — SHOULD:** Express valid states through constructors, enums, sealed-by-convention tagged unions, exhaustive `match` and typed result classes. Avoid sentinel values (`false`, `null`, `0`) whose meaning depends on context.
- **CADR-IMM-009 — MUST:** Enforce purity and immutability with Psalm annotations and static-analysis rules; annotations alone are not proof. Test invariants and isolate exceptions in explicitly reviewed boundary adapters.

### 4.1 Example: immutable grant decision

This illustrative code uses syntax available on PHP 8.5 and 8.6. It demonstrates a single pure policy predicate, not a complete OAuth grant validator.

```php
<?php

declare(strict_types=1);

namespace Coxy\Domain\Authorization;

enum Decision: string
{
    case Allow = 'ALLOW';
    case Deny = 'DENY';
}

/** @psalm-immutable */
final readonly class GrantFacts
{
    public function __construct(
        public bool $tenantMatches,
        public bool $clientMatches,
        public bool $scopeAllowed,
        public bool $revoked,
        public int $expiresAt,
    ) {}
}

/** @psalm-pure */
function evaluateGrant(GrantFacts $grant, int $now): Decision
{
    // All facts and the current time are explicit inputs.
    // Authorization requires every relevant predicate to pass.
    return !$grant->revoked
        && $now < $grant->expiresAt
        && $grant->tenantMatches
        && $grant->clientMatches
        && $grant->scopeAllowed
            ? Decision::Allow
            : Decision::Deny;
}
```

The caller obtains authoritative grant facts, invokes the pure function, and performs an authorized operation only through an effectful service. The operation must still handle concurrent revocation and other changes at its commit boundary.

### 4.2 JavaScript immutability

`const` protects a binding, not its object contents. Use fresh values, defensive copying, frozen plain objects with recursively immutable contents where appropriate, and validated structured data. `Object.freeze()` is shallow and is not a general security boundary; typed arrays, Maps, Sets, nested mutable objects and external references need special care. Use exact canonical transaction bytes/digests at authorization and signing boundaries, not object freezing as a substitute for cryptographic binding.

## 05. Architecture and dependency direction

Adopt a **Functional Core, Imperative Shell** architecture, organized as a modular monolith by default. Use ports and adapters (hexagonal architecture) so financial decisions are not coupled to HTTP, PDO, browser views or blockchain provider APIs.

```mermaid
flowchart TD
    A[Mobile-first UI and dApp SDK] --> B[HTTP boundary: parse and authenticate]
    B --> C[Application use cases and authorization]
    C --> D[Immutable domain core: pure decisions and invariants]
    C --> P[Ports: repositories, clock, signer, chain, logger]
    I[Infrastructure adapters: PDO, RPC, crypto, logging] -. implements .-> P
    C --> O[Controlled effects and reconciliation]
    O --> P
```

- **CADR-ARC-001 — MUST:** Keep domain modules independent of SQL, HTTP, UI, filesystem, environment variables and external provider SDKs. Ports define required capabilities; infrastructure implements them.
- **CADR-ARC-002 — MUST:** Pass dependencies explicitly through constructor or function parameters. A composition root creates configuration, service implementations and use cases once per request or appropriate lifecycle.
- **CADR-ARC-003 — MUST NOT:** Use a global service locator, arbitrary module include path, or hidden access to a container inside domain code. Use explicit interfaces such as `GrantRepository`, `Clock`, `ChainReader`, `TransactionSigner` and `AuditLogger`.
- **CADR-ARC-004 — MUST:** Scope every feature module using namespaces (PHP) or ES modules (JS). No circular dependencies, unreviewed cross-module writes or load-order-dependent state.
- **CADR-ARC-005 — MUST:** Define request/response contracts and domain invariants independently of storage and presentation. A migration to another UI framework or provider must preserve these contracts.
- **CADR-ARC-006 — SHOULD:** Apply SOLID, separation of concerns, cohesion, loose coupling, DRY for true shared policy, KISS and YAGNI. Do not extract incidental similarity into a premature abstraction or create unnecessary microservices.
- **CADR-ARC-007 — MUST:** Record cross-module dependency rules and enforce them with architecture tests (e.g., Deptrac). An unauthorized dependency is a release failure for new code.
- **CADR-ARC-008 — MUST:** Clearly differentiate an immutable value, an effectful service, a persistent state transition and a capability. Restrict access to sensitive capabilities to the smallest necessary interface.

## 06. Directory structure, packaging and module boundaries

Use a predictable source layout. The following is a reference, not a mandatory framework. Adopt a module only when the product needs it; names remain consistent across repositories.

```text
coxy-product/
├── README.md
├── ARCHITECTURAL_RULES.md       # This standard (version pinned)
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── composer.json / composer.lock
├── package.json / package-lock.json   # Dev-only JS tooling if used
├── public/                    # ONLY the web document root
│   ├── index.php
│   ├── api/                   # Thin endpoint entrypoints
│   ├── assets/{css,js,icons}/
│   └── .well-known/            # Intentional public metadata only
├── src/
│   ├── Bootstrap/              # Composition root, validated configuration
│   ├── Domain/                 # Pure types, invariants, policies
│   ├── Application/            # Use cases and orchestration
│   ├── Ports/                  # Explicit capability interfaces
│   ├── Infrastructure/        # PDO, RPC, crypto, storage, logger adapters
│   ├── Http/                  # Authentication, request DTOs, responses
│   └── Modules/               # Wallet, grants, MORF, payments, DEX, etc.
├── frontend/
│   ├── domain/                 # Pure JS transformations and state reducers
│   ├── api/                    # HTTP/SDK clients
│   ├── views/                  # DOM rendering and accessible components
│   └── security/               # Approval binding, browser security helpers
├── contracts/
│   ├── cardano/                # Source, tests, build manifest
│   ├── evm/                    # Source, tests, build manifest (if relevant)
│   └── specifications/        # Invariants, state machines, threat models
├── database/
│   ├── migrations/
│   ├── schema/
│   └── fixtures/               # Synthetic data only
├── sdk/{php,js}/
├── config/                     # Public-safe schema and templates only
├── tests/{unit,property,contract,integration,e2e,security,regression}/
├── tools/{audit,build,qa,release}/
├── docs/{architecture,adr,api,developer,operator,security,proofs}/
├── deploy/{cpanel,installer}/
└── .github/{workflows,ISSUE_TEMPLATE}/
```

Deployment layout (illustrative, paths supplied by the installer):

```text
account home/
├── wallet-private/             # Outside all public document roots
│   ├── installed runtime code and vendor libraries
│   ├── private configuration and protected data (host-managed)
│   └── protected operational logs
├── wallet-public/              # HTTPS wallet origin, own document root
└── dapp-public/                # Separate HTTPS dApp origin and document root
```

A dApp must have its own private configuration and data directory outside public roots. Distinct document roots do not provide OS isolation if both applications execute under the same cPanel account/OS identity.

- **CADR-DIR-001 — MUST:** Deploy only explicitly allowed files to the public root. Exclude `.git`, source maps containing private material, backup ZIPs, test fixtures, development tools, internal docs, Composer auth files, raw logs and secrets.
- **CADR-DIR-002 — MUST:** Maintain a machine-readable deployment manifest with file hashes, runtime requirements, migration dependencies and ownership. Reject archive traversal, symlinks escaping the target, unexpected files and overwrites outside allowlisted locations.
- **CADR-DIR-003 — MUST:** Use one canonical autoload strategy, normally PSR-4 for PHP and ES modules for browser code. Never dynamically include a filename derived from an HTTP parameter.
- **CADR-DIR-004 — MUST:** Preserve backwards-compatible entrypoints only through explicit, thin adapters with sunset dates; do not accumulate forked copies of entire features with version-number filenames indefinitely.
- **CADR-DIR-005 — SHOULD:** Provide separate canonical source and verified deployable ZIP artifacts. The deployable ZIP excludes dev dependencies and never contains actual private configuration or credentials.

## 07. PHP 8.6 server-side engineering

- **CADR-PHP-001 — MUST:** Use `declare(strict_types=1);` in new PHP source, typed properties, typed signatures, namespaced code, enums where appropriate, and explicit handling of nullable types. Validate untrusted data before constructing typed domain objects; strict types are not input validation.
- **CADR-PHP-002 — MUST:** Load legacy configuration in a deliberately isolated scope only after verifying its contract. A new configuration file returns validated data; it does not mutate globals or perform hidden initialization. Maintain one composition root.
- **CADR-PHP-003 — MUST:** Use one canonical connection factory/service per application. Do not duplicate PDO connection code in feature endpoints or allow a module registry to replace the wallet's configuration.
- **CADR-PHP-004 — MUST:** Use bounded request sizes, strict content types, explicit HTTP methods, validated JSON schemas, correct response codes and stable machine-readable error codes. Reject unexpected fields where protocol security requires exact schemas.
- **CADR-PHP-005 — MUST:** Validate all external URLs against an allowlist or an explicit safe destination policy; defend against SSRF (including DNS rebinding, redirect chains and private/metadata addresses). Use TLS verification, deadlines, response size caps and safe retry policies. Never disable certificate verification to fix connectivity.
- **CADR-PHP-006 — MUST NOT:** Use `eval`, unsafe deserialization of untrusted PHP data, shell execution from request input, untrusted dynamic includes, string-concatenated SQL or arbitrary file paths. An isolated development tool requiring process execution must use fixed commands and validated arguments, never be exposed publicly.
- **CADR-PHP-007 — MUST:** Map expected exceptions into typed domain failures at the boundary. Unknown failures return a generic safe response and correlation ID; only a protected log may receive allowlisted technical detail. No raw exception message, stack trace with arguments, SQL or config dump in browser responses.
- **CADR-PHP-008 — MUST:** Configure secure session handling, disable public error display, prevent unnecessary access to sensitive runtime files, and run syntax, static analysis, dependency and integration checks on all supported PHP versions.
- **CADR-PHP-009 — SHOULD:** Use Composer with locked versions and reviewed update PRs; build the production `vendor/` directory in trusted CI with development dependencies excluded. Audit scripts/plugins and do not require Composer on the cPanel host.

### 7.1 Isolated configuration loading pattern

```php
<?php

declare(strict_types=1);

namespace Coxy\Bootstrap;

/** Load only an installation-selected, trusted configuration file. */
function loadConfiguration(string $trustedPath): array
{
    // The file must follow the return-only configuration contract.
    // This confines ordinary local variables, not malicious PHP code.
    $value = (static function (string $path): mixed {
        return require $path;
    })($trustedPath);

    if (!is_array($value)) {
        throw new \UnexpectedValueException('CONFIG_SCHEMA_INVALID');
    }

    return $value; // Immediately validate and construct readonly config.
}
```

This pattern does not sandbox executable PHP. A configuration file containing `global`, `define()`, arbitrary IO or malicious code can still affect the process; enforce a return-only format and trusted file permissions. Prefer validated data formats where appropriate. Do not load legacy bootstrap inside a local scope until its implicit globals have been eliminated or carefully adapted.

## 08. SQL, data integrity and independent database routing

- **CADR-DB-001 — MUST:** Each application owns its database, migrations and credentials. A Contest, LMS or merchant application must not directly use the wallet database for its own login or business data. Cross-application communication uses authorized HTTPS APIs and documented events.
- **CADR-DB-002 — MUST:** Maintain a single connection factory per application or explicitly named connection per justified datastore. Validate driver capabilities and configure PDO exception mode, native prepared statements where supported, explicit character set and safe transaction behaviour. Avoid persistent connections unless isolation/reset behavior has been tested.
- **CADR-DB-003 — MUST:** Use prepared statements for values. SQL identifiers and sort expressions must come from fixed allowlists. Apply least-privilege database users, distinct migration/admin and runtime permissions where the hosting platform permits, and separate read/write capabilities for sensitive services.
- **CADR-DB-004 — MUST:** Enforce `NOT NULL`, unique constraints, foreign keys, check constraints (where actually enforced), indexes and explicit transaction isolation. Financial operations require atomic conditional updates, uniqueness and locking appropriate to the engine. Never trust application-level checks alone under concurrency.
- **CADR-DB-005 — MUST:** Bind tenant/account ownership to each sensitive query and update. Use composite tenant keys or equivalent enforced scoping; object IDs alone do not authorize access. Test cross-tenant access and race conditions.
- **CADR-DB-006 — MUST:** Use exact integer atomic units or validated fixed-point decimal representations. Select SQL precision from chain limits, avoid binary floats for value accounting, and account for PHP integer overflow and SQL overflow. Use decimal strings/big-integer arithmetic for values beyond machine range.
- **CADR-DB-007 — MUST:** Model financial records as append-oriented journal entries with immutable event IDs, balancing rules, reconciliation status and explicit corrections. Never edit financial history silently. Retain only necessary personal data and respect retention requirements.
- **CADR-DB-008 — MUST:** Use idempotency keys scoped to tenant, operation and request digest; enforce uniqueness at the database level. A reused key with different content is rejected. Never automatically repeat an irreversible effect after an ambiguous timeout.
- **CADR-DB-009 — MUST:** Migrations are ordered, versioned, checksummed, preflighted and repeat-safe. Use expand/migrate/contract where feasible. MySQL DDL can implicitly commit; do not assume all schema changes can roll back. Document rollback or forward recovery and rehearse it with synthetic data.
- **CADR-DB-010 — MUST:** Maintain encrypted, access-controlled backups, tested restoration, documented RPO/RTO and an audit trail of migrations. A backup is not proven until restore succeeds.
- **CADR-DB-011 — MUST:** When MORF or another asset is designed to use the blockchain as its authoritative ledger, treat off-chain balances as reconstructible projections of verified chain events, including reversals/reorgs. The database may still be authoritative for off-chain user identity, private records and operational metadata; these require their own backup and recovery strategy.

### 8.1 Permanent MORF regression requirement

The historical MORF grant endpoint reached the database connection stage and returned HTTP 503. The successful subsequent patch isolated request variables that could collide with Wallet bootstrap variables. The precise internal PDO dependency was not independently verified; treat this as evidence of a dangerous architectural pattern, not proof that every global is already defective.

For every future dApp, simulate unrelated configuration variables and different application databases. The wallet database service must resolve to the same authorized configuration before and after every request handler. The test must fail on an intentional global overwrite and pass on isolated code. Verify two existing dApps and one new independent dApp through the same gateway without changing wallet core source.

## 09. JavaScript, HTML, CSS and mobile-first user experience

- **CADR-FE-001 — MUST:** Use ES modules, small focused functions, named exports, explicit imports and unidirectional state transitions. Avoid implicit globals, shared mutable objects, undocumented DOM side effects and inline script event handlers.
- **CADR-FE-002 — MUST:** Use `const` by default, `let` only for deliberate local reassignment, and never use `var` in new application code. Use pure reducers and immutable domain snapshots; separate DOM rendering and browser IO.
- **CADR-FE-003 — MUST:** Treat browser storage, URL parameters, API responses, dApp messages and DOM attributes as untrusted. Validate schemas and origin/network/tenant context at trust boundaries. Client-side validation is usability, not authorization.
- **CADR-FE-004 — MUST:** Render user content with safe DOM APIs such as `textContent`. Avoid `innerHTML` for untrusted data; vetted sanitization is mandatory for deliberately supported rich content. Never execute untrusted scripts or build unsafe HTML strings.
- **CADR-FE-005 — MUST:** Use a restrictive Content Security Policy (CSP), `frame-ancestors`, `base-uri`, appropriate `form-action`, MIME sniffing protection and a restrictive referrer policy. Avoid `unsafe-inline` and `unsafe-eval`; pin or self-host critical assets. Apply SRI where appropriate and verify deployment headers.
- **CADR-FE-006 — MUST:** Never store plaintext wallet seeds, private keys, PINs, tokens or signing secrets in localStorage, analytics, service worker caches or logs. Treat IndexedDB encrypted vault data as sensitive; origin compromise can still access usable material during unlock.
- **CADR-FE-007 — MUST:** Keep monetary calculations exact using validated decimal strings or `BigInt`; define precision and rounding at explicit boundaries. Never serialize a BigInt as an ambiguous JSON number; use decimal-string wire formats.
- **CADR-FE-008 — MUST:** Use semantic HTML, associated form labels, keyboard navigation, visible focus, responsive layouts, reduced-motion support, contrast, accessible status/error announcements and non-color-only indicators. Target WCAG 2.2 AA [R10].
- **CADR-FE-009 — MUST:** Design mobile-first for touch, small screens, low bandwidth, slow CPUs and interrupted connectivity. Require a usable keyboard-only desktop experience too. Test current supported Chrome/Edge, Firefox, Safari, Android and iOS browser combinations; feature-detect WebAuthn, WebCrypto and other optional APIs.
- **CADR-FE-010 — MUST:** Financial UI shows network, asset, amount, fees, destination, estimated slippage or other material effects before approval. Use human-readable units while displaying exact canonical values on demand. Identify pending vs confirmed vs failed vs unknown states; do not present optimistic UI as final settlement.
- **CADR-FE-011 — SHOULD:** Build reusable CSS design tokens, accessible components and a consistent navigation pattern without a mandatory frontend framework. Keep framework-independent domain and SDK modules so React/Vue migration is an adapter change.
- **CADR-FE-012 — MUST:** Offline caching must not serve stale approval pages or sensitive account responses. Do not queue financial submissions automatically when connectivity resumes; require idempotent recovery and user-visible status.

## 10. Identity, authentication and cryptography

- **CADR-AUTH-001 — MUST:** Separate identity, authentication, authorization, wallet unlock, and transaction approval. A successful application login is not proof of a wallet signature or authorization to spend.
- **CADR-AUTH-002 — MUST:** Prefer phishing-resistant WebAuthn/passkeys for high-risk account access, with verified server-side challenge, origin, RP ID, credential, signature and required user-verification flags. Challenges are cryptographically random, single-use and short-lived. Implement recovery as a separately threat-modeled flow.
- **CADR-AUTH-003 — MUST:** Use a vetted implementation of WebAuthn and cryptographic primitives. Where passwords are retained, use PHP `password_hash()` with an approved memory-hard configuration where supported, `password_verify()`, rate limiting, safe recovery and parameter upgrades. Never use a plain or repeatedly hashed PIN as a reusable network authentication credential.
- **CADR-AUTH-004 — MUST:** A short local activation code may be a usability mechanism, not the sole protection for high-value encrypted wallet material. Enforce attempt controls and use high-entropy device-bound key wrapping or a properly designed recovery scheme. Test offline guessing resistance; server rate limits do not protect a stolen encrypted vault against offline brute force.
- **CADR-AUTH-005 — MUST:** Use secure, HttpOnly, appropriately SameSite and narrowly scoped session cookies, regenerate session IDs at authentication/privilege transitions, invalidate on revocation, and protect state-changing endpoints from CSRF. Use idle/absolute timeouts appropriate to risk. Never transmit a PIN or wallet secret in a URL.
- **CADR-AUTH-006 — MUST:** Use cryptographically secure randomness, approved algorithms, authenticated encryption, unique nonces as required, domain-separated signatures and independent key roles. Use standard libraries such as Sodium/WebCrypto where suitable. Verify actual algorithm support and fail closed if absent. Compatibility implementations require explicit vetting and known-answer tests, not a silent weaker fallback.
- **CADR-AUTH-007 — MUST:** Noncustodial wallet seed generation, private-key access and signing remain within the designated trusted user-controlled signing boundary. Never send seed phrases, private keys or unlock codes to the dApp or application server. Do not confuse browser-side encryption with defense against a compromised Wallet origin. High-value use should offer independently trusted signing such as hardware wallets when feasible.
- **CADR-AUTH-008 — MUST:** Custodial signing, bridge/admin keys and treasury keys require a separate risk assessment, hardened infrastructure, role separation, rotation, revocation, recovery and appropriate independent signing/multisig/HSM controls. Do not store high-value custody keys on commodity shared hosting.
- **CADR-AUTH-009 — MUST:** Protect against replay using appropriate one-time challenges/nonces, atomic consumption and expiry, plus operation, version, method, path, tenant, audience and network binding. A timestamp window by itself does not prevent replay.
- **CADR-AUTH-010 — MUST:** Never expose or request passwords, PINs, mnemonics, seed phrases, private keys, database passwords or database usernames in source uploads, QA fixtures, issue reports, AI prompts, diagnostic logs or generated documentation. Use placeholders, synthetic fixtures and host-local configuration mechanisms. Runtime secret use is confined to its authorized component, not copied elsewhere.

## 11. Universal multi-dApp API, SDK and tenant isolation

- **CADR-API-001 — MUST:** Adding a registered dApp is a configuration/registration operation, not a wallet-core source modification. Provide versioned gateway interfaces for connect, disconnect, grant verification, scoped reads, user-approved signing requests, status and revocation.
- **CADR-API-002 — MUST:** Distinguish public browser clients from confidential server clients. Public clients cannot keep shared client secrets. Use OAuth authorization code + PKCE with `S256`, exact registered redirect URIs, transaction-specific state and other protocol-required binding; follow RFC 9700 [R06]. Do not implement new implicit or resource-owner-password grant flows.
- **CADR-API-003 — MUST:** Bind grants to the exact registered client, tenant, user, wallet account, chain/network, authorized scope, expiry and revocation state. Separate app origin from exact redirect path, and do not authorize two same-origin apps merely because their origin matches.
- **CADR-API-004 — MUST:** Use one canonical registry and grant policy service. Server-to-server authenticated requests may use reviewed standards or an explicitly specified signed protocol with anti-replay, audience binding and rotation. Verify signatures in constant-time comparisons as appropriate; never log signed secrets or bearer tokens.
- **CADR-API-005 — MUST:** Revalidate current authorization for sensitive actions, including tenant suspension and grant revocation. Access tokens are least-privilege and short-lived; refresh-token use must be secured and rotated or sender-constrained where required. Disconnect clears local state and requests server revocation; distinguish confirmed revocation from an unavailable server.
- **CADR-API-006 — MUST:** Cross-origin communication uses strict origin checks, exact message schemas and expected source/window binding. No wildcard `postMessage` target for sensitive data; no URL tokens. CORS is an origin-access control, not authentication.
- **CADR-API-007 — MUST:** Provide stable, versioned JSON contracts and a machine-readable OpenAPI or JSON Schema specification. Document error codes, limits, idempotency, network identifiers, compatibility and deprecation rules. SDKs must not silently widen scopes or bypass user consent.
- **CADR-API-008 — MUST:** Rate-limit by appropriate identity and resource, cap payloads, paginate lists and avoid unrestricted batch actions. Protect against BOLA/IDOR, excessive data exposure, broken function authorization and resource exhaustion. Use opaque correlation IDs.
- **CADR-API-009 — MUST:** Verify at least three independent applications (including same-origin distinct clients where supported) can register, connect, bind, inspect grants, revoke, suspend and reconnect with isolated data and no wallet-core changes.
- **CADR-API-010 — SHOULD:** Adopt applicable open interoperability standards (for example, Wallet Standard, chain-native wallet interfaces and CAIP identifiers) through adapters. A specification must be version-pinned and conformance-tested before claiming compatibility.

## 12. On-chain development and smart-contract security

- **CADR-CHAIN-001 — MUST:** Write a contract specification before code: roles, state transitions, data model, token conservation, authorization, liveness assumptions, failure states, upgrade policy and adversary model. State whether the contract is immutable, upgradeable or migratable.
- **CADR-CHAIN-002 — MUST:** Pin compiler, language/ledger version, dependencies, protocol assumptions and test vectors. Produce reproducible script/bytecode artifacts, hashes, manifests and source-to-artifact verification. Verify the deployed hash/address against the release artifact.
- **CADR-CHAIN-003 — MUST:** Treat all transaction fields, redeemers, datums, witnesses, external calls and caller-provided outputs as adversarial. Validate complete transaction context and state ownership; never assume off-chain validation is sufficient.
- **CADR-CHAIN-004 — MUST:** Preserve value and authorization invariants with explicit checks for double spending, unauthorized mint/burn, state substitution, stale oracle data, overflow/underflow, rounding, replay and invalid transitions. Define allowed fees, dust, minimum output value and economic constraints per chain.
- **CADR-CHAIN-005 — MUST:** For Cardano/eUTXO, validate consumed inputs, relevant continuing outputs, datum/redeemer shape, policy IDs and quantities, required signers, validity intervals, reference inputs, minting purposes, exact ledger-supported cost model and execution units. Test UTxO contention, transaction size, collateral, min-ADA, malicious extra inputs/outputs and multiple-script interactions. Do not assume all Plutus language versions share cost-model shape or protocol compatibility.
- **CADR-CHAIN-006 — MUST:** For EVM/account-based contracts, model reentrancy (including token callbacks), access control, approval behavior, proxy initialization, storage layout, signature replay and chain ID, external-call failures, MEV and gas limits. Use reviewed token interfaces and account for nonstandard tokens; do not equate all ERC-20 behavior.
- **CADR-CHAIN-007 — MUST:** For privacy/ZK protocols, define what is public, private and leaked by metadata. Verify circuit constraints, public-input binding, nullifier uniqueness, proof system assumptions and verifier version; test unsatisfied witnesses and invalid proofs. Privacy claims require explicit threat-model evidence.
- **CADR-CHAIN-008 — MUST:** Other chains (e.g., Bitcoin, Solana, XRPL, TRON) require independent ledger-specific specifications and test suites, including native units, replay rules, fees, transaction lifetime and finality. A generic adapter must not erase chain-specific security semantics.
- **CADR-CHAIN-009 — MUST:** For bridges/oracles, document trust assumptions, quorum, source chain finality, message uniqueness, domain separation, stale data, price manipulation, limits and emergency policy. Treat cross-chain transfers as asynchronous distributed operations, not atomic by default.
- **CADR-CHAIN-010 — MUST:** No R3 smart-contract release without reviewed invariants, negative tests, property/fuzz tests, testnet acceptance, an independent security review and applicable formal assurance evidence. For high-value novel protocols, obtain independent external audit before exposing real funds. A contract passing tests is not automatically safe.
- **CADR-CHAIN-011 — MUST:** Explicitly document and constrain any admin power (pause, upgrade, mint, sweep, oracle change). Use timelocks, multisig and public monitoring where appropriate. Emergency controls must not become undisclosed custody or arbitrary seizure powers.

## 13. Off-chain transaction building, signing and submission

- **CADR-TX-001 — MUST:** Separate the stages: collect intent, validate, select inputs/fees, build canonical transaction, independently decode and verify, show exact effects, approve, sign, verify signatures, submit, observe and reconcile. No hidden signing or submission during connection or read operations.
- **CADR-TX-002 — MUST:** Bind approval to the exact canonical transaction body/signing payload, network, selected account, tenant/client, operation, expiry and a unique approval ID. The signer independently validates the bound content before signing; if material content changes, invalidate approval and request fresh consent.
- **CADR-TX-003 — MUST:** Use standard chain serialization and cryptographic libraries. Test encoding/decoding round trips, canonicalization, known-answer vectors, boundary amounts and malformed data. Do not sign arbitrary bytes as a generic convenience feature without typed intent, domain separation and clear user consent.
- **CADR-TX-004 — MUST:** Validate all external transaction proposals against an approved intent: recipients, amounts, fees, assets, mint/burn, contract calls, allowances, outputs/change, collateral, network and other chain-specific effects. Unknown or unsupported operations fail closed or require separately reviewed explicit handling.
- **CADR-TX-005 — MUST:** Treat RPC/indexer responses as potentially stale, incomplete or malicious. Verify relevant data against trusted chain evidence or independent providers when risk warrants. Distinguish provider unavailability from zero balance, failed transaction and unsupported operation.
- **CADR-TX-006 — MUST:** Use bounded retries and durable operation IDs. After a submit timeout, reconcile by transaction identifier before rebuilding; where the chain permits, resubmit the identical signed payload under documented policy rather than producing a new transfer. Prevent duplicate economic effects.
- **CADR-TX-007 — MUST:** Define chain-specific finality and reorg policy. A submitted or included transaction is not necessarily final. Record block/slot references, confirmations or finalized state and reconcile rollbacks. Never claim finality earlier than the configured policy.
- **CADR-TX-008 — MUST:** Signing and submission require current authorization; handle lock expiry, revocation, concurrent requests, device changes and account/network switches. A stale preview must not authorize a new transaction.
- **CADR-TX-009 — MUST:** Model transaction state transitions explicitly, e.g. `Draft -> Reviewed -> Approved -> Signed -> Submitted -> Included -> Confirmed`, with `Rejected`, `Expired`, `Failed`, `Unknown`, `Reorged` and safe recovery paths. Store only minimal data needed for recovery; never persist plaintext signing secrets.

## 14. DeFi, DEX, payment and financial integrity

- **CADR-FIN-001 — MUST:** Define monetary units, decimal precision, rounding direction, maximum bounds, conservation and permitted inflation/burn. Use exact arithmetic and overflow checks across PHP, JS, SQL and smart contracts. Convert display values to atomic units once at a validated boundary.
- **CADR-FIN-002 — MUST:** For swaps, present route, quoted input/output, minimum output, fees, price impact, slippage, expiry and network. Validate those constraints at execution. Defend against stale quotes, malicious routing, MEV, manipulated oracle prices and unsupported tokens.
- **CADR-FIN-003 — MUST:** Model liquidity and lending risks: insolvency, collateralization, liquidation, oracle liveness, utilization, rounding, bad debt, flash-loan manipulation and correlated collateral. Specify economic invariants and stress scenarios; do not equate contract correctness with economic safety.
- **CADR-FIN-004 — MUST:** Merchant settlement independently verifies chain, asset, exact recipient, required amount, transaction uniqueness and required finality. Browser return pages, wallet success messages, screenshots and unsigned webhook payloads are never proof of payment. Handle partial, overpaid, duplicate, late and refunded payments explicitly.
- **CADR-FIN-005 — MUST:** Validate signed provider webhooks using the documented mechanism, timestamp/replay policy and idempotent handling. Reconcile provider events against authoritative settlement records. Do not mark a payment fulfilled simply because an API returned HTTP 200.
- **CADR-FIN-006 — MUST:** For on-chain credits, define authoritative mint/burn and usage events, supply invariants, authorized issuers/spenders, conversion rates, transferability, ledger recovery and fees. Off-chain entitlements must not grant duplicate services after chain retries or reorgs. Define what happens when fees exceed credit value.
- **CADR-FIN-007 — MUST:** Use a double-entry or equivalently verifiable ledger where the application maintains internal financial liabilities, and reconcile with external balances. Assert per-asset conservation and never combine assets by display symbol alone; use canonical asset identifiers.
- **CADR-FIN-008 — MUST:** Document protocol risk limits, monitoring and emergency controls. Review regulatory classification, custody, consumer disclosures, applicable financial services, privacy and sanctions requirements with qualified advisers before real-money launch. Open source or decentralization does not automatically remove legal obligations.

## 15. Formal methods and provable behaviour

Formal assurance is about demonstrating particular properties under stated assumptions. It is not a blanket guarantee that a whole system is secure. Use formal methods in proportion to the loss that an incorrect decision could cause.

- **CADR-FM-001 — MUST:** Specify critical invariants mathematically or as precise executable predicates before implementing them. State the model, assumptions, scope, trust boundaries and excluded behavior.
- **CADR-FM-002 — MUST:** Trace each critical invariant to code, property tests, negative cases, review and, where required, a formal proof or model-check result. Keep the specification under Git and version it with the implementation.
- **CADR-FM-003 — MUST:** For R3 contracts/protocols, use appropriate formal techniques for critical properties (e.g., state-machine model checking, SMT-based verification, proof assistants or symbolic execution). If a property cannot be formally verified, document the limitation and compensating controls; it must not be marketed as proven.
- **CADR-FM-004 — MUST:** Validate the model against implementation and ledger semantics. A proof of an abstract model does not automatically prove compiled bytecode, compiler correctness, provider integrity, frontend integrity, economics or operations.
- **CADR-FM-005 — SHOULD:** Use TLA+/PlusCal or Alloy for distributed state machines; Lean, Coq/Rocq, Agda or Isabelle for theorem proving when justified; chain-specific verifier/model tools for on-chain code. Choose tools with a maintained toolchain and check their supported versions. A symbolic or bounded result applies only within its modeled bounds.
- **CADR-FM-006 — MUST:** Keep formal proof artifacts, tool versions, assumptions, solver output, model limits and known counterexamples in the release evidence. Any counterexample affecting a safety property blocks financial release.

### 15.1 Example invariant register

| ID | Invariant | Evidence expected |
| --- | --- | --- |
| INV-01 | A tenant cannot exercise another tenant's grant. | Pure policy proof/test, integration tests, adversarial cross-tenant tests. |
| INV-02 | Revoked or expired grants cannot authorize a protected commit under the defined concurrency policy. | State-machine model, DB concurrency tests, endpoint tests. |
| INV-03 | Approved canonical transaction payload equals the payload presented to the signer. | Digest binding, tampering tests, independent decoder. |
| INV-04 | Credit supply after a valid event equals prior supply plus authorized mint minus authorized burn. | Contract property tests, accounting specification, applicable formal verification. |
| INV-05 | A confirmed payment is fulfilled at most once per order under retry and recovery. | Idempotency constraints, concurrent delivery tests, model checking. |
| INV-06 | A testnet approval cannot authorize mainnet execution. | Network-bound types, signed-intent verification, cross-network negative tests. |
| INV-07 | Replaying the same finalized chain history yields the same reconstructed projection. | Deterministic replay tests, checkpoints, reorg model. |
| INV-08 | Request-specific variables cannot alter wallet configuration or DB routing. | Immutable config tests, architecture scanning, permanent MORF regression. |

## 16. Human-readable code and documentation inside code

- **CADR-CODE-001 — MUST:** Prefer meaningful domain names (`approvedTransaction`, `walletDb`, `requestedScope`) over ambiguous shared names such as `$cfg`, `$private`, `$x` or `data` at boundaries. A short loop index is fine where unambiguous.
- **CADR-CODE-002 — MUST:** Use a consistent formatter and versioned style configuration. PHP: PSR-12 or a documented successor/consistent standard; JS: consistent ES module style enforced by ESLint/Prettier or equivalent. UTF-8, LF, predictable indentation and no unrelated reformatting in a security patch.
- **CADR-CODE-003 — MUST:** Inline comments explain why, invariants, trust boundaries, assumptions, units, rounding, concurrency and non-obvious security choices. Do not narrate every self-explanatory line or use comments to excuse unreadable code. Remove stale or misleading comments.
- **CADR-CODE-004 — MUST:** Public functions/classes have concise documentation of inputs, outputs, failure modes, side effects and pre/postconditions as relevant. Document security-critical APIs and financial units explicitly.
- **CADR-CODE-005 — SHOULD:** Keep functions focused and files cohesive; extract a named domain operation when control flow becomes hard to reason about. Prefer early validation and explicit returns over deeply nested conditionals. Complexity limits are review signals, not an excuse for fragmented code.
- **CADR-CODE-006 — MUST:** Avoid silent exception swallowing, magic financial numbers, unexplained flags and dead code. Every intentional exception suppression has a documented reason and test (e.g., best-effort telemetry must not override a fail-closed security decision).
- **CADR-CODE-007 — MUST:** Treat AI-generated code as untrusted contribution. Require the same review, tests, license checks, dependency verification and proof obligations as human code. AI must not invent passing results, claim inspected files that were unavailable, or receive production secrets.

## 17. Human-readable errors and PHPMyLog / MyLogPHP

Coxy errors must explain **what failed, why it matters, and what to do next** without disclosing sensitive details. Use the Coxy PHP logging component referred to as PHPMyLog/MyLogPHP; confirm its canonical package name, version and actual API in each product before integrating it. This document specifies an adapter contract rather than assuming unverified library methods.

- **CADR-LOG-001 — MUST:** Use stable error codes, category, safe user guidance, retryability and opaque request correlation ID. Distinguish validation, configuration, permission, provider, database connection, query, timeout, chain rejection and unknown state.
- **CADR-LOG-002 — MUST:** Emit structured events with UTC timestamp, severity, operation, stage, outcome, correlation ID, component/version, duration and allowlisted diagnostic categories. Use stable tags shared by PHP, JS, contract tools and SDKs where appropriate.
- **CADR-LOG-003 — MUST NOT:** Log passwords, PINs, seed phrases, private keys, authentication headers, session cookies, access tokens, database usernames/passwords, raw SQL parameters, full configuration, request bodies or sensitive exception messages. Avoid unnecessary wallet addresses or personal data; redact or minimize identifiers under a documented privacy policy.
- **CADR-LOG-004 — MUST:** Store logs outside the public root with least-privilege access. A protected-adjacent PHP log is legacy compatibility only and is not a substitute for private storage; backups, server misconfiguration and alternate extensions can expose files. Do not use public diagnostic endpoints to reveal internals.
- **CADR-LOG-005 — MUST:** Apply bounded size, rotation, retention, safe encoding against log injection and disk-quota controls. Test log failure, full disk and redaction. Best-effort diagnostic logging cannot make an unauthorized operation succeed; if a security-required audit record cannot be written, use the defined fail-closed policy.
- **CADR-LOG-006 — MUST:** Centralize the PHPMyLog adapter and use it consistently; make verbose tracing opt-in, time-bounded and restricted to staging/authorized operators. Disable verbose tracing by default on production. Any temporary diagnostic endpoint requires authentication and removal after use.
- **CADR-LOG-007 — SHOULD:** For R3 environments, forward critical audit events to a separately controlled append-only/tamper-evident destination. Local logs alone cannot prove integrity after host compromise.

### 17.1 Example safe diagnostic contract

```json
{
  "ok": false,
  "code": "WALLET_DB_CONNECTION_UNAVAILABLE",
  "message": "The wallet service cannot reach its database.",
  "action": "Try again later. An administrator should check the wallet connection service.",
  "retryable": true,
  "request_id": "example-correlation-id"
}
```

Return a more generic message to anonymous callers if detailed categories would reveal sensitive internals. The protected log can record an allowlisted stage and driver code without exception text or configuration values. A read-only verification outage must not be mistaken for a revoked grant or a successful authorization.

## 18. Testing strategy: Jimba, unit, property and integration tests

Every product must have a test pyramid with a small but comprehensive end-to-end suite, a substantial integration suite and fast deterministic unit/property tests. On-chain contracts also require ledger-level conformance. No test suite should need a production database, live private wallet or mainnet funds.

- **CADR-TEST-001 — MUST:** For every defect, create a regression test that fails on the old implementation and passes on the fix where reproducible. Keep the test in the canonical source tree; include the MORF scope collision in permanent fixtures.
- **CADR-TEST-002 — MUST:** Use unit tests for pure logic, contract tests for interfaces, integration tests for SQL/HTTP/crypto adapters, and end-to-end browser tests for the real user workflow. Test successful, rejected, expired, revoked, malformed, unavailable, duplicate and concurrent operations.
- **CADR-TEST-003 — MUST:** Integrate **Jimba (jimba.js)** into the Coxy JavaScript testing workflow for its verified assertion, diagnostics and test-running capabilities. Pin the canonical Jimba source/version and document the actual supported API. If it lacks a required capability (e.g., shrinking or coverage), use a complementary maintained tool or add a separately tested adapter. Do not assume a particular API exists without inspection.
- **CADR-TEST-004 — MUST:** For critical pure functions, use property-based testing with generated inputs, recorded seeds, reproducible failing cases and shrinking/minimization. Use Eris or another maintained PHP generator and fast-check or an equivalent JS generator alongside Jimba when compatible. Generators must cover both valid and invalid states, not merely random examples.
- **CADR-TEST-005 — MUST:** Include adversarial tests for boundary amounts, integer overflow, rounding, invalid encoding, empty/missing fields, wrong network, wrong account, wrong client, stale or revoked grants, repeated operations and unexpected provider responses.
- **CADR-TEST-006 — MUST:** Test concurrency with real transactional SQL engines: racing authorizations, duplicate payment callbacks, simultaneous spend attempts, worker/cron overlap, revocation during an operation, and retries following an ambiguous timeout. Mock-only tests cannot establish DB isolation or atomicity.
- **CADR-TEST-007 — MUST:** Test each supported network with independent ledger or reference implementation vectors, script execution, exact cost/fee calculations, transaction serialization and finality/reorg behavior. Compare against upstream tooling; record version and network.
- **CADR-TEST-008 — MUST:** Execute live acceptance in a controlled staging/testnet environment before enabling a new financial operation. Use purpose-created test wallets and disposable test accounts, never personal wallets or production secrets in logs/fixtures.
- **CADR-TEST-009 — MUST:** Tests must be independently executable and have meaningful assertions. Do not skip or weaken tests to achieve a green pipeline; record deliberately quarantined noncritical flaky tests with an owner and deadline. Security-critical flaky tests block release.
- **CADR-TEST-010 — MUST:** Validate installation and upgrades on representative PHP/cPanel configurations without SSH, including missing extensions, disabled functions, permissions, upload limits and recovery after partial failure. A local CLI pass is not sufficient evidence of cPanel compatibility.

### 18.1 Testing tools and responsibilities

| Test layer | Primary tools or approach | Evidence |
| --- | --- | --- |
| PHP unit | PHPUnit; small native test harness where needed | Assertions, deterministic test report |
| PHP property | Eris or reviewed generator/shrinker | Seed, minimized counterexample, property ID |
| JS unit | Jimba + standard JS assertions; optional Node test runner in CI | Structured test results and useful failure messages |
| JS property | fast-check or equivalent, integrated with Jimba | Generated inputs, seeds, shrinking |
| SQL integration | Disposable MySQL/MariaDB instances; real migrations | Engine/version, concurrency and recovery results |
| Browser E2E | Playwright or equivalent | Cross-browser/mobile journeys, security checks |
| Cardano | Toolchain-native tests, UPLC evaluator and ledger differential tests | Script hash, protocol parameters, execution units |
| EVM | Foundry/forge or equivalent, fuzz and invariant tests | Bytecode/ABI, gas and state invariant evidence |
| Other chains | Chain-native test harness and official vectors | Network-specific conformance |
| Security | OWASP ZAP in authorized staging, static/taint analysis, negative tests | Reviewed findings and remediation |
| Formal | Model/proof/solver tools chosen for the property | Versioned specification and proof/model result |

Development-only tooling may use containers, Node, Python, Rust, Haskell or CLI programs even though the deployed web runtime is vanilla PHP/JS. Do not ship those tools to production unless a documented runtime need and security review justify them.

### 18.2 Property examples

| Property | Required counterexamples |
| --- | --- |
| Identical pure inputs produce identical outputs. | Vary request order, environment and simulated time separately. |
| A tenant never sees another tenant's grants or resources. | Identical resource IDs across tenants, same-origin distinct clients, forged client IDs. |
| A revoked/expired grant cannot authorize a protected commit. | Boundary timestamps, racing revoke/commit, repeated tokens. |
| Approved bytes and signed bytes represent the same intended transaction. | One changed recipient, fee, output, amount, network or mint operation. |
| No unauthorized minting or burning. | Invalid policy, signer, output, datum, replay, quantity and purpose. |
| No duplicate economic effect after retries. | Parallel duplicate requests, crash after submission, reorg, duplicated webhook. |
| Monetary conservation per asset holds. | Zero, maximum bounds, decimal conversions, dust, fees and rounding. |
| Configuration cannot be changed by request data. | Globals/includes with colliding names, invalid network flags, stale caches. |

For each generated property, a proposed initial CI target is at least 1,000 successful cases where tractable, plus explicit boundaries. Nightly/stress runs target at least 10,000 cases where practical. Expensive ledger/model tests may use a justified smaller budget and separately run deeper campaigns. Never claim the number of generated cases proves absence of defects.

## 19. Coverage, mutation testing and regression gates

Coverage is evidence of code execution, not evidence of correctness. The percentages below are Coxy proposed starting gates, not industry guarantees; ratify and refine with actual measurement. Critical invariants are mandatory regardless of aggregate coverage.

| Scope | Minimum line coverage | Minimum branch coverage | Other mandatory evidence |
| --- | ---: | ---: | --- |
| New/changed ordinary domain and application code | 85% | 80% | Positive and negative tests |
| New/changed authorization, signing, settlement and accounting core | 95% | 90% | Critical paths and all safety invariants explicitly tested |
| New/changed UI or infrastructure adapters | 80% where measurable | 75% where measurable | Browser/integration failure tests |
| Critical on-chain code | 100% of identifiable safety-critical decisions exercised | All meaningful critical branches exercised | Ledger conformance, fuzz/property, formal evidence as required |
| Existing legacy tree | Measure baseline and never silently lower it | Measure baseline and track improvement | New/modified critical code follows new gates |

- **CADR-COV-001 — MUST:** Generate and retain coverage reports for PHP (e.g., Xdebug and PHPUnit), JS (e.g., c8/coverage with an appropriate instrumenter) and chain-specific coverage where supported. Some drivers expose line but not branch coverage; use a capable instrumenter or explicitly record a gap, never manufacture branch numbers.
- **CADR-COV-002 — MUST:** Enforce the applicable changed-code thresholds and require a non-decreasing whole-project baseline. Exclude generated/vendor code only through a reviewed configuration. Coverage is measured on executable application code, not padding or trivial tests.
- **CADR-COV-003 — MUST:** Map every safety-critical invariant to at least one positive and one negative test or an applicable proof, with boundary/concurrency tests where relevant. A high coverage score cannot override a missing authorization or financial safety test.
- **CADR-COV-004 — SHOULD:** Use Infection (PHP), Stryker or equivalent (JS) and domain-specific mutation tests to verify tests detect meaningful changes. A proposed target is an 80% mutation score on new critical pure code with reviewed exclusions for equivalent/unsupported mutants. Surviving mutations that bypass a critical security predicate block release regardless of score.
- **CADR-COV-005 — MUST:** Keep regression tests tied to incident IDs, rule IDs and release baselines. Report failure in human-readable language with the reproducible seed/case, expected result, actual result and safe guidance.
- **CADR-COV-006 — MUST:** Record unavailable metrics, failed checks, environmental limitations and excluded paths explicitly. A release that lacks real ledger, database, browser or deployment testing cannot be labeled as having passed those tests.

## 20. Static analysis, architecture linting and security tools

Use a layered toolchain; no scanner replaces a human security review or a threat model. Pin reviewed versions, validate PHP 8.6 and language compatibility and keep tool configuration in source control. Where tooling lags PHP 8.6, restrict syntax to supported constructs or use a compatible analysis environment, and document the gap. Do not pretend an unsupported tool passed.

| Tool | Role in Coxy |
| --- | --- |
| Psalm | High-strictness types, `@psalm-pure`, `@psalm-immutable`, taint analysis, custom plugins |
| PHPStan | Independent type analysis, strictness and custom PHP architectural rules |
| nikic/PHP-Parser | AST inspection for global state, unsafe includes, direct PDO creation and forbidden calls |
| Deptrac | Enforce allowed architecture layers and module dependencies |
| PHP_CodeSniffer / PHP CS Fixer | Consistent reviewed code style (select one primary formatter) |
| PHPUnit / Eris / Infection | PHP tests, property tests, mutation testing |
| Jimba / fast-check / ESLint / Prettier | JS test diagnostics, generated properties and code quality |
| Playwright | Browser E2E, mobile and cross-browser regression |
| Semgrep / CodeQL (where supported) | Security pattern and data-flow analysis |
| Composer audit / npm audit / OSV-Scanner | Dependency and vulnerability analysis |
| Gitleaks or equivalent | Secret scanning of commits and release artifacts without exposing detected values |
| OWASP ZAP | Authorized dynamic web testing in staging; never uncontrolled scans of production or third parties |
| Slither / Foundry, chain-native analyzers | Contract analysis, fuzzing and invariant verification where applicable |
| TLA+, Alloy, Lean, Coq/Rocq or applicable solver | Formal specification and verification |
| CycloneDX/SPDX tooling, SLSA/in-toto/Sigstore tooling | SBOM, provenance and artifact verification |

- **CADR-AN-001 — MUST:** Run PHP syntax checks, static types, purity/immutability rules, dependency rules, JavaScript lint and relevant contract compilers/analyzers before merge. Begin legacy analysis with an explicit baseline; do not allow new violations or baseline inflation as an easy fix.
- **CADR-AN-002 — MUST:** New security-critical code must have no unresolved high/critical analyzer findings or unreviewed suppression. Validate false positives with a documented reason, owner and narrow scope.
- **CADR-AN-003 — MUST:** Treat audit scans as read-only by default. Report file/line, violated rule, severity, explanation, evidence and remediation without displaying or retaining secrets. Do not scan production credential files, private vaults or data backups for routine source audits; scan approved sanitized source and release contents.
- **CADR-AN-004 — MUST:** Establish Coxy custom AST-based rules; prefer syntax-aware analysis over text-only grep to reduce false positives. Test the checker itself with passing/failing synthetic code.

### 20.1 Initial custom architectural checker catalog

| Checker | Detects | Maps to |
| --- | --- | --- |
| COXY001 | Mutable global configuration and global declarations in new domain/application modules | CADR-IMM-001 |
| COXY002 | Unapproved top-level assignments/includes with shared-scope collisions | CADR-IMM-001, CADR-PHP-002 |
| COXY003 | Direct PDO creation outside approved infrastructure factory | CADR-PHP-003, CADR-DB-002 |
| COXY004 | IO, randomness, mutable dependencies or logging inside declared pure code | CADR-IMM-006 |
| COXY005 | Untyped/unvalidated domain values at security or financial boundaries | CADR-PHP-001 |
| COXY006 | Floating-point monetary operations in financial paths | CADR-FIN-001 |
| COXY007 | Forbidden cross-module dependencies or unscoped tenant data access | CADR-ARC-007, CADR-DB-005 |
| COXY008 | Mutable network/security policy or plaintext secret constant | CADR-IMM-002, CADR-SEC-005 |
| COXY009 | Untrusted dynamic include, unsafe execution or config loading outside bootstrap | CADR-PHP-002, CADR-PHP-006 |
| COXY010 | Potentially sensitive data passed into logging/error channels | CADR-LOG-003 |
| COXY011 | Mutable post-approval transaction data or missing signing payload binding | CADR-TX-002 |
| COXY012 | Unapproved dependency direction, direct DB/RPC from domain layer | CADR-ARC-001 |
| COXY013 | Unvalidated external fetch destinations or disabled TLS validation | CADR-PHP-005 |
| COXY014 | Raw HTML construction from potentially untrusted data | CADR-FE-004 |
| COXY015 | Risky public packaging, untracked executable files or dev-only artifacts | CADR-DIR-001 |

Static checks are partial: COXY007, COXY010 and COXY011 also need data-flow analysis and explicit integration/security tests; a simple lint rule cannot prove those properties. The catalog is a specification for future tooling, not a claim that a checker has already been implemented.

## 21. Scalability, efficiency and cross-platform portability

- **CADR-SCALE-001 — MUST:** Define capacity requirements and measurable SLOs before claiming scalability: concurrent users, requests per second, p50/p95/p99 latency, chain synchronization lag, error rate, CPU/memory, database connections and throughput. Distinguish registered users from simultaneous users.
- **CADR-SCALE-002 — MUST:** Benchmark representative flows with synthetic workload on the actual target hosting plan. Test cold/warm cache, peak traffic, slow RPC, database contention, quotas and recovery. Document the saturation point and capacity limits; do not claim millions of users based on a small demo.
- **CADR-SCALE-003 — SHOULD:** Start with a modular monolith and stateless PHP request handling where possible. Use indexed bounded queries, pagination, connection budgets, batching, cache keys scoped by tenant/account/network, and resource-aware HTTP calls. Never cache authorization as active beyond its permitted freshness/revocation policy.
- **CADR-SCALE-004 — MUST:** Use bounded, resumable background work. On shared hosting, authenticated web administration or cPanel cron may schedule short jobs with a durable checkpoint, lease, idempotency and time budget; do not expose an unauthenticated public cron trigger. Prevent overlapping jobs and handle partial completion.
- **CADR-SCALE-005 — MUST:** Implement backpressure and rate limits, bounded retry with jitter where appropriate, provider quotas, circuit-breaker behavior and clear degraded modes. Do not let a provider outage produce fabricated balances, duplicate payments or uncontrolled retry storms.
- **CADR-SCALE-006 — SHOULD:** Design scaling seams (repository, cache, queue, indexer, chain reader, signer, storage ports) so components may move to managed infrastructure without rewriting the domain. Use CDN/cache only for suitable public assets; avoid caching private API responses.
- **CADR-SCALE-007 — MUST:** Keep browser and network payloads lean, optimize SQL using query plans and measure user-perceived performance. Establish and test explicit performance budgets per application; do not optimize away security checks.
- **CADR-SCALE-008 — MUST:** Support shared-hosting deployment as a capability profile, not an assumption that a cheap single host is adequate for R3 workloads. Split high-risk services and heavy indexers onto isolated environments when risk, scale, uptime or regulatory requirements demand it.

Example targets to ratify per product: mobile-first initial UI payload budget excluding optional media, p95 application response target under a specified workload, max synchronization lag, acceptable provider timeout and documented maximum concurrent writes. Publish hardware/hosting assumptions with every benchmark.

## 22. Shared hosting, cPanel and secure deployment

Affordable, fast deployment is a Coxy advantage only if security remains a first-class constraint. Prefer a small, self-contained release ZIP with a browser-based installer; provide an optional CLI for developers, not a production requirement.

### 22.1 Hosting capability profiles

| Profile | Intended use | Restrictions |
| --- | --- | --- |
| H1 — Commodity shared/cPanel | Public UI, read-only or low-risk apps, controlled testnet, development/staging | No high-value custody keys; strict private/public separation; documented provider limitations. |
| H2 — Stronger isolated deployment | Production noncustodial wallets, financial backends and authorization services depending on threat model | Separate OS identity/hosting account or container boundary as appropriate, monitored recovery and integrity, hardened configuration. |
| H3 — High-assurance infrastructure | Custody, high-value admin/bridge/oracle signing, sensitive settlement services | Dedicated or otherwise independently isolated signing, hardened key management, reviewed operations, independent security assessment. |

A separate HTTPS subdomain creates a distinct browser origin, not OS-level isolation. If two PHP applications share the same system user, a compromised application may access both applications' readable files. A randomly named wallet subdomain is not an access control. TLS protects transport, not compromised server-side code or a malicious same-origin script. Evaluate providers and tenancy separately.

- **CADR-HOST-001 — MUST:** Provide a browser-only installation workflow where H1 is supported: upload ZIP, verify release artifact, extract into intended directories, configure document roots and HTTPS, run capability checks, apply migrations and lock installer. No required SSH, persistent daemon, npm or Composer on production cPanel.
- **CADR-HOST-002 — MUST:** Installer is authenticated by a host-local setup mechanism, time-limited, safe against CSRF/replay, restricted to intended paths and disabled after installation. Never expose setup secrets in URLs, logs or default files. Use safe extraction, restrictive permissions, a lock, atomic staging where available and explicit recovery procedures.
- **CADR-HOST-003 — MUST:** Verify exact PHP runtime/version, PDO driver, required crypto, secure RNG, TLS/cURL, ZIP capability, writable private paths, document-root separation, limits, database access and required schema. Do not assume a native extension exists; a compatibility implementation must be vetted and pass known-answer tests. If required cryptography is unavailable, installation fails securely.
- **CADR-HOST-004 — MUST:** Use HTTPS with correct certificates, narrowly scoped cookies, correct security headers, no public directory listing, restricted uploads and protected private storage. Test direct requests to private directories, backups, hidden files, logs and installer paths. Reject unsupported or unverifiable host configurations.
- **CADR-HOST-005 — MUST:** Separate Wallet and dApp origins and document roots where applicable. Prefer separate OS accounts for security-sensitive deployments, not merely sibling folders. Restrict access between applications; use only registered authenticated API calls.
- **CADR-HOST-006 — MUST:** Provide preflight, install, upgrade, post-install diagnostics and rollback/forward-recovery documentation. Do not overwrite user data or private config with release defaults. Use a database backup and verify compatibility before migrations.
- **CADR-HOST-007 — MUST:** Use signed or independently verifiable release manifests, protect publishing rights, verify hashes before extraction and after deployment, and retain a known-good artifact. A hash delivered from the same compromised channel as the ZIP is not sufficient authenticity evidence.
- **CADR-HOST-008 — MUST:** A staging smoke test includes installation lock, direct private-file access denial, TLS/CSP, authentication, grant isolation, database service, supported chains and all changed workflows. Do not enable mainnet solely because installation succeeded.
- **CADR-HOST-009 — SHOULD:** Support Softaculous or equivalent automated distribution only after installer acceptance, packaging review, update behavior, uninstallation policy and security maintenance responsibilities are validated. Do not assume distribution acceptance.

## 23. Git, GitHub, peer review and collaborative development

- **CADR-GIT-001 — MUST:** Use Git as the authoritative source of history. Commit small coherent changes with descriptive messages; link issue/incident, rule IDs and tests. Use tags for releases and never rewrite published release history silently.
- **CADR-GIT-002 — MUST:** Protect the default and release branches with required checks, reviewed pull requests and restricted force-push/deletion. Use branch protection/rulesets and CODEOWNERS where supported. Restrict repository, workflow and release permissions; require MFA/passkeys for maintainers.
- **CADR-GIT-003 — MUST:** No self-approval of changes affecting authentication, signing, authorization, settlement, contract logic or CI/release security. Require at least one qualified independent reviewer for ordinary changes and two for R3/high-impact changes where practicable; require independent external review for novel high-risk financial code. If reviewers are unavailable, R3 launch is blocked, not declared reviewed by AI.
- **CADR-GIT-004 — MUST:** Review the whole changed execution path, not just the diff: affected callers, security invariants, compatibility, migrations, errors, tests, dependency impact, logs and rollback. Reviewers must verify that new tests would fail for the defect being fixed.
- **CADR-GIT-005 — MUST:** Use `.gitignore`, secret scanning and synthetic examples; never commit private settings, seed material, private database exports or production logs. If a secret is accidentally committed, revoke/rotate it and follow incident response; deletion from a commit alone does not remove copies from history or forks.
- **CADR-GIT-006 — MUST:** Pin reviewed dependency locks, GitHub Actions to full commit SHAs where supported, least-privilege workflow tokens, protected environments and release approvals. Do not expose privileged secrets to code from untrusted forks or pull requests; isolate build and publish jobs.
- **CADR-GIT-007 — SHOULD:** Use signed commits/tags or verified release attestations according to the threat model, documented contribution guidelines and a clear release owner. Track technical debt in issues rather than informal chat-only records.

### 23.1 Pull request template

```markdown
## Purpose / linked issue
## Rule IDs and affected invariants
## Threat model or ADR changes
## Files, API, SQL and dependency impact
## Tests and exact commands/results
## Coverage, negative cases, property seeds and proof evidence
## Compatibility / deployment / rollback
## Privacy and logging review
## Remaining limitations and risks
## Reviewer(s) and release decision
```

## 24. CI/CD, secure supply chain and reproducible releases

CI is a trusted verification process, not simply a deployment trigger. Local tools and CI must run equivalent essential checks. Use NIST SSDF [R07] and SLSA [R08] as reference frameworks; map controls explicitly, do not claim compliance or a SLSA level without evidence.

- **CADR-CI-001 — MUST:** Every change executes required checks in a clean, pinned environment. At minimum: lint/type checks, architecture rules, unit/property tests, integration tests, applicable contract tests, dependency/security/license scans and packaging validation.
- **CADR-CI-002 — MUST:** Test a matrix for PHP 8.6, each promised compatibility runtime, supported SQL engines and browsers, plus exact chain toolchain/ledger versions. Separate fast PR checks from extended/nightly tests without omitting mandatory release gates.
- **CADR-CI-003 — MUST:** Build immutable, versioned release artifacts from an approved Git commit. Lock dependencies, normalize archive ordering/timestamps where practical, record source commit and artifact hashes, and perform reproducibility checks where feasible. Do not install unpinned third-party code at deployment time.
- **CADR-CI-004 — MUST:** Produce an SBOM (CycloneDX or SPDX), dependency/license inventory, vulnerability findings, signed release manifest or verifiable provenance, migration notes and test summary. Store attestations and verification instructions with the release.
- **CADR-CI-005 — MUST:** Use a staged workflow: validate, build, test, package, verify, deploy to staging, run acceptance, then explicitly approve production. Restrict publication of financial/mainnet features to protected environments. Prefer short-lived deployment credentials and no standing CI production access where practical.
- **CADR-CI-006 — MUST:** Separate deployment from feature activation. Safe defaults and versioned server-side feature flags gate high-risk functionality; flags cannot bypass authorization and are independently reviewed. Rollout and rollback must preserve data consistency.
- **CADR-CI-007 — MUST:** Record all failures or unexecuted steps. No fabricated `PASS`, ignored pipeline failures, unsupported extension workaround or manual hotfix without a follow-up reviewed commit and regression test. Emergency change procedures must still protect custody, authorization and artifact integrity.

### 24.1 Pipeline reference

```text
Git issue + design / threat model / invariants
  -> Reviewed change + regression tests
  -> Syntax, formatting, type and architectural analysis
  -> Unit / property / contract tests
  -> SQL concurrency + browser + chain integration tests
  -> Security, secrets, dependency and license checks
  -> Reproducible build + SBOM + hashes + provenance
  -> Deploy verified artifact to staging
  -> cPanel install/upgrade and live testnet acceptance
  -> Independent review + release approval
  -> Controlled production deployment and smoke tests
  -> Monitoring, incident response and documented recovery
```

Every artifact must identify its release version, commit, build environment, supported capabilities and what has actually been tested. Staging and production must not share signing credentials or mutable deployment directories.

## 25. Open-source licensing and public-source threat model

Coxy intends to publish source code. Public visibility can improve review and trust, but does not eliminate vulnerabilities. Attackers are assumed to know the full implementation, build process, public protocol and deployment documentation.

- **CADR-OSS-001 — MUST:** Choose an approved open-source license per repository before public release. Include `LICENSE`, copyright notices, SPDX identifiers where appropriate, third-party notices and dependency license inventory. Do not publish material whose ownership or licensing is uncertain.
- **CADR-OSS-002 — MUST:** Understand obligations of direct and transitive dependencies, generated outputs, contract libraries, images/fonts and copied snippets. Verify compatibility with the chosen license; obtain legal review for material uncertainty. Open source does not mean public domain.
- **CADR-OSS-003 — MUST:** Publish security policy, supported versions, private vulnerability-reporting channel, coordinated disclosure process and maintainer responsibilities. Do not publish exploitable details before an appropriate remediation/disclosure decision; never suppress valid reports merely to protect reputation.
- **CADR-OSS-004 — MUST:** Ensure source and reproducible build inputs contain no secrets or user data. Review public repository history, releases, CI logs and example configuration. Use synthetic identities, credentials placeholders and public test vectors.
- **CADR-OSS-005 — SHOULD:** Use a contributor policy (DCO or reviewed CLA where appropriate), code-of-conduct/contribution guide, public changelog, security advisories and clear maintainer/ownership model. Document which repositories or components are covered by which license.

### 25.1 License decision guide (not a license selection)

| License family | Typical purpose | Key consideration |
| --- | --- | --- |
| MIT | Broad reuse with simple obligations | Retain copyright and license notice; no express patent grant of the type provided by Apache-2.0. |
| Apache-2.0 | Permissive reuse with express patent terms | Preserve required notices and comply with license/patent provisions. |
| GPLv3 | Strong copyleft for distributed covered works | Distribution triggers corresponding source and license obligations under its terms. |
| AGPLv3 | Copyleft designed to address network interaction | Modified covered software offered over a network has additional source-offer obligations under its terms. |

Decide licensing for application code, SDKs, smart contracts, documentation and tools separately where appropriate. A license choice is an owner decision; this standard does not assign a license on the owner's behalf. Verify texts with SPDX/OSI [R11, R12] and counsel when needed.

## 26. Operations, observability, resilience and incident response

- **CADR-OPS-001 — MUST:** Define service ownership, health checks, uptime objectives, alert thresholds, RPO/RTO, runbooks and incident contacts. Health endpoints expose only minimal authorized state and must not leak versions/configuration or private data unnecessarily.
- **CADR-OPS-002 — MUST:** Monitor chain synchronization/finality, failed grants, rejected signatures, duplicate payment events, abnormal mint/burn, settlement mismatches, provider latency, DB errors, resource exhaustion and unexpected configuration changes. Alerts need actionable thresholds and noise control.
- **CADR-OPS-003 — MUST:** Design emergency stop, maintenance, suspension and revocation controls before enabling financial writes. Preserve safe read/recovery paths where possible. Clearly distinguish operator capability from protocol-level pause functionality; immutable on-chain code may not be pausable.
- **CADR-OPS-004 — MUST:** Define incident playbooks for compromise, unauthorized signing, dependency compromise, data leak, key loss, reorg, database corruption and provider failure. Include containment, protection of users, evidence preservation, credential rotation by authorized operators, remediation, communications, recovery and postmortem.
- **CADR-OPS-005 — MUST:** Reconcile financial records regularly and verify backups/restores in isolated environments. A migration or rollback is not complete until the reconciled state is verified. On-chain state cannot be undone by restoring a database backup.
- **CADR-OPS-006 — MUST:** Implement data minimization, retention, deletion and access controls consistent with applicable law and the threat model. For immutable ledgers, avoid storing personal/confidential data on-chain in the first place. Hashing low-entropy personal data is not necessarily anonymization.
- **CADR-OPS-007 — SHOULD:** Maintain scheduled dependency/runtime patch review, security advisory monitoring, periodic access review, backup drills, chaos/fault tests and capacity review. Track vulnerabilities and incident corrective actions to closure, with an owner and date.

## 27. Technical documentation and developer experience

Documentation is part of the product. A developer should be able to understand, install, extend, test and recover the software without searching old chat conversations or guessing hidden dependencies.

- **CADR-DOC-001 — MUST:** Maintain a versioned README with purpose, supported features/networks, prerequisites, installation, security warnings, quick-start, demo/test workflow, support and license. Distinguish proposed, implemented, offline-tested, testnet-accepted and production-approved features.
- **CADR-DOC-002 — MUST:** Maintain architecture diagrams, directory/module map, data-flow diagrams, dependency rules, ADRs, threat models, domain specifications, API/SDK contracts, DB schema and migration notes. Record assumptions and reasons for major decisions, including rejected alternatives.
- **CADR-DOC-003 — MUST:** Document every new public endpoint/function, required permission, request and response example, error codes, limits, supported chains, compatibility, security boundaries, and any side effects. Provide only synthetic sample values and placeholders.
- **CADR-DOC-004 — MUST:** Provide a practical cPanel guide with step-by-step folder mapping, PHP/extension prerequisites, install, safe configuration, upgrade, test, rollback/recovery and troubleshooting; also provide local development instructions and CI commands.
- **CADR-DOC-005 — MUST:** Maintain a test catalog and invariant-to-evidence matrix. Record how to reproduce errors, run tests, generate counterexamples, read PHPMyLog/Jimba diagnostics and report bugs without private data.
- **CADR-DOC-006 — MUST:** Each release includes change log, version, affected files/modules, breaking changes, migration steps, known limitations, QA output and security impact. No unexplained version patches or silent removal of features.
- **CADR-DOC-007 — SHOULD:** Maintain tutorials for integrating a new dApp, sending a test transaction, merchant checkout, credit issuance/spending, reconciling chain history and safely adding a new module. Include expected failure cases, not only happy paths.

### 27.1 Architecture decision record template

```markdown
# ADR-NNN: Decision title
- Status / date / owner / affected release
- Context, problem and constraints
- Options considered
- Decision and rationale
- Security, privacy, performance and cost implications
- Trade-offs and residual risks
- Migration, rollback and validation plan
- References to CADR rules and evidence
```

## 28. Additive modular development and technical roadmap

Additive development means that new capabilities extend a stable core through documented interfaces. It does not mean accumulating unmaintainable files, duplicate APIs and dead code forever. Consolidation and removal of obsolete code are controlled, versioned engineering tasks.

- **CADR-DEV-001 — MUST:** Before changing code, identify the current canonical version, working acceptance baseline, target capability, affected modules, invariants and regression risks. Define measurable acceptance criteria and rollback/recovery plan.
- **CADR-DEV-002 — MUST:** Add a new feature as a cohesive module or adapter using existing validated core services. Avoid copying authorization, DB, transaction-building or cryptographic code. New features default to disabled until acceptance, where activation carries material risk.
- **CADR-DEV-003 — MUST:** Maintain compatibility contracts, migration paths and deprecation windows. Do not introduce unannounced schema/API changes, remove working features, or force dApps to update wallet-core code merely to register.
- **CADR-DEV-004 — MUST:** Periodically consolidate patches into the canonical source, remove replaced paths after compatibility checks, verify deterministic release contents and rerun all relevant baseline tests. Support rollback only where data/protocol changes permit; otherwise document forward recovery.
- **CADR-DEV-005 — MUST:** Maintain an ordered roadmap with owner, dependencies, risk, version, testable deliverables and exit criteria. A version number is not evidence of maturity; advance milestones based on acceptance, not schedule alone.

### 28.1 Proposed migration roadmap for the current Coxy Wallet

Retain v2.4.4.61.8.3.21 as the user-confirmed wallet-linking baseline. This is a proposed mapping from the earlier Coxy roadmap, not an assertion that other current versions or tests have been inspected or completed.

| Milestone | Work | Exit criteria |
| --- | --- | --- |
| v2.4.4.61.8.4.0 | Full architectural audit, source inventory, global state and dependency mapping | Canonical tree identified; findings with file/line, rule ID, severity, explanation and fix plan; sanitized baseline captured. |
| v2.4.4.61.8.4.1 | Immutable configuration, scoped bootstrap, typed domain values | No new mutable global configuration; compatibility tests and MORF regression pass. |
| v2.4.4.61.8.4.2 | Functional core and controlled side effects | Critical authorization and financial policies separated into pure, tested functions; architecture rules enforced. |
| v2.4.4.61.8.4.3 | Canonical DB service, dependency injection and tenancy | One connection service per app, independent SQL routing, concurrency and migration tests. |
| v2.4.4.61.8.4.4 | Immutable transaction drafts and security policy binding | Exact approval/signing payload binding; tamper and cross-network tests pass. |
| v2.4.4.61.8.4.5 | Jimba/PHPMyLog integration, property tests, static/mutation analysis | Reproducible test seeds, sanitized diagnostics, measured coverage and quality gates. |
| v2.4.4.61.8.4.6 | Universal multi-dApp gateway and PHP/JS SDK | Original dApp, MORF Contest and independent third dApp pass connect/bind/revoke/suspend tests with no wallet-core modifications. |
| v2.4.4.61.8.5.0 | Consolidated functional architecture and security acceptance | Canonical source + verified installer, full regression, chain/testnet acceptance, docs and independent review. |

Cross-cutting work (threat model, on-chain invariants, privacy, CI, review, documentation) begins with the audit; do not postpone security testing until the last milestone. Continue MORF purchase/spend/reconciliation acceptance on testnet when feasible, but do not represent wallet linking as evidence that these financial flows have passed.

### 28.2 Audit finding schema

```text
Finding ID: AUD-YYYY-NNN
Rule IDs: CADR-... / COXY...
Component and source commit:
File and line range:
Severity and risk level:
Observed behavior (sanitized):
Why it is unsafe / violated invariant:
Evidence and reproduction (synthetic):
Recommended remediation and affected tests:
Owner, target version, status:
Residual risk / verification evidence:
```

Audit categories: global state and mutable config; duplicate bootstrap/DB factories; authorization, tenant and network scoping; unsafe includes; session and browser storage; XSS/CSRF/SSRF; SQL integrity; signing/approval binding; smart-contract invariants and cost models; provider trust and reconciliation; dependency/licenses; file packaging; logging/privacy; test/coverage gaps; deployment/operations. Prioritize actual evidence over pattern-counting. An audit should not open live private settings or collect credentials.

## 29. Definition of done and release acceptance checklist

Use the checklist in each release. Mark `PASS`, `FAIL`, `NOT RUN` or `NOT APPLICABLE` with justification and evidence. A blank box is not a pass. These gates do not confer regulatory certification or guarantee freedom from vulnerabilities.

### Design and code

- [ ] Canonical commit and release version identified; requirements, rule IDs and ADR recorded.
- [ ] Threat model and invariants reviewed for changed behavior.
- [ ] No unauthorized global state, new dependency boundary violation or duplicated DB factory.
- [ ] Typed immutable values and explicit effects used for new critical code.
- [ ] Financial precision, tenant/network scoping, approval binding and failure behavior verified.
- [ ] Readable formatting, meaningful inline comments, updated API/docs and no unnecessary dead code.

### Security and testing

- [ ] PHP 8.6 syntax/runtime tests and all promised compatibility profiles passed.
- [ ] Unit, property, regression, SQL integration, browser and relevant contract tests passed.
- [ ] Coverage thresholds and critical decision tests satisfied; mutation findings reviewed.
- [ ] Cross-tenant, replay, expiry/revocation, malformed input and concurrency tests passed.
- [ ] Ledger conformance, script hashes/cost models, signing and reconciliation tested where applicable.
- [ ] Formal evidence and external security review for applicable R3 scope complete; assumptions documented.
- [ ] No unresolved critical/high security findings or unreviewed secrets/license issues.
- [ ] PHPMyLog/Jimba safe diagnostics verified; no sensitive information in logs or artifacts.

### Release and deployment

- [ ] Independent peer review completed and required Git checks passed.
- [ ] Verified canonical build, SBOM, hashes/provenance, dependency lock and license notices produced.
- [ ] cPanel installer/upgrade, private root protection, HTTPS, schema migration, backups and recovery tested for supported deployment profiles.
- [ ] Live testnet acceptance complete for affected financial flows; actual results documented.
- [ ] Production hosting isolation, monitoring, emergency controls and incident contacts verified as required.
- [ ] Changelog, technical documentation, limitations and rollback/forward recovery instructions published.
- [ ] Explicit release owner approval; mainnet activation independently authorized where applicable.

### 29.1 Evidence and approval rules

- **CADR-REL-001 — MUST:** Require evidence for all applicable mandatory gates. Offline/mock, local integration, staging, testnet and production validation are distinct categories; label them accurately.
- **CADR-REL-002 — MUST:** Block release for unresolved critical/high vulnerabilities affecting the release, unverified signing/settlement, compromised credentials, broken tenant/network isolation, missing R3 review or failed safety invariants. Do not use a general exception to waive those blockers.
- **CADR-REL-003 — MUST:** For a permissible temporary exception, record rule ID, scope, rationale, risk, compensating control, approver, expiry and remediation issue. Re-evaluate at expiry; do not accumulate indefinite exceptions.
- **CADR-REL-004 — MUST:** Keep release evidence linked to the exact artifact hash and source commit, with date and test environment. Do not treat an earlier release's acceptance as proof for a changed execution path.
- **CADR-REL-005 — MUST:** Distinguish proposed release, offline-tested release candidate, testnet-accepted release and approved production release. Never promise a future pass or invent results to satisfy a deadline.

## 30. Glossary of terms

| Term | Definition |
| --- | --- |
| ABI | Application Binary Interface; describes interaction with compiled contracts or binary interfaces. |
| ADR | Architecture Decision Record; documents context, options, decision, consequences and evidence. |
| Additive development | Extending a stable system through compatible interfaces or modules, with planned consolidation. |
| AEAD | Authenticated Encryption with Associated Data; encryption that also authenticates ciphertext and associated context. |
| API | Application Programming Interface; a defined programmatic interaction contract. |
| ASVS | OWASP Application Security Verification Standard; a security requirements and verification framework. |
| AST | Abstract Syntax Tree; a structured representation of parsed source code used by analyzers. |
| Atomic unit | Smallest exact indivisible unit used for a particular asset, such as lovelace or wei. |
| Atomicity | All-or-nothing execution of a defined transaction within its consistency boundary. |
| Authentication | Establishing an identity or proving control of a credential. |
| Authorization | Determining whether an authenticated subject may perform an action on a resource. |
| BOLA / IDOR | Broken object-level authorization / insecure direct object reference; access to another subject's object without appropriate authorization. |
| Branch coverage | Proportion of measured control-flow branches exercised by tests. |
| CAIP | Chain Agnostic Improvement Proposals; standards for cross-chain identifiers and interactions. |
| cPanel | Web-hosting management interface; a control panel, not in itself an isolation guarantee. |
| CI/CD | Continuous integration and continuous delivery/deployment; automated verification and controlled release practices. |
| Composition root | The place that constructs configuration and binds concrete dependencies to interfaces. |
| Contract test | Test that verifies the behavior expected by consumers/providers of an interface; distinct from testing a blockchain smart contract. |
| CORS | Cross-Origin Resource Sharing; browser enforcement of cross-origin read access rules, not a substitute for authentication. |
| CSP | Content Security Policy; browser policy restricting allowed resource loads and execution. |
| CSRF | Cross-site request forgery; unauthorized action induced through a user's authenticated browser. |
| Custody | Responsibility and capability to control another party's funds or signing keys. |
| DeFi | Decentralized finance; financial services mediated by blockchain protocols, subject to their actual trust model. |
| Dependency injection | Providing required capabilities explicitly to a component rather than obtaining them from hidden globals. |
| DEX | Decentralized exchange; a protocol or application for exchanging assets via blockchain-based mechanisms. |
| Deterministic | Produces identical defined results for identical inputs and specified environment. |
| Domain invariant | A property that must remain true across all valid domain states or transitions. |
| DTO | Data Transfer Object; a typed representation of boundary or transported data. |
| eUTXO | Extended unspent transaction output model, combining UTxO accounting with richer script/data semantics. |
| Effect | Interaction with external or mutable state, such as SQL writes, time, IO or signing. |
| Finality | Chain-specific confidence/condition under which a transaction is treated as settled. |
| Formal method | Mathematical or logic-based specification, modeling or verification technique with stated assumptions. |
| Functional core / imperative shell | Architecture separating pure decisions from orchestration and side effects. |
| Fuzz testing | Automated exploration of generated, mutated or malformed inputs to reveal failures. |
| Global state | State accessible outside explicit local or object scope; mutable globals can create hidden coupling. |
| Grant | A bounded authorization linking a subject/client to permitted capabilities and conditions. |
| Haskell | Functional language used here as inspiration for immutability, purity, typed modeling and explicit effects. |
| HMAC | Keyed message authentication code; authenticates a message using a shared secret, not a public-key signature. |
| HSM | Hardware Security Module; device/service designed to protect cryptographic keys and operations. |
| Idempotency | Repeating the same defined request does not create an additional economic or state effect. |
| Immutability | A value cannot be modified after creation; updates create new values. |
| InnoDB | MySQL/MariaDB storage engine family supporting transactions and relevant integrity mechanisms. |
| Invariant testing | Tests that assert essential properties hold across generated states/operations. |
| Jimba | Coxy JavaScript testing/diagnostic component (jimba.js); actual API/capabilities must be verified against its canonical source. |
| Least privilege | Grant only the capabilities necessary for the operation and limit scope and lifetime. |
| Line coverage | Proportion of executable source lines exercised by a test suite. |
| Mainnet | Production blockchain network where operations may involve real financial value. |
| MEV | Maximal extractable value; value obtained from ordering/inclusion/censoring transactions. |
| Model checking | Systematic exploration of a specified state model to verify properties within defined bounds/assumptions. |
| Modular monolith | One deployable application with enforced internal module boundaries. |
| MORF | Coxy credit system/application concept; its asset, mint/burn and accounting semantics must be formally defined per release. |
| Mutation testing | Deliberately changing program behavior to check whether tests detect defects. |
| Nonce | Value intended for one-time use or uniqueness in a security protocol; exact requirements depend on context. |
| Noncustodial wallet | Wallet architecture in which users control the relevant signing keys; verify the actual implementation and trust boundary. |
| OAuth / OIDC | OAuth provides delegated authorization; OpenID Connect adds identity authentication on top of OAuth 2.0. |
| Oracle | A mechanism that supplies external data to a blockchain protocol, subject to explicit trust and integrity assumptions. |
| OSI / SPDX | Open Source Initiative / Software Package Data Exchange; open-source licensing resources and standardized license/package identifiers. |
| Passkey / WebAuthn | Public-key credential mechanism with relying-party/origin binding; secure server verification and recovery remain necessary. |
| PDO | PHP Data Objects; a database access interface used by the canonical database adapter. |
| PHPMyLog / MyLogPHP | Coxy PHP structured diagnostic logging component; use a verified canonical implementation and sanitized adapter. |
| PKCE | Proof Key for Code Exchange; binds an OAuth authorization code to the client transaction. |
| Port / adapter | Interface defining required capabilities / concrete implementation of those capabilities. |
| Property-based testing | Tests general behavioral properties with generated inputs and reproducible counterexamples. |
| Provenance | Verifiable information about artifact origin, inputs and build process. |
| Pure function | A computation whose result depends only on explicit inputs and which has no observable side effects. |
| R0–R3 | Coxy risk classifications defined in Section 03. |
| Reconciliation | Comparing and correcting projections/records against authoritative events and defined consistency rules. |
| Referent / reference mutation | Changing an object referenced by a variable; a readonly binding may not prevent this. |
| Regression test | Test designed to detect the recurrence of a known defect or loss of established behavior. |
| Reorg | Blockchain reorganization that changes the canonical history, potentially reversing previous inclusion. |
| RPC | Remote Procedure Call; interface to chain nodes or providers. |
| RPO / RTO | Recovery Point Objective (acceptable data loss) / Recovery Time Objective (acceptable restoration time). |
| SBOM | Software Bill of Materials; machine-readable inventory of software components/dependencies. |
| Scope | Explicit permissions associated with an authorization or grant. |
| SLO | Service Level Objective; measurable target for service performance or reliability. |
| SLSA | Supply-chain Levels for Software Artifacts; build and provenance security framework. |
| SMT | Satisfiability Modulo Theories; solving logical constraints in defined mathematical theories. |
| SRI | Subresource Integrity; browser verification of supported resources against expected cryptographic hashes. |
| SSRF | Server-side request forgery; inducing a server to make unintended requests. |
| TCB | Trusted Computing Base; components whose correct behavior is necessary for a security property. |
| Tenant isolation | Separation of applications/accounts/organizations so access and effects cannot cross authorized boundaries. |
| Testnet / Preprod | Non-mainnet blockchain environment used for controlled testing; not proof of mainnet readiness. |
| Threat model | Structured description of assets, trust boundaries, attackers, risks and mitigations. |
| Typed Result | A representation of success or an explicit failure category, rather than ambiguous return values. |
| UPLC | Untyped Plutus Core; Cardano smart-contract execution language. |
| UTxO | Unspent transaction output; a spendable output not yet consumed on a UTxO ledger. |
| WCAG | Web Content Accessibility Guidelines; web accessibility requirements. |
| XSS | Cross-site scripting; execution of untrusted script in a web origin. |
| ZK | Zero-knowledge; proof techniques that can establish specified statements without revealing designated witness data. |

## 31. Reference standards, documentation and tool resources

The following resources inform this standard and are starting points for implementation. Always pin the exact version/edition used in a project, verify support and maintain a reference record in the repository. The normative Coxy rules above are original project recommendations, not reproductions of external standards or claims of certification.

### 31.1 Baseline references

| Ref | Source | Relevance |
| --- | --- | --- |
| R01 | [PHP 8.6 release announcement](https://www.php.net/releases/8.6/en.php) | GA on 19 November 2026; language/runtime target. |
| R02 | [PHP supported versions](https://www.php.net/supported-versions.php) | Active/security support policy; review regularly. |
| R03 | [W3Techs server-side language statistics](https://w3techs.com/technologies/overview/programming_language) | Adoption rationale; dynamic survey, figure cited as of 24 November 2026. |
| R04 | [PHP readonly properties](https://www.php.net/manual/en/language.oop5.properties.php) and [class basics](https://www.php.net/manual/en/language.oop5.basic.php) | PHP readonly semantics; not deep immutability. |
| R05 | [OWASP ASVS](https://asvs.owasp.org/) | Stable v5.0.0 reference for web/API controls; map applicable controls per risk. |
| R06 | [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html) | Secure authorization and redirect/client binding. |
| R07 | [NIST SP 800-218 SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) | Secure software development practices. |
| R08 | [SLSA specification](https://slsa.dev/spec/) | Supply-chain assurance and provenance. |
| R09 | [W3C Web Authentication](https://www.w3.org/TR/webauthn/) | WebAuthn relying-party requirements; use a stable supported specification and reviewed implementation. |
| R10 | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Accessible mobile and desktop web UI. |
| R11 | [SPDX license list](https://spdx.org/licenses/) | Standard license identifiers and texts. |
| R12 | [Open Source Initiative licenses](https://opensource.org/licenses) | Open-source license resources. |
| R13 | [OWASP API Security](https://owasp.org/API-Security/) | API risk categories and defensive design. |
| R14 | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Practical implementation references for secure web controls. |
| R15 | [PHP-FIG PSRs](https://www.php-fig.org/psr/) | Interoperability, autoloading and coding-style references. |

### 31.2 Tool documentation

- PHP: [Psalm](https://psalm.dev/docs/), [PHPStan](https://phpstan.org/), [PHP-Parser](https://github.com/nikic/PHP-Parser), [Deptrac](https://deptrac.github.io/deptrac/), [Composer](https://getcomposer.org/doc/), [PHPUnit](https://phpunit.de/), [Eris](https://github.com/giorgiosironi/eris), [Infection](https://infection.github.io/).
- JavaScript and browser: [MDN](https://developer.mozilla.org/), [ESLint](https://eslint.org/), [Prettier](https://prettier.io/), [fast-check](https://fast-check.dev/), [Playwright](https://playwright.dev/), [Stryker](https://stryker-mutator.io/). Jimba: use the project's verified canonical repository and pinned release.
- Logging: PHPMyLog/MyLogPHP: use the project's verified canonical source and documentation, not a guessed public package.
- Supply chain and security: [GitHub Actions security hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions), [OWASP ZAP](https://www.zaproxy.org/), [Gitleaks](https://github.com/gitleaks/gitleaks), [OSV-Scanner](https://google.github.io/osv-scanner/), [CycloneDX](https://cyclonedx.org/), [Sigstore](https://www.sigstore.dev/).
- Blockchain and formal methods: [Cardano developer portal](https://developers.cardano.org/), [Cardano ledger](https://github.com/IntersectMBO/cardano-ledger), [Solidity documentation](https://docs.soliditylang.org/), [Foundry](https://getfoundry.sh/), [Slither](https://github.com/crytic/slither), [TLA+](https://lamport.azurewebsites.net/tla/tla.html), [Alloy](https://alloytools.org/), [Lean](https://lean-lang.org/). Use the actual chain-native and proof toolchain selected by the project.
- Hosting: [cPanel documentation](https://docs.cpanel.net/). Confirm provider-specific capabilities instead of assuming every cPanel installation supports the same features.

## 32. Adoption and maintenance of this standard

- **CADR-MAINT-001 — MUST:** Keep this document under Git as `ARCHITECTURAL_RULES.md` (or a version-pinned link/copy) in each Coxy project. Assign a maintainer and review schedule, and version changes to rules, coverage gates and supported runtimes. Keep rule IDs stable; deprecate rather than silently renumber old controls.
- **CADR-MAINT-002 — MUST:** Adopt incrementally against a verified legacy baseline. Capture actual violations, classify impact, create regression tests and implement fixes in reviewed modules. Do not declare legacy code compliant merely by adding this document.
- **CADR-MAINT-003 — MUST:** Revisit standards, runtime support, dependencies, threats, licensing and hosting profiles at each material release and periodically thereafter. Document policy changes and affected projects.


