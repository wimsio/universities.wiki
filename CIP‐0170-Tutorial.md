
<img  alt="image" src="https://github.com/user-attachments/assets/1b1e0dd2-3fab-4016-90b4-1a7641f282c7" />


## KERI-Backed Metadata Attestations on Cardano

### A Beginner-to-Implementation Guide

# 📑 Table of Contents

1. 🎯 Introduction
2. 🧩 What problem does CIP-0170 solve?
3. 🪪 What is a digital identity?
4. 🔑 What is KERI?
5. 🆔 What is an AID?
6. 📜 What is a Key Event Log or KEL?
7. 📦 What is an ACDC?
8. 🏢 What are LEI and vLEI?
9. 🌳 Understanding the root of trust
10. 🔗 Understanding credential chains
11. ⛓️ How CIP-0170 connects identity to Cardano
12. 🔄 The complete CIP-0170 lifecycle
13. 🟢 `AUTH_BEGIN` — establishing signing authority
14. ✍️ `ATTEST` — creating a verifiable record
15. 🔴 `AUTH_END` — revoking authority
16. 🔍 How a verifier checks a CIP-0170 transaction
17. 📡 KEL discovery, watchers, and OOBIs
18. 🧾 Understanding CESR, qb64, qb64b, and qb2
19. 🏢 Complete vLEI example
20. ⚙️ Designing a CIP-0170 indexer
21. 💻 Beginner implementation architecture
22. 🛡️ Security model
23. ⚠️ Limitations and design trade-offs
24. 🌍 Practical use cases
25. 🧪 Beginner exercises
26. ✅ Implementation checklist
27. 📖 Glossary

# 1. 🎯 Introduction

CIP-0170 proposes a way of connecting **real, verifiable digital identities** to actions recorded on the Cardano blockchain.

Normally, a Cardano transaction proves that somebody controlled the private key required to spend from a particular blockchain address.

That is useful, but it does not necessarily answer a different question:

> **Who is this person, company, organization, machine, or authority?**

A blockchain address is normally pseudonymous.

For example:

```text
addr1...
```

may prove control of funds, but the address itself does not tell an application whether it belongs to:

* a bank,
* a university,
* a government department,
* a Cardano stake pool,
* a registered company,
* an employee,
* an accountant,
* a machine,
* or an anonymous user.

CIP-0170 addresses this problem by combining:

```text
Cardano
   +
Transaction Metadata
   +
KERI
   +
ACDC Credentials
   +
Optional recognized roots of trust
```

The result is a mechanism through which a transaction can be associated with a **persistent cryptographic identifier** and, when an appropriate credential chain exists, with a recognized organization or legal entity.

The CIP describes this as a flexible and trust-agnostic identity-binding mechanism that can support accountability, regulatory compliance, and interoperability while remaining compatible with self-sovereign identity ideas.

# 2. 🧩 What Problem Does CIP-0170 Solve?

Imagine that a company publishes financial information onto Cardano.

The transaction appears on-chain.

You can prove that the transaction exists.

You can prove which wallet submitted it.

But how do you prove that:

> **This information was actually authorized by Company ABC?**

That requires more than a wallet signature.

The application needs a way to connect:

```text
Transaction
     ↓
Signer
     ↓
Digital Identifier
     ↓
Credential
     ↓
Organization
     ↓
Trusted authority
```

CIP-0170 provides a standardized mechanism for creating this connection.

The specification explains that regulated environments increasingly require accountability, traceability, and persistent identity. KERI helps provide that persistence using cryptographically verifiable event logs, including mechanisms for key rotation and continuity of control.

# 3. 🪪 What Is a Digital Identity?

A digital identity is information that allows software to recognize an entity.

That entity could be:

```text
Person
Company
Government
DAO
Server
Software agent
IoT device
Robot
AI system
```

A simple username is a weak digital identifier.

For example:

```text
bernard123
```

Anyone controlling the database could potentially change who owns that username.

Cryptographic identity systems work differently.

They use cryptographic keys and proofs so that ownership or control can be independently verified.

CIP-0170 relies on **KERI identifiers** for this purpose.

# 4. 🔑 What Is KERI?

**KERI** means:

> **Key Event Receipt Infrastructure**

KERI is a cryptographic identity architecture.

Instead of saying:

```text
Identity = one permanent public key
```

KERI effectively manages identity as a sequence of cryptographically verifiable key-control events.

This matters because keys may need to change.

For example, a company's signing key may be:

* rotated,
* replaced,
* compromised,
* transferred to new infrastructure,
* protected by multiple keys,
* or updated because security policies changed.

