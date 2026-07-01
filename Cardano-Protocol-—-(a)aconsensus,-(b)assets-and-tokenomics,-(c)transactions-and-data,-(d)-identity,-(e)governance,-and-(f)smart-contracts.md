# Cardano: A Structured Overview of the Protocol

### South African Commercial training tutorial with Aiken, Plutus Haskell, Lucid, JavaScript, HTML, CSS, PHP, and MySQL

## Table of Contents

1. What Cardano is
2. Consensus
3. Assets and tokenomics
4. Transactions and data
5. Identity
6. Governance
7. Smart contracts
8. South African commercial project example: SME milestone escrow
9. Aiken on-chain validator example
10. Plutus Haskell on-chain validator example
11. Lucid off-chain JavaScript example
12. HTML frontend
13. CSS frontend
14. Browser app JavaScript
15. MySQL database
16. PHP backend
17. Real-world applications in South Africa
18. Career paths after this training
19. Suggested learning path
20. Glossary of Cardano terms for ordinary people
21. Expanded identity module: on-chain and off-chain examples
22. Expanded governance module: on-chain and off-chain examples
23. Staking and delegation module with Lucid examples
24. Extra database tables for identity, governance, and staking
25. Summary
26. Latest sources used

## 1. What Cardano is

Cardano is a decentralized proof-of-stake blockchain built around formal methods, peer-reviewed research, native assets, the Extended UTXO model, and on-chain governance. In simple terms, Cardano is a public digital infrastructure where people can transfer value, create tokens, run smart contracts, verify credentials, and participate in protocol governance without depending on one central company. Cardano is a research-first, third-generation proof-of-stake blockchain with developer resources for mainnet, testnets, transactions, smart contracts, native tokens, and governance. ([docs.cardano.org][1])

For a South African learner, Cardano can be understood as a digital public road. A business in Johannesburg, a freelancer in Durban, a school in Limpopo, and a cooperative in the Eastern Cape can all use the same shared network. The network records transactions, but it does not automatically know the real-world meaning of those transactions. The developer must design the business logic, user interface, compliance process, and off-chain database correctly.


## 2. Consensus

Consensus is the process by which Cardano nodes agree on the correct chain of blocks. Cardano uses Ouroboros, a proof-of-stake consensus protocol. Cardano Docs describe Ouroboros as the consensus protocol for Cardano and as the first provably secure proof-of-stake protocol based on peer-reviewed research. ([docs.cardano.org][2])

In proof of work, miners spend electricity to compete for block production. In Cardano Proof of Stake, ada holders participate through stake pools. Stake pool operators run reliable server nodes, and ada holders can delegate their stake to those pools. The protocol uses stake to influence which pool gets the chance to produce blocks and earn rewards. ([docs.cardano.org][3])

### South African Example

Imagine a Cape Town cooperative wants to support a South African stake pool that trains unemployed youth in Cardano development. The cooperative delegates ada to that pool. The cooperative does not give away its ada; it keeps ownership in its wallet. Delegation simply says, “Use my stake weight to support this pool.” If the pool performs well, rewards are distributed by the protocol.

### Important consensus concepts

A **node** is software that connects to the Cardano network, validates blocks, shares transactions, and keeps a copy of the ledger. A **stake pool** is a node operation that produces blocks on behalf of delegators. A **slot leader** is the selected pool that may produce a block for a particular slot. A **block** contains validated transactions. A **chain selection rule** helps nodes decide which valid chain is the correct one.

Cardano nodes also use different cryptographic keys. For stake pool operators, there are cold keys, KES keys, and VRF keys. The documentation explains that operational certificates link an offline key to an operational key, while VRF keys help with block production randomness. ([docs.cardano.org][4])

### Commercial use

Consensus gives confidence that a transaction accepted by the network cannot easily be changed by one company, one bank, or one server administrator. For South African businesses, this is useful for audit trails, escrow payments, supply-chain records, education credentials, agricultural vouchers, and cooperative governance.

## 3. Assets and Tokenomics



Ada is the native currency of Cardano. It is used for transaction fees, deposits, staking, and rewards. Cardano Docs state that ada is the principal currency on Cardano and the only currency currently accepted for fee payment, deposits, and rewards. ([docs.cardano.org][5])

One ada equals 1,000,000 lovelaces. This is important for developers because Cardano transaction libraries often use lovelace values internally. For example, 5 ada is written as 5,000,000 lovelaces. ([docs.cardano.org][5])

Cardano also supports native tokens. Native tokens allow users to create and transfer custom assets directly on the ledger without requiring a smart contract just to represent the token. Cardano Docs explain that users can transact with ada and an unlimited number of user-defined tokens natively, and that this native support removes complexity compared with smart-contract-managed token ledgers. ([docs.cardano.org][6])

Cardano’s maximum ada supply is 45 billion ada. The reserves are the difference between the maximum supply and the circulating supply, and reserves are gradually released through rewards and treasury mechanisms. ([cardano.org][7])

### South African examples of native assets

A training company in Pretoria can issue **course completion tokens** for learners who finish a Plutus course. A farming cooperative in Limpopo can issue **maize delivery receipts** as tokens. A township market in Soweto can issue **vendor reputation badges** as NFTs. A solar installer in the Northern Cape can issue **maintenance plan tokens** that prove a customer has paid for a service package.

The important design rule is this: do not put private personal information directly on-chain. If a token represents a learner certificate, the token should point to a verifiable credential or hashed record, while the learner’s full name, ID number, and contact details should remain off-chain. South Africa’s POPIA law is designed to protect personal information processed by public and private bodies, so Cardano applications serving South African users must design carefully around privacy and consent. ([South African Government][8])

### Tokenomics design example

Suppose a South African training platform creates a token called `COXY-CREDIT`. The token is not an investment. It is used only inside the platform to redeem lessons, book mentorship sessions, or prove completion. A safer design would clearly state that the token is a utility record, not a promise of profit. If the token is sold, traded, marketed as an investment, or used for payment services, the project needs legal and regulatory review.

South African crypto regulation is evolving. A 2026 SARB joint communication specifically discusses crypto assets used for domestic payments, including payments for goods and services and person-to-person, person-to-business, and business-to-business payments within South Africa. ([South African Reserve Bank][9])



## 4. Transactions and Data

Cardano uses the Extended UTXO model, usually called EUTXO. A UTXO is an unspent transaction output. In simple language, a wallet balance is not one account number with one changing number. It is a collection of unspent “coins” or “boxes” that can be used as inputs in future transactions. Cardano Docs explain that a transaction has inputs and outputs, and that inputs are previous unspent outputs. ([docs.cardano.org][10])

The EUTXO model extends the basic UTXO model by supporting multi-assets, datums, redeemers, and scripts. This is the foundation of Cardano smart contracts. A smart contract does not run forever as a background service. Instead, a validator script checks whether a transaction is allowed to spend a script-locked UTXO.

### Important transaction parts

A **transaction input** consumes a previous UTXO. A **transaction output** creates a new UTXO. A **value** contains ada and possibly native tokens. A **datum** is data attached to a script output. A **redeemer** is data provided when someone tries to spend from a script. A **script context** contains information about the whole transaction being validated.

Cardano transactions can transfer ada, transfer tokens, mint tokens, register delegation certificates, interact with smart contracts, and participate in governance. Cardano Docs describe a transaction as an event created, signed, and submitted by a user to modify ledger state. ([docs.cardano.org][11])

### South African example

A Johannesburg client wants a Durban freelancer to build a website for R10,000 worth of work. Instead of paying the freelancer directly before delivery, the client locks ada into a smart contract. The datum says:

```json
{
  "client": "client_pkh",
  "freelancer": "freelancer_pkh",
  "assessor": "assessor_pkh",
  "orderId": "ZA-WEB-0001",
  "amountLovelace": 50000000
}
```

When the freelancer completes the work, the assessor signs an approval transaction. The redeemer says:

```json
{
  "action": "Approve"
}
```

The validator checks that the assessor signed the transaction. If the assessor signed, the funds can be released to the freelancer. If the project is cancelled, the client may sign a refund transaction, depending on the rules written into the validator.

### Determinism

Cardano smart contracts are deterministic. This means the result should be predictable from the transaction data itself. Cardano Docs describe transaction cost and determinism features, including redeemers and execution budgets for Plutus scripts. ([docs.cardano.org][12])

This matters commercially because a dApp can estimate fees and validation behavior before submission. For a South African business, this avoids a bad user experience where a customer thinks an escrow transaction will work, but it fails unpredictably after submission.



## 5. Identity

Cardano identity can mean several things. At the basic blockchain level, identity means cryptographic keys, public key hashes, addresses, stake credentials, and signatures. Cardano Docs explain that Cardano keys are asymmetric cryptography key pairs used for signing payments, validating certificates, and identifying addresses. ([docs.cardano.org][4])

At the application level, identity can mean decentralized identifiers, verifiable credentials, company credentials, learner credentials, or project issuer credentials. Cardano’s real-world use-case material describes credential solutions where students can control and share verifiable academic records. ([cardano.org][13])

### South African identity example

A TVET college in KwaZulu-Natal can issue a verifiable credential to a learner who completed a Cardano smart contract course. The credential may say:

```json
{
  "learner": "did:example:learner123",
  "course": "Cardano Aiken Smart Contracts",
  "issuer": "did:example:tvetcollege",
  "issuedDate": "2026-07-01"
}
```

The learner stores the credential in a wallet. An employer can verify the credential cryptographically without needing to phone the college. The blockchain may store only a hash, issuer proof, token reference, or metadata pointer. It should not store the learner’s South African ID number publicly.

### Why selective disclosure matters

In South Africa, many users will not want full KYC for every small dApp. A better design is selective disclosure. For example, a user can prove “I completed the training” or “I am over 18” or “this business is verified” without revealing every private detail. This is useful for youth employment, freelancer platforms, business registrations, cooperative membership, and education records.

### Practical rule

Store public proofs on-chain. Store sensitive personal information off-chain. Encrypt private records. Ask for consent. Keep only what is necessary. Use hashes and verifiable credentials where possible. This helps align with privacy-by-design principles and POPIA’s purpose of protecting personal information. ([South African Government][8])



## 6. Governance

Governance is how Cardano changes over time. Cardano has moved into the Voltaire era, where governance is designed to become community-driven and self-sustaining. Cardano Docs explain that governance evolved significantly with CIP-1694, which laid the foundation for decentralized and community-driven decision-making. ([docs.cardano.org][14])

CIP-1694 introduced a governance framework involving delegated representatives, stake pool operators, constitutional committee mechanisms, governance actions, and voting. The Chang upgrade enabled on-chain participatory governance mechanisms from CIP-1694, while the Plomin upgrade completed Cardano’s on-chain governance features under CIP-1694 in the Conway era. ([docs.cardano.org][15])

### South African example

A South African Cardano education community can choose a DRep who understands local issues such as youth unemployment, affordable developer training, multilingual learning, and rural internet access. Ada holders can delegate voting power to that DRep. When governance actions are proposed, the DRep votes according to the mandate given by the community.

### Commercial governance example

A Cardano-based cooperative marketplace can copy the principle of on-chain governance at application level. For example, a township supplier cooperative can issue membership tokens. Members can vote on platform fees, dispute reviewer rules, delivery policies, and treasury spending. The app can use Cardano for public voting records while keeping sensitive member data private.



## 7. Smart Contracts

A Cardano smart contract is a validator that decides whether a transaction is allowed. Cardano Docs describe Plutus as Cardano’s native smart contract language, with Plutus smart contracts effectively being Haskell programs. ([docs.cardano.org][16])

Aiken is another smart contract language for Cardano. Aiken is designed for developer experience and compiles to Untyped Plutus Core. Cardano Docs state that Aiken is easier to get started with for developers less familiar with functional languages like Haskell, and that Aiken scripts compile down to UPLC. ([docs.cardano.org][17])

Aiken is used for on-chain validator scripts. Off-chain code must be written in another language such as JavaScript, TypeScript, Rust, Python, or Haskell. ([docs.cardano.org][17])

### Cardano smart contract pattern

A complete Cardano dApp usually has five parts.

First, the **on-chain validator** checks the rules. Second, the **off-chain transaction builder** creates transactions that satisfy those rules. Third, the **wallet connection** asks the user to sign. Fourth, the **backend** stores business data such as order status, invoices, chat messages, delivery notes, and user profiles. Fifth, the **database** stores searchable application data that should not be read from chain every time.

### South African business example

A small business in Polokwane orders a logo design from a freelancer in Gqeberha. The client locks funds into a milestone escrow. The freelancer submits work. The assessor approves delivery. The smart contract releases the funds. The MySQL database stores the project title, invoice number, customer email, order status, and tx hash. The blockchain stores the settlement proof.



# 8. Project Example: South African SME Milestone Escrow

## Business story

A client hires a freelancer, supplier, or service provider. The client deposits ada into a smart contract. The contract records the client, freelancer, assessor, order ID, and amount. The assessor can approve release. The client can refund before delivery or by agreement, depending on the business rules.

This example is useful for:

1. website development jobs,
2. township delivery services,
3. solar installation milestones,
4. training project bounties,
5. agricultural supply orders,
6. construction progress payments,
7. freelance design and software work.

## Architecture

```text
Browser UI
  |
  | CIP-30 wallet connection
  v
Lucid JavaScript off-chain code
  |
  | builds lock/release transaction
  v
Cardano wallet signs transaction
  |
  | submits transaction
  v
Cardano blockchain
  |
  | tx hash saved
  v
PHP API + MySQL
```

CIP-30 is the Cardano dApp-wallet web bridge that lets browser dApps communicate with wallet extensions. The CIP explains that dApps use the wallet endpoint for an initial handshake and to access wallet capabilities. ([Cardano Improvement Proposals][18])

Lucid Evolution is a TypeScript off-chain framework for Cardano transaction building, wallet management, signing data, and Plutus integration. ([anastasia-labs.github.io][19])

Blockfrost is a hosted REST API provider for Cardano, including mainnet and testnet access. It can be used by PHP backends to verify transaction hashes, addresses, assets, scripts, and metadata. ([docs.blockfrost.io][20])



# 9. Aiken On-Chain Validator Example

This Aiken validator represents a simple South African commercial escrow. The client locks funds. The assessor can approve release. The client can request refund. This is a learning example; production contracts should include deadlines, dispute handling, continuation outputs, exact value checks, and thorough tests.

Aiken validators are written as handlers such as `spend`, `mint`, `withdraw`, `vote`, and `propose`. Aiken’s `spend` handler receives an optional datum, a redeemer, the UTXO reference, and the transaction. ([aiken-lang.org][21])

```aiken
// validators/za_sme_escrow.ak

use aiken/collection/list
use aiken/crypto.{VerificationKeyHash}
use cardano/script_context.{ScriptContext}
use cardano/transaction.{OutputReference, Transaction}

pub type EscrowDatum {
  client: VerificationKeyHash,
  freelancer: VerificationKeyHash,
  assessor: VerificationKeyHash,
  order_id: ByteArray,
  amount_lovelace: Int,
}

pub type EscrowRedeemer {
  Approve
  Refund
}

validator za_sme_escrow {
  spend(
    datum_opt: Option<EscrowDatum>,
    redeemer: EscrowRedeemer,
    _own_ref: OutputReference,
    self: Transaction,
  ) {
    expect Some(datum) = datum_opt

    when redeemer is {
      Approve -> {
        // The assessor approves the milestone.
        // Example: a Johannesburg client hired a Durban web developer,
        // and the assessor confirms that the website was delivered.
        list.has(self.extra_signatories, datum.assessor)?
      }

      Refund -> {
        // The client refunds the locked order.
        // Example: the freelancer never accepted the work,
        // so the client signs a refund transaction.
        list.has(self.extra_signatories, datum.client)?
      }
    }
  }

  else(_ctx: ScriptContext) {
    False
  }
}
```

## How to build it

```bash
aiken new coxygen/za-sme-escrow
cd za-sme-escrow
mkdir -p validators
# Save the file as validators/za_sme_escrow.ak
aiken check
aiken build
```

After `aiken build`, Aiken generates a blueprint file. You use the compiled validator CBOR in Lucid off-chain code. Aiken documentation explains that validators compile to on-chain code and that validator hashes can be used to construct addresses. ([aiken-lang.org][22])



# 10. Plutus Haskell On-Chain Validator Example

