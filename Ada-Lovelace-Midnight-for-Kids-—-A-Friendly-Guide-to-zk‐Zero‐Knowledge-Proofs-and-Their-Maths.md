
<img  alt="Pasted image" src="https://github.com/user-attachments/assets/89cb04e2-6583-4dc2-89f6-4bcff8f11cbc" />

Title: "Coxy ZK Basics for High School : Digital Transformation"
Subtitle: "Ada Lovelace Midnight for Kids — A Friendly Guide to zk-Zero-Knowledge Proofs and Their Maths"
Author: "Bernard Sibanda"
Date: "December 2026"
Lang: en
Rights: "MIT License."
Keywords: [zero-knowledge, ZK, cryptography, mathematics, high-school, Midnight, blockchain, education, coxygen global, ada lovelace]


# Coxy ZK Basics for High School - Ada lovelace

**Midnight for Kids**  
*A friendly guide to zero-knowledge proofs and their maths*  
**11 December 2026**

**Author:** Bernard Sibanda  
**Company:** Coxygen Global Pty Ltd  
**License:** MIT License  
**Audience:** High school students (roughly Grades 9–12), teachers, clubs and curious beginners. Ada Lovelace

> **A promise to learners.** You do not need to know advanced cryptography to begin. We will use school maths—remainders, powers, algebra and probability—before exploring the more advanced ideas. The small numbers in the exercises are **not secure for real-world use**.

**About this learning guide.** This independently written educational summary is inspired by zkSecurity's article *10 Must-Read Papers That Shaped Modern Zero-Knowledge Proofs* (12 November 2024) and Midnight's official documentation. It is not an official publication of zkSecurity or Midnight. The cited papers and external materials retain their own rights.

<img  alt="Pasted image (2)" src="https://github.com/user-attachments/assets/bbf64b43-e4f7-4fd2-8816-cf500c8b351e" />

<!-- BEGIN_MD_TOC -->
## Table of contents

- [1. ZK in one minute](#1-zk-in-one-minute)
- [2. The three rules of a ZK proof](#2-the-three-rules-of-a-zk-proof)
- [3. Maths toolbox](#3-maths-toolbox)
- [4. A toy identification proof](#4-a-toy-identification-proof)
- [5. From equations to circuits](#5-from-equations-to-circuits)
- [6. Hashes and Merkle trees](#6-hashes-and-merkle-trees)
- [7. Polynomial tricks](#7-polynomial-tricks)
- [8. Sum-check and big computations](#8-sum-check-and-big-computations)
- [9. Ten landmark ZK papers](#9-ten-landmark-zk-papers)
- [10. SNARKs STARKs recursion and zkVMs](#10-snarks-starks-recursion-and-zkvms)
- [11. Midnight for Kids](#11-midnight-for-kids)
- [12. Classroom activities and projects](#12-classroom-activities-and-projects)
- [13. Security privacy and honest claims](#13-security-privacy-and-honest-claims)
- [14. Knowledge check](#14-knowledge-check)
- [15. Answers and explanations](#15-answers-and-explanations)
- [16. Glossary of terms](#16-glossary-of-terms)
- [17. References and further reading](#17-references-and-further-reading)
- [18. MIT License](#18-mit-license)
<!-- END_MD_TOC -->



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

# 3. Maths toolbox

## 3.1 Remainders: modular arithmetic

When $17$ is divided by $5$, the quotient is $3$ and the remainder is $2$:

$$17=3\times5+2,\qquad17\bmod5=2.$$

In cryptography, we often care about **remainders** instead of the original large number. For example:

$$7^2=49,\qquad49\bmod11=5.$$

We write the same remainder relationship as:

$$7^2\equiv5\pmod{11}.$$

The symbol $\equiv$ means "has the same remainder" (with the stated modulus).

**Try it:** calculate $23\bmod7$ and $5^2\bmod11$ before checking the answers in Section 15.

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

**Teacher's question:** Find the other integer solution. (See Section 15.)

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

# 12. Classroom activities and projects

## 12.1 Activity A — Remainders race (10 minutes)

With paper and pencil, compute $19\bmod6$, $28\bmod5$ and $9^2\bmod7$. Explain how you found the remainder. **Goal:** understand arithmetic modulo a number.

## 12.2 Activity B — Challenge-response role-play (15 minutes)

In pairs, act as Alice and Bob. Recalculate the example in Section 4 for challenge $e=0$ and for challenge $e=1$. **Goal:** see why a random challenge makes a proof more meaningful. **Safety:** use only the invented classroom numbers, never real secrets.

## 12.3 Activity C — Three-color a graph (20 minutes)

Draw a triangle and connect a fourth vertex to two of its corners. Find a valid three-coloring. Hide the complete coloring; ask a classmate to check one random edge at a time. Shuffle your color names on each round. **Goal:** understand commitments and partial verification. This paper exercise illustrates intuition, not a cryptographically secure proof.

## 12.4 Activity D — Build a Merkle mini-tree (20 minutes)

Write four short invented words on cards. Use a teacher-supplied hash tool or symbolic labels $H_1,H_2,H_3,H_4$ to build the two parent hashes and the root. Identify the two sibling hashes needed to verify one leaf. **Goal:** understand tree-shaped evidence.

## 12.5 Activity E — Design for privacy (group project)

Create a one-page mockup for a privacy-aware school-club registration app. Label: (a) the public rule, (b) private data, (c) who issues a trusted credential, (d) what the verifier learns, and (e) what could still leak. **Goal:** connect mathematics to responsible product design.

# 13. Security privacy and honest claims

A ZK proof answers a precisely programmed question. It does **not** automatically prove that a person's identity is genuine, that a bank has authorized a payment, or that the underlying data was collected correctly.

- **Never use sample arithmetic as real cryptography.** Numbers such as 11 and 101 are deliberately tiny.
- **Do not share secrets in class or on public websites.** Use invented data in every exercise. Never type a wallet seed phrase, private key or password into a demo.
- **Check the source of a claim.** "I am over 18" needs a trusted credential or a properly authorized verification method, not only arithmetic.
- **Check what remains public.** Account activity, disclosed outputs, timing or metadata can reveal information even if a witness stays hidden.
- **Verify the implementation.** Strong mathematics can still be undermined by buggy circuits, unsafe wallets, poor randomness or incorrect permission checks.

> **Big lesson:** ZK is a powerful tool for *minimizing disclosure*, not a promise that every blockchain action is automatically anonymous, legal or secure.

# 14. Knowledge check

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

# 15. Answers and explanations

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

**Extra algebra challenge (Section 5):** $x^2+3x+2=30$ gives $x^2+3x-28=0=(x-4)(x+7)$, so the other integer root is $x=-7$.

# 16. Glossary of terms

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

# 17. References and further reading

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

**Scope:** MIT covers the original teaching content and design in this guide. Referenced papers, website content and trademarks retain their own rights.

# 18. MIT License

**Copyright (c) 2026 Bernard Sibanda and Coxygen Global Pty Ltd**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.



*Coxy ZK Basics for High School · Midnight for Kids · December 2026*  
*Bernard Sibanda · Coxygen Global Pty Ltd · MIT License*