A simple identity system may accidentally make the identity dependent on one permanent key.

KERI separates the long-lived identifier from the individual keys that happen to control it at a particular moment.

This allows an identifier to remain stable even while its keys change.

The CIP describes KERI identifiers as **self-certifying, portable, and decentralized identifiers**.

# 5. 🆔 What Is an AID?

In KERI, an identifier is commonly called an:

> **AID — Autonomic Identifier**

An AID represents a cryptographic identity.

A simplified example might look like:

```text
EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL
```

This is not a Cardano wallet address.

It is a KERI identifier.

CIP-0170 uses the field:

```json
"i": "..."
```

to identify the signer.

You can mentally read:

```text
i = identifier
```

For example:

```json
{
  "i": "EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL"
}
```

means:

> “The KERI identity represented by this AID is claiming responsibility for this operation.”

The claim still needs to be cryptographically verified.

# 6. 📜 What Is a Key Event Log or KEL?

**KEL** means:

> **Key Event Log**

A KEL is one of the most important concepts to understand before implementing CIP-0170.

You can think of a KEL as the cryptographically secured history of a KERI identifier.

A simplified history might look like this:

```text
Event 0
Identity created

      ↓

Event 1
Keys updated

      ↓

Event 2
Interaction recorded

      ↓

Event 3
Keys rotated

      ↓

Event 4
Digest anchored

      ↓

Event 5
Keys rotated again
```

Because these events are cryptographically connected, a verifier can examine the history and determine whether an event is legitimate.

This is important for CIP-0170 because the actual proof behind an `ATTEST` transaction is associated with an event in the signer's KEL.

The CIP requires KEL information for credential-chain and metadata verification. It permits KELs to exist off-chain because requiring every KEL event to live directly on Cardano would reduce scalability and interoperability.

# 7. 📦 What Is an ACDC?

**ACDC** means:

> **Authentic Chained Data Container**

ACDCs are credentials used within the KERI ecosystem.

Think of an ACDC as a cryptographically verifiable statement.

For example, a credential might effectively express:

```text
Company ABC declares:

AID XYZ is authorized to publish
Cardano metadata label 1447
on behalf of Company ABC.
```

The credential can then be connected to another credential.

This gives us a **credential chain**.

The CIP explicitly states that credentials used in the KERI ecosystem are ACDCs.

# 8. 🏢 What Are LEI and vLEI?

## 8.1 LEI

**LEI** means:

> **Legal Entity Identifier**

An LEI identifies a legally recognized organization.

For example, imagine:

```text
Company:
Coxygen Global

LEI:
50670047U83746F70E20
```

The exact example LEI above is the value used in the CIP's example rather than an assertion about Coxygen Global.

An LEI gives systems a standardized identifier for a legal entity.

## 8.2 vLEI

**vLEI** means:

> **verifiable Legal Entity Identifier**

A vLEI brings LEI information into a cryptographically verifiable credential ecosystem.

Instead of simply querying a database and asking:

```text
Who owns LEI X?
```

a verifier can validate a chain of cryptographic credentials.

The CIP uses vLEI as its major reference example and identifies **GLEIF**, the Global Legal Entity Identifier Foundation, as the vLEI ecosystem's root of trust.

# 9. 🌳 Understanding the Root of Trust

Every credential ecosystem eventually needs to answer:

> **Why should I trust the first authority in this chain?**

That first trusted authority is commonly called the:

> **Root of Trust**

Consider the following chain:

```text
GLEIF
  │
  ▼
Qualified vLEI Issuer
  │
  ▼
Legal Entity
  │
  ▼
Metadata Signer
```

Each level authorizes the next level.

For the vLEI example:

```text
GLEIF
  ↓ issues
Qualified vLEI Issuer credential
  ↓ issues
Legal Entity vLEI credential
  ↓ issues
Cardano Metadata Signer credential
```

The CIP's reference chain contains these three credential levels below the GLEIF root.

# 10. 🔗 Understanding Credential Chains

A credential chain allows authority to be delegated.

Imagine a company named:

```text
ABC Corporation
```

The company cannot personally press a keyboard.

A person or machine must act for the company.

Therefore, the company might issue a credential saying:

```text
Signer AID:
E123...

may sign:

Cardano metadata label 1447

on behalf of:

ABC Corporation
```

The resulting trust chain becomes:

```text
Trusted Root
     │
     ▼
Authorized Credential Issuer
     │
     ▼
Legal Entity
     │
     ▼
Employee / Machine / Signer
```

ACDC credentials can be cryptographically chained in a way that serves a purpose similar to certificate chains while supporting KERI's credential model.

# 11. ⛓️ How CIP-0170 Connects Identity to Cardano

CIP-0170 reserves the examples around Cardano metadata label:

```text
170
```

Application metadata can exist beside it.

For example:

```json
{
  "170": {
    "...": "CIP-0170 identity information"
  },

  "1447": {
    "...": "application information"
  }
}
```

The application metadata could represent things such as:

```text
Financial report
Audit result
Supply-chain record
University credential event
Business authorization
Compliance record
Corporate announcement
```

CIP-0170 does not require every application to use label `1447`.

The value `1447` is used by the specification's reference example.

# 12. 🔄 The Complete CIP-0170 Lifecycle

<img  alt="image" src="https://github.com/user-attachments/assets/5633d926-e760-40f6-90b8-7ff57780deb6" />

<img  alt="image" src="https://github.com/user-attachments/assets/308bea7c-c4ad-48b2-baab-1c6fd67584e7" />

There are three major operations that every beginner should memorize:

```text
1. AUTH_BEGIN
2. ATTEST
3. AUTH_END
```

They create a lifecycle:

```text
             AUTH_BEGIN
                 │
                 ▼
      ┌─────────────────────┐
      │ Authority becomes   │
      │ valid               │
      └─────────────────────┘
                 │
                 ▼
              ATTEST
                 │
                 ▼
              ATTEST
                 │
                 ▼
              ATTEST
                 │
                 ▼
              AUTH_END
                 │
                 ▼
      ┌─────────────────────┐
      │ Authority no longer │
      │ valid               │
      └─────────────────────┘
```

An `ATTEST` occurring before valid authority exists should not be considered authenticated.

An `ATTEST` occurring during the valid authorization period may be verified.

An `ATTEST` occurring after valid revocation should no longer be accepted under that credential chain.

This lifecycle is explicitly described by the CIP.

# 13. 🟢 `AUTH_BEGIN` — Establishing Signing Authority

Before a signer can create trusted attestations, its authority must be established.

CIP-0170 calls this transaction:

```text
AUTH_BEGIN
```

Its basic structure is:

```json
{
  "170": {
    "t": "AUTH_BEGIN",
    "s": "{{saidOfLeafCredentialSchema}}",
    "i": "{{aidOfSigner}}",
    "c": "{{credentialChainByteStream}}",
    "v": {
      "v": "{{CIPVersion}}",
      "k": "{{KERIVersion}}",
      "a": "{{ACDCVersion}}"
    },
    "m": "{{optionalMetadata}}"
  }
}
```

This structure comes directly from the CIP's establishment-of-authority specification.

## 13.1 `t`

```json
"t": "AUTH_BEGIN"
```

`t` means the transaction operation or type.

Here it tells the indexer:

> “Begin recognizing this identity as authorized under this credential chain.”

## 13.2 `i`

```json
"i": "{{aidOfSigner}}"
```

`i` identifies the KERI signer.

The identifier must correspond to the issuee of the leaf credential.

The **leaf credential** is the credential at the end of the chain held by the actual signer.

## 13.3 `s`

```json
"s": "{{saidOfLeafCredentialSchema}}"
```

During `AUTH_BEGIN`, `s` identifies the schema of the leaf credential.

This helps an indexer determine what kind of authority is being presented.

## 13.4 `c`

```json
"c": "{{credentialChainByteStream}}"
```

`c` contains the credential-chain byte stream.

The CIP expects the chain to contain the credentials and the relevant registry information and attachments required for verification.

## 13.5 `v`

```json
"v": {
  "v": "1.0",
  "k": "KERI10",
  "a": "ACDC10"
}
```

This communicates compatibility information.

Conceptually:

```text
v.v = CIP version
v.k = KERI version
v.a = ACDC version
```

## 13.6 `m`

```json
"m": {
  "LEI": "...",
  "l": [1447]
}
```

`m` is optional application-oriented metadata intended to make indexing easier.

For example, an implementation may include:

```text
LEI
metadata labels
organization information
application identifiers
```

An important rule is that `AUTH_BEGIN` establishes authority **from that transaction onward** when the credential chain is valid. The CIP says the issuance date of the leaf credential should not determine the Cardano authority starting point.

# 14. ✍️ `ATTEST` — Creating a Verifiable Record

Once authority has been established, the signer can attest to application data.

This is the core operation:

```text
ATTEST
```

The process is approximately:

```text
Application data
      │
      ▼
Create digest
      │
      ▼
Anchor digest into signer's KEL
      │
      ▼
Obtain KEL event sequence number
      │
      ▼
Create Cardano transaction
      │
      ▼
Store ATTEST reference in metadata label 170
```

