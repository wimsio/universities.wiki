<img  alt="Pasted image (3)" src="https://github.com/user-attachments/assets/392c122f-3797-49ec-90a6-890f086f0684" />

- Title: "Coxy ZK Basics for High School"
- Subtitle: "Midnight for Kids — ZK, Lattice Cryptography, Post-Quantum Security, Cardano and Midnight"
- Author: "Bernard Sibanda"
- Date: "December 2026"
- Lang: en
- Rights: "Copyright © 2026 Bernard Sibanda and Coxygen Global Pty Ltd. Licensed under the MIT License."
- Keywords: [zero-knowledge, ZK, cryptography, lattice, post-quantum, mathematics, high-school, Midnight, Cardano, blockchain, education]

# Coxy ZK Basics for High School

**Midnight for Kids**  
*Zero-knowledge proofs, lattice mathematics, post-quantum security and privacy for young learners*  
**December 2026**

**Author:** Bernard Sibanda  
**Company:** Coxygen Global Pty Ltd  
**Learning series:** High School Ada Lovelace — Mathematics and Computing  \
**Theme:** Cardano & Midnight Technologies - Security & Privacy  \
**License:** MIT License  
**Audience:** High school students (roughly Grades 9–12), teachers, clubs and curious beginners.

> **A promise to learners.** You do not need to know advanced cryptography to begin. We will use school maths—remainders, powers, algebra and probability—before exploring the more advanced ideas of lattice cryptography, post-quantum security and privacy-aware blockchains. The small numbers in the exercises are **not secure for real-world use**.

**About this learning guide.** This independently written educational summary is inspired by zkSecurity's article *10 Must-Read Papers That Shaped Modern Zero-Knowledge Proofs* (12 November 2024) and Midnight's official documentation. It also draws on NIST standards, EMVCo, Cardano and Bitcoin documentation as listed in Section 27. It is not an official publication of zkSecurity or Midnight. The cited papers and external materials retain their own rights.

**Course route:** Foundations (1-10); Midnight and Cardano privacy (11-12); history, banks and blockchains (13-15); quantum and lattice mathematics (16-20); security integration (21); activities, assessment, terms and sources (22-28).

<img alt="Pasted image (2)" src="https://github.com/user-attachments/assets/5fdf2250-456a-46d9-8c26-9a4062b3dbc7" />

**Learning-series theme:** **High School Ada Lovelace - Mathematics and Computing**. **Cardano & Midnight Technologies - Security & Privacy**.

## Table of contents