This is the same commercial escrow idea in Plutus Haskell. It checks signatures for approval and refund. In a stronger production version, the contract should also check exact outputs, deadlines, dispute roles, and whether the freelancer receives the correct amount.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE DeriveAnyClass #-}
{-# LANGUAGE DeriveGeneric #-}
{-# LANGUAGE ImportQualifiedPost #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE ScopedTypeVariables #-}
{-# LANGUAGE TemplateHaskell #-}

module ZaSmeEscrow where

import PlutusTx
import PlutusTx.Prelude
import Plutus.V2.Ledger.Api
  ( BuiltinData
  , PubKeyHash
  , ScriptContext
  , Validator
  , mkValidatorScript
  , unsafeFromBuiltinData
  )
import Plutus.V2.Ledger.Contexts
  ( txSignedBy
  , scriptContextTxInfo
  )
import Prelude qualified as Haskell

data EscrowDatum = EscrowDatum
  { clientPkh        :: PubKeyHash
  , freelancerPkh    :: PubKeyHash
  , assessorPkh      :: PubKeyHash
  , orderId          :: BuiltinByteString
  , amountLovelace   :: Integer
  }

data EscrowRedeemer
  = Approve
  | Refund

PlutusTx.unstableMakeIsData ''EscrowDatum
PlutusTx.unstableMakeIsData ''EscrowRedeemer

{-# INLINABLE mkEscrowValidator #-}
mkEscrowValidator :: EscrowDatum -> EscrowRedeemer -> ScriptContext -> Bool
mkEscrowValidator datum redeemer ctx =
  case redeemer of
    Approve ->
      traceIfFalse "assessor signature missing" signedByAssessor

    Refund ->
      traceIfFalse "client signature missing" signedByClient
  where
    info :: TxInfo
    info = scriptContextTxInfo ctx

    signedByAssessor :: Bool
    signedByAssessor = txSignedBy info (assessorPkh datum)

    signedByClient :: Bool
    signedByClient = txSignedBy info (clientPkh datum)

{-# INLINABLE wrapped #-}
wrapped :: BuiltinData -> BuiltinData -> BuiltinData -> ()
wrapped d r c =
  check
    ( mkEscrowValidator
        (unsafeFromBuiltinData d)
        (unsafeFromBuiltinData r)
        (unsafeFromBuiltinData c)
    )

validator :: Validator
validator = mkValidatorScript $$(PlutusTx.compile [|| wrapped ||])
```

## What the Haskell validator does

The datum stores the commercial agreement. The redeemer tells the validator what action is being attempted. The script context contains the transaction. If the redeemer is `Approve`, the assessor must sign. If the redeemer is `Refund`, the client must sign.

This is a good first training contract because it teaches datum, redeemer, context, signatures, and role-based authorization. It is not enough for production escrow until output checks, deadlines, continuation state, and dispute rules are added.



# 11. Lucid Off-Chain JavaScript Example

The off-chain code connects to a browser wallet, builds a lock transaction, submits it, and sends the transaction hash to the PHP backend.

Install:

```bash
npm init -y
npm install @lucid-evolution/lucid
```

Create `src/escrow.js`:

```javascript
import {
  Lucid,
  Blockfrost,
  Data,
  Constr,
  validatorToAddress
} from "@lucid-evolution/lucid";

// Use Preprod for training.
// Never hard-code a mainnet key in public frontend code.
const NETWORK = "Preprod";
const BLOCKFROST_URL = "https://cardano-preprod.blockfrost.io/api/v0";

// For production, fetch this from server-side config or use a proxy.
// Do not expose paid API secrets in frontend code.
const BLOCKFROST_PROJECT_ID = "preprodYOUR_BLOCKFROST_KEY_HERE";

// Paste your compiled Aiken or Plutus script CBOR here after build.
const escrowValidator = {
  type: "PlutusV3",
  script: "590000..." // Replace with compiled script CBOR.
};

let lucid;
let walletApi;
let walletAddress;

export async function initLucid(walletName = "eternl") {
  lucid = await Lucid(
    new Blockfrost(BLOCKFROST_URL, BLOCKFROST_PROJECT_ID),
    NETWORK
  );

  if (!window.cardano || !window.cardano[walletName]) {
    throw new Error(`Wallet ${walletName} was not found.`);
  }

  walletApi = await window.cardano[walletName].enable();
  lucid.selectWallet.fromAPI(walletApi);

  walletAddress = await lucid.wallet().address();

  return {
    walletAddress,
    scriptAddress: validatorToAddress(NETWORK, escrowValidator)
  };
}

export function makeEscrowDatum({
  clientPkh,
  freelancerPkh,
  assessorPkh,
  orderId,
  amountLovelace
}) {
  // Aiken constructor layout must match the Aiken datum type.
  // VerificationKeyHash and ByteArray are represented as bytes.
  return Data.to(
    new Constr(0, [
      clientPkh,
      freelancerPkh,
      assessorPkh,
      Buffer.from(orderId, "utf8").toString("hex"),
      BigInt(amountLovelace)
    ])
  );
}

export async function lockEscrow({
  orderId,
  clientPkh,
  freelancerPkh,
  assessorPkh,
  amountAda
}) {
  if (!lucid) {
    throw new Error("Lucid is not initialized. Connect wallet first.");
  }

  const scriptAddress = validatorToAddress(NETWORK, escrowValidator);
  const amountLovelace = BigInt(Math.round(Number(amountAda) * 1_000_000));

  const datum = makeEscrowDatum({
    clientPkh,
    freelancerPkh,
    assessorPkh,
    orderId,
    amountLovelace
  });

  const tx = await lucid
    .newTx()
    .pay.ToContract(
      scriptAddress,
      { kind: "inline", value: datum },
      { lovelace: amountLovelace }
    )
    .attachMetadata(674, {
      app: "ZA SME Escrow",
      orderId,
      country: "South Africa"
    })
    .complete();

  const signedTx = await tx.sign.withWallet().complete();
  const txHash = await signedTx.submit();

  await saveTxToBackend({
    orderId,
    txHash,
    scriptAddress,
    amountLovelace: amountLovelace.toString()
  });

  return txHash;
}

async function saveTxToBackend(payload) {
  const res = await fetch("./api/save_escrow_tx.php", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(payload)
  });

  const json = await res.json();

  if (!json.ok) {
    throw new Error(json.error || "Backend failed to save transaction.");
  }

  return json;
}
```

## Important note about wallet public key hashes

A real application must derive or request the client, freelancer, and assessor public key hashes correctly. Do not ask users to type long hashes manually unless you also provide a wallet utility that converts a connected wallet address to a payment key hash. The frontend can show the connected wallet address, derive the payment credential, and store only the public key hash needed by the contract.



# 12. HTML Frontend

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>ZA SME Cardano Escrow</title>
  <link rel="stylesheet" href="./style.css" />
</head>
<body>
  <main class="page">
    <section class="card">
      <h1>ZA SME Cardano Escrow</h1>
      <p>
        Lock milestone funds for a South African freelancer, supplier,
        or service provider.
      </p>

      <button id="connectWalletBtn">Connect Wallet</button>

      <div class="info">
        <p><strong>Wallet Address:</strong></p>
        <pre id="walletAddress">Not connected</pre>

        <p><strong>Script Address:</strong></p>
        <pre id="scriptAddress">Not loaded</pre>
      </div>
    </section>

    <section class="card">
      <h2>Create Escrow Order</h2>

      <label>Order ID</label>
      <input id="orderId" value="ZA-WEB-0001" />

      <label>Client PKH</label>
      <input id="clientPkh" placeholder="Client payment key hash" />

      <label>Freelancer PKH</label>
      <input id="freelancerPkh" placeholder="Freelancer payment key hash" />

      <label>Assessor PKH</label>
      <input id="assessorPkh" placeholder="Assessor payment key hash" />

      <label>Amount in ADA</label>
      <input id="amountAda" type="number" step="0.000001" value="10" />

      <button id="lockEscrowBtn">Lock Escrow</button>

      <p id="status"></p>
    </section>
  </main>

  <script type="module" src="./app.js"></script>
</body>
</html>
```

# 13. CSS Frontend

Create `style.css`:

```css
:root {
  --bg: #f5f7fb;
  --panel: #ffffff;
  --text: #172033;
  --muted: #64748b;
  --line: #dbe3ef;
  --accent: #1d4ed8;
  --danger: #b91c1c;
  --success: #15803d;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  color: var(--text);
  background: var(--bg);
}

.page {
  width: min(980px, 94vw);
  margin: 40px auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.card {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 18px;
  padding: 22px;
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
}

h1,
h2 {
  margin-top: 0;
}

p {
  color: var(--muted);
  line-height: 1.5;
}

label {
  display: block;
  margin-top: 14px;
  font-weight: 700;
}

input {
  width: 100%;
  margin-top: 6px;
  padding: 12px;
  border: 1px solid var(--line);
  border-radius: 10px;
  font-size: 15px;
}

button {
  margin-top: 18px;
  width: 100%;
  padding: 13px 16px;
  border: 0;
  border-radius: 12px;
  background: var(--accent);
  color: white;
  font-weight: 700;
  cursor: pointer;
}

button:hover {
  opacity: 0.92;
}

pre {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  background: #eef2ff;
  padding: 12px;
  border-radius: 10px;
  font-size: 13px;
}

#status.success {
  color: var(--success);
}

#status.error {
  color: var(--danger);
}

@media (max-width: 760px) {
  .page {
    grid-template-columns: 1fr;
  }
}
```

# 14. Browser App JavaScript

Create `app.js`:

```javascript
import { initLucid, lockEscrow } from "./src/escrow.js";

const $ = (id) => document.getElementById(id);

function setStatus(message, type = "") {
  const status = $("status");
  status.textContent = message;
  status.className = type;
}

$("connectWalletBtn").addEventListener("click", async () => {
  try {
    setStatus("Connecting wallet...");
    const result = await initLucid("eternl");

    $("walletAddress").textContent = result.walletAddress;
    $("scriptAddress").textContent = result.scriptAddress;

    setStatus("Wallet connected.", "success");
  } catch (err) {
    console.error(err);
    setStatus(err.message, "error");
  }
});

$("lockEscrowBtn").addEventListener("click", async () => {
  try {
    setStatus("Building escrow transaction...");

    const payload = {
      orderId: $("orderId").value.trim(),
      clientPkh: $("clientPkh").value.trim(),
      freelancerPkh: $("freelancerPkh").value.trim(),
      assessorPkh: $("assessorPkh").value.trim(),
      amountAda: $("amountAda").value.trim()
    };

    if (!payload.orderId) throw new Error("Order ID is required.");
    if (!payload.clientPkh) throw new Error("Client PKH is required.");
    if (!payload.freelancerPkh) throw new Error("Freelancer PKH is required.");
    if (!payload.assessorPkh) throw new Error("Assessor PKH is required.");
    if (!payload.amountAda || Number(payload.amountAda) <= 0) {
      throw new Error("Amount must be greater than zero.");
    }

    const txHash = await lockEscrow(payload);

    setStatus(`Escrow locked. Transaction hash: ${txHash}`, "success");
  } catch (err) {
    console.error(err);
    setStatus(err.message, "error");
  }
});
```

# 15. MySQL Database

Create a database table for commercial orders. This table stores the business view of the escrow. The blockchain stores the settlement proof, but the database stores information needed for search, dashboards, customer support, and invoices.

```sql
CREATE TABLE escrow_orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  order_id VARCHAR(80) NOT NULL,
  client_pkh VARCHAR(120) NOT NULL,
  freelancer_pkh VARCHAR(120) NOT NULL,
  assessor_pkh VARCHAR(120) NOT NULL,
  amount_lovelace BIGINT UNSIGNED NOT NULL,
  script_address TEXT NOT NULL,
  lock_tx_hash VARCHAR(120) DEFAULT NULL,
  release_tx_hash VARCHAR(120) DEFAULT NULL,
  status ENUM('draft','locked','approved','refunded','disputed','cancelled')
    NOT NULL DEFAULT 'draft',
  country VARCHAR(80) NOT NULL DEFAULT 'South Africa',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_order_id (order_id)
);
```

# 16. PHP Backend

Create `api/db.php`:

```php
<?php
declare(strict_types=1);

function db(): PDO {
    $host = "localhost";
    $dbname = "cardano_escrow";
    $user = "DB_USER";
    $pass = "DB_PASSWORD";

    $dsn = "mysql:host={$host};dbname={$dbname};charset=utf8mb4";

    return new PDO($dsn, $user, $pass, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);
}

function json_response(array $data, int $status = 200): void {
    http_response_code($status);
    header("Content-Type: application/json");
    echo json_encode($data, JSON_PRETTY_PRINT);
    exit;
}
```

Create `api/save_escrow_tx.php`:

```php
<?php
declare(strict_types=1);

require_once __DIR__ . "/db.php";

try {
    $raw = file_get_contents("php://input");
    $data = json_decode($raw, true);

    if (!is_array($data)) {
        json_response(["ok" => false, "error" => "Invalid JSON."], 400);
    }

    $orderId = trim((string)($data["orderId"] ?? ""));
    $txHash = trim((string)($data["txHash"] ?? ""));
    $scriptAddress = trim((string)($data["scriptAddress"] ?? ""));
    $amountLovelace = (string)($data["amountLovelace"] ?? "0");

    if ($orderId === "" || $txHash === "" || $scriptAddress === "") {
        json_response(["ok" => false, "error" => "Missing required fields."], 400);
    }

    if (!ctype_digit($amountLovelace)) {
        json_response(["ok" => false, "error" => "Invalid amount."], 400);
    }

    $pdo = db();

    $stmt = $pdo->prepare("
        INSERT INTO escrow_orders
          (order_id, client_pkh, freelancer_pkh, assessor_pkh,
           amount_lovelace, script_address, lock_tx_hash, status)
        VALUES
          (:order_id, '', '', '', :amount_lovelace, :script_address, :tx_hash, 'locked')
        ON DUPLICATE KEY UPDATE
          amount_lovelace = VALUES(amount_lovelace),
          script_address = VALUES(script_address),
          lock_tx_hash = VALUES(lock_tx_hash),
          status = 'locked',
          updated_at = CURRENT_TIMESTAMP
    ");

    $stmt->execute([
        ":order_id" => $orderId,
        ":amount_lovelace" => $amountLovelace,
        ":script_address" => $scriptAddress,
        ":tx_hash" => $txHash,
    ]);

    json_response([
        "ok" => true,
        "message" => "Escrow transaction saved.",
        "orderId" => $orderId,
        "txHash" => $txHash
    ]);

} catch (Throwable $e) {
    json_response([
        "ok" => false,
        "error" => $e->getMessage()
    ], 500);
}
```

Create `api/verify_tx_blockfrost.php`:

```php
<?php
declare(strict_types=1);

require_once __DIR__ . "/db.php";

function blockfrost_get(string $path): array {
    $projectId = getenv("BLOCKFROST_PROJECT_ID");

    if (!$projectId) {
        throw new RuntimeException("BLOCKFROST_PROJECT_ID is not set.");
    }

    $base = "https://cardano-preprod.blockfrost.io/api/v0";
    $url = $base . $path;

    $ch = curl_init($url);

    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_HTTPHEADER => [
            "project_id: " . $projectId
        ]
    ]);

    $body = curl_exec($ch);

    if ($body === false) {
        throw new RuntimeException(curl_error($ch));
    }

    $status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);

    $json = json_decode($body, true);

    if ($status >= 400) {
        throw new RuntimeException("Blockfrost error: " . $body);
    }

    if (!is_array($json)) {
        throw new RuntimeException("Invalid Blockfrost response.");
    }

    return $json;
}

try {
    $txHash = trim((string)($_GET["tx_hash"] ?? ""));

    if ($txHash === "") {
        json_response(["ok" => false, "error" => "tx_hash is required."], 400);
    }

    $tx = blockfrost_get("/txs/" . rawurlencode($txHash));
    $utxos = blockfrost_get("/txs/" . rawurlencode($txHash) . "/utxos");

    json_response([
        "ok" => true,
        "tx" => $tx,
        "utxos" => $utxos
    ]);

} catch (Throwable $e) {
    json_response([
        "ok" => false,
        "error" => $e->getMessage()
    ], 500);
}
```

## Security rule

The browser should not hold database passwords. The browser should not hold private server API secrets. The browser asks the wallet to sign transactions. The PHP backend verifies and stores business records. The wallet keeps private keys on the user side.

# 17. Real-World South African Applications

## 17.1 Freelancer escrow

A South African freelancer platform can use Cardano smart contracts to lock milestone payments. The client pays into escrow. The freelancer submits work. An assessor approves. The smart contract releases funds. This reduces trust problems between clients and workers who do not know each other.

## 17.2 Township supplier marketplace

A spaza shop can order stock from a verified supplier. The buyer locks payment. The supplier delivers. A delivery agent or assessor confirms delivery. The smart contract releases payment. The database stores delivery notes, invoices, and dispute messages.

## 17.3 Solar installation milestones

A solar company can split work into milestones: deposit, equipment delivery, installation, inspection, and maintenance. Each milestone can have its own escrow output. This protects both customer and installer.

## 17.4 Education credentials

A training provider can issue verifiable credentials or completion tokens. A learner can prove completion of Python, Haskell, Aiken, Plutus, cybersecurity, or AI training. Employers can verify claims faster.

## 17.5 Agricultural receipts

A cooperative can tokenize delivery receipts for maize, vegetables, or livestock. The token does not need to represent a speculative investment. It can represent proof that a farmer delivered a quantity of goods to a cooperative warehouse.

## 17.6 Community governance

A youth coding hub can use governance tokens or membership credentials to vote on curriculum, mentors, local events, treasury spending, or dispute reviewer selection.

# 18. Career Paths After This Training

## 18.1 Cardano smart contract developer

This person writes Aiken or Plutus validators. They understand datum, redeemer, script context, UTXO design, security, testing, and transaction validation.

## 18.2 Off-chain dApp developer

This person writes JavaScript or TypeScript code using Lucid, Mesh, Evolution SDK, Blockfrost, Koios, or cardano-cli. They build transactions, connect wallets, handle errors, and submit transactions.

## 18.3 Full-stack blockchain developer

This person builds the complete app: HTML, CSS, JavaScript, PHP, MySQL, APIs, wallet connection, authentication, dashboards, and blockchain settlement.

## 18.4 Cardano backend engineer

This person builds APIs that index transactions, verify payments, listen to webhooks, process metadata, store events, and integrate Cardano with business systems.

## 18.5 Stake pool operator

This person runs Cardano nodes, maintains servers, monitors uptime, manages keys, rotates KES keys, updates node software, and supports decentralization.

## 18.6 Blockchain security auditor

This person reviews smart contracts, off-chain code, wallet signing flows, database logic, and business logic. They look for double-spend mistakes, missing signatures, incorrect datum encoding, wrong network settings, and unsafe key handling.

## 18.7 Tokenization specialist

This person designs native assets, NFTs, real-world asset proofs, metadata, CIP-25 assets, CIP-68 assets, and business rules for token usage.

## 18.8 Decentralized identity developer

This person builds DID, verifiable credential, selective disclosure, and credential verification systems for education, employment, business verification, and compliance.

## 18.9 Governance analyst or DRep support officer

This person studies Cardano governance proposals, explains them to communities, supports DRep operations, prepares voting summaries, and helps ada holders participate responsibly.

## 18.10 Product manager for Web3 platforms

This person translates real-world South African business problems into safe blockchain products. They understand users, regulations, costs, UX, training, privacy, and commercial value.

# 19. Suggested Learning Path

## Phase 1: Cardano foundations

Learn wallets, addresses, ada, lovelaces, UTXOs, native tokens, staking, testnets, and explorers.

## Phase 2: Web foundations

Learn HTML, CSS, JavaScript, PHP, MySQL, JSON, REST APIs, sessions, authentication, and secure form handling.

## Phase 3: Cardano transactions

Learn how to build, sign, submit, and verify transactions. Learn Blockfrost, cardano-cli, and Lucid.

## Phase 4: Aiken smart contracts

Start with always-succeed, signature-locked, escrow, minting policy, deadline, and dispute examples.

## Phase 5: Plutus Haskell

Learn Haskell types, pattern matching, data encoding, PlutusTx compilation, validators, and script contexts.

## Phase 6: Production dApp design

Learn testing, indexing, database reconciliation, error handling, metadata standards, wallet UX, logging, monitoring, privacy, and compliance.



# 20. Glossary of Cardano Terms for Ordinary People

This glossary explains common Cardano words in simple language. Each term is written for an ordinary person, business owner, learner, freelancer, cooperative member, or public-sector worker who wants to understand Cardano without first becoming a cryptography expert. The goal is not only to define the words, but also to show what they mean in real South African commercial and community situations.

## 20.1 Cardano

Cardano is a public blockchain network. A blockchain is like a shared digital record book that many independent computers keep together. No single company owns the whole record book. On Cardano, people can send ada, create tokens, write smart contracts, issue proofs, delegate stake, and participate in governance. In a South African context, Cardano can support applications such as freelancer escrow, training certificates, cooperative voting, supplier payments, agricultural receipts, and community development funding.

## 20.2 Ada

Ada is the main currency of the Cardano blockchain. It is used to pay transaction fees, register staking accounts, delegate stake, interact with smart contracts, and participate in the Cardano economy. Think of ada as the fuel used to operate on Cardano. For example, if a learner in Soweto pays 3 ada to register for a blockchain course, that payment is recorded as a Cardano transaction.

## 20.3 Lovelace

A lovelace is the smallest unit of ada. One ada is equal to 1,000,000 lovelaces. Developers usually work in lovelaces because computers handle whole numbers more safely than decimal numbers. For example, 10 ada is written in code as 10,000,000 lovelaces. This prevents rounding mistakes when building payment, escrow, or token applications.

## 20.4 Blockchain

A blockchain is a digital record made of blocks of transactions. Each block is linked to the previous block, forming a chain. Many computers store and verify the same chain. This makes it difficult for one person to secretly change old records. For example, a South African training platform can use a blockchain to prove that a certificate hash was recorded on a certain date.

## 20.5 Ledger

The ledger is the official record of what exists on the blockchain. It records which UTXOs exist, which tokens exist, which stake addresses are registered, which pool a wallet delegated to, and which governance choices were submitted. In ordinary terms, it is the blockchain’s public accounting book.

## 20.6 Cardano Node

A Cardano node is software that connects to the Cardano network. It receives transactions, checks whether they are valid, shares them with other nodes, and keeps a copy of the blockchain. A stake pool operator runs one or more nodes so that the network remains alive, synchronized, and decentralized.

## 20.7 Decentralization

Decentralization means power is spread across many independent participants instead of being controlled by one central company, server, or government department. In Cardano, decentralization involves many stake pools, many wallet users, many developers, and governance participation. A South African example is a national education credential system where proof does not depend on only one private database that can disappear or be changed silently.

## 20.8 Consensus

Consensus is the process by which the network agrees on the correct version of the blockchain. It answers the question, “Which transactions are valid, and which chain of blocks is the accepted chain?” Without consensus, different computers could disagree about who paid whom. Cardano uses a proof-of-stake consensus protocol called Ouroboros.

## 20.9 Ouroboros

Ouroboros is Cardano’s proof-of-stake consensus protocol. It selects stake pools to produce blocks according to protocol rules and the amount of stake delegated to them. Instead of using electricity-heavy mining, Cardano uses stake and cryptographic randomness to decide block production. For a business user, this means Cardano can secure transactions without depending on traditional proof-of-work mining.

## 20.10 Proof of Stake

Proof of stake is a way to secure a blockchain by using stake instead of mining power. Ada holders can delegate their stake to a stake pool. The ada does not leave the wallet. Delegation is like saying, “I support this pool to help run the network.” If the pool performs well, delegators may receive staking rewards according to Cardano’s reward rules.

## 20.11 Stake Pool

A stake pool is a professionally operated Cardano node setup that can produce blocks. The operator is responsible for keeping servers online, secure, and updated. A South African stake pool could also support a mission, such as funding developer training, sponsoring youth coding clubs, or helping universities learn Cardano infrastructure.

## 20.12 Stake Delegation

Stake delegation means choosing a stake pool to represent your ada for block production. Delegation does not transfer ownership of your ada. You can still spend your ada. If you delegate 100 ada to a pool, the ada stays in your wallet, but the pool receives your stake weight for consensus purposes.

## 20.13 Stake Address

A stake address is the part of a Cardano wallet used for staking and rewards. A wallet may have many payment addresses, but it usually has a stake credential that connects those addresses to staking. In simple terms, the payment address receives and sends funds, while the stake address is used for delegation and rewards.

## 20.14 Reward Address

A reward address is where staking rewards are tracked. Rewards are not automatically mixed into ordinary UTXOs until they are withdrawn. When a user withdraws rewards, the rewards become part of the wallet’s spendable balance. For example, a Cape Town learner who delegated to a pool may later withdraw accumulated staking rewards and use them for transaction fees.

## 20.15 Staking Rewards

Staking rewards are ada earned when the delegated stake helps a stake pool produce blocks successfully. Rewards are not guaranteed like a salary. They depend on protocol rules, pool performance, pool fees, stake distribution, and network conditions. Users should understand that delegation supports network security and may produce rewards over time.

## 20.16 Saturation

Saturation is a condition where a stake pool has more stake than the protocol’s ideal level. When a pool becomes saturated, rewards for delegators can reduce. This encourages stake to spread across many pools instead of all ada being delegated to a few large pools. For ordinary users, saturation is a reminder to choose a healthy pool, not only the biggest pool.

## 20.17 Pledge

Pledge is the amount of ada that a stake pool operator commits to their own pool. It shows that the operator has personal stake in the pool’s success. A higher pledge can indicate commitment, but users should also consider performance, fees, reliability, mission, and transparency.

## 20.18 Margin Fee

A margin fee is the percentage of staking rewards that a stake pool operator keeps after fixed costs. This fee helps pay for servers, monitoring, security, and operator time. For example, a pool with a small margin may return more rewards to delegators, but a mission-driven pool may use part of its margin to support community training.

## 20.19 Fixed Pool Cost

The fixed pool cost is a set amount taken from a pool’s rewards before remaining rewards are shared with delegators. It helps cover operating costs. A delegator should not look at only one number when choosing a pool. Performance, saturation, pledge, mission, and transparency also matter.

## 20.20 Wallet

A wallet is software or hardware that lets a user control blockchain keys and sign transactions. A wallet does not literally store ada like a leather wallet stores cash. The ada is recorded on the blockchain. The wallet stores the keys that prove the user has the right to spend certain UTXOs. Examples include browser wallets, mobile wallets, and hardware wallets.

## 20.21 Seed Phrase

A seed phrase is a list of words that can restore a wallet. It is extremely sensitive. Whoever has the seed phrase can usually control the wallet funds. A beginner must never send a seed phrase by email, WhatsApp, Telegram, or website form. A legitimate dApp should never ask for a user’s seed phrase.

## 20.22 Private Key

A private key is a secret cryptographic key used to sign transactions. It proves ownership or authority. If a private key is stolen, funds or credentials controlled by that key may be stolen or misused. In everyday language, the private key is like the master signing authority for a wallet.

## 20.23 Public Key

A public key is derived from a private key and can be shared. It allows others to verify that a signature came from the matching private key. Public keys are part of how blockchains prove that a transaction was approved by the correct wallet without revealing the private key.

## 20.24 Public Key Hash

A public key hash is a shorter fingerprint of a public key. Smart contracts often use public key hashes to check who signed a transaction. For example, an escrow validator can say, “Only the assessor public key hash may approve this milestone.” A public key hash is not the same as a person’s legal name or South African ID number.

## 20.25 Signature

A signature is a mathematical proof that a private key approved something. In a normal business, a signature may be handwritten on paper. In Cardano, a digital signature proves that a wallet approved a transaction. A smart contract can check signatures before allowing funds to move.

## 20.26 Address

A Cardano address is where ada or tokens can be sent. It looks like a long string of letters and numbers. Some addresses belong to ordinary wallets. Other addresses belong to scripts. A user should always check the network before sending funds, because a mainnet address and a testnet address are not the same.

## 20.27 Script Address

A script address is controlled by a smart contract instead of a normal wallet key. Funds at a script address can move only if the validator script approves the spending transaction. In a South African escrow app, the client locks payment at a script address until delivery is approved.

## 20.28 UTXO

UTXO means unspent transaction output. Think of it as a sealed digital money box. A wallet balance may be made from several UTXOs instead of one account balance. If a wallet shows 30 ada, it may actually contain UTXOs of 10 ada, 8 ada, 7 ada, and 5 ada. When spending, the wallet opens some boxes and creates new boxes as outputs.

## 20.29 EUTXO

EUTXO means Extended UTXO. Cardano extends the UTXO model so that UTXOs can carry data and be protected by scripts. This makes Cardano smart contracts possible. A script-locked UTXO can include a datum saying who the client, freelancer, assessor, and order ID are.

## 20.30 Transaction

A transaction is an action submitted to the blockchain. It can send ada, send tokens, mint tokens, burn tokens, lock funds in a smart contract, register a stake address, delegate to a pool, delegate to a DRep, withdraw rewards, or submit governance certificates. A transaction must follow ledger rules and must include required signatures.

## 20.31 Transaction Input

A transaction input is a UTXO being spent. It is the old money box being opened. If a learner pays 5 ada for a course, the transaction input comes from the learner’s wallet. Once used, that input cannot be used again.

## 20.32 Transaction Output

A transaction output is a new UTXO created by a transaction. It is the new money box. If a learner pays 5 ada from a 10 ada UTXO, the transaction may create one output for the training provider and another output returning change to the learner.

## 20.33 Change Output

A change output is the leftover value returned to the sender after a transaction. It is similar to receiving change after paying cash at a shop. If a wallet uses a 20 ada UTXO to pay 7 ada plus fees, the remaining ada returns to the wallet as a new UTXO.

## 20.34 Collateral

Collateral is extra ada used when submitting Plutus smart contract transactions. It protects the network if script validation fails. In simple terms, collateral discourages users from sending failing script transactions that waste network resources. A wallet usually manages collateral automatically, but developers must understand it.

## 20.35 Datum

A datum is data attached to a script output. It describes the state or information needed by the smart contract. In an escrow, the datum can store the client, freelancer, assessor, amount, deadline, and order ID. The validator reads the datum when someone tries to spend the script UTXO.

## 20.36 Inline Datum

An inline datum is datum stored directly in the transaction output. This makes it easier for dApps and indexers to read the contract state. For example, an escrow UTXO can contain an inline datum showing the order ID and role public key hashes.

## 20.37 Datum Hash

A datum hash is a fingerprint of datum data. Older or alternative designs may store only the hash on-chain and provide the full datum when spending. A hash proves that the full datum matches the committed fingerprint.

## 20.38 Redeemer

A redeemer is data supplied when someone tries to spend from a script. It tells the validator what action is being attempted. In an escrow contract, redeemers might be `Approve`, `Refund`, `Cancel`, or `RaiseDispute`.

## 20.39 Script Context

The script context is the transaction information available to a validator. It includes inputs, outputs, signatories, minted tokens, validity time range, withdrawals, certificates, and other details. A validator uses the context to ask questions such as, “Did the assessor sign?” and “Is the correct amount paid to the freelancer?”

## 20.40 Validator

A validator is an on-chain script that decides whether a script-locked UTXO may be spent. If the validator approves, the transaction can proceed. If the validator rejects, the transaction fails. Validators are used for escrows, marketplaces, credential registries, voting systems, lending, auctions, and many other applications.

## 20.41 Smart Contract

A smart contract is blockchain-based business logic. On Cardano, a smart contract usually means a validator plus off-chain code that builds valid transactions. The validator checks the rules on-chain, while the off-chain code helps users create transactions that satisfy those rules.

## 20.42 Plutus

Plutus is Cardano’s native smart contract platform. Plutus validators are often written using Haskell-style code and compiled into on-chain code. Plutus is powerful and precise, but it requires careful understanding of Haskell, types, data encoding, and the EUTXO model.

## 20.43 Aiken

Aiken is a smart contract language for Cardano. It is designed to make on-chain development easier and more friendly for many developers. Aiken compiles to Cardano’s on-chain script format. It is useful for learners who want to build validators without starting with the full complexity of Plutus Haskell.

## 20.44 Lucid

Lucid is a JavaScript or TypeScript library for building Cardano transactions. It helps web developers connect wallets, create transactions, attach datums and redeemers, mint tokens, delegate stake, delegate governance voting power, and submit transactions. In a simple dApp, Lucid is the bridge between the website and Cardano.

## 20.45 Off-Chain Code

Off-chain code is code that runs outside the blockchain. It can run in a browser, server, mobile app, or backend service. In Cardano dApps, off-chain code builds transactions, talks to wallets, stores business information, and reads blockchain data. PHP, JavaScript, MySQL, and APIs are examples of off-chain components.

## 20.46 On-Chain Code

On-chain code is code that runs as part of blockchain validation. On Cardano, validator scripts run when a transaction tries to spend script-locked funds. On-chain code should be small, deterministic, and focused on rules that must be enforced by the blockchain.

## 20.47 Determinism

Determinism means the same input always gives the same result. Cardano smart contracts must be deterministic so that every node can independently verify the transaction and reach the same answer. This is important because a blockchain cannot depend on random web APIs, private databases, or changing external information during validation.

## 20.48 Native Token

A native token is a custom asset created directly on Cardano. It can represent course credits, cooperative membership, delivery receipts, loyalty points, community vouchers, or NFTs. Native tokens are called native because Cardano supports them at the ledger level, not only through smart contract balances.

## 20.49 Fungible Token

A fungible token is interchangeable with another token of the same kind. For example, one platform credit token may be equal to another platform credit token. Money is usually fungible because one R10 coin has the same value as another R10 coin of the same type.

## 20.50 NFT

NFT means non-fungible token. It is unique or limited in a way that makes it different from ordinary interchangeable tokens. A certificate NFT may represent one learner’s completed course. A land survey document token, artwork token, or membership badge can also be designed as an NFT.

## 20.51 Minting

Minting means creating new tokens. A training academy can mint a completion token after a learner passes an assessment. A marketplace can mint a supplier badge after verification. Minting rules should be controlled so that unauthorized users cannot create fake tokens.

## 20.52 Burning

Burning means destroying tokens. A token may be burned when it is redeemed, cancelled, expired, or issued by mistake. For example, a voucher token can be burned when a learner uses it to pay for a mentorship session.

## 20.53 Minting Policy

A minting policy is the rule that controls when tokens can be created or destroyed. It can require a specific signature, a deadline, a token name, or other transaction conditions. For example, a college certificate policy may allow only the college issuer key to mint certificate tokens.

## 20.54 Policy ID

A policy ID is the identifier of a minting policy. It helps distinguish one token family from another. Two tokens can have the same name but different policy IDs, so the policy ID is essential when identifying the real asset.

## 20.55 Asset Name

An asset name is the name of a token under a policy. For example, under a training provider’s policy, an asset name could be `AI-BEGINNER-CERT-001`. The full asset identity combines the policy ID and asset name.

## 20.56 Asset Class

An asset class identifies a specific token by combining its policy ID and asset name. Developers use asset classes to check whether a transaction contains the correct token. For example, a voting contract may require a specific cooperative membership token before allowing a vote.

## 20.57 Metadata

Metadata is extra information attached to a transaction. It can store public labels such as an order ID, app name, course code, or credential hash. Metadata should not contain private information such as South African ID numbers, phone numbers, home addresses, or private learner marks.

## 20.58 Hash

A hash is a fixed-length digital fingerprint of data. If the original data changes, the hash changes. A college can hash a certificate and store the hash on-chain. Later, an employer can hash the presented certificate and compare it with the on-chain hash to check whether it was altered.

## 20.59 DID

DID means Decentralized Identifier. It is an identifier that can be controlled by a person, organization, wallet, school, cooperative, or service without depending entirely on one central identity provider. A DID can point to public keys and service information used to verify credentials.

## 20.60 Verifiable Credential

A verifiable credential is a digital credential that can be checked using cryptography. It can prove that a learner completed a course, a supplier is verified, a cooperative member has voting rights, or a worker has a license. The ordinary idea is simple: an issuer makes a claim, the holder stores it, and a verifier checks it.

## 20.61 Issuer

The issuer is the person or organization that creates a credential. In a South African training example, the issuer could be a TVET college, university, training academy, employer, or professional body. The issuer signs the credential so others can verify where it came from.

## 20.62 Holder

The holder is the person or organization that receives and controls a credential. A learner who completed a Cardano smart contract course is the holder of the course credential. The holder decides when to present the credential to an employer, funder, or marketplace.

## 20.63 Verifier

The verifier is the person or organization checking a credential. An employer can be a verifier when checking whether a developer really completed a Plutus training course. A marketplace can be a verifier when checking whether a supplier is approved.

## 20.64 Selective Disclosure

Selective disclosure means revealing only the information that is needed. For example, a learner may prove that they completed an Aiken course without revealing their South African ID number, home address, phone number, or full academic history. This is important for privacy and user trust.

## 20.65 KYC

KYC means Know Your Customer. It is the process of verifying who a customer is. Some financial applications require strong KYC. However, not every education, cooperative, or training application should collect full identity documents. Good design uses only the level of identity needed for the risk and legal context.

## 20.66 POPIA

POPIA is South Africa’s Protection of Personal Information Act. It protects personal information and affects how businesses collect, store, process, and share user data. For blockchain developers, the practical lesson is simple: do not put private personal information directly on a public blockchain.

## 20.67 Privacy by Design

Privacy by design means building privacy into the system from the beginning instead of adding it later. A Cardano app should decide early what data belongs on-chain, what belongs off-chain, what must be encrypted, what must be deleted, and what should never be collected.

## 20.68 Governance

Governance is how Cardano makes decisions about changes to the protocol, treasury spending, constitutional matters, and parameter updates. Governance matters because blockchains must evolve carefully. Good governance helps avoid one small group controlling the future of the network.

## 20.69 DRep

DRep means Delegated Representative. Ada holders can delegate their governance voting power to a DRep. The DRep studies governance actions and votes. For example, a South African education community may support a DRep who understands youth unemployment, developer training, rural access, and public-good funding.

## 20.70 Governance Action

A governance action is a formal proposal submitted to Cardano governance. It may propose a protocol parameter change, treasury withdrawal, hard fork, constitutional change, or other supported action. For ordinary users, it is like a formal motion placed before the Cardano community for voting.

## 20.71 Treasury

The Cardano treasury is a pool of ada used to fund ecosystem work through governance. A public-good project, education program, infrastructure tool, or community initiative may seek treasury support if it follows governance rules and receives enough approval.

## 20.72 Constitutional Committee

The Constitutional Committee is a governance body that checks whether governance actions are constitutional. Its role is not simply to choose favorite projects. It asks whether an action follows Cardano’s constitutional rules and principles.

## 20.73 Cardano Constitution

The Cardano Constitution is the set of high-level principles and rules that guide governance. It helps the community judge whether proposals are acceptable. In ordinary language, it is like a public rulebook for how Cardano should be governed.

## 20.74 Vote Delegation

Vote delegation means giving another person or DRep the power to vote on governance actions on your behalf. This is separate from stake pool delegation. A wallet can delegate stake to one pool for block production and delegate voting power to a DRep for governance decisions.

## 20.75 Stake Pool Operator

A stake pool operator is a person or organization that runs a stake pool. The operator manages servers, security, monitoring, keys, updates, and reliability. A good operator communicates clearly with delegators and keeps infrastructure healthy.

## 20.76 Hard Fork

A hard fork is a major protocol upgrade that changes blockchain rules. On Cardano, hard forks are coordinated through the protocol’s upgrade process. A hard fork can add new features, improve governance, change ledger rules, or support new developer capabilities.

## 20.77 Protocol Parameters

Protocol parameters are adjustable settings of the blockchain. They can affect fees, deposits, transaction sizes, script execution limits, and other network behavior. Governance can change some parameters through formal processes.

## 20.78 Epoch

An epoch is a fixed period in Cardano’s time system. Rewards, delegation changes, and network processes often use epochs. For a beginner, an epoch is like a regular cycle in the blockchain calendar.

## 20.79 Slot

A slot is a small unit of time inside an epoch. Cardano uses slots when selecting block producers and ordering time-sensitive blockchain activity. Developers may encounter slots when working with validity intervals, deadlines, and protocol timing.

## 20.80 Validity Interval

A validity interval is the time range in which a transaction is allowed to be included on-chain. It can say, “This transaction is valid from this time until that time.” Escrow contracts can use validity intervals to enforce deadlines, such as allowing refunds after a delivery deadline passes.

## 20.81 Time Lock

A time lock is a rule that depends on time. It can prevent tokens from being minted after a deadline or prevent funds from being refunded before a deadline. For example, a construction milestone escrow may allow refund only if the installer fails to deliver by a certain date.

## 20.82 Oracle

An oracle is a system that brings outside information to a blockchain. Blockchains cannot directly know the weather, exchange rate, school attendance, or whether a delivery truck arrived. An oracle or trusted verifier can provide such information, but oracle design must be secure because bad outside data can cause bad on-chain decisions.

## 20.83 Indexer

An indexer is software that reads blockchain data and organizes it for easy searching. Blockchains are not designed like ordinary business databases. A dApp may use an indexer to find all escrow UTXOs, all certificate proofs, all votes, or all transactions for one user.

## 20.84 Blockfrost

Blockfrost is a hosted API that helps developers read Cardano blockchain data and submit transactions. A PHP backend can use Blockfrost to check whether a transaction exists, inspect UTXOs, read metadata, and confirm that a payment or credential proof was recorded.

## 20.85 CIP

CIP means Cardano Improvement Proposal. It is a document that proposes or describes standards, improvements, or conventions for the Cardano ecosystem. For example, CIP-30 describes how browser dApps communicate with Cardano wallets.

## 20.86 CIP-30

CIP-30 is the Cardano dApp-wallet web bridge. It allows a website to request connection to a browser wallet. The user still approves access and signs transactions. A website should not be able to spend funds without the user’s wallet signature.

## 20.87 CIP-95

CIP-95 relates to governance features for wallets and dApps. It helps applications work with governance-related wallet capabilities, such as accessing stake credentials and supporting DRep delegation or voting flows. For beginners, it means governance needs wallet support, not just smart contract code.

## 20.88 Testnet

A testnet is a blockchain network used for testing. Testnet ada has no real market value. Developers use testnets to practice sending transactions, deploying contracts, minting tokens, and testing dApps safely before using mainnet.

## 20.89 Preprod

Preprod is a Cardano test network often used by developers before mainnet. It is useful for training and application testing. A South African training class can use Preprod so learners can build real transactions without risking real funds.

## 20.90 Mainnet

Mainnet is the real Cardano network where ada has real value. Production applications run on mainnet only after testing, audits, security checks, and careful user experience design. Mistakes on mainnet can cost real money.

## 20.91 Faucet

A faucet is a service that gives test ada for test networks. Developers and learners use faucets to get test funds for practice. A faucet is not a source of real ada; it is only for testnet learning and development.

## 20.92 Explorer

A blockchain explorer is a website used to view transactions, addresses, tokens, blocks, and metadata. It is like a search engine for blockchain activity. A user can paste a transaction hash into an explorer to check whether a payment was submitted.

## 20.93 Transaction Hash

A transaction hash is the unique fingerprint or ID of a transaction. After a transaction is submitted, the app can show the transaction hash to the user. A business can store the hash in MySQL as proof that a payment, vote, or credential anchor was submitted.

## 20.94 Finality

Finality means confidence that a transaction is settled and will not be reversed. In blockchains, confidence usually grows as more blocks are added after the transaction. Businesses should decide how many confirmations they require before treating a transaction as final.

## 20.95 Fee

A fee is the ada paid to submit a transaction. Fees help protect the network from spam and pay for blockchain resource use. More complex smart contract transactions usually cost more than simple ada transfers because they require script validation.

## 20.96 Minimum Ada

Minimum ada is the required amount of ada that must be stored with certain UTXOs, especially UTXOs containing tokens or data. This prevents the ledger from being filled with tiny, useless outputs. Developers must account for minimum ada when creating token or script outputs.

## 20.97 Multi-Signature

Multi-signature means more than one signature is required to approve an action. A cooperative treasury may require signatures from three out of five committee members before spending funds. This reduces the risk that one person can misuse shared money.

## 20.98 Escrow

Escrow is an arrangement where funds are locked until agreed conditions are met. In a Cardano escrow, a smart contract can hold funds until a freelancer delivers work, an assessor approves, or a deadline passes. This is useful for South African SMEs that need safer online payments.

## 20.99 Dispute

A dispute happens when parties disagree about whether work was delivered, goods arrived, or contract conditions were met. A dApp can include dispute reviewers, evidence uploads, deadlines, and escalation rules. Sensitive evidence should usually be stored off-chain, while only proofs or decisions are anchored on-chain.

## 20.100 Audit Trail

An audit trail is a record of important actions. Cardano can provide a public audit trail for transactions, token minting, credential anchoring, and votes. A normal database can also store a private audit trail for user actions, admin decisions, and customer support events.

# 21. Expanded Identity Module: On-Chain and Off-Chain Examples

Identity should be designed with privacy first. A blockchain should not become a public database of South African ID numbers, learner addresses, phone numbers, or private employment records. A safer pattern is to keep the private credential off-chain, store only a hash or proof on-chain, and let the user selectively disclose what is necessary.

The W3C Verifiable Credentials model uses three ordinary roles: the issuer, the holder, and the verifier. The issuer creates the credential, the holder stores and presents it, and the verifier checks it. The W3C model also explains selective disclosure as the holder’s ability to make fine-grained decisions about what information to share. DIDs provide identifiers that can be connected to verification keys and service endpoints.

## 21.1 South African identity use case

Assume Coxygen Global trains a learner from Mthatha in Aiken smart contract development. The training provider wants to issue proof that the learner completed the course. The learner wants to show the proof to an employer without publishing their South African ID number on-chain.

The safe design is this:

1. The training provider creates a verifiable credential off-chain.
2. The credential includes the learner DID, course name, issuer DID, issue date, and result.
3. The private credential is stored by the learner or encrypted in the platform database.
4. The app calculates a hash of the credential.
5. The hash is anchored on Cardano using a transaction or a script UTXO.
6. The learner later presents the credential to an employer.
7. The employer hashes the presented credential and checks whether the hash matches the on-chain proof.

## 21.2 Formal Methods - 'are mathematically rigorous techniques for the specification, development, analysis, and verification of software and hardware systems.'(Wikipedia)

## 22.2 Example credential JSON kept off-chain

```json
{
  "@context": ["https://www.w3.org/ns/credentials/v2"],
  "type": ["VerifiableCredential", "CardanoCourseCredential"],
  "issuer": "did:example:coxygen-training-academy",
  "validFrom": "2026-07-01T10:00:00Z",
  "credentialSubject": {
    "id": "did:example:learner-mthatha-001",
    "course": "Aiken Smart Contract Development",
    "level": "Beginner to Intermediate",
    "country": "South Africa",
    "completed": true
  }
}
```

This JSON is not placed directly on-chain. The app hashes it and stores only the hash on Cardano. If the learner wants to prove completion, they show the credential to a verifier, and the verifier checks the hash.

## 22.3 Aiken on-chain identity proof registry

This script protects an identity proof UTXO. The UTXO datum contains the issuer, subject, credential hash, and expiry. The issuer can update or revoke it. The subject can also revoke it. This is useful when a learner says, “I no longer want this public proof linked to my wallet.”

```aiken
// validators/identity_proof_registry.ak

use aiken/collection/list
use aiken/crypto.{VerificationKeyHash}
use cardano/transaction.{OutputReference, Transaction}
use cardano/script_context.{ScriptContext}

pub type CredentialDatum {
  issuer: VerificationKeyHash,
  subject: VerificationKeyHash,
  credential_hash: ByteArray,
  expires_at: Int,
}

pub type CredentialRedeemer {
  UpdateProof
  RevokeByIssuer
  RevokeBySubject
}

validator identity_proof_registry {
  spend(
    datum_opt: Option<CredentialDatum>,
    redeemer: CredentialRedeemer,
    _own_ref: OutputReference,
    self: Transaction,
  ) {
    expect Some(datum) = datum_opt

    when redeemer is {
      UpdateProof -> {
        // Only the issuer may update this proof.
        // Example: a training academy corrects the expiry date.
        list.has(self.extra_signatories, datum.issuer)?
      }

      RevokeByIssuer -> {
        // The issuer can revoke a credential proof.
        // Example: a certificate was issued by mistake.
        list.has(self.extra_signatories, datum.issuer)?
      }

      RevokeBySubject -> {
        // The learner can remove their own proof UTXO.
        // Example: the learner wants privacy and no longer wants this proof visible.
        list.has(self.extra_signatories, datum.subject)?
      }
    }
  }

  else(_ctx: ScriptContext) {
    False
  }
}
```

## 22.4 Plutus Haskell identity proof registry

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE ScopedTypeVariables #-}

module IdentityProofRegistry where

import PlutusTx
import PlutusTx.Prelude
import Plutus.V2.Ledger.Api
  ( BuiltinByteString
  , BuiltinData
  , PubKeyHash
  , ScriptContext
  , TxInfo
  , Validator
  , mkValidatorScript
  , unsafeFromBuiltinData
  )
import Plutus.V2.Ledger.Contexts
  ( scriptContextTxInfo
  , txSignedBy
  )

data CredentialDatum = CredentialDatum
  { issuerPkh       :: PubKeyHash
  , subjectPkh      :: PubKeyHash
  , credentialHash  :: BuiltinByteString
  , expiresAt       :: Integer
  }

data CredentialRedeemer
  = UpdateProof
  | RevokeByIssuer
  | RevokeBySubject

PlutusTx.unstableMakeIsData ''CredentialDatum
PlutusTx.unstableMakeIsData ''CredentialRedeemer

{-# INLINABLE mkIdentityValidator #-}
mkIdentityValidator :: CredentialDatum -> CredentialRedeemer -> ScriptContext -> Bool
mkIdentityValidator datum redeemer ctx =
  case redeemer of
    UpdateProof ->
      traceIfFalse "issuer signature missing" signedByIssuer

    RevokeByIssuer ->
      traceIfFalse "issuer signature missing" signedByIssuer

    RevokeBySubject ->
      traceIfFalse "subject signature missing" signedBySubject
  where
    info :: TxInfo
    info = scriptContextTxInfo ctx

    signedByIssuer :: Bool
    signedByIssuer = txSignedBy info (issuerPkh datum)

    signedBySubject :: Bool
    signedBySubject = txSignedBy info (subjectPkh datum)

{-# INLINABLE wrapped #-}
wrapped :: BuiltinData -> BuiltinData -> BuiltinData -> ()
wrapped d r c =
  check
    ( mkIdentityValidator
        (unsafeFromBuiltinData d)
        (unsafeFromBuiltinData r)
        (unsafeFromBuiltinData c)
    )

validator :: Validator
validator = mkValidatorScript $$(PlutusTx.compile [|| wrapped ||])
```

## 22.5 JavaScript helper to hash credentials

```javascript
// src/identityHash.js

export async function sha256Hex(text) {
  const data = new TextEncoder().encode(text);
  const digest = await crypto.subtle.digest("SHA-256", data);
  return [...new Uint8Array(digest)]
    .map((byte) => byte.toString(16).padStart(2, "0"))
    .join("");
}

export function stableJson(value) {
  return JSON.stringify(value, Object.keys(value).sort(), 2);
}
```

For production, use a stronger stable JSON canonicalization method. The example above is good for beginner training, but canonicalization is important because two JSON documents can contain the same meaning with different spacing or key order.

## 22.6 Lucid off-chain code to anchor a credential hash

```javascript
// src/identity.js

import {
  Lucid,
  Blockfrost,
  Data,
  Constr,
  validatorToAddress
} from "@lucid-evolution/lucid";
import { sha256Hex } from "./identityHash.js";

const NETWORK = "Preprod";
const BLOCKFROST_URL = "https://cardano-preprod.blockfrost.io/api/v0";
const BLOCKFROST_PROJECT_ID = "preprodYOUR_BLOCKFROST_KEY_HERE";

const identityValidator = {
  type: "PlutusV3",
  script: "590000..." // Replace with compiled Aiken or Plutus script CBOR.
};

let lucid;

export async function connectIdentityWallet(walletName = "eternl") {
  lucid = await Lucid(
    new Blockfrost(BLOCKFROST_URL, BLOCKFROST_PROJECT_ID),
    NETWORK
  );

  const walletApi = await window.cardano[walletName].enable();
  lucid.selectWallet.fromAPI(walletApi);

  return lucid.wallet().address();
}

export async function anchorCredentialProof({
  issuerPkh,
  subjectPkh,
  credential,
  expiresAt = 0
}) {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const credentialJson = JSON.stringify(credential);
  const credentialHash = await sha256Hex(credentialJson);
  const scriptAddress = validatorToAddress(NETWORK, identityValidator);

  const datum = Data.to(
    new Constr(0, [
      issuerPkh,
      subjectPkh,
      credentialHash,
      BigInt(expiresAt)
    ])
  );

  const tx = await lucid
    .newTx()
    .pay.ToContract(
      scriptAddress,
      { kind: "inline", value: datum },
      { lovelace: 2_000_000n }
    )
    .attachMetadata(674, {
      app: "ZA Credential Proof Registry",
      credentialHash,
      country: "South Africa",
      pii: "none-on-chain"
    })
    .complete();

  const signed = await tx.sign.withWallet().complete();
  const txHash = await signed.submit();

  await fetch("./api/save_credential.php", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      issuerPkh,
      subjectPkh,
      credentialHash,
      credential,
      txHash,
      status: "active"
    })
  });

  return { txHash, credentialHash, scriptAddress };
}
```

## 22.7 HTML for issuing a credential

```html
<section class="card">
  <h2>Issue Training Credential</h2>
  <p>
    This form creates a private credential, hashes it, anchors the hash on Cardano,
    and saves the private credential off-chain.
  </p>

  <label>Learner DID</label>
  <input id="holderDid" value="did:example:learner-mthatha-001" />

  <label>Issuer DID</label>
  <input id="issuerDid" value="did:example:coxygen-training-academy" />

  <label>Issuer PKH</label>
  <input id="issuerPkh" placeholder="Issuer payment key hash" />

  <label>Learner PKH</label>
  <input id="subjectPkh" placeholder="Learner payment key hash" />

  <label>Course</label>
  <input id="courseName" value="Aiken Smart Contract Development" />

  <button id="issueCredentialBtn">Issue Credential Proof</button>
  <pre id="credentialStatus"></pre>
</section>
```

## 22.8 Browser JavaScript for the credential form

```javascript
// src/identity-ui.js

import { connectIdentityWallet, anchorCredentialProof } from "./identity.js";

const el = (id) => document.getElementById(id);

await connectIdentityWallet("eternl");

el("issueCredentialBtn").addEventListener("click", async () => {
  try {
    const credential = {
      "@context": ["https://www.w3.org/ns/credentials/v2"],
      type: ["VerifiableCredential", "CardanoCourseCredential"],
      issuer: el("issuerDid").value.trim(),
      validFrom: new Date().toISOString(),
      credentialSubject: {
        id: el("holderDid").value.trim(),
        course: el("courseName").value.trim(),
        country: "South Africa",
        completed: true
      }
    };

    const result = await anchorCredentialProof({
      issuerPkh: el("issuerPkh").value.trim(),
      subjectPkh: el("subjectPkh").value.trim(),
      credential
    });

    el("credentialStatus").textContent = JSON.stringify(result, null, 2);
  } catch (error) {
    el("credentialStatus").textContent = error.message;
  }
});
```

## 22.9 PHP API for saving credential records

```php
<?php
// api/save_credential.php

declare(strict_types=1);
require_once __DIR__ . "/db.php";

try {
    $data = json_decode(file_get_contents("php://input"), true);

    if (!is_array($data)) {
        json_response(["ok" => false, "error" => "Invalid JSON"], 400);
    }

    $credentialHash = trim((string)($data["credentialHash"] ?? ""));
    $issuerPkh = trim((string)($data["issuerPkh"] ?? ""));
    $subjectPkh = trim((string)($data["subjectPkh"] ?? ""));
    $txHash = trim((string)($data["txHash"] ?? ""));
    $credentialJson = json_encode($data["credential"] ?? [], JSON_UNESCAPED_SLASHES);

    if ($credentialHash === "" || $issuerPkh === "" || $subjectPkh === "" || $txHash === "") {
        json_response(["ok" => false, "error" => "Missing fields"], 400);
    }

    $pdo = db();
    $stmt = $pdo->prepare("\n        INSERT INTO identity_credentials\n          (credential_hash, issuer_pkh, subject_pkh, tx_hash, credential_json, status)\n        VALUES\n          (:credential_hash, :issuer_pkh, :subject_pkh, :tx_hash, :credential_json, 'active')\n        ON DUPLICATE KEY UPDATE\n          tx_hash = VALUES(tx_hash),\n          credential_json = VALUES(credential_json),\n          status = 'active',\n          updated_at = CURRENT_TIMESTAMP\n    ");

    $stmt->execute([
        ":credential_hash" => $credentialHash,
        ":issuer_pkh" => $issuerPkh,
        ":subject_pkh" => $subjectPkh,
        ":tx_hash" => $txHash,
        ":credential_json" => $credentialJson,
    ]);

    json_response(["ok" => true, "credentialHash" => $credentialHash]);

} catch (Throwable $e) {
    json_response(["ok" => false, "error" => $e->getMessage()], 500);
}
```

# 22. Expanded Governance Module: On-Chain and Off-Chain Examples

Governance means deciding how a system changes. Cardano governance is protocol-level governance. A local dApp can also have its own application governance. These two are related, but they are not the same thing.

Cardano protocol governance is for the Cardano network itself. It uses ada owners, DReps, stake pool operators, and the constitutional committee. Application governance is for your own platform. For example, a South African freelancer marketplace can let members vote on platform fees, dispute reviewer rules, training priorities, and community treasury spending.

## 22.1 South African governance use case

Imagine a South African Cardano training cooperative called `Coxygen Student Builders`. Members want to vote on this proposal:

```text
Proposal ZA-GOV-0001:
Should the cooperative use 1,000 ada from the community treasury
for a Durban Aiken bootcamp for unemployed youth?
```

The application can create a governance proposal in MySQL, create ballot UTXOs on Cardano, and count the results from the blockchain. The private member profile stays off-chain, while the ballot proof is public.

## 22.2 Aiken on-chain ballot validator

This simple validator protects a ballot UTXO. The voter signs to withdraw or change their ballot. The dApp dashboard counts all active ballot UTXOs at the script address.

```aiken
// validators/community_ballot.ak

use aiken/collection/list
use aiken/crypto.{VerificationKeyHash}
use cardano/transaction.{OutputReference, Transaction}
use cardano/script_context.{ScriptContext}

pub type VoteChoice {
  VoteYes
  VoteNo
  Abstain
}

pub type BallotDatum {
  voter: VerificationKeyHash,
  proposal_id: ByteArray,
  choice: VoteChoice,
  weight_lovelace: Int,
}

pub type BallotRedeemer {
  WithdrawBallot
}

validator community_ballot {
  spend(
    datum_opt: Option<BallotDatum>,
    redeemer: BallotRedeemer,
    _own_ref: OutputReference,
    self: Transaction,
  ) {
    expect Some(datum) = datum_opt

    when redeemer is {
      WithdrawBallot -> {
        // Only the voter can withdraw or change their own ballot.
        list.has(self.extra_signatories, datum.voter)?
      }
    }
  }

  else(_ctx: ScriptContext) {
    False
  }
}
```

This design is easy for learners because every vote is a visible UTXO. It is not perfect for production because it does not prevent one person from creating many wallets. For stronger governance, combine this with membership credentials, stake snapshots, reputation, or verified community membership.

## 22.3 Plutus Haskell ballot validator

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE ScopedTypeVariables #-}

module CommunityBallot where

import PlutusTx
import PlutusTx.Prelude
import Plutus.V2.Ledger.Api
  ( BuiltinByteString
  , BuiltinData
  , PubKeyHash
  , ScriptContext
  , TxInfo
  , Validator
  , mkValidatorScript
  , unsafeFromBuiltinData
  )
import Plutus.V2.Ledger.Contexts
  ( scriptContextTxInfo
  , txSignedBy
  )

data VoteChoice = VoteYes | VoteNo | Abstain

data BallotDatum = BallotDatum
  { voterPkh       :: PubKeyHash
  , proposalId     :: BuiltinByteString
  , voteChoice     :: VoteChoice
  , weightLovelace :: Integer
  }

data BallotRedeemer = WithdrawBallot

PlutusTx.unstableMakeIsData ''VoteChoice
PlutusTx.unstableMakeIsData ''BallotDatum
PlutusTx.unstableMakeIsData ''BallotRedeemer

{-# INLINABLE mkBallotValidator #-}
mkBallotValidator :: BallotDatum -> BallotRedeemer -> ScriptContext -> Bool
mkBallotValidator datum WithdrawBallot ctx =
  traceIfFalse "voter signature missing" signedByVoter
  where
    info :: TxInfo
    info = scriptContextTxInfo ctx

    signedByVoter :: Bool
    signedByVoter = txSignedBy info (voterPkh datum)

{-# INLINABLE wrapped #-}
wrapped :: BuiltinData -> BuiltinData -> BuiltinData -> ()
wrapped d r c =
  check
    ( mkBallotValidator
        (unsafeFromBuiltinData d)
        (unsafeFromBuiltinData r)
        (unsafeFromBuiltinData c)
    )

validator :: Validator
validator = mkValidatorScript $$(PlutusTx.compile [|| wrapped ||])
```

## 22.4 Lucid off-chain code to cast a community vote

```javascript
// src/communityGovernance.js

import {
  Lucid,
  Blockfrost,
  Data,
  Constr,
  validatorToAddress
} from "@lucid-evolution/lucid";

const NETWORK = "Preprod";
const BLOCKFROST_URL = "https://cardano-preprod.blockfrost.io/api/v0";
const BLOCKFROST_PROJECT_ID = "preprodYOUR_BLOCKFROST_KEY_HERE";

const ballotValidator = {
  type: "PlutusV3",
  script: "590000..." // Replace with compiled ballot validator CBOR.
};

let lucid;

export async function connectGovernanceWallet(walletName = "eternl") {
  lucid = await Lucid(
    new Blockfrost(BLOCKFROST_URL, BLOCKFROST_PROJECT_ID),
    NETWORK
  );

  const api = await window.cardano[walletName].enable();
  lucid.selectWallet.fromAPI(api);

  return lucid.wallet().address();
}

function voteChoiceToConstr(choice) {
  if (choice === "yes") return new Constr(0, []);
  if (choice === "no") return new Constr(1, []);
  return new Constr(2, []);
}

export async function castCommunityVote({
  voterPkh,
  proposalId,
  choice,
  weightLovelace
}) {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const scriptAddress = validatorToAddress(NETWORK, ballotValidator);

  const proposalIdHex = Buffer.from(proposalId, "utf8").toString("hex");

  const datum = Data.to(
    new Constr(0, [
      voterPkh,
      proposalIdHex,
      voteChoiceToConstr(choice),
      BigInt(weightLovelace)
    ])
  );

  const tx = await lucid
    .newTx()
    .pay.ToContract(
      scriptAddress,
      { kind: "inline", value: datum },
      { lovelace: 2_000_000n }
    )
    .attachMetadata(674, {
      app: "ZA Community Governance",
      proposalId,
      choice,
      country: "South Africa"
    })
    .complete();

  const signed = await tx.sign.withWallet().complete();
  const txHash = await signed.submit();

  await fetch("./api/save_vote.php", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      proposalId,
      voterPkh,
      choice,
      weightLovelace,
      txHash
    })
  });

  return { txHash, proposalId, choice };
}
```

## 22.5 PHP API for saving local governance votes

```php
<?php
// api/save_vote.php

declare(strict_types=1);
require_once __DIR__ . "/db.php";

try {
    $data = json_decode(file_get_contents("php://input"), true);

    if (!is_array($data)) {
        json_response(["ok" => false, "error" => "Invalid JSON"], 400);
    }

    $proposalId = trim((string)($data["proposalId"] ?? ""));
    $voterPkh = trim((string)($data["voterPkh"] ?? ""));
    $choice = trim((string)($data["choice"] ?? ""));
    $txHash = trim((string)($data["txHash"] ?? ""));
    $weight = (string)($data["weightLovelace"] ?? "0");

    if ($proposalId === "" || $voterPkh === "" || $txHash === "") {
        json_response(["ok" => false, "error" => "Missing fields"], 400);
    }

    if (!in_array($choice, ["yes", "no", "abstain"], true)) {
        json_response(["ok" => false, "error" => "Invalid vote choice"], 400);
    }

    if (!ctype_digit($weight)) {
        json_response(["ok" => false, "error" => "Invalid vote weight"], 400);
    }

    $pdo = db();
    $stmt = $pdo->prepare("\n        INSERT INTO governance_votes\n          (proposal_id, voter_pkh, choice, weight_lovelace, tx_hash)\n        VALUES\n          (:proposal_id, :voter_pkh, :choice, :weight_lovelace, :tx_hash)\n        ON DUPLICATE KEY UPDATE\n          choice = VALUES(choice),\n          weight_lovelace = VALUES(weight_lovelace),\n          tx_hash = VALUES(tx_hash),\n          updated_at = CURRENT_TIMESTAMP\n    ");

    $stmt->execute([
        ":proposal_id" => $proposalId,
        ":voter_pkh" => $voterPkh,
        ":choice" => $choice,
        ":weight_lovelace" => $weight,
        ":tx_hash" => $txHash,
    ]);

    json_response(["ok" => true, "proposalId" => $proposalId]);

} catch (Throwable $e) {
    json_response(["ok" => false, "error" => $e->getMessage()], 500);
}
```

## 22.6 HTML for a South African community proposal vote

```html
<section class="card">
  <h2>Community Proposal Vote</h2>
  <p>
    Example proposal: fund a Durban Aiken bootcamp for unemployed youth.
  </p>

  <label>Proposal ID</label>
  <input id="proposalId" value="ZA-GOV-0001" />

  <label>Voter PKH</label>
  <input id="voterPkh" placeholder="Connected wallet payment key hash" />

  <label>Vote choice</label>
  <select id="voteChoice">
    <option value="yes">Yes</option>
    <option value="no">No</option>
    <option value="abstain">Abstain</option>
  </select>

  <label>Vote weight in lovelaces</label>
  <input id="voteWeight" value="1000000" />

  <button id="castVoteBtn">Cast Vote</button>
  <pre id="voteStatus"></pre>
</section>
```

## 22.7 Browser JavaScript for the vote form

```javascript
import { connectGovernanceWallet, castCommunityVote } from "./src/communityGovernance.js";

const el = (id) => document.getElementById(id);

await connectGovernanceWallet("eternl");

el("castVoteBtn").addEventListener("click", async () => {
  try {
    const result = await castCommunityVote({
      voterPkh: el("voterPkh").value.trim(),
      proposalId: el("proposalId").value.trim(),
      choice: el("voteChoice").value,
      weightLovelace: el("voteWeight").value.trim()
    });

    el("voteStatus").textContent = JSON.stringify(result, null, 2);
  } catch (error) {
    el("voteStatus").textContent = error.message;
  }
});
```

# 23. Staking and Delegation Module with Lucid Examples

Staking is one of the easiest ways for ada holders to participate in Cardano. A wallet owner delegates stake to a stake pool. The ada stays in the wallet and can still be spent. In current Cardano governance, the user may also delegate governance voting power to a DRep. Stake pool delegation and DRep delegation are separate choices.

## 23.1 South African staking example

A learner in Polokwane buys a small amount of ada for learning. They delegate their stake to a South African stake pool that supports developer education. Their ada remains in their wallet. Later, they also delegate governance voting power to a DRep who supports African developer training proposals. This means the same wallet can support block production through a stake pool and governance participation through a DRep.

## 23.2 Lucid: delegate to a stake pool

```javascript
// src/staking.js

import { Lucid, Blockfrost } from "@lucid-evolution/lucid";

const NETWORK = "Preprod";
const BLOCKFROST_URL = "https://cardano-preprod.blockfrost.io/api/v0";
const BLOCKFROST_PROJECT_ID = "preprodYOUR_BLOCKFROST_KEY_HERE";

let lucid;

export async function connectStakingWallet(walletName = "eternl") {
  lucid = await Lucid(
    new Blockfrost(BLOCKFROST_URL, BLOCKFROST_PROJECT_ID),
    NETWORK
  );

  const api = await window.cardano[walletName].enable();
  lucid.selectWallet.fromAPI(api);

  return {
    address: await lucid.wallet().address(),
    rewardAddress: await lucid.wallet().rewardAddress()
  };
}

export async function delegateToPool(poolId) {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const rewardAddress = await lucid.wallet().rewardAddress();

  const tx = await lucid
    .newTx()
    .delegateTo(rewardAddress, poolId)
    .complete();

  const signed = await tx.sign.withWallet().complete();
  return await signed.submit();
}

export async function registerAndDelegateToPool(poolId) {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const rewardAddress = await lucid.wallet().rewardAddress();

  const tx = await lucid
    .newTx()
    .registerAndDelegate.ToPool(rewardAddress, poolId)
    .complete();

  const signed = await tx.sign.withWallet().complete();
  return await signed.submit();
}
```

Use `registerAndDelegateToPool` when the stake key is not yet registered. Use `delegateToPool` when the stake key already exists on-chain.

## 23.3 Lucid: withdraw staking rewards

```javascript
export async function withdrawRewards() {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const rewardAddress = await lucid.wallet().rewardAddress();
  const delegation = await lucid.wallet().getDelegation();

  if (!delegation.rewards || delegation.rewards === 0n) {
    throw new Error("No rewards available to withdraw.");
  }

  const tx = await lucid
    .newTx()
    .withdraw(rewardAddress, delegation.rewards)
    .complete();

  const signed = await tx.sign.withWallet().complete();
  return await signed.submit();
}
```

## 23.4 Lucid: delegate governance voting power to a DRep

```javascript
// src/drepDelegation.js

import { drepIDToCredential } from "@lucid-evolution/lucid";

export async function delegateVotingPowerToDRep(drepId) {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const rewardAddress = await lucid.wallet().rewardAddress();
  const drepCredential = drepIDToCredential(drepId);

  const tx = await lucid
    .newTx()
    .delegate.VoteToDRep(rewardAddress, drepCredential)
    .complete();

  const signed = await tx.sign.withWallet().complete();
  return await signed.submit();
}
```

## 23.5 Lucid: register stake, delegate to pool, and delegate to DRep in one transaction

```javascript
export async function registerStakeAndDelegateToPoolAndDRep(poolId, drepId) {
  if (!lucid) {
    throw new Error("Connect wallet first.");
  }

  const rewardAddress = await lucid.wallet().rewardAddress();
  const drepCredential = drepIDToCredential(drepId);

  const tx = await lucid
    .newTx()
    .registerAndDelegate.ToPoolAndDRep(rewardAddress, poolId, drepCredential)
    .complete();

  const signed = await tx.sign.withWallet().complete();
  return await signed.submit();
}
```

This is useful for onboarding a new wallet. The learner registers the stake address, chooses a stake pool, and chooses a DRep. In a real production app, the UI must clearly explain the difference between pool delegation and governance delegation before the user signs.

## 23.6 HTML for staking and governance delegation

```html
<section class="card">
  <h2>Staking and Governance Delegation</h2>
  <p>
    Delegate stake to a pool and voting power to a DRep. Your ada remains in your wallet.
  </p>

  <button id="connectStakeWalletBtn">Connect Wallet</button>

  <label>Stake Pool ID</label>
  <input id="poolId" placeholder="pool1..." />

  <label>DRep ID</label>
  <input id="drepId" placeholder="drep1..." />

  <button id="delegatePoolBtn">Delegate to Pool</button>
  <button id="delegateDrepBtn">Delegate Voting Power to DRep</button>
  <button id="delegateBothBtn">Register and Delegate to Pool + DRep</button>
  <button id="withdrawRewardsBtn">Withdraw Rewards</button>

  <pre id="stakingStatus"></pre>
</section>
```

## 23.7 Browser JavaScript for staking controls

```javascript
import {
  connectStakingWallet,
  delegateToPool,
  registerAndDelegateToPool,
  withdrawRewards
} from "./src/staking.js";
import {
  delegateVotingPowerToDRep,
  registerStakeAndDelegateToPoolAndDRep
} from "./src/drepDelegation.js";

const el = (id) => document.getElementById(id);

function show(value) {
  el("stakingStatus").textContent =
    typeof value === "string" ? value : JSON.stringify(value, null, 2);
}

el("connectStakeWalletBtn").addEventListener("click", async () => {
  try {
    show(await connectStakingWallet("eternl"));
  } catch (error) {
    show(error.message);
  }
});

el("delegatePoolBtn").addEventListener("click", async () => {
  try {
    const txHash = await delegateToPool(el("poolId").value.trim());
    show({ action: "delegateToPool", txHash });
  } catch (error) {
    show(error.message);
  }
});

el("delegateDrepBtn").addEventListener("click", async () => {
  try {
    const txHash = await delegateVotingPowerToDRep(el("drepId").value.trim());
    show({ action: "delegateVotingPowerToDRep", txHash });
  } catch (error) {
    show(error.message);
  }
});

el("delegateBothBtn").addEventListener("click", async () => {
  try {
    const txHash = await registerStakeAndDelegateToPoolAndDRep(
      el("poolId").value.trim(),
      el("drepId").value.trim()
    );
    show({ action: "registerStakeAndDelegateToPoolAndDRep", txHash });
  } catch (error) {
    show(error.message);
  }
});

el("withdrawRewardsBtn").addEventListener("click", async () => {
  try {
    const txHash = await withdrawRewards();
    show({ action: "withdrawRewards", txHash });
  } catch (error) {
    show(error.message);
  }
});
```

## 23.8 Practical staking safety notes

A staking dApp must not hide important choices. It should show the pool ID, pool ticker, pool website, fees, margin, pledge, and performance data. It should explain that delegation does not transfer ada. It should also explain that a user may choose a different DRep from the stake pool. A responsible South African training platform should teach learners to verify the pool and DRep before signing.

# 24. Extra Database Tables for Identity, Governance, and Staking

The blockchain is not a replacement for a database. The blockchain gives settlement and public proof. MySQL gives search, reports, dashboards, private records, customer support, and admin tools.

## 24.1 Identity credential table

```sql
CREATE TABLE identity_credentials (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  credential_hash CHAR(64) NOT NULL,
  issuer_pkh VARCHAR(120) NOT NULL,
  subject_pkh VARCHAR(120) NOT NULL,
  issuer_did VARCHAR(255) DEFAULT NULL,
  subject_did VARCHAR(255) DEFAULT NULL,
  tx_hash VARCHAR(120) NOT NULL,
  credential_json JSON DEFAULT NULL,
  status ENUM('active','revoked','expired') NOT NULL DEFAULT 'active',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_credential_hash (credential_hash)
);
```

## 24.2 Governance proposal table

```sql
CREATE TABLE governance_proposals (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  proposal_id VARCHAR(80) NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  proposer_pkh VARCHAR(120) NOT NULL,
  status ENUM('draft','open','closed','passed','rejected','cancelled')
    NOT NULL DEFAULT 'draft',
  opens_at DATETIME DEFAULT NULL,
  closes_at DATETIME DEFAULT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_proposal_id (proposal_id)
);
```

## 24.3 Governance votes table

```sql
CREATE TABLE governance_votes (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  proposal_id VARCHAR(80) NOT NULL,
  voter_pkh VARCHAR(120) NOT NULL,
  choice ENUM('yes','no','abstain') NOT NULL,
  weight_lovelace BIGINT UNSIGNED NOT NULL DEFAULT 0,
  tx_hash VARCHAR(120) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_vote_once (proposal_id, voter_pkh),
  KEY idx_proposal_choice (proposal_id, choice)
);
```

## 24.4 Staking activity table

```sql
CREATE TABLE staking_activity (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  wallet_address TEXT NOT NULL,
  reward_address VARCHAR(255) NOT NULL,
  pool_id VARCHAR(255) DEFAULT NULL,
  drep_id VARCHAR(255) DEFAULT NULL,
  action ENUM('register','delegate_pool','delegate_drep','delegate_pool_and_drep','withdraw_rewards')
    NOT NULL,
  tx_hash VARCHAR(120) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_reward_address (reward_address(120)),
  KEY idx_tx_hash (tx_hash)
);
```

## 24.5 PHP API for saving staking activity

```php
<?php
// api/save_staking_activity.php

declare(strict_types=1);
require_once __DIR__ . "/db.php";

try {
    $data = json_decode(file_get_contents("php://input"), true);

    if (!is_array($data)) {
        json_response(["ok" => false, "error" => "Invalid JSON"], 400);
    }

    $walletAddress = trim((string)($data["walletAddress"] ?? ""));
    $rewardAddress = trim((string)($data["rewardAddress"] ?? ""));
    $poolId = trim((string)($data["poolId"] ?? ""));
    $drepId = trim((string)($data["drepId"] ?? ""));
    $action = trim((string)($data["action"] ?? ""));
    $txHash = trim((string)($data["txHash"] ?? ""));

    $validActions = [
        'register',
        'delegate_pool',
        'delegate_drep',
        'delegate_pool_and_drep',
        'withdraw_rewards'
    ];

    if ($walletAddress === "" || $rewardAddress === "" || $action === "" || $txHash === "") {
        json_response(["ok" => false, "error" => "Missing fields"], 400);
    }

    if (!in_array($action, $validActions, true)) {
        json_response(["ok" => false, "error" => "Invalid action"], 400);
    }

    $pdo = db();
    $stmt = $pdo->prepare("\n        INSERT INTO staking_activity\n          (wallet_address, reward_address, pool_id, drep_id, action, tx_hash)\n        VALUES\n          (:wallet_address, :reward_address, :pool_id, :drep_id, :action, :tx_hash)\n    ");

    $stmt->execute([
        ":wallet_address" => $walletAddress,
        ":reward_address" => $rewardAddress,
        ":pool_id" => $poolId !== "" ? $poolId : null,
        ":drep_id" => $drepId !== "" ? $drepId : null,
        ":action" => $action,
        ":tx_hash" => $txHash,
    ]);

    json_response(["ok" => true, "txHash" => $txHash]);

} catch (Throwable $e) {
    json_response(["ok" => false, "error" => $e->getMessage()], 500);
}
```


# 25. Summary

Cardano consensus gives the network a decentralized way to agree on valid blocks. Native assets allow businesses to create tokens without writing token-management smart contracts. The EUTXO model makes Cardano smart contracts transaction-based and deterministic. Identity should be built with privacy and selective disclosure in mind. Governance allows the Cardano community to participate in protocol evolution. Smart contracts in Aiken and Haskell can support practical South African use cases such as escrow, credentials, cooperative voting, supplier payments, and training platforms.

The most important development lesson is this: the blockchain should settle value and prove important events, while the normal web application should still handle customer support, search, invoices, user profiles, file uploads, messages, and private data. This creates a practical hybrid system that is useful for real businesses.

# 26. References

1. [[Welcome to Cardano Docs | Cardano Docs](https://docs.cardano.org/)](https://docs.cardano.org)
1. [[Ouroboros overview - Cardano Docs](https://docs.cardano.org/about-cardano/learn/ouroboros-overview)](https://docs.cardano.org/about-cardano/learn/ouroboros-overview)
1. [[Proof of stake - Cardano Docs](https://docs.cardano.org/about-cardano/new-to-cardano/proof-of-stake)](https://docs.cardano.org/about-cardano/new-to-cardano/proof-of-stake)
1. [[Cardano keys | Cardano Docs](https://docs.cardano.org/about-cardano/learn/cardano-keys)](https://docs.cardano.org/about-cardano/learn/cardano-keys)
1. [[What is a cryptocurrency? - Cardano Docs](https://docs.cardano.org/about-cardano/new-to-cardano/what-is-a-cryptocurrency)](https://docs.cardano.org/about-cardano/new-to-cardano/what-is-a-cryptocurrency)
1. [[Native tokens - Cardano Docs](https://docs.cardano.org/developer-resources/native-tokens)](https://docs.cardano.org/developer-resources/native-tokens)
1. [[Cardano Supply Summary](https://cardano.org/insights/supply/summary)](https://cardano.org/insights/supply/summary)
1. [[Protection of Personal Information Act 4 of 2013 - South African Government](https://www.gov.za/documents/protection-personal-information-act)](https://www.gov.za/documents/protection-personal-information-act)
1. [[Joint Communication: Crypto assets for domestic payment purposes](https://www.resbank.co.za/content/dam/sarb/what-we-do/payments-and-settlements/regulation-oversight-and-supervision/designation-notices/280526%20Joint%20Communication_Crypto%20assets%20for%20domestic%20payment%20purposes.pdf)](https://www.resbank.co.za/content/dam/sarb/what-we-do/payments-and-settlements/regulation-oversight-and-supervision/designation-notices/280526%20Joint%20Communication_Crypto%20assets%20for%20domestic%20payment%20purposes.pdf)
1. [[Extended UTXO model - Cardano Docs](https://docs.cardano.org/about-cardano/learn/eutxo-explainer)](https://docs.cardano.org/about-cardano/learn/eutxo-explainer)
1. [[Transaction tutorials - Cardano Docs](https://docs.cardano.org/developer-resources/transaction-tutorials)](https://docs.cardano.org/developer-resources/transaction-tutorials)
1. [[Transaction costs and determinism - Cardano Docs](https://docs.cardano.org/about-cardano/learn/transaction-costs-determinism)](https://docs.cardano.org/about-cardano/learn/transaction-costs-determinism)
1. [[Cardano Enterprise Solutions and Real-World Use Cases | Cardano](https://cardano.org/use-cases)](https://cardano.org/use-cases)
1. [[Governance overview | Cardano Docs](https://docs.cardano.org/about-cardano/governance-overview)](https://docs.cardano.org/about-cardano/governance-overview)
1. [[Chang - Cardano Docs](https://docs.cardano.org/about-cardano/evolution/upgrades/chang)](https://docs.cardano.org/about-cardano/evolution/upgrades/chang)
1. [[Plutus - Cardano Docs](https://docs.cardano.org/developer-resources/smart-contracts/plutus)](https://docs.cardano.org/developer-resources/smart-contracts/plutus)
1. [[Aiken - Cardano Docs](https://docs.cardano.org/developer-resources/smart-contracts/aiken)](https://docs.cardano.org/developer-resources/smart-contracts/aiken)
1. [[CIP-30 | Cardano dApp-Wallet Web Bridge](https://cips.cardano.org/cip/CIP-30)](https://cips.cardano.org/cip/CIP-30)
1. [[Welcome | Lucid Evolution](https://anastasia-labs.github.io/lucid-evolution)](https://anastasia-labs.github.io/lucid-evolution)
1. [[Blockfrost Open API Documentation](https://docs.blockfrost.io/)](https://docs.blockfrost.io)
1. [[Aiken | Validators](https://aiken-lang.org/language-tour/validators)](https://aiken-lang.org/language-tour/validators)
1. [[Aiken | Hello, World!](https://aiken-lang.org/example--hello-world/basics)](https://aiken-lang.org/example--hello-world/basics)
1. [[Cryptocurrency Regulation in South Africa](https://www.michalsons.com/blog/cryptocurrency-regulation-in-south-africa/79721)](https://www.michalsons.com/blog/cryptocurrency-regulation-in-south-africa/79721)
1. [[Plutus Haskell Training Coxygen Haskell & EBU](https://coxygen.co/universities)](https://coxygen.co/universities)
1. [[Zonke: Decentralized Students Jobs Practicals Platform](https://coxygen.co/universities/zonke)](https://coxygen.co/universities/zonke)
1. [[W3C Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0)](https://www.w3.org/TR/vc-data-model-2.0)
1. [[W3C Decentralized Identifiers DID v1.1](https://www.w3.org/TR/did-1.1)](https://www.w3.org/TR/did-1.1)
1. [[Cardano Docs - Delegation](https://docs.cardano.org/about-cardano/learn/delegation)](https://docs.cardano.org/about-cardano/learn/delegation)
1. [[Lucid Evolution - Governance](https://anastasia-labs.github.io/lucid-evolution/documentation/deep-dives/governance)](https://anastasia-labs.github.io/lucid-evolution/documentation/deep-dives/governance)
1. [[Lucid Evolution - Register Stake and Delegation](https://anastasia-labs.github.io/lucid-evolution/documentation/deep-dives/register-stake)](https://anastasia-labs.github.io/lucid-evolution/documentation/deep-dives/register-stake)
1. [[Cardano Developer Portal - Vote Delegation](https://developers.cardano.org/docs/get-started/client-sdks/typescript/evolution-sdk/governance/vote-delegation)](https://developers.cardano.org/docs/get-started/client-sdks/typescript/evolution-sdk/governance/vote-delegation)
1. [[Cardano Docs - Governance Overview](https://docs.cardano.org/about-cardano/governance-overview)](https://docs.cardano.org/about-cardano/governance-overview)
1. [[Aiken Language Tour - Validators](https://aiken-lang.org/language-tour/validators)](https://aiken-lang.org/language-tour/validators)
1. [[Cardano Docs - Stake Pool Keys and Certificates](https://docs.cardano.org/stake-pool-operators/creating-keys-and-certificates)](https://docs.cardano.org/stake-pool-operators/creating-keys-and-certificates)
1. [[CIP-1694 On-chain Governance](https://github.com/cardano-foundation/CIPs/blob/master/CIP-1694/README.md)](https://github.com/cardano-foundation/CIPs/blob/master/CIP-1694/README.md)
1. [[Formal Methods](https://en.wikipedia.org/wiki/Formal_methods)](https://en.wikipedia.org/wiki/Formal_methods)