The CIP explains that the digest is anchored into the signer's KEL, commonly through an interaction event. That makes the proof persistent even if the controller later rotates its keys.

## 14.1 ATTEST structure

```json
{
  "170": {
    "t": "ATTEST",
    "i": "{{aidOfSigner}}",
    "d": "{{digest}}",
    "s": "{{hexEncodedSequenceNumber}}",
    "v": {
      "v": "{{CIPVersion}}"
    }
  },

  "YYYY": {
    "{{applicationMetadata}}"
  }
}
```

The formal example is provided by the CIP.

## 14.2 `d`

```json
"d": "{{digest}}"
```

`d` is the cryptographic digest representing the data being attested.

A digest is produced by a cryptographic hash process.

Conceptually:

```text
Application metadata
        │
        ▼
 Cryptographic digest
        │
        ▼
Eabc123...
```

A secure digest acts like a fingerprint for the original data.

Changing the original data should produce a different digest.

## 14.3 `s` in ATTEST

This is an important beginner warning.

In:

```text
AUTH_BEGIN
```

`s` identifies the **credential schema**.

But in:

```text
ATTEST
```

`s` represents the **KEL sequence number**.

For example:

```json
"s": "1a"
```

The CIP's example explains that hexadecimal:

```text
1a
```

represents decimal:

```text
26
```

Therefore the verifier searches for the relevant proof at the 26th KERI event in that example.

This difference in the meaning of `s` is one of the easiest implementation mistakes to make.

# 15. 🔴 `AUTH_END` — Revoking Authority

Eventually, authority may have to end.

Examples include:

```text
Employee leaves company
Private key compromise
Signing policy changes
Department changes
Contract expires
Machine is retired
Credential is revoked
```

CIP-0170 uses:

```text
AUTH_END
```

The structure is:

```json
{
  "170": {
    "t": "AUTH_END",
    "s": "{{saidOfLeafCredentialSchema}}",
    "i": "{{aidOfSigner}}",
    "c": "{{revocationRegistryEventsByteStream}}",
    "v": {
      "v": "{{CIPVersion}}",
      "k": "{{KERIVersion}}",
      "a": "{{ACDCVersion}}"
    },
    "m": "{{optionalMetadata}}"
  }
}
```

The CIP specifies that valid attestations under a particular credential chain exist in the authorization interval beginning with `AUTH_BEGIN` and ending with `AUTH_END`.

After valid revocation:

```text
Future ATTEST
     ↓
Signer identified
     ↓
Authority lookup
     ↓
Authority revoked
     ↓
❌ Unverified
```

A new valid authority establishment would be required before the signer could once again create accepted attestations under the new authorization period.

### Specification wording note

One sentence in the supplied CIP text refers to a subsequent **`AUTH_START`**, while the formal transaction descriptions and examples use **`AUTH_BEGIN`**. This tutorial uses `AUTH_BEGIN` consistently because that is the transaction type defined throughout the formal lifecycle and examples.

# 16. 🔍 How a Verifier Checks a CIP-0170 Transaction

A verifier or indexer should not merely check that metadata label `170` exists.

Proper verification involves several independent checks.

Consider:

```json
{
  "170": {
    "t": "ATTEST",
    "i": "E123...",
    "d": "EABC...",
    "s": "1a",
    "v": {
      "v": "1.0"
    }
  },

  "1447": {
    "result": "approved"
  }
}
```

A verifier conceptually performs:

```text
STEP 1
Read metadata label 170.

        ↓

STEP 2
Recognize transaction type ATTEST.

        ↓

STEP 3
Find identifier i.

        ↓

STEP 4
Find earlier valid AUTH_BEGIN.

        ↓

STEP 5
Check that no applicable AUTH_END
has already revoked its authority.

        ↓

STEP 6
Validate credential chain.

        ↓

STEP 7
Determine which metadata labels
the credential permits the signer to attest.

        ↓

STEP 8
Calculate digest of application metadata.

        ↓

STEP 9
Compare calculated digest with d.

        ↓

STEP 10
Retrieve signer's KEL.

        ↓

STEP 11
Find KEL event identified by s.

        ↓

STEP 12
Verify that the event contains the
expected digest seal.

        ↓

✅ VERIFIED
```

If any required step fails:

```text
❌ UNVERIFIED
```

The CIP's example verification explicitly checks current label authority, the application data digest, and the matching KEL event seal.

# 17. 📡 KEL Discovery, Watchers, and OOBIs

A verifier needs access to KERI Key Event Logs.