- [1. ZK in one minute](#sec1)
- [2. The three rules of a ZK proof](#sec2)
- [3. Maths toolbox](#sec3)
- [4. A toy identification proof](#sec4)
- [5. From equations to circuits](#sec5)
- [6. Hashes and Merkle trees](#sec6)
- [7. Polynomial tricks](#sec7)
- [8. Sum-check and big computations](#sec8)
- [9. Ten landmark ZK papers](#sec9)
- [10. SNARKs STARKs recursion and zkVMs](#sec10)
- [11. Midnight for Kids](#sec11)
- [12. Cardano & Midnight Technologies - Security & Privacy](#sec12)
- [13. A Short History of Cryptography: From Ciphers to Digital Money](#sec13)
- [14. Cryptography in Banks and Card Payments Today](#sec14)
- [15. Cryptography in Blockchain: Bitcoin, Cardano and Midnight](#sec15)
- [16. Quantum Computers: Why Some Cryptography Must Change](#sec16)
- [17. Lattice Cryptography: Start With Graph Paper](#sec17)
- [18. Learning With Errors (LWE): Why Tiny Noise Matters](#sec18)
- [19. From Lattices to ML-KEM and ML-DSA](#sec19)
- [20. Post-Quantum Standards and Safe Migration](#sec20)
- [21. ZK + Lattices + Midnight: What Is Protected?](#sec21)
- [22. Classroom activities and projects](#sec22)
- [23. Security privacy and honest claims](#sec23)
- [24. Knowledge check](#sec24)
- [25. Answers and explanations](#sec25)
- [26. Glossary of terms](#sec26)
- [27. References and further reading](#sec27)
- [28. MIT License](#sec28)



<a name="sec1"></a>

# 1. ZK in one minute

**Zero-knowledge (ZK)** is a way to prove a claim without sharing the private information behind it.

Imagine a learner must prove, "I know the password," but must not say the password. The learner is the **prover**. The person checking is the **verifier**. The prover sends a **proof**, not the password.

```text
PROVER (knows a secret)      VERIFIER (checks a claim)
          |                             ^
          + mathematical proof +
          |                             |
          + secret stays private -+
```

Other examples: prove that you qualify for a school activity without publishing your birthday, or demonstrate that a calculation is correct without sharing every intermediate value.

> **Think about it.** A locked door shows that you have a key when it opens, but the door alone is not a formal ZK proof. A genuine zero-knowledge protocol needs carefully designed mathematics and security guarantees.

**Words to learn:** *statement* means the claim being proved; *witness* means secret evidence that makes the claim true; and *proof* means what the verifier receives.

<a name="sec2"></a>

# 2. The three rules of a ZK proof

A good zero-knowledge proof system has three essential qualities.

| Rule | Student-friendly meaning | Simple test |
|:--|:--|:--|
| **Completeness** | An honest prover with a true claim should pass. | A learner who really knows the secret is accepted. |
| **Soundness** | A dishonest prover should almost never convince the verifier of a false claim. | Guessing should not reliably work. |
| **Zero-knowledge** | The proof should not reveal extra private information beyond the allowed claim. | The verifier learns "valid," not the password. |

In computer science, we often describe a proof with a public input $x$, a private witness $w$, and a relation $R$:

$$R(x,w)=1$$

This reads: "The public claim $x$ has a valid secret witness $w$." A ZK system should allow verification without handing $w$ to the verifier.

**Important distinction:** a proof can establish that a computation was correct without protecting privacy. We only call it zero-knowledge when it also meets the privacy property.

<a name="sec3"></a>

# 3. Maths toolbox

## 3.1 Remainders: modular arithmetic

When $17$ is divided by $5$, the quotient is $3$ and the remainder is $2$:

$$17=3\times5+2,\qquad17\bmod5=2.$$

In cryptography, we often care about **remainders** instead of the original large number. For example:

$$7^2=49,\qquad49\bmod11=5.$$

We write the same remainder relationship as:

$$7^2\equiv5\pmod{11}.$$

The symbol $\equiv$ means "has the same remainder" (with the stated modulus).

**Try it:** calculate $23\bmod7$ and $5^2\bmod11$ before checking the answers in Section 25.

## 3.2 Powers and secret numbers

Suppose $x^2=49$. Both $x=7$ and $x=-7$ work. The equation tells us a **condition**, not necessarily a unique secret. A ZK proof can demonstrate knowledge of a solution without disclosing which valid solution the prover uses.

## 3.3 Probability and repeated checks

Suppose a cheater has a $1/2$ chance of passing one random challenge. If ten challenges are independent, the probability of passing them all is:

$$P(\text{all 10 passes})=\left(\frac12\right)^{10}=\frac1{1024}\approx0.098\%.$$

This is the intuition behind *challenge-response* protocols. Real security depends on the precise design and assumptions, not simply on repeating any question.

## 3.4 Polynomials

A polynomial is an expression such as:

$$f(x)=x^2+2x+1=(x+1)^2.$$

At $x=3$, the result is $f(3)=16$. Modern ZK systems frequently transform computations into polynomial identities that can be checked efficiently.

## 3.5 Summation notation

The symbol $\sum$ means "add the listed values." For example:

$$\sum_{i=1}^{4}i=1+2+3+4=10.$$

**Maths checkpoint:** If you understand remainders, powers, probability, polynomials and sums, you have the foundation for the rest of this guide.

<a name="sec4"></a>

# 4. A toy identification proof

Fiat and Shamir helped show how mathematical challenges could be used to identify someone without handing over their secret [R2]. This **small-number classroom demonstration** illustrates the idea; it is not a secure implementation or the full historical protocol.

**Alice's secret:** $s=3$.  **Public modulus:** $p=11$.  **Public value:**

$$v=s^2\bmod p=3^2\bmod11=9.$$

**Step 1 — Make a commitment.** Alice secretly chooses $r=4$ and sends:

$$t=r^2\bmod11=16\bmod11=5.$$

**Step 2 — Receive a random challenge.** Bob chooses a bit $e\in\{0,1\}$. Suppose he sends $e=1$.

**Step 3 — Respond.** Alice computes:

$$z=r\,s^e\bmod11=4\times3\bmod11=1.$$

**Step 4 — Verify.** Bob checks the equation:

$$z^2\equiv t\,v^e\pmod{11}.$$

For this round, the left side is $1^2\bmod11=1$; the right side is $5\times9\bmod11=1$. The values match, so Bob accepts this **one round**. If Bob had sent $e=0$, Alice could have answered $z=4$; then $4^2\bmod11=5$ matches $t$.

| Sent publicly | Kept secret |
|:--|:--|
| $p=11$, $v=9$, $t=5$, challenge $e=1$, response $z=1$ | The private value $s=3$ and the fresh randomness $r=4$ before the response |

> **Do not mistake this for real encryption.** With only eleven possible remainders, anyone can try candidate secrets. Secure protocols use carefully designed large parameters, unpredictable challenges, fresh randomness and formal analysis. A single successful round is never proof of perfect security.

<a name="sec5"></a>

# 5. From equations to circuits

A computer program can be split into small arithmetic operations that a proof system can check.

Consider the claim that the prover knows an $x$ satisfying:

$$x^2+3x+2=30.$$

Choose $x=4$. Break the calculation into steps:

| Gate | Calculation | Result |
|:--|:--|--:|
| 1 | $a=x\times x$ | 16 |
| 2 | $b=3\times x$ | 12 |
| 3 | $c=a+b$ | 28 |
| 4 | $c+2=30$ | True |

Many systems represent such relations through multiplication-style constraints:

$$A\times B=C.$$

The private solution and intermediate values are called a **witness**. The public statement includes the circuit/rules and the expected result.

In cryptographic circuits, arithmetic usually happens in a **finite field**, such as remainders modulo a large prime. The real statement may therefore look like:

$$x^2+3x+2\equiv30\pmod{101}.$$

To enforce ordinary age, money or integer limits, programmers may also need **range constraints**. "Equals modulo 101" is not always the same as "equals as an ordinary integer."

**Teacher's question:** Find the other integer solution. (See Section 25.)

<a name="sec6"></a>

# 6. Hashes and Merkle trees

A **cryptographic hash** turns data into a digital fingerprint. A well-designed hash makes it difficult to find different inputs with the same fingerprint.

A **Merkle tree** combines many hashes into a single **root hash**. Someone can then prove that one item belongs to the original data by supplying the hashes along a short path.

```text
                  ROOT HASH
                 /         \
             HASH A       HASH B
             /   \        /   \
           H1     H2     H3    H4
           |      |      |     |
         Data1  Data2  Data3 Data4
```

For a balanced binary tree with $N=1024$ leaves, the path has approximately:

$$\log_2(1024)=10\text{ levels}.$$

So a membership check can use around ten sibling hashes rather than all 1,024 original items.

**Crucial nuance:** a normal Merkle membership proof is not automatically zero-knowledge: it can expose which item is being checked. Merkle commitments can, however, be useful building blocks inside ZK protocols [R4].

<a name="sec7"></a>

# 7. Polynomial tricks

Suppose two polynomials are claimed to be equal:

$$f(x)=x^2+2x+1,\qquad g(x)=(x+1)^2.$$

They are equal at every $x$. But verifying enormous polynomials term by term can be costly. A technique used in cryptography is to check equality at a randomly selected point $r$:

$$f(r)\stackrel{?}{=}g(r).$$

For **distinct univariate polynomials** with degree at most $d$ over a field containing $p$ elements, they can agree at no more than $d$ points. So, if the polynomials are fixed before the challenge and $r$ is selected uniformly:

$$P(\text{false match})\leq\frac{d}{p}.$$

**Example:** if $d=2$ and $p=101$, the upper bound is $2/101\approx1.98\%$.

> **Why commitments matter.** If a dishonest prover could change the polynomial after seeing $r$, the random check would lose its meaning. Real protocols bind the prover to data before challenges and combine several checks.

PLONK uses polynomial-based techniques to verify circuits and arrangements of values [R7]. STARKs combine polynomial testing with hashes and error-correcting-code ideas [R8].

<a name="sec8"></a>

# 8. Sum-check and big computations

Imagine checking a sum over many combinations of 0s and 1s. Let:

$$g(x,y)=x+2y+1,\qquad x,y\in\{0,1\}.$$

| $x$ | $y$ | $g(x,y)$ |
|:--:|:--:|--:|
| 0 | 0 | 1 |
| 0 | 1 | 3 |
| 1 | 0 | 2 |
| 1 | 1 | 4 |

The total is:

$$H=\sum_{x\in\{0,1\}}\sum_{y\in\{0,1\}}g(x,y)=10.$$

Now imagine **30** binary variables. The number of combinations is:

$$2^{30}=1,073,741,824.$$

The **sum-check protocol** lets a prover and verifier reduce certain claims about huge polynomial sums to a series of smaller, random checks. The **GKR protocol** builds on ideas like sum-check to verify layered arithmetic circuits efficiently [R5].

**What to remember:** the verifier need not repeat a billion separate additions when the computation has the right mathematical structure.

<a name="sec9"></a>

# 9. Ten landmark ZK papers

This timeline follows the ten selections in zkSecurity's historical guide [R0]. The years identify the versions or publication dates used by that guide; some papers also circulated earlier or appeared later in proceedings.

| No. | Research milestone | High-school takeaway |
|:--:|:--|:--|
| **1** | **Origins** — Goldwasser, Micali & Rackoff (1985) [R1] | Define what it means to prove something while revealing no extra knowledge. |
| **2** | **Identification** — Fiat & Shamir (1986) [R2] | Respond to random challenges without saying a secret; hashing can replace interactive challenges in suitable settings. |
| **3** | **General statements** — Goldreich, Micali & Wigderson (1987) [R3] | Use hidden three-color graph solutions to illustrate ZK for a broad family of efficiently checkable problems. |
| **4** | **Short verification** — Micali (2000) [R4] | Check tiny pieces of a very large proof using commitments and Merkle paths. |
| **5** | **GKR** — Goldwasser, Kalai & Rothblum (2015) [R5] | Check a large layered calculation using more efficient interactive reasoning. |
| **6** | **Quadratic span programs** — Gennaro, Gentry, Parno & Raykova (2013) [R6] | Translate circuits into polynomial relations for practical small proofs. |
| **7** | **PLONK** — Gabizon, Williamson & Ciobotaru (2019) [R7] | Reusable polynomial arguments and checks that values have been permuted correctly. |
| **8** | **STARKs** — Ben-Sasson, Bentov, Horesh & Riabzev (2018) [R8] | Transparent, scalable proof checking with hashes and polynomial tests. |
| **9** | **Recursion** — Valiant (2008) [R9] | Combine proofs so a later proof attests to earlier computation steps. |
| **10** | **zkVMs** — Ben-Sasson, Chiesa, Tromer & Virza (2014) [R10] | Prove execution of programs on a virtual computer rather than writing every low-level circuit by hand. |

## 9.1 A graph-coloring thought experiment

Draw three vertices $A$, $B$, $C$ as a triangle and give each a different color. Imagine **hiding** the coloring, then showing only the colors at a randomly chosen edge. Shuffle color names each round. This illustrates the graph three-coloring ZK idea [R3].

## 9.2 From theory to useful systems

The history moves from **"What is a ZK proof?"** to **"Can anyone check large computations cheaply?"** and then **"Can developers prove the behavior of ordinary programs?"** The ten papers are milestones, not the only contributions to the field.

<a name="sec10"></a>

# 10. SNARKs STARKs recursion and zkVMs

These names describe different kinds of proof systems or ways to use them.

| Term | Friendly meaning | Key caution |
|:--|:--|:--|
| **zk-SNARK** | A compact, non-interactive proof that also preserves privacy. | Setup and cryptographic assumptions depend on the specific system. |
| **STARK** | A scalable, transparent proof family using polynomial tests and hashes. | The base proof may show correctness without hiding secrets; ZK requires privacy features. |
| **Recursive proof** | A proof that checks earlier proofs. | Combining proofs does not automatically preserve security or privacy. |
| **zkVM** | A virtual computer that produces proofs about program execution. | Public inputs and outputs can still reveal information. |

One useful example of recursion is the repeated update:

$$S_0=2,\qquad S_{n+1}=S_n+3.$$

The states are $2,5,8,11,14,\ldots$. A recursive proving system aims to keep evidence about a long sequence manageable rather than independently publishing every proof.

**There is no universal winner.** Choice depends on prover cost, verifier cost, proof size, setup requirements, compatibility and what data must stay private.

<a name="sec11"></a>

# 11. Midnight for Kids

**Midnight** combines public smart-contract rules with confidential data. ZK proofs and **selective disclosure** help verify permitted claims without sharing everything [M1, M2].

## 11.1 The school-club example

A school club has a minimum age requirement. A student wants to prove eligibility without publishing their date of birth. The mathematical claim is:

$$\text{age}\geq18.$$

But a trustworthy application needs more than this inequality: a credible issuer must certify the date or age, the proof must be bound to that credential, and the program must evaluate the current date and the club's rule correctly.

**Public answer:** "Eligible: yes."  **Private information:** date of birth, full identity and other credential details. Some data may still be revealed if the application chooses to disclose it.

## 11.2 What is private and what is public?

| Private or local data | Public or verifiable data |
|:--|:--|
| A student's confidential credential and private inputs | The application's published eligibility rule |
| The private witness used to make a proof | The submitted proof and permitted public outputs |
| Secret values kept on the user's device | Public blockchain state, commitments and visible transaction metadata |

Midnight documentation describes a model with public on-chain state and private local state, using proofs to connect them [M2, M3]. **Privacy is selective, not magical invisibility.**

## 11.3 Compact and the privacy workflow

Midnight smart contracts use **Compact**, a programming language that can compile contract logic into ZK circuits [M1]. A simple conceptual workflow is:

```text
1. Define a rule (example: eligible = age >= 18)
2. Decide which inputs must remain private
3. Obtain a trustworthy credential or private witness
4. Generate a proof using the compiled circuit
5. Verify the proof and apply the allowed public result
```

This is **pseudocode for learning**, not deployable Compact code.

## 11.4 Three ideas for helpful Midnight applications

1. **Private eligibility:** prove a qualifying attribute without posting the whole credential.
2. **Private classroom achievement:** prove that a signed certificate meets a rule without publishing the student's entire transcript.
3. **Fair contest entry:** prove an entrant meets a verified condition while minimizing personally identifiable data collected by the organizer.

Every real system also needs careful authorization, data protection, anti-replay protections, abuse prevention and appropriate human oversight. A proof does not check whether its *original input data was honest* unless the circuit validates a trustworthy source.

<a name="sec12"></a>

# 12. Cardano & Midnight Technologies - Security & Privacy

## 12.1 A problem with ordinary public blockchains

A public blockchain is useful because independent computers can check the same rules. However, **publicly verifiable** does not mean **private**. Depending on the network, transaction amounts, addresses, contract data and activity patterns may be visible or traceable. A blockchain address is usually a pseudonym, not a guarantee of anonymity.

Consider a family paying a school fee. They want the school to confirm payment, but they do not want everyone on the internet to learn the family's finances. This is a **data-minimization problem**.

| Question | Conventional public-ledger approach | Privacy-aware design using Midnight |
|:--|:--|:--|
| Can rules be checked? | Yes, through public transaction validation. | Yes, using public rules and ZK verification. |
| Must all underlying details be public? | Some transaction and contract details commonly are public. | Applications can keep designated inputs private and prove permitted claims. |
| Can the school see the permitted result? | Yes, usually with transaction details. | Yes, if the application selectively discloses the result. |
| Are fraud and bad credentials automatically prevented? | No. Extra controls are required. | No. Extra controls are still required. |

## 12.2 What Cardano and Midnight contribute

**Cardano** is a public, programmable blockchain with signatures, hashing, consensus and an extended UTXO (EUTXO) transaction model [C1, C2]. It is designed so independent parties can verify ledger updates. Its native public transactions do not magically hide their values or their history.

**Midnight** is a **separate data-protection blockchain in the Cardano ecosystem**, designed for applications that combine **public verification** with **confidential information**. The Midnight documentation describes locally held private state, on-chain public state, ZK proofs and selective disclosure [M1-M4, M5]. It does not make every transaction on Cardano private merely because the networks are connected.

The basic idea can be written as a relation:

$$\mathrm{Check}(\text{public rule},\ \text{secret data})=\text{true}.$$

A well-designed ZK proof lets the verifier learn that **the rule passed**, without being given the secret data.

## 12.3 Midnight's two-state learning model

1. **Private or local information:** a credential, account secret or private application state held under the user's control.
2. **Public information:** commitments, proof-verification data, contract state and explicitly disclosed outputs recorded on-chain.
3. **The bridge:** a proof ties the public claim to the private witness without disclosing that witness.

```text
USER'S DEVICE                         MIDNIGHT NETWORK
Private credential                    Public rule / contract
Private witness  -->   Proof and allowed public output
Local computation                     Validators check proof
        (the witness is not sent as a public input)
```

The diagram is **conceptual**, not a description of every software component. In practice, wallet software, local storage, service providers, proving systems and app permissions all affect privacy.

## 12.4 Example: proving a scholarship requirement

Suppose a scholarship asks a learner to show that a test result is at least $70$ out of $100$. The learner's score is $83$. The public rule is:

$$70\leq\text{score}\leq100.$$

A private witness could contain the score and a properly signed result from a trusted school. The public output could be just **"Qualifies: yes"**. The proof must also establish that the score was issued by an approved school, the credential is genuine and the applicant is authorized to use it.

**What is gained?** The scholarship committee can check eligibility without receiving a detailed transcript. **What is not guaranteed?** A ZK proof does not establish that an untrusted school's original mark was honest or that the issuer was authorized.

## 12.5 Selective disclosure, compliance and the remaining risks

Selective disclosure means **revealing only what a specific task genuinely needs**. For example, a bank might need to know that a customer passed a permitted eligibility check without receiving the customer's full academic record. Compliance is still a matter of law, identity controls, auditing and organizational processes; ZK alone does not supply legal compliance.

| Privacy risk | Required question for the designer |
|:--|:--|
| Addresses, timing or network metadata | What can an observer still infer? |
| False or stolen credentials | Who issued and signed the original claim? |
| Reuse of an old proof | Is the proof bound to this request, user and time? |
| Lost local private data | Is there a safe, tested backup and recovery plan? |
| Unintended disclosure | Are public outputs and logs limited to what is necessary? |
| Changing network features | Is the feature actually enabled and tested on this network? |

**As of the November 2026 Midnight node documentation**, Midnight was operating with permissioned block production, and the Cardano-to-Midnight bridge was not to be treated as enabled on Mainnet [M6]. Do not promise users that an unverified network feature is already operational.

> **Important:** Midnight uses ZK techniques for privacy. That is **not** the same as proving the entire network, wallet or signature stack is post-quantum secure. We revisit this in Section 21.

<a name="sec13"></a>

# 13. A Short History of Cryptography: From Ciphers to Digital Money

Cryptography means using mathematics and carefully managed keys to protect information or verify claims. People have used ciphers for centuries. Modern electronic banking relies on much stronger mathematical methods.

| Period | Landmark | What high-school students should learn |
|:--|:--|:--|
| Ancient world | Substitution ciphers, such as Caesar shifts | A message can be transformed using a rule. These are easy to break today. |
| 1940s | Modern cryptanalysis and wartime codebreaking | Security depends on mathematics, engineering and secrecy of keys, not secrecy of the algorithm. |
| 1970s | DES and computerized financial cryptography | Shared-secret encryption becomes central to digital information systems. |
| 1976 | Diffie-Hellman key agreement | Two parties can establish a shared secret over an open channel under mathematical assumptions. |
| 1977-1978 | RSA public-key cryptography | Public keys can be used for certain encryption or signature designs. |
| 1980s-1990s | Elliptic-curve cryptography (ECC), digital signatures and secure web protocols | Smaller keys can provide strong public-key security; protocols protect connections. |
| 1990s-2000s | EMV payment cards and online banking | Cryptograms, authentication and hardware protections reduce payment fraud. |
| 2001 | AES standardized by NIST | Efficient symmetric encryption protects data in many systems [B1]. |
| 2009 onward | Bitcoin and then programmable blockchains | Hashes and signatures support decentralized verification of transactions. |
| 2024-2026 | First NIST PQC standards and migration guidance | Standardized quantum-resistant options begin to enter real security planning [P1-P4]. |

## 13.1 A simple historical cipher

A Caesar cipher changes letters using a fixed shift. If $A=0$, $B=1$ and $Z=25$, a shift of three is:

$$E(x)=(x+3)\bmod26.$$

For $x=0$ (the letter A), $E(0)=3$ (the letter D). To undo the shift:

$$D(y)=(y-3)\bmod26.$$

**Classroom exercise:** Encrypt `MATH` by shifting each letter three places forward. **Answer (Section 25):** `PDWK`.

Modern encryption is far more sophisticated. The Caesar cipher teaches a transformation and a key, **not** modern security.

## 13.2 Four jobs that cryptography performs

| Job | Plain-language meaning | Example |
|:--|:--|:--|
| **Confidentiality** | Keep the contents secret. | Encrypted bank connection. |
| **Integrity** | Detect changed data. | A tamper-detection code. |
| **Authentication** | Verify an entity or message origin. | Bank server authentication. |
| **Authorization** | Decide who is permitted to act. | Account permissions and payment approval. |

**Privacy** is wider than encryption: even an encrypted message may reveal **who talked to whom, when and how often**. ZK can sometimes reduce what a verifier needs to learn.

<a name="sec14"></a>

# 14. Cryptography in Banks and Card Payments Today

Banks do not depend on one algorithm. They use several layers because different threats need different protections [B1-B4]. The exact systems vary by institution and country.

## 14.1 Encryption: the same key or different keys?

**Symmetric encryption** means the sender and receiver use the same secret key. AES is an example. A teaching diagram is:

$$C=E_K(M),\qquad M=D_K(C),$$

where $M$ is the message, $K$ the secret key and $C$ the encrypted message. This is *notation*, not a complete AES formula.

**Public-key cryptography** uses a related **public key** and **private key**. Typical systems use public-key methods to establish keys or check signatures, then symmetric encryption for bulk data. RSA and ECC have historically performed some public-key jobs, but their security assumptions are threatened by sufficiently capable quantum computers.

## 14.2 What happens during an online bank login?

A simplified secure connection uses the following layers:

1. **TLS** protects traffic between a customer's device and the bank's service. The bank proves control of its service identity using certificates and cryptographic authentication.
2. A **key-establishment** method helps both endpoints agree on traffic keys.
3. **Authenticated encryption** protects transaction data and detects tampering while in transit.
4. A **login factor**, access policy and transaction checks decide whether the customer is allowed to act.
5. **Audit logs, fraud detection and key management** help the institution identify abnormal activity.

TLS protects data **in transit**, not necessarily the records displayed on the bank server or everything revealed by the user's device. Bank systems also need endpoint security, access controls and retention policies.

## 14.3 Why bank cards use one-time cryptograms

EMV chip cards can generate a transaction-specific cryptogram. This makes copying only old transaction data less useful for creating a fraudulent transaction [B3]. The cryptogram is not the cardholder's PIN, and a payment terminal does not simply encrypt a PIN with the Caesar cipher.

```text
Card and terminal -> transaction-specific cryptogram
Issuer/bank       -> checks cryptographic evidence and risk rules
Result            -> authorized or declined payment
```

**Hardware security modules (HSMs)** are specialized systems banks can use to protect high-value cryptographic keys and perform sensitive operations. PCI DSS describes requirements for protecting account data and strong cryptography in transmission [B2].

## 14.4 Where ZK might add something

A ZK-based system **could** establish that an account meets a permitted threshold without giving every intermediary the complete statement of assets. But it would **not** replace the bank's duties to know customers, prevent fraud, obtain consent or retain legally required evidence. Design the rules and authorized disclosures first; choose a proof system second.

<a name="sec15"></a>

# 15. Cryptography in Blockchain: Bitcoin, Cardano and Midnight

## 15.1 Three different tools

**Hashing** makes a fingerprint of data. **Digital signatures** show that the holder of a signing key authorized a message. **Encryption** hides a message from unauthorized readers. **Zero-knowledge proofs** can prove a defined claim without revealing designated secret inputs. These are related, but they do different jobs.

| Network or system | Examples of relevant cryptography | What it does **not** automatically guarantee |
|:--|:--|:--|
| Bitcoin | SHA-256 hashing; secp256k1 signatures (ECDSA and, for Taproot, Schnorr) | Confidential balances or untraceable transactions. |
| Cardano | Blake2b hashing; Ed25519 signatures; EUTXO validation | Automatic secrecy of public transaction history. |
| Midnight | Public validation, local private state and ZK proof verification | That every app discloses nothing, or that the entire system is PQ secure. |

Bitcoin's developer documentation explains secp256k1/ECDSA in ordinary transaction signing [C3]. Cardano's developer material explains Ed25519 and Blake2b [C1, C2]. Midnight's official concepts explain selective disclosure and public/private state [M2-M4].

## 15.2 Why a digital signature is different from encryption

A conceptual signing process is:

$$\sigma=\mathrm{Sign}(sk,m),$$
$$\mathrm{Verify}(pk,m,\sigma)=\text{true},$$

where $sk$ is the private signing key, $pk$ the public verification key, $m$ the transaction message and $\sigma$ its signature.

Anyone with the public key can verify a signature. **Verification does not require the bank or blockchain validator to know the signing key.** This is an important security property, but it is **not** automatically a ZK proof about a private salary or a private date of birth.

## 15.3 The public-ledger privacy challenge

Suppose Alice sends a public blockchain payment to a school. Observers may see addresses, amounts and movement between outputs even if they do not immediately know which address belongs to Alice. Linking those records to real people can happen through exchanges, invoices, timing or public announcements.

A Midnight app can instead be designed to publish a result or cryptographic commitment while keeping the **underlying witness** local. Whether amounts, identities or particular transfers are concealed depends on the exact transaction type and application design, not the words "privacy blockchain" alone.

## 15.4 A classroom comparison

**Scenario:** A scholarship office wants to check that a family paid school fees.

- **Ordinary public-payment approach:** show a public transaction reference, which may expose more payment metadata than the office needs.
- **Privacy-preserving design goal:** prove that a properly authenticated payment meets the required condition and show only the permitted result.
- **Essential checks:** who certifies the payment, whether it is final, whether the claim has already been used and how disputes are handled.

A correct cryptographic proof checks a specified program. It does not make a false payment receipt true.

<a name="sec16"></a>

# 16. Quantum Computers: Why Some Cryptography Must Change

A classical computer handles ordinary bits, each taking a value $0$ or $1$. Quantum computation uses **qubits**, which have mathematical states that can be combined and measured. This does **not** mean a quantum computer instantly tries every password and reads every answer.

## 16.1 Two algorithms worth remembering

**Shor's algorithm:** A sufficiently powerful and fault-tolerant quantum computer could efficiently solve the mathematical problems behind widely used RSA and elliptic-curve cryptography. This threatens certain **public-key encryption, key agreement and digital signatures**.

**Grover's algorithm:** Provides a mathematical square-root speedup for some unstructured search problems. This affects how cryptographers assess brute-force resistance of symmetric keys and hashes, but does not mean AES is simply broken. The costs of a realistic attack are more complicated than one textbook equation.

For a search space of size $N$, the simplified comparison is:

$$\text{classical search}:\ O(N),\qquad\text{Grover-style search}:\ O(\sqrt N).$$

If $N=2^{128}$, its square root is $2^{64}$. **This is an illustration of a query-complexity bound**, not a claim that an actual machine can break AES-128 today.

## 16.2 What post-quantum means

**Post-quantum cryptography (PQC)** is cryptography designed to run on **ordinary computers** while resisting the best currently known attacks from both classical and quantum computers.

It is not the same as **quantum cryptography**, which may use physical quantum systems. And it is not the same as **zero knowledge**, whose main goal is proving without unnecessary disclosure.

## 16.3 Why upgrade before a quantum attack becomes practical?

An adversary might copy encrypted traffic now, store it for years and try to decrypt it in the future. This is called **harvest now, decrypt later**. Long-lived secrets need special attention. NIST published final transition guidance in October 2026 [P4].

> **Status in December 2026:** Quantum computers have not been publicly demonstrated to break deployed, properly configured RSA or ECC at the scales used by secure financial systems. Planning for future risk is still prudent. No algorithm is promised to remain secure forever.

<a name="sec17"></a>

# 17. Lattice Cryptography: Start With Graph Paper

A **mathematical lattice** is a repeating arrangement of points made by combining some starting vectors using whole-number multipliers. It looks like a grid, but the grid may be slanted.

## 17.1 Coordinates and vectors

A vector $(x,y)$ describes movement $x$ steps horizontally and $y$ steps vertically. For example:

$$\mathbf{a}=(2,1),\qquad \mathbf{b}=(3,4).$$

Their **dot product** is:

$$\mathbf{a}\cdot\mathbf{b}=2(3)+1(4)=10.$$

The **length** of $(3,2)$ is found using Pythagoras:

$$\|(3,2)\|=\sqrt{3^2+2^2}=\sqrt{13}\approx3.61.$$

Students only need Pythagoras and multiplication to start exploring lattice maths.

## 17.2 Generate a two-dimensional lattice

Choose two basis vectors:

$$\mathbf{b}_1=(2,0),\qquad\mathbf{b}_2=(1,2).$$

A lattice point is **any** vector of the form:

$$\boxed{\mathbf{v}=m\mathbf{b}_1+n\mathbf{b}_2,\qquad m,n\in\mathbb Z.}$$

Because $m,n$ are integers, they can be positive, negative or zero.

**Example A:** Let $m=1$ and $n=1$. Then:

$$\mathbf{v}=(2,0)+(1,2)=(3,2).$$

**Example B:** Let $m=2$ and $n=-1$. Then:

$$\mathbf{v}=2(2,0)-(1,2)=(3,-2).$$

**Graph-paper tutorial:** Mark the origin $(0,0)$. Draw $(2,0)$ and $(1,2)$ as arrows. Plot the points $(3,2)$, $(3,-2)$, $(-1,-2)$ and $(0,0)$. Check which whole-number combinations make each point.

## 17.3 What makes lattice problems hard?

In two dimensions, finding short vectors or nearby lattice points is often easy to visualize. In **hundreds or thousands of dimensions**, carefully chosen computational problems can be much more difficult.

Two important problems are:

- **Shortest Vector Problem (SVP):** Find a nonzero lattice vector that is as short as possible.
- **Closest Vector Problem (CVP):** Given a target point, find a lattice point closest to it.

The security of practical lattice cryptography does **not** follow simply because a picture contains a grid. It depends on the specific problem, parameters, implementation and best available attacks. Our graph-paper lattice is for learning, not for protecting money.

<a name="sec18"></a>

# 18. Learning With Errors (LWE): Why Tiny Noise Matters

The **Learning With Errors** problem connects modular arithmetic, simultaneous equations and a small amount of randomness. Variants such as *Module-LWE* help support modern post-quantum algorithms [P1].

## 18.1 Review: easy simultaneous equations

If you know exactly that:

$$2x+y=11,\qquad4x+3y=27,$$

then ordinary algebra finds $x=3$ and $y=5$.

But what if each result includes a **small unknown error**, and all calculations use remainders modulo a number? Recovering a large hidden vector from many such noisy equations can be computationally challenging when the cryptographic parameters are chosen correctly.

## 18.2 A complete tiny LWE-style example

We choose a secret vector, a public matrix, a small error vector and a modulus:

$$\mathbf{s}=\begin{bmatrix}3\\5\end{bmatrix},\quad
A=\begin{bmatrix}2&1\\4&3\\1&6\end{bmatrix},\quad
\mathbf{e}=\begin{bmatrix}1\\-1\\1\end{bmatrix},\quad q=17.$$

The basic noisy relationship is:

$$\boxed{\mathbf{b}=A\mathbf{s}+\mathbf{e}\pmod q.}$$

We compute each row separately:

$$b_1=(2\cdot3+1\cdot5+1)\bmod17=12,$$
$$b_2=(4\cdot3+3\cdot5-1)\bmod17=26\bmod17=9,$$
$$b_3=(1\cdot3+6\cdot5+1)\bmod17=34\bmod17=0.$$

Therefore:

$$\boxed{\mathbf{b}=\begin{bmatrix}12\\9\\0\end{bmatrix}.}$$

The public information in this teaching example is $A$, $\mathbf{b}$ and $q$. A real LWE construction hides $\mathbf{s}$ and samples noise using carefully chosen distributions. We show the secret here only so students can verify the maths.

| Row | $A\mathbf{s}$ before error | Error | Published remainder mod 17 |
|:--:|--:|--:|--:|
| 1 | $11$ | $+1$ | $12$ |
| 2 | $27$ | $-1$ | $9$ |
| 3 | $33$ | $+1$ | $0$ |

## 18.3 Why add errors?

Without error, the problem is ordinary **linear algebra**, and enough equations can usually reveal the secret using efficient elimination. When small unknown errors are added, there is no longer one perfectly consistent exact system to solve. Large, well-designed versions underpin cryptographic hardness assumptions.

In our row 2, the difference between the noisy output and the exact calculation is:

$$9-27=-18\equiv16\pmod{17}.$$

Because $16$ modulo $17$ also represents $-1$, the small error is visible when we use the **centered representative** $-1$. Real attacks exploit such structure, so the choice of dimensions, error distribution and modulus is crucial.

> **Safety:** $q=17$ and a two-number secret are deliberately trivial to brute-force. This example is neither encryption nor a secure implementation of LWE, ML-KEM or ML-DSA.

## 18.4 Student challenge

Change the first error from $+1$ to $-1$ but keep all the other values unchanged. What is the new first public remainder? **Answer (Section 25):** $10$.

<a name="sec19"></a>

# 19. From Lattices to ML-KEM and ML-DSA

Two important post-quantum systems use **module-lattice mathematics**, an advanced extension of ideas students saw in Section 18. A *module* organizes arrays of polynomials, often with coefficient arithmetic modulo a number.

## 19.1 ML-KEM: agreeing on a shared secret

**ML-KEM** stands for *Module-Lattice-Based Key-Encapsulation Mechanism*. It is standardized in **NIST FIPS 203** [P1]. A key-encapsulation mechanism helps two parties obtain the **same shared secret key** over a public channel.

A simplified workflow is:

```text
Bob:   create a public key and a secret decapsulation key
Alice: use Bob's public key to make a ciphertext + shared key K
Bob:   use his secret key on the ciphertext to recover shared key K
Both:  use K with an appropriate symmetric encryption protocol
```

ML-KEM is a **key-establishment building block**. By itself it is not a secure messaging app, a ZK proof or a complete encrypted bank connection. Real implementations must follow the full standard and validated protocols.

## 19.2 ML-DSA: signing a message

**ML-DSA** stands for *Module-Lattice-Based Digital Signature Algorithm*, standardized in **NIST FIPS 204** [P2]. A signature checks who authorized a message and whether the message was changed.

The learner-friendly equations are:

$$\sigma=\mathrm{Sign}(sk,m),$$
$$\mathrm{Verify}(pk,m,\sigma)\in\{\text{true},\text{false}\}.$$

Here $m$ could be a fictional school certificate and $\sigma$ its signature. **Signing does not encrypt or hide $m$.** A bank may need signatures **and** encryption **and** authorization rules.

## 19.3 What do the names mean?

| Method | Main job | Mathematical family |
|:--|:--|:--|
| ML-KEM / FIPS 203 | Shared key establishment | Module lattice / Module-LWE |
| ML-DSA / FIPS 204 | Digital signatures | Module-lattice assumptions |
| SLH-DSA / FIPS 205 | Digital signatures | Hash-based, **not** lattice-based |

SLH-DSA is a separate post-quantum option standardized by NIST [P3]. Not every post-quantum algorithm uses lattices.

<a name="sec20"></a>

# 20. Post-Quantum Standards and Safe Migration

## 20.1 Which NIST standards are final?

NIST approved these three core post-quantum standards on **13 August 2024** [P1-P3]. As of December 2026 they are established standards, although further research and additional standards work continues.

| Standard | Algorithm | Use | High-school summary |
|:--|:--|:--|:--|
| **FIPS 203** | ML-KEM | Establish shared symmetric keys | "Agree on a secret." |
| **FIPS 204** | ML-DSA | Sign and verify messages | "Prove this message was signed." |
| **FIPS 205** | SLH-DSA | Sign and verify messages | "Another quantum-resistant signature family." |

The FIPS 203 standard specifies ML-KEM-512, ML-KEM-768 and ML-KEM-1024 parameter sets. **The numbers are parameter-set names**, not passwords or simple 512-, 768- or 1024-bit AES keys.

NIST's **October 2026 transition report (IR 8547)** discusses moving away from quantum-vulnerable key establishment and signature methods. It describes planned deprecation after 2030 and disallowance after 2035 for certain methods within NIST's federal-standard framework; specific systems and regulations can require earlier changes [P4]. These dates are **not** a worldwide guarantee that every bank or blockchain has completed migration.

## 20.2 What should banks and blockchain developers do?

A careful migration plan can use the following sequence:

1. **Inventory:** list all places where RSA, ECC, certificates, wallet signatures, firmware signatures, TLS and long-lived encryption are used.
2. **Prioritize:** identify data that must remain confidential for many years and credentials that cannot be rotated easily.
3. **Test:** evaluate standardized PQC algorithms and compatibility in a safe environment.
4. **Consider hybrid designs:** when a suitable protocol supports it, combine a classical and a PQ key-establishment method during transition.
5. **Protect keys:** retain strong device security, randomness, access controls, updates and recovery procedures.
6. **Monitor:** track new standards, published attacks, implementation bugs and migration deadlines.

**Hybrid** means relying on two suitable cryptographic components together under a reviewed protocol, not improvising "two encryptions" with homemade code.

## 20.3 Four misunderstandings to avoid

- **"Quantum computers break every encryption method."** False. The effect differs between public-key methods, symmetric encryption and hashes.
- **"Lattice cryptography is perfectly secure."** False. Security is based on well-studied assumptions and correct implementations, not mathematical certainty against all future attacks.
- **"Post-quantum means zero-knowledge."** False. These are different security goals.
- **"We can replace a blockchain signing algorithm overnight."** Usually false. Address formats, transaction rules, wallet software, HSMs, consensus and recovery all need careful engineering.

<a name="sec21"></a>

# 21. ZK + Lattices + Midnight: What Is Protected?

This section combines the guide's three big ideas. **Confidentiality**, **validity** and **quantum resistance** are separate questions.

| Security question | Tool or feature that may help | What still must be checked |
|:--|:--|:--|
| Can the verifier check a claim without seeing the witness? | Zero-knowledge proof | Circuit correctness, public outputs and metadata. |
| Can two parties agree on a key resistant to known quantum attacks? | A correctly implemented PQ KEM such as ML-KEM | Protocol design, authentication, deployment and key management. |
| Can a signed message resist known quantum signature attacks? | A standardized PQ signature such as ML-DSA | Verification integration, certificate formats and rollback risk. |
| Can a smart contract mix privacy and verification? | Midnight public/private state plus ZK proofs | Trusted data sources, local storage, logs, permissions and system status. |

## 21.1 Can we say "Midnight is post-quantum secure"?

**Not as a blanket statement.** Midnight documentation currently describes zk-SNARKs and node signature schemes including ECDSA, Ed25519 and Sr25519 [M3, M6]. Those signature families use classical mathematical assumptions, and a sufficiently capable quantum computer would change their security outlook. The privacy of a ZK construction and the quantum resistance of **every system component** need separate assessment.

Some **hash-based STARK-style** proof systems aim for post-quantum security under suitable assumptions, but even this does not automatically give an entire blockchain or app quantum-resistant account signatures. The 2018 STARK paper is a relevant research reference [R8].

## 21.2 A student-friendly architecture exercise

A hypothetical future school application might combine:

- **ZK/Midnight:** prove that a verified grade exceeds a threshold while disclosing only "yes".
- **PQC:** use an appropriate standardized quantum-resistant channel or signature mechanism where the deployed software actually supports it.
- **Conventional controls:** check trusted school issuers, student consent, access rights, logging policy, recovery and dispute procedures.

This is a **design exercise**, not an announcement that these features are integrated in current Midnight wallets or a particular Cardano deployment.

## 21.3 The final equation to remember

$$\boxed{\text{Trustworthy privacy}\ne\text{cryptography alone}.}$$

Secure systems require sound mathematics **plus** tested software **plus** honest data sources **plus** operational and legal controls.

<a name="sec22"></a>

# 22. Classroom activities and projects

## 22.1 Activity A — Remainders race (10 minutes)

With paper and pencil, compute $19\bmod6$, $28\bmod5$ and $9^2\bmod7$. Explain how you found the remainder. **Goal:** understand arithmetic modulo a number.

## 22.2 Activity B — Challenge-response role-play (15 minutes)

In pairs, act as Alice and Bob. Recalculate the example in Section 4 for challenge $e=0$ and for challenge $e=1$. **Goal:** see why a random challenge makes a proof more meaningful. **Safety:** use only the invented classroom numbers, never real secrets.

## 22.3 Activity C — Three-color a graph (20 minutes)

Draw a triangle and connect a fourth vertex to two of its corners. Find a valid three-coloring. Hide the complete coloring; ask a classmate to check one random edge at a time. Shuffle your color names on each round. **Goal:** understand commitments and partial verification. This paper exercise illustrates intuition, not a cryptographically secure proof.

## 22.4 Activity D — Build a Merkle mini-tree (20 minutes)

Write four short invented words on cards. Use a teacher-supplied hash tool or symbolic labels $H_1,H_2,H_3,H_4$ to build the two parent hashes and the root. Identify the two sibling hashes needed to verify one leaf. **Goal:** understand tree-shaped evidence.

## 22.5 Activity E — Design for privacy (group project)

Create a one-page mockup for a privacy-aware school-club registration app. Label: (a) the public rule, (b) private data, (c) who issues a trusted credential, (d) what the verifier learns, and (e) what could still leak. **Goal:** connect mathematics to responsible product design.

## 22.6 Activity F - Graph-paper lattice (25 minutes)

Use the basis vectors $\mathbf{b}_1=(2,0)$ and $\mathbf{b}_2=(1,2)$. On graph paper, draw at least eight points $m\mathbf{b}_1+n\mathbf{b}_2$ using integers $-2\leq m,n\leq2$. Label the point for $m=2,n=-1$. **Goal:** practice vectors, coordinates and negative numbers.

## 22.7 Activity G - Noisy maths detective (20 minutes)

Use the toy matrix and secret in Section 18. Compute the un-noised value of each row, then add its error and reduce modulo $17$. Change one error and recompute. **Goal:** see how a small error changes a modular equation. **Safety:** do not turn these small-number exercises into cryptographic software.

## 22.8 Activity H - Classify the security tool (15 minutes)

Match the following jobs to **AES, digital signatures, ZK proofs or ML-KEM**: (a) protect bank traffic after key agreement; (b) check a certificate was signed; (c) prove eligibility without showing the exact grade; (d) establish a shared session key using a standardized PQ mechanism. **Goal:** avoid mixing up encryption, authentication, proof and key establishment.

## 22.9 Activity I - Research post-quantum migration (30 minutes)

Read the NIST FIPS 203, 204 and 205 summary pages [P1-P3]. In a small group, make a three-column table: **algorithm**, **main job**, and **mathematical family**. Add one sentence explaining why SLH-DSA is not a lattice algorithm. **Goal:** practice reading real standards.

## 22.10 Activity J - Midnight privacy and safety audit (group project)

Design a mock scholarship application. Identify **public rules**, **private witnesses**, **credential issuers**, **permitted disclosures**, **replay prevention**, **recovery** and **possible metadata leaks**. Mark each proposed feature as a *design idea*, not an already implemented feature. **Goal:** combine ZK, privacy engineering and responsible claims.


<a name="sec23"></a>

# 23. Security privacy and honest claims

A ZK proof answers a precisely programmed question. It does **not** automatically prove that a person's identity is genuine, that a bank has authorized a payment, or that the underlying data was collected correctly.

- **Never use sample arithmetic as real cryptography.** Numbers such as 11 and 101 are deliberately tiny.
- **Do not share secrets in class or on public websites.** Use invented data in every exercise. Never type a wallet seed phrase, private key or password into a demo.
- **Check the source of a claim.** "I am over 18" needs a trusted credential or a properly authorized verification method, not only arithmetic.
- **Check what remains public.** Account activity, disclosed outputs, timing or metadata can reveal information even if a witness stays hidden.
- **Verify the implementation.** Strong mathematics can still be undermined by buggy circuits, unsafe wallets, poor randomness or incorrect permission checks.

> **Big lesson:** ZK is a powerful tool for *minimizing disclosure*, not a promise that every blockchain action is automatically anonymous, legal or secure.

<a name="sec24"></a>

# 24. Knowledge check

Answer these questions without consulting the answer key.

1. Who is the **prover** and who is the **verifier**?
2. Name the three properties of a good ZK proof system.
3. Calculate $23\bmod7$.
4. Calculate $5^2\bmod11$.
5. If a cheater has a $1/2$ chance of succeeding in one independent challenge, what is the chance of succeeding in **three**?
6. What does the variable $w$ mean in the relation $R(x,w)=1$?
7. In the toy proof, what does Bob check using $z$, $t$ and $v$?
8. How many levels are there in a balanced binary Merkle tree with **256** leaves?
9. Why must a prover be committed to a polynomial **before** learning the random test point?
10. For $g(x,y)=x+2y+1$, add the four values with $x,y\in\{0,1\}$.
11. Explain the difference between a proof of **correctness** and a proof with **zero-knowledge**.
12. Name one real-world privacy application for Midnight and one security check it still requires.

13. Use $\mathbf{b}_1=(2,0)$ and $\mathbf{b}_2=(1,2)$. Find $2\mathbf{b}_1-\mathbf{b}_2$.
14. Compute $\|(3,2)\|$ and give an answer rounded to two decimal places.
15. In the toy LWE example, compute $(4\cdot3+3\cdot5-1)\bmod17$.
16. If the first error in row 1 changes from $+1$ to $-1$, what is the new row 1 result?
17. Name the jobs of ML-KEM, ML-DSA and SLH-DSA. Which one is hash-based?
18. Why might future quantum computers affect RSA and ECC more directly than AES?
19. Name two types of data a Midnight application may keep private, and one kind of information that might still be public.
20. Does a ZK proof automatically mean an application is post-quantum secure? Explain in one sentence.


<a name="sec25"></a>

# 25. Answers and explanations

1. The **prover** makes a claim and supplies evidence; the **verifier** checks it.
2. **Completeness, soundness, zero-knowledge.**
3. $23\bmod7=2$, because $23=3\times7+2$.
4. $5^2=25$ and $25\bmod11=3$.
5. $(1/2)^3=1/8=12.5\%$.
6. $w$ is a **private witness**, the evidence that satisfies the public claim.
7. Bob checks $z^2\equiv t\,v^e\pmod{11}$ for the selected challenge $e$.
8. $\log_2(256)=8$ levels.
9. Otherwise a dishonest prover could create or change the polynomial to pass the known challenge.
10. $1+3+2+4=10$.
11. Correctness shows that rules were followed; zero-knowledge additionally ensures the proof reveals no extra secret information beyond the allowed claim.
12. Example: age eligibility without disclosing the birth date; still check a **trusted issuer**, signed credential, authorization, replay protection and public outputs as applicable.

13. $2(2,0)-(1,2)=(3,-2)$.
14. $\sqrt{3^2+2^2}=\sqrt{13}\approx3.61$.
15. $12+15-1=26$ and $26\bmod17=9$.
16. $2(3)+1(5)-1=10$, so the new first remainder is $10$.
17. **ML-KEM:** key establishment; **ML-DSA:** lattice-based digital signature; **SLH-DSA:** hash-based digital signature.
18. **Shor's algorithm** threatens the number-theory problems behind RSA and elliptic-curve public-key cryptography. Symmetric AES is affected differently by quantum search ideas; no deployed AES is automatically broken.
19. Examples: a credential, date of birth, private witness or local contract state. Public items can include a contract rule, commitment, submitted proof, permitted output or transaction metadata.
20. **No.** Zero knowledge concerns what a proof reveals; post-quantum security concerns resistance to known attacks by quantum computers across the system.

**Extra algebra challenge (Section 5):** $x^2+3x+2=30$ gives $x^2+3x-28=0=(x-4)(x+7)$, so the other integer root is $x=-7$.

<a name="sec26"></a>

# 26. Glossary of terms

| Term | Meaning in plain language |
|:--|:--|
| **Arithmetic circuit** | A calculation represented as small addition and multiplication steps. |
| **Blockchain** | A shared digital ledger whose participants follow rules for agreeing on updates. |
| **Challenge** | An unpredictable question or value used to test the prover. |
| **Commitment** | A cryptographic way to lock in a value while usually keeping it hidden until a permitted opening. |
| **Compact** | Midnight's language for writing privacy-aware smart contracts. |
| **Completeness** | An honest prover with a valid claim should pass. |
| **Constraint** | An equation or rule that a witness must satisfy. |
| **Digital credential** | An electronically issued statement of an attribute or qualification. |
| **Field** | A number system with addition, subtraction, multiplication and division by nonzero values; ZK often uses finite fields. |
| **Fiat–Shamir transform** | A method that replaces certain interactive random challenges with hash-derived challenges. |
| **GKR protocol** | A method for efficiently verifying certain layered arithmetic circuits. |
| **Hash function** | A function that creates a short digital fingerprint of data. |
| **Merkle tree** | A tree of hashes used to prove data membership efficiently. |
| **Midnight** | A blockchain network focused on programmable privacy and selective disclosure. |
| **Modulus** | The number used to calculate remainders, as in "mod 11." |
| **Non-interactive** | A proof that can be checked without a back-and-forth challenge conversation during verification. |
| **Nullifier** | A public cryptographic marker that helps prevent certain hidden items from being reused. |
| **Polynomial** | An expression involving powers of variables, such as $x^2+2x+1$. |
| **Privacy** | Control over what personal or sensitive information is disclosed. |
| **Proof** | Evidence that a verifier can check against defined rules. |
| **Prover** | The person or computer making a claim and producing a proof. |
| **Public input** | Data that the verifier is allowed to know. |
| **Recursive proof** | A proof that can verify one or more earlier proofs. |
| **Selective disclosure** | Revealing only permitted facts rather than the underlying private record. |
| **SNARK** | Succinct non-interactive argument of knowledge; a compact proof family. |
| **Soundness** | A false claim should almost never be accepted. |
| **STARK** | Scalable transparent argument of knowledge; a proof family using polynomial tests and hashes. |
| **Sum-check** | A protocol for checking a claimed sum of polynomial evaluations. |
| **Trusted setup** | An initial parameter-generation process whose safety depends on correctly handling secret setup material. |
| **Verifier** | The person or computer checking a proof. |
| **Virtual machine (VM)** | A software model of a computer that executes instructions. |
| **Witness** | Secret or non-public data satisfying a stated computational rule. |
| **Zero-knowledge** | The privacy property that a valid proof reveals nothing additional beyond the allowed statement. |
| **zkVM** | A VM whose execution can be backed by cryptographic proofs; privacy requires an appropriate ZK design. |
| **AES** | Advanced Encryption Standard; a family of symmetric block ciphers used to protect information. |
| **Authenticated encryption** | Encryption that also checks whether protected data was modified. |
| **Caesar cipher** | A simple substitution cipher that shifts letters by a fixed number of places; insecure today. |
| **Ciphertext** | Data after encryption; it should be unintelligible without the appropriate key. |
| **Closest Vector Problem (CVP)** | Find a lattice point closest to a target vector. |
| **Diffie-Hellman** | A classical method of agreeing on a secret key over a public channel. |
| **Digital signature** | Cryptographic evidence that a message was signed by the holder of a signing key. |
| **EMV** | Global chip-card technology using cryptograms and other security controls for payments. |
| **Elliptic-curve cryptography (ECC)** | A family of public-key schemes based on elliptic-curve mathematics. |
| **Grover's algorithm** | A quantum algorithm giving a square-root speedup for some search problems. |
| **Hardware security module (HSM)** | Special-purpose equipment for protecting and using sensitive cryptographic keys. |
| **Hybrid key establishment** | Reviewed protocol design combining two suitable key-establishment mechanisms during migration. |
| **Key encapsulation mechanism (KEM)** | A method for establishing shared secret key material via a public-key mechanism. |
| **Lattice** | Points formed by integer combinations of specified basis vectors. |
| **Learning With Errors (LWE)** | A hard-problem family involving noisy modular linear equations. |
| **ML-DSA** | NIST's module-lattice-based digital signature algorithm (FIPS 204). |
| **ML-KEM** | NIST's module-lattice-based key-encapsulation mechanism (FIPS 203). |
| **Modular arithmetic** | Arithmetic about remainders after division by a modulus. |
| **Module-LWE** | A structured form of Learning With Errors used in post-quantum cryptography. |
| **Noise / error vector** | Small hidden errors added to equations in LWE-type constructions. |
| **Post-quantum cryptography (PQC)** | Cryptography designed for ordinary computers to resist currently known quantum and classical attacks. |
| **Public-key cryptography** | Methods using related public and private keys for specific encryption, key agreement or signing jobs. |
| **Quantum computer** | A computing system using quantum states; some large fault-tolerant future machines could threaten widely used public-key cryptography. |
| **RSA** | A classical public-key cryptographic family linked to arithmetic with large integers. |
| **Shor's algorithm** | A quantum algorithm that threatens RSA and elliptic-curve security assumptions. |
| **Shortest Vector Problem (SVP)** | Find a shortest nonzero vector in a lattice. |
| **SLH-DSA** | NIST's stateless hash-based digital signature algorithm (FIPS 205), not a lattice scheme. |
| **Symmetric encryption** | Encryption and decryption using the same secret key. |
| **TLS** | Transport Layer Security, a protocol protecting connections on networks. |
| **Vector** | A mathematical object with components, such as $(3,2)$; often treated as a direction and distance. |


<a name="sec27"></a>

# 27. References and further reading

**Reading note:** The summaries and school exercises in this guide are new teaching explanations, not reproductions of the research papers. For technical depth, follow the original sources. Paper titles are presented as published in the cited sources.

**Overview and Midnight documentation**

- **[R0]** zkSecurity (2024, 12 November). *10 Must-Read Papers That Shaped Modern Zero-Knowledge Proofs*. <https://blog.zksecurity.xyz/posts/ten-zk-papers/>
- **[M1]** Midnight. *Midnight developer documentation*. <https://docs.midnight.network/>
- **[M2]** Midnight. *What is Midnight?* <https://docs.midnight.network/what-is-midnight>
- **[M3]** Midnight. *Zero-knowledge proofs*. <https://docs.midnight.network/concepts/zero-knowledge-proofs>
- **[M4]** Midnight. *Concepts*. <https://docs.midnight.network/concepts>

**Ten papers highlighted by zkSecurity**

1. **[R1]** Goldwasser, S., Micali, S. & Rackoff, C. (1985). *The Knowledge Complexity of Interactive Proof-Systems*. <https://dl.acm.org/doi/10.1145/22145.22178>
2. **[R2]** Fiat, A. & Shamir, A. (1986; published in CRYPTO '86 proceedings, 1987). *How to Prove Yourself: Practical Solutions to Identification and Signature Problems*. <https://link.springer.com/content/pdf/10.1007/3-540-47721-7_12>
3. **[R3]** Goldreich, O., Micali, S. & Wigderson, A. (1987). *How to Prove All NP Statements in Zero-Knowledge and a Methodology of Cryptographic Protocol Design*. <https://link.springer.com/content/pdf/10.1007/3-540-47721-7_11.pdf>
4. **[R4]** Micali, S. (2000). *Computationally Sound Proofs*. <https://people.csail.mit.edu/silvio/Selected%20Scientific%20Papers/Proof%20Systems/Computationally_Sound_Proofs.pdf>
5. **[R5]** Goldwasser, S., Kalai, Y. T. & Rothblum, G. N. (2015; earlier manuscript 2008). *Delegating Computation: Interactive Proofs for Muggles*. <https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/2008-DelegatingComputation.pdf>
6. **[R6]** Gennaro, R., Gentry, C., Parno, B. & Raykova, M. (2013). *Quadratic Span Programs and Succinct NIZKs without PCPs*. <https://eprint.iacr.org/2012/215.pdf>
7. **[R7]** Gabizon, A., Williamson, Z. J. & Ciobotaru, O. (2019). *PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive Arguments of Knowledge*. <https://eprint.iacr.org/2019/953.pdf>
8. **[R8]** Ben-Sasson, E., Bentov, I., Horesh, Y. & Riabzev, M. (2018). *Scalable, Transparent, and Post-Quantum Secure Computational Integrity*. <https://eprint.iacr.org/2018/046.pdf>
9. **[R9]** Valiant, P. (2008). *Incrementally Verifiable Computation or Proofs of Knowledge Imply Time/Space Efficiency*. <https://iacr.org/archive/tcc2008/49480001/49480001.pdf>
10. **[R10]** Ben-Sasson, E., Chiesa, A., Tromer, E. & Virza, M. (2014). *Succinct Non-Interactive Zero Knowledge for a von Neumann Architecture*. <https://eprint.iacr.org/2013/879.pdf>


**Banking, payment and historical sources**

- **[B1]** NIST (2001; updated 2023). *Advanced Encryption Standard (AES), FIPS 197*. <https://csrc.nist.gov/pubs/fips/197/final>
- **[B2]** PCI Security Standards Council. *PCI Data Security Standard (PCI DSS)*. <https://www.pcisecuritystandards.org/document_library/>
- **[B3]** EMVCo. *EMV Contact Chip - security and transaction cryptograms*. <https://www.emvco.com/emv-technologies/emv-contact-chip/>
- **[B4]** NIST. *History of Cryptography and Security Standards*. <https://csrc.nist.gov/nist-cyber-history/cryptography/chapter>

**Cardano, Bitcoin and Midnight technology**

- **[C1]** Cardano Developer Portal. *Cryptographic primitives: Blake2b and Ed25519*. <https://developers.cardano.org/docs/developers/curriculum/fundamentals/cryptographic-primitives/>
- **[C2]** Cardano Documentation. *Extended UTXO model*. <https://docs.cardano.org/learn/eutxo-explainer/>
- **[C3]** Bitcoin Developer Guide. *Transactions and ECDSA signing*. <https://developer.bitcoin.org/devguide/transactions.html>
- **[M5]** Midnight. *Network concepts and on-chain visibility*. <https://docs.midnight.network/concepts>
- **[M6]** Midnight. *Nodes, network status, bridge status and node signature schemes* (read as of December 2026). <https://docs.midnight.network/nodes>

**Post-quantum cryptography - official NIST standards**

- **[P1]** NIST (13 August 2024). *FIPS 203 - Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM)*. <https://csrc.nist.gov/pubs/fips/203/final>
- **[P2]** NIST (13 August 2024). *FIPS 204 - Module-Lattice-Based Digital Signature Algorithm (ML-DSA)*. <https://csrc.nist.gov/pubs/fips/204/final>
- **[P3]** NIST (13 August 2024). *FIPS 205 - Stateless Hash-Based Digital Signature Algorithm (SLH-DSA)*. <https://csrc.nist.gov/pubs/fips/205/final>
- **[P4]** NIST (27 October 2026). *NIST IR 8547 - Transition to Post-Quantum Cryptography Standards*. <https://csrc.nist.gov/pubs/ir/8547/final>
- **[P5]** NIST (2024). *Announcing Approval of Three FIPS Standards for PQC*. <https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/>

**Source and illustration note:** The PDF edition contains two images supplied by the commissioning user. Image ownership, permissions and any third-party marks are not established by this guide. The MIT license below applies to the original text and document source/layout; it does not relicense third-party research, names, marks or images without permission.

**Scope:** MIT covers the original teaching content and design in this guide. Referenced papers, website content and trademarks retain their own rights.

<a name="sec28"></a>

# 28. MIT License

**Copyright (c) 2026 Bernard Sibanda and Coxygen Global Pty Ltd**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.



*Coxy ZK Basics for High School · Midnight for Kids · December 2026*  
*Bernard Sibanda · Coxygen Global Pty Ltd · MIT License*