But CIP-0170 does not require every KEL to be stored directly on Cardano.

Therefore, the verifier needs a discovery mechanism.

## 17.1 Watcher network

KERI watcher infrastructure helps a verifier discover and observe the state of a KEL.

A watcher can help reduce the risk that a verifier sees a valid-looking but forked version of an event log.

The CIP therefore recommends watcher networks where the ecosystem supports them.

## 17.2 OOBI

**OOBI** means:

> **Out-of-Band Introduction**

An OOBI gives software a way to discover information associated with an identifier.

In simplified terms:

```text
AID
 ↓
OOBI
 ↓
Endpoint
 ↓
KERI information
 ↓
KEL
```

The information remains cryptographically verifiable.

The endpoint is used for discovery rather than becoming the source of cryptographic truth.

The CIP proposes OOBIs as an interim discovery technique where mature watcher-network deployment is unavailable.

# 18. 🧾 Understanding CESR, qb64, qb64b, and qb2

CIP-0170 uses several KERI encoding terms that may initially look intimidating.

## 18.1 CESR

**CESR** is a structured encoding approach used throughout KERI-related infrastructure.

The important beginner idea is:

> CESR gives KERI systems a standardized way of representing cryptographic material and related data.

You do not need to manually implement the entire CESR specification before understanding CIP-0170.

In production software, you should normally use a compatible library.

## 18.2 qb64

`qb64` is a text-friendly encoded representation used in the CESR ecosystem.

You will see identifiers such as:

```text
EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL
```

represented in this type of textual format.

## 18.3 qb2

`qb2` is a binary representation.

Binary encoding can reduce the amount of data placed into a Cardano transaction.

That matters because blockchain storage consumes transaction space and fees.

The CIP's vLEI example recommends a qb2 CESR stream for the credential chain and states that it should include credentials, issuance events, registry events, and necessary attachments.

# 19. 🏢 Complete vLEI Example

Now we can combine everything.

The CIP uses this signer:

```text
EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL
```

and authorizes it for metadata label:

```text
1447
```

The example `AUTH_BEGIN` is conceptually:

```json
{
  "170": {
    "t": "AUTH_BEGIN",

    "s":
      "EJVgEQO8BEhGGM7GcAjlqoKG1upeuBZj9WjvjZo353sQ",

    "i":
      "EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL",

    "c":
      "{{credentialChainByteStream}}",

    "v": {
      "v": "1.0",
      "k": "KERI10",
      "a": "ACDC10"
    },

    "m": {
      "l": [1447],
      "LEI": "50670047U83746F70E20"
    }
  }
}
```

The optional metadata gives the indexer two extremely useful hints:

```text
l
=
authorized labels

LEI
=
legal entity identifier
```

The CIP explains that these fields make it easier for an indexer to filter transactions by metadata label or legal entity.

## 19.1 The attestation

Later, the signer creates:

```json
{
  "170": {
    "t": "ATTEST",

    "i":
      "EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL",

    "d":
      "ELC5L3iBVD77d_MYbYGGCUQgqQBju1o4x1Ud-z2sL-ux",

    "s": "1a",

    "v": {
      "v": "1.0"
    }
  },

  "1447":
    "{{someApplicationMetadata}}"
}
```

The verifier checks:

```text
Signer currently authorized?
              │
              ▼
             YES
              │
              ▼
Authorized for label 1447?
              │
              ▼
             YES
              │
              ▼
Digest of label 1447 correct?
              │
              ▼
             YES
              │
              ▼
Digest exists in KEL event 1a?
              │
              ▼
             YES
              │
              ▼
        ✅ VERIFIED
```

## 19.2 Revocation

The organization later publishes:

```json
{
  "170": {
    "t": "AUTH_END",

    "s":
      "EJVgEQO8BEhGGM7GcAjlqoKG1upeuBZj9WjvjZo353sQ",

    "i":
      "EKtQ1lymrnrh3qv5S18PBzQ7ukHGFJ7EXkH7B22XEMIL",

    "c":
      "{{revocationRegistryEventsByteStream}}",

    "v": {
      "v": "1.0",
      "k": "KERI10",
      "a": "ACDC10"
    },

    "m": {
      "l": [1447],
      "LEI": "50670047U83746F70E20"
    }
  }
}
```

From that point forward:

```text
Signer
  │
  ▼
ATTEST
  │
  ▼
Authority state = revoked
  │
  ▼
❌ UNVERIFIED
```

The reference example explicitly states that subsequent attestations are ignored as verified attestations after successful revocation unless authority is established again.

# 20. ⚙️ Designing a CIP-0170 Indexer

A practical CIP-0170 ecosystem requires an off-chain component that tracks identity state.

A simple database might contain:

```text
signers
────────────────────────────
aid
schema_id
authority_status
auth_begin_slot
auth_end_slot
credential_chain
lei


permissions
────────────────────────────
aid
metadata_label


attestations
────────────────────────────
tx_hash
aid
metadata_label
digest
kel_sequence
verification_status


kel_cache
────────────────────────────
aid
sequence_number
event_digest
retrieved_at
```

This schema is tutorial-oriented rather than prescribed by CIP-0170.

## 20.1 AUTH_BEGIN processing

Pseudocode:

```text
function processAuthBegin(transaction):

    metadata = transaction[170]

    require metadata.t == "AUTH_BEGIN"

    signer = metadata.i
    schema = metadata.s
    chain  = metadata.c

    kel = discoverKEL(signer)

    result = verifyACDCCredentialChain(
        chain,
        kel
    )

    if result.invalid:
        mark transaction UNVERIFIED
        return

    require leafCredential.issuee == signer
    require leafCredential.schema == schema

    permissions =
        determineAuthorizedLabels(
            leafCredential
        )

    storeAuthority(
        signer,
        permissions,
        transaction.position
    )
```

# 21. 💻 Beginner Implementation Architecture

A clean implementation can be separated into modules.

```text
┌──────────────────────────┐
│ Cardano Blockchain       │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Cardano Indexer          │
│ Reads metadata 170       │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ CIP-0170 Parser          │
│ AUTH_BEGIN / ATTEST /    │
│ AUTH_END                 │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ KERI Resolver            │
│ OOBI / Watchers / KEL    │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ ACDC Verifier            │
│ Credential-chain checks  │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Authority State Engine   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Application API          │
│ verified / unverified    │
└──────────────────────────┘
```

This modular architecture makes testing considerably easier.

## 21.1 Suggested software modules

```text
cip170-parser
    Parses Cardano metadata.

keri-client
    Retrieves and verifies KERI information.

kel-resolver
    Finds KEL data.

acdc-verifier
    Validates credential chains.

authority-store
    Maintains AUTH_BEGIN/AUTH_END state.

attestation-verifier
    Validates ATTEST operations.

cardano-indexer
    Monitors Cardano transactions.

api
    Exposes verified identity information
    to wallets and dApps.
```

# 22. 🛡️ Security Model

CIP-0170 does not say:

> “Trust the server that supplied the identity.”

Instead, the intended model relies heavily on cryptographic verification.

A verifier checks multiple levels:

```text
Cardano transaction
        │
        ▼
CIP-0170 metadata
        │
        ▼
KERI identifier
        │
        ▼
KEL
        │
        ▼
ACDC credential
        │
        ▼
Credential issuer
        │
        ▼
Credential chain
        │
        ▼
Root of trust
```

The specification calls this **multi-layer verification**.

Compromising one ordinary application database should therefore not automatically provide the attacker with a valid credential chain and KERI history.

The CIP contrasts this model with oracle networks and describes KERI verification as relying on cryptographic signatures and tamper-evident event logs, with the ultimate trust assumption associated with the chosen root of trust.

# 23. ⚠️ Limitations and Design Trade-Offs

CIP-0170 deliberately uses transaction metadata.

This has several advantages.

```text
✅ No Cardano protocol change is required.

✅ Wallets and transaction builders can add
   the metadata.

✅ Different credential ecosystems can be used.

✅ Existing Cardano infrastructure remains
   compatible.
```

However, the specification also identifies important limitations.

The largest is:

```text
Credential validation occurs off-chain.
```

Therefore, an ordinary Cardano smart contract cannot automatically determine all of the KERI and ACDC identity facts described by this CIP purely from the proposed metadata mechanism.

The CIP explicitly notes that smart contracts cannot enforce these credential checks under this design and that additional indexer and KERI infrastructure is required.

This distinction is extremely important:

```text
ON-CHAIN
─────────────────────
Metadata
Transaction
Immutable record


OFF-CHAIN
─────────────────────
KEL discovery
ACDC verification
Credential validation
Authority state
Identity interpretation
```

# 24. 🌍 Practical Use Cases

CIP-0170 can support many applications where the question is not merely:

> “Which wallet submitted this?”

but:

> “Which recognized entity authorized this?”

Examples include:

### 🏦 Financial reporting

A company could attest to a financial statement published through Cardano metadata.

### 📊 Auditing

An audit firm could cryptographically associate its identifier with an audit record.

### 🚢 Supply chains

A manufacturer, transporter, customs authority, and retailer could attest to different stages of a product's journey.

### 🎓 Universities

A university could attest to educational records or credential-related events.

### 🏛️ Government

A department could publish records associated with a verifiable organizational identity.

### 🤖 Machines and AI agents

A legal entity could delegate particular signing authority to an automated service.

### 🏢 Enterprise dApps

Applications could distinguish:

```text
Anonymous user

from

Verified employee of Company X

from

Authorized signer acting for Company X
```

### 🔐 Access control

A service could grant particular capabilities only if an identifier has an active credential allowing the relevant action.

These categories align with the CIP's stated goals of supporting identity-bound actions, regulated workflows, compliance, auditing, and other accountable blockchain interactions.

# 25. 🧪 Beginner Exercises

## Exercise 1 — Identify the lifecycle

Given:

```text
TX1 = AUTH_BEGIN
TX2 = ATTEST
TX3 = ATTEST
TX4 = AUTH_END
TX5 = ATTEST
```

Which attestations are potentially valid?

Answer:

```text
TX2 ✅
TX3 ✅
TX5 ❌ under the revoked authority
```

TX2 and TX3 must still pass all cryptographic and credential checks.

## Exercise 2 — Find the signer

Given:

```json
{
  "170": {
    "t": "ATTEST",
    "i": "EABC123",
    "d": "EDIGEST456",
    "s": "0f"
  }
}
```

The signer identifier is:

```text
EABC123
```

## Exercise 3 — Find the KEL sequence number

Given:

```json
"s": "1a"
```

Convert hexadecimal `1a` to decimal.

```text
1a hex
=
26 decimal
```

Therefore, the verifier examines the corresponding KERI event at sequence number 26.

## Exercise 4 — Understand revocation

Suppose:

```text
10:00 AUTH_BEGIN

10:15 ATTEST A

10:30 ATTEST B

11:00 AUTH_END

11:20 ATTEST C
```

Assuming all other verification succeeds:

```text
A ✅

B ✅

C ❌
```

because C occurs after the authority is revoked.

## Exercise 5 — Identify the root of trust

For the CIP's vLEI example:

```text
GLEIF
   ↓
QVI
   ↓
Legal Entity
   ↓
Metadata Signer
```

The root of trust is:

```text
GLEIF
```

# 26. ✅ Implementation Checklist

A production-oriented implementation should eventually be able to answer all of these questions:

```text
□ Can I read Cardano metadata label 170?

□ Can I parse AUTH_BEGIN?

□ Can I parse ATTEST?

□ Can I parse AUTH_END?

□ Can I decode the required CESR representations?

□ Can I retrieve a KERI KEL?

□ Can I validate KERI event history?

□ Can I validate ACDC credentials?

□ Can I validate an ACDC credential chain?

□ Can I identify the leaf credential?

□ Can I confirm the leaf issuee equals the signer AID?

□ Can I identify the credential schema?

□ Can I determine authorized Cardano metadata labels?

□ Can I calculate the application-data digest?

□ Can I locate the digest anchor in the KEL?

□ Can I process credential revocations?

□ Can I keep historical authorization periods?

□ Can I distinguish verified and unverified attestations?

□ Can I safely discover the intended root of trust?

□ Can I handle watcher/OOBI discovery?

□ Can applications query the resulting identity state?
```

# 27. 📖 Glossary

| Term                           | Beginner-friendly meaning                                                                                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ACDC**                       | An **Authentic Chained Data Container** is a cryptographically verifiable credential format used in the KERI ecosystem. ACDCs can be connected together to create credential chains.             |
| **AID**                        | An **Autonomic Identifier** is a KERI identifier representing a cryptographic identity controlled through KERI keys and events.                                                                  |
| **Attestation**                | An attestation is a verifiable statement that a particular authorized KERI identifier has approved or signed specific application data.                                                          |
| **`ATTEST`**                   | `ATTEST` is the CIP-0170 transaction type used to create a verifiable record while the identifier has valid signing authority.                                                                   |
| **`AUTH_BEGIN`**               | `AUTH_BEGIN` establishes a period during which a KERI identifier is authorized to sign particular Cardano metadata according to a valid credential chain.                                        |
| **`AUTH_END`**                 | `AUTH_END` removes previously established signing authority when the associated credential has been validly revoked.                                                                             |
| **Cardano metadata**           | Cardano transaction metadata is additional structured information attached to a blockchain transaction. CIP-0170 places its identity information under metadata label `170`.                     |
| **CESR**                       | CESR is an encoding and serialization system used by KERI technologies to represent cryptographic information in structured forms.                                                               |
| **Credential**                 | A credential is a verifiable statement made by an issuer about another entity. For example, a company may issue a credential authorizing an employee to perform a particular action.             |
| **Credential chain**           | A credential chain links several credentials so that the authority of the final credential can be traced back through its issuers to a recognized root.                                          |
| **Digest**                     | A digest is a cryptographic fingerprint of data. If the original data changes, its expected digest also changes.                                                                                 |
| **GLEIF**                      | The **Global Legal Entity Identifier Foundation** operates the global LEI system and serves as the root of trust in the vLEI reference model used by the CIP.                                    |
| **Indexer**                    | An indexer reads blockchain transactions and builds searchable state from them. A CIP-0170 indexer also tracks authorization and verifies identity-related information.                          |
| **Issuee**                     | The issuee is the entity that receives a credential. In CIP-0170, the signer AID must correspond to the issuee of the relevant leaf credential.                                                  |
| **Issuer**                     | An issuer is the entity that creates and cryptographically issues a credential to another entity.                                                                                                |
| **KEL**                        | A **Key Event Log** is the cryptographically verifiable history of events belonging to a KERI identifier.                                                                                        |
| **KERI**                       | **Key Event Receipt Infrastructure** is the key-event-based identity architecture used by CIP-0170 for persistent, cryptographically verifiable identifiers.                                     |
| **Leaf credential**            | The leaf credential is the credential at the end of a credential chain that is held by the person or software actually performing the attestation.                                               |
| **LEI**                        | A **Legal Entity Identifier** is a standardized identifier for a legally recognized organization.                                                                                                |
| **Metadata label**             | A Cardano metadata label is a numerical key identifying a particular class of transaction metadata. CIP-0170 uses label `170` for its identity information.                                      |
| **OOBI**                       | An **Out-of-Band Introduction** gives a verifier information it can use to discover KERI resources associated with an identifier.                                                                |
| **qb2**                        | qb2 is a binary CESR representation. Its compact nature can make it appropriate for blockchain data where size matters.                                                                          |
| **qb64**                       | qb64 is a text-friendly CESR representation commonly encountered when working with KERI identifiers and cryptographic material.                                                                  |
| **QVI**                        | A **Qualified vLEI Issuer** is an organization authorized within the vLEI ecosystem to issue qualifying vLEI credentials.                                                                        |
| **Revocation**                 | Revocation is the process of invalidating a previously valid credential or authority.                                                                                                            |
| **Root of trust**              | A root of trust is the authority at the beginning of a credential-validation chain whose identity and authority the verifier already accepts through an appropriate trust process.               |
| **Schema**                     | A credential schema defines what a credential means and what structure or attributes it contains. CIP-0170 uses the leaf credential's schema identifier to help classify credential-chain types. |
| **Self-certifying identifier** | A self-certifying identifier is designed so that cryptographic properties are used to verify important facts about the identifier instead of depending solely on a central database.             |
| **Sequence number**            | A KERI sequence number identifies the position of an event within a Key Event Log. In an `ATTEST` record, CIP-0170 encodes this value as a hexadecimal string.                                   |
| **Signer**                     | The signer is the person, machine, or software controller whose KERI AID creates the relevant cryptographic attestation.                                                                         |
| **vLEI**                       | A **verifiable Legal Entity Identifier** combines legal-entity identity with verifiable credential technology.                                                                                   |
| **Watcher**                    | A KERI watcher helps discover and observe KERI event information and can reduce risks associated with receiving an inconsistent or forked view of a KEL.                                         |


# 🎓 Final Mental Model

The easiest way to remember CIP-0170 is:

```text
WHO ARE YOU?
     │
     ▼
    KERI
    AID
     │
     ▼
WHO AUTHORIZED YOU?
     │
     ▼
ACDC Credential Chain
     │
     ▼
WHAT MAY YOU SIGN?
     │
     ▼
AUTH_BEGIN
     │
     ▼
WHAT DID YOU SIGN?
     │
     ▼
Digest
  + KEL
  + ATTEST
     │
     ▼
ARE YOU STILL AUTHORIZED?
     │
     ├──────── YES ────────► ✅ VERIFIED
     │
     ▼
  AUTH_END
     │
     ▼
Future attestations
under that authority
     │
     ▼
❌ UNVERIFIED
```

In one sentence:

> **CIP-0170 allows a Cardano application to connect transaction metadata to a KERI identity, verify that the identity received authority through a credential chain, verify that specific data was cryptographically attested through the identity's KEL, and determine whether that authority was valid at the time of the transaction.**

