# QWS · Quantum Wen Save

**One-time records on Solana under a post-quantum seal, with no key behind the rules.** Solana devnet, versions 1 and 2.

<!-- status:start -->
> **Where QWS stands (December 24, 2026).** Version 2 is complete and locked on Solana devnet: program Hbbwe9sVaBj2XFKz3S6GBXme7CPZadNKi4ruuJ557Us3, no upgrade key, 42 of 42 bad attempts refused. Protocol 1.2 is adopted, and outside witnesses hold its date. The proof is the expert opinion on the rule: 47 theorems in Lean 4 that the kernel checks on your own machine. They need no title, no signature and no trust in us. The program around them is tested, not proved, no third-party security audit has been made, and nothing runs on mainnet. Whoever adopts QWS decides that, has it certified where that is required, and answers for it.
<!-- status:end -->

**[Evidence: one document](EVIDENCE.md)** Every claim with its word (proved, measured, dated, assumed), where it lies, how often it is checked, how to check it yourself and what it does not prove. The pair of [the rights](RIGHTS.md); as data: [qws/evidence.json](qws/evidence.json).

**[Technical review: can a second sender record the same proof twice?](TECHNICAL-REVIEW.md)** One case, five steps: the model, the host test and the devnet transactions under both seals, how to rerun it, and where a difference could hide. [The run of December 29, 2026](REPRODUCTION-2026-12-29.md).

**[Project verification: who answers, and how to confirm it](PROJECT-VERIFICATION.md)** The public identity of the project, what a reviewer can check, and three checks anyone can ask for in an issue: a reply from the account wen-watt, the reference in a commit here, the same line on both sites. [The log of checks](ACCESS-CHECKS.md).

> In one QWS-001 registry, a proof enters once per sender and epoch. The entry is 32 bytes: a hash of the proof, the sender, the mint and the epoch. An entry is sealed when conditions S1 to S5 hold. If any instruction of its transaction fails, none of its entries stay.

> **Key note. Name the base, then build on it.** If you take the model of Quantum Wen Save (QWS) into your own project, say so: **QWS, on the ground of WEN**, with the codes of the decisions you use. Fifteen decisions, P1 to P15, each with its date, bytes, fingerprint and, where it ran, its slot: [PROVENANCE.md](PROVENANCE.md). Build on top, not beside. Learning, teaching, research and every other use, commercial too, are welcome without a question. In an act that cannot be undone the name comes first: [the protocol](PROTOCOL.md), version 1.2, and its check, and [the record of rights](qws/RIGHTS.md). Its adoptions, P13 to P15, stand [between two clocks](qws/adoption/README.md): values of NIST, Solana and Bitcoin inside, signatures of two US timestamp servers after. Who takes the work into a product or an institution decides, checks and carries the responsibility: [section 11](PROTOCOL.md#11-proof-decision-responsibility), P14.

**[You are invited: start today](https://wen-watt.github.io/qws/start/)** · **[The 77 theorems, one by one](https://wen-watt.github.io/qws/theorems/)** · **[Who keeps us honest](https://wen-watt.github.io/qws/trust/)** · **[The key and the message for engineers](https://wen-watt.github.io/qws/key/)** · **[RESULT.md](RESULT.md)**: every constant, condition and limit with its source · [result.json](qws/result.json) for machines · [read devnet live](https://wen-watt.github.io/qws/), no wallet · [graphs to copy](https://wen-watt.github.io/lab/graphs.html) · [your rights on one page](https://wen-watt.github.io/qws/protocol/) · [Falcon-512 and ML-DSA-44: taken, added, assumed](https://wen-watt.github.io/qws/falcon-512-ml-dsa-44/)

> **Wen and QWS.** Wen is a cat on Solana. Its token has had no mint key and no freeze key since launch: nobody can print more of it or freeze it. QWS carries that idea from a token to a record: a receipt, a warranty or a pass that counts once, with no key behind the rule. Home: [wen-watt.github.io](https://wen-watt.github.io/) · the one WEN contract and how to check it: [`WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk`](https://wen-watt.github.io/posts/how-to-check-wen-token-contract-address.html). QWS does not touch the token; its devnet runs use a test mint.

WEN · nothing to trust, everything to check.

## Start here: the system pages, for two readers

Each page of the menu has two doors. **For everyone:** what it means, in one line. **For engineers:** what to open and run. Every picture leads to its page. The main site is canonical; this repository mirrors the code and the records.

### The trust proof: who keeps us honest

<table>
<tr><td width="58%" valign="top"><a href="https://wen-watt.github.io/qws/trust/"><img src="https://wen-watt.github.io/wen-media-f/qws/trust/two-clocks-wen.jpg" alt="Wen, a grey and white cat with blue eyes, stands in a white spacesuit and a glass helmet beside a large gold Wen coin. On the left a time line, Between two clocks: Bitcoin, NIST and Solana above the record P13.json, DigiCert, SSL.com, Sigstore and Bitcoin again below it." width="100%"></a></td>
<td width="42%" valign="top"><a href="https://wen-watt.github.io/qws/trust/"><img src="https://wen-watt.github.io/wen-media-f/qws/graphs/two-clocks.jpg" alt="Chart: between two clocks, how a date is proved. A time line for December 23, 2026, UTC: Bitcoin block 981,302 at 10:39:51, NIST pulse 2,076,009 at 10:47:00 and Solana slot 484,971,168 at 10:49:01 stand inside the record P13.json; after it DigiCert and SSL.com sign at 10:49:03, Sigstore at 10:49:11, and Bitcoin again hours later through OpenTimestamps." width="100%"></a><br><sub>A date that we cannot move, even if we wanted to. <a href="TRUST-PROOF.md">Trust proof 1.0</a> · <a href="https://wen-watt.github.io/qws/trust/">nine witnesses on the web</a></sub></td></tr>
</table>

```
max(NIST, Solana) ≤ t(record) ≤ min(DigiCert, SSL.com)
```

| | For everyone | For engineers |
|---|---|---|
| **The idea** | A letter with the day's newspaper inside cannot be older than the paper. It cannot be younger than a postmark that someone else put on it. Our record holds numbers that nobody knew before, and clocks that are not ours sign it after. | Lower bound: a NIST beacon pulse (512 random bits, signed and chained), a Solana block hash and a Bitcoin block hash stand inside the record. Upper bound: RFC 3161 timestamps of DigiCert and SSL.com over its SHA-256, an entry in the Sigstore log, and OpenTimestamps into Bitcoin blocks. |
| **What is enough** | One honest name on each side, and you choose which one you believe. | One number inside unknown before its time; one witness after it that tells the truth; no second text with the same SHA-256. |
| **What it does not say** | Whether the text is right, whether the idea is new, or whether any witness agrees with it. A witness proves a date and approves nothing. | The DigiCert (RSA-4096) and SSL.com (P-256) signatures are classical. The path into Bitcoin is hashes only, with no signature in it. |
| **The records** | Four, all of December 23, 2026: the decisions P13, P14 and P15, and this document as TRUST-1. | <code>node qws/adoption/verify.mjs --net</code> checks every date with one command and no package. Files: <a href="qws/adoption/README.md">qws/adoption</a>. |

The same in plain words, nine steps: [How a decision gets its date](https://wen-watt.github.io/posts/how-a-decision-gets-its-date-the-open-process-behind-qws.html).

### The other pages of the menu

<table>
<tr><td width="50%" valign="top"><a href="https://wen-watt.github.io/truth/2026/"><img src="https://wen-watt.github.io/wen-media-f/qws/year/cover-trust-you-can-compute.jpg" alt="Wen in his white spacesuit floats in dark space beside the words Trust You Can Compute, from SWIFT to WEN Universe." width="100%"></a><br><b><a href="https://wen-watt.github.io/truth/2026/">Truth and Results: the year 2026</a></b><br><sub><b>For everyone.</b> What the year holds for WEN and QWS, each result sorted as proved, measured, dated or assumed.</sub><br><sub><b>For engineers.</b> One page for each year with a source and a check for every line. A closed year is not rewritten; a correction carries its date.</sub></td><td width="50%" valign="top"><a href="https://wen-watt.github.io/post-quantum/"><img src="https://wen-watt.github.io/wen-media-f/qws/time/ownership-calendar.png" alt="Chart: a time line from 2024 to 2036 with NIST at FIPS 204 and IR 8547, a band from 2030, when ECDSA, EdDSA and RSA are deprecated, to after 2035, when they are disallowed, a Bitcoin draft point in 2026 and the Solana target of February 2027." width="100%"></a><br><b><a href="https://wen-watt.github.io/post-quantum/">Time and Ownership: the post-quantum transition</a></b><br><sub><b>For everyone.</b> A quantum computer would not move the date of the last bitcoin. What it could reach is the signature that says whose a coin is.</sub><br><sub><b>For engineers.</b> Issuance by height from GetBlockSubsidy; NIST IR 8547 (final October 27, 2026): deprecated after 2030, disallowed after 2035; one spend at 154, 530 and 1,072 vbytes. Dates come from those who publish them.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://wen-watt.github.io/universe/"><img src="https://wen-watt.github.io/wen-media-f/qws/universe/cover.jpg" alt="Wen, a white cat with orange ears in a white spacesuit, stands in a dark starry space inside glowing orbits; labels around him name Falcon-512, ML-DSA-44, the sphere and the QWS waves." width="100%"></a><br><b><a href="https://wen-watt.github.io/universe/">WEN Universe: the protocol as a 3D room</a></b><br><sub><b>For everyone.</b> Walk through seven doors: the two seals, the road of a date, the theorems and the films.</sub><br><sub><b>For engineers.</b> Its own WebGL; the page loads and stores nothing about you. A light model of 0.44 MB opens first; every panel names its source. A snapshot of December 24, 2026.</sub></td><td width="50%" valign="top"><a href="https://wen-watt.github.io/qws/"><img src="https://wen-watt.github.io/wen-media-f/qws/sapphire/01-no-seal-no-write-1600x900.jpg" alt="Among streams of blue crystals and a golden nebula Wen in his spacesuit waves, his helmet under one arm; Maki Tao laughs, the boy in golden armour points up, the enchantress raises her glowing staff. Caption: No seal, no write. 28 records, one post-quantum seal, 42 of 42 bad attempts refused." width="100%"></a><br><b><a href="https://wen-watt.github.io/qws/">QWS, the result, live</a></b><br><sub><b>For everyone.</b> Version 2 on Solana devnet, read live in your browser. No wallet, nothing to sign.</sub><br><sub><b>For engineers.</b> Program <code>Hbbwe9…JJ557Us3</code>, no upgrade key, 42 of 42 bad attempts refused; 28 records in 1,221 bytes for 191,484 CU with Falcon-512 and 287,280 with ML-DSA-44.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://wen-watt.github.io/qws/key/"><img src="https://wen-watt.github.io/wen-media-f/qws/sapphire/02-nine-cards-one-key-1600x900.jpg" alt="Wen, Maki Tao, the boy in golden armour and the enchantress fly in a ring of blue crystals under a planet with bright auroras and a crystal bowl that holds a galaxy. Caption: Nine cards and one key. Decode it, then check it." width="100%"></a><br><b><a href="https://wen-watt.github.io/qws/key/">The key and the message</a></b><br><sub><b>For everyone.</b> Nine cards and one key: decode the message, then check it.</sub><br><sub><b>For engineers.</b> Constants K1 to K14, conditions S1 to S5, limits L1 to L8, where to look W1 to W13. One source: <a href="qws/result.json">result.json</a>; <code>node --test qws/result.test.mjs</code> holds it.</sub></td><td width="50%" valign="top"><a href="https://wen-watt.github.io/qws/theorems/"><img src="https://wen-watt.github.io/wen-media-f/qws/universe/11-wen-universe-theorems.jpg" alt="A dark green panel named Theorems shows 77, 47 and 30. Caption: 77 theorems, each one linked to its source." width="100%"></a><br><b><a href="https://wen-watt.github.io/qws/theorems/">The theorems, one by one</a></b><br><sub><b>For everyone.</b> Every rule of QWS written as a theorem, with the line where it stands and what it needs.</sub><br><sub><b>For engineers.</b> 77 in Lean 4, 47 for version 2 and 30 for version 1; 9 carry a hypothesis, 7 of them hUnforge. <code>bash qws-lean/check.sh</code>, standard axioms only; the same proofs under six checkers: <a href="qws-lean/KERNELS.md">KERNELS.md</a>. A model, not the Rust program.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://wen-watt.github.io/qws/protocol/"><img src="https://wen-watt.github.io/wen-media-f/qws/open-space/wen-in-open-space-1200x736.jpg" alt="Wen in a white spacesuit with a name plate that reads Wen floats with open arms above the bright edge of the Earth; a white spaceship flies past and leaves streams of light." width="100%"></a><br><b><a href="https://wen-watt.github.io/qws/protocol/">Rights: one document</a></b><br><sub><b>For everyone.</b> Open to everyone, commercial work too. One duty: say which decisions of QWS you use, and that the ground is WEN.</sub><br><sub><b>For engineers.</b> Protocol 1.2 word for word; section 11: the proof settles the rule, the adopter decides and answers. Row 9: the technical disclosure, item 14330 of Technical Disclosure Commons, published December 28, 2026.</sub></td><td width="50%" valign="top"><a href="https://wen-watt.github.io/qws/start/"><img src="https://wen-watt.github.io/wen-media-f/qws/start/01-you-are-invited-1600x900.jpg" alt="Wen in his spacesuit waves in a meadow of round-roofed cottages while children look up at him. Caption: You are invited. Take it, name it, check it." width="100%"></a><br><b><a href="https://wen-watt.github.io/qws/start/">You are invited: start today</a></b><br><sub><b>For everyone.</b> Take it, name it, check it. Nothing to sign and nobody to ask.</sub><br><sub><b>For engineers.</b> Three lines to copy: the idea, the code, a request for a digital mind (AI). The cycle from invitation to responsibility, with the limits at the door.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://wen-watt.github.io/qws/falcon-512-ml-dsa-44/"><img src="https://wen-watt.github.io/wen-media-f/qws/graphs/batch-cost.jpg" alt="Chart: fill the batch, what one record costs under a post-quantum seal. Pairs of bars for Falcon-512 and ML-DSA-44: 177,377 and 272,812 compute units for 1 record, 17,328 and 27,935 for 10, 6,839 and 10,260 for 28." width="100%"></a><br><b><a href="https://wen-watt.github.io/qws/falcon-512-ml-dsa-44/">Falcon-512 and ML-DSA-44: the facts</a></b><br><sub><b>For everyone.</b> The two seals: what QWS took, what it added, what it only assumes.</sub><br><sub><b>For engineers.</b> Blueshift verifiers (MIT), credited in NOTICE. One seal per transaction, so a record gets cheaper as the batch fills. The seal is taken as published, not proved unforgeable.</sub></td><td width="50%" valign="top"><a href="https://wen-watt.github.io/compare-wen.html"><img src="https://wen-watt.github.io/wen-media-f/compare-wen-poster-1.jpg" alt="A dark card with the words Compare WEN with any Solana token, 14 properties read live from the chain, no prices, no wallet; at the right a poster where Wen in a spacesuit waves among jets and streams of light beside a cat in a purple suit, under the words Compare WEN." width="100%"></a><br><b><a href="https://wen-watt.github.io/compare-wen.html">Compare WEN with any Solana token</a></b><br><sub><b>For everyone.</b> Mint key, freeze key, fees, hooks, who can replace the program below: side by side, presence and not a score.</sub><br><sub><b>For engineers.</b> Nine tokens read by a public job with the slot; where a key is not checked, the table says "not checked here", never "absent".</sub></td></tr>
</table>

## Rights: one document

**Open to everyone, for commercial work too. One duty: say which decisions of QWS you use, and that the ground is WEN.** You decide about your own use, and you carry the responsibility.

| Where | What you find |
|---|---|
| [**Where WEN comes from**](RIGHTS.md#where-wen-comes-from) | first of all: the poem of @weremeow, and its NFT, the mint and the burn as the network shows them |
| [**RIGHTS.md**](RIGHTS.md) | all rights on one page: what holds for you, the line to copy, every document that belongs to it, and which one comes first if two differ |
| [**The same on the web**](https://wen-watt.github.io/qws/protocol/) | with the whole protocol, version 1.2, the path of proof and the questions |
| [PROTOCOL.md](PROTOCOL.md) | the rules, and [section 11](PROTOCOL.md#11-proof-decision-responsibility): what the proof settles, who decides, who is responsible |
| [PROVENANCE.md](PROVENANCE.md) · [what it is built from](qws/RIGHTS.md) · [the time of the decisions](qws/adoption/README.md) · **[the trust proof: who keeps us honest](TRUST-PROOF.md)** · [the technical disclosure](qws/disclosure/README.md) | the evidence: fifteen decisions, P1 to P15, inputs and patents, two clocks |
| [LICENSE](LICENSE) · [NOTICE](NOTICE) · [OPEN-USE.md](OPEN-USE.md) · [AI-POLICY.md](AI-POLICY.md) | the licences, the names that travel with the code, learn and do not clone |

The path: [wen-watt.github.io](https://wen-watt.github.io/) → [QWS, live](https://wen-watt.github.io/qws/) → [rights](https://wen-watt.github.io/qws/protocol/) → [start today](https://wen-watt.github.io/qws/start/).

## The result

| Code | Constant | In plain words |
|---|---|---|
| [K1](RESULT.md#k1--entry) | Entry | One registry entry is SHA-256 of five fields: the domain QWS-001/nullifier/v0, the proof, the sender, the mint and the epoch. Before each field goes its length as u32 big-endian; the epoch itself is u64 little-endian. The entry holds the hash only. |
| [K2](RESULT.md#k2--batch) | Batch | The digest D is SHA-256 of the domain QWS-PQ1/batch/v0, the QWS-001 program, the mint, the registry, the epoch (u64 LE), the count (u16 LE) and the proofs in order, joined without lengths. The sender, the seal program, the algorithm, the network and an expiry are not in D. |
| [K3](RESULT.md#k3--order) | Order | In the recorded transactions two budget commands come first, then k UseProof commands of QWS-001, then one check. Each UseProof looks for a repeat, then for room, then writes. The check looks at owners, the pin, the registry header, D and the seal, in this order. One failure rolls everything back. |
| [K4](RESULT.md#k4--records-per-transaction) | Records per transaction | 22 records without a seal take 1,210 bytes. 17 with a seal take 1,230 of 1,232. In a v1 transaction 61 with a seal take 3,322 bytes, and the limit of 64 instructions binds, not the bytes. |
| [K5](RESULT.md#k5--work-on-devnet) | Work on devnet | Version 1: 17 records with a seal, both keys prepared and pinned, on two deployments: Falcon-512 used 223,143 and 223,287 compute units, ML-DSA-44 319,121 and 318,988. The two seals covered the same 17 records, each in its own registry. |
| [K6](RESULT.md#k6--work-in-the-solana-vm) | Work in the Solana VM | Three runs in CI. ML-DSA-44 used 401,775 compute units at 49 records and 433,195 at 61, the same each time. Falcon-512 used 296,113 to 306,150 at 49 and 327,283 to 337,318 at 61. |
| [K7](RESULT.md#k7--transactions-before-the-first-seal) | Transactions before the first seal | The sealing transaction is the last step. Registry, key, pin and signature need 8 transactions before it for Falcon-512 and 16 for ML-DSA-44. Each later batch needs 2 or 5 for its new signature. The ML-DSA-44 key is prepared once. |
| [K8](RESULT.md#k8--refusals) | Refusals | Version 1: 11 bad attempts, 2 seals, 2 deployments: 44 of 44 refused with the expected code. 4 is another batch or a seal that does not verify, 0x40 another key, 0x44 a second pin, 0x45 a pin without the registry's signature, 1 a repeat. The registries read 0, 0, 17, 17. Version 2 refused 42 of 42, K14. |
| [K9](RESULT.md#k9--room) | Room | A registry in these runs has 64 places in 2,092 bytes. A repeat is refused with REPLAY 1, a new entry without room with FULL 2, and no entry is ever removed. Two full batches of 22 fit and leave 20 places; three sealed batches of 17 fit and leave 13. |
| [K10](RESULT.md#k10--accounts-apart) | Accounts apart | QWS-001 has one more kind of account, and its commands write only to an account of exactly 376 bytes. A registry takes 44 + 32c bytes. No whole c gives 376, so no other command of the program can write over a registry. |
| [K11](RESULT.md#k11--same-bytes) | Same bytes | The seal program 6nit2t… on devnet has the hash of the build that CI repeats from this source with solana-verify and --arch v3. This holds for 6nit2t… only. The earlier Grau9… was built on the keeper's machine, and QWS-001 has no such record yet. |
| [K12](RESULT.md#k12--no-upgrade-key) | No upgrade key | All five programs of version 1 on devnet show Authority: none, and so does version 2. Nobody can change them. A fix is a new program at a new address. |
| [K13](RESULT.md#k13--proved-in-a-model) | Proved in a model | Version 1: 30 Lean 4 theorems, 16 in QWS.lean and 14 in Binding.lean, checked by the kernel without added axioms. They speak about a model. Three things are assumed by name: D has no collision, the key hash has no collision, and the seal accepts one digest, the signed one. A key that signs many batches is covered in the model of version 2, K14: 77 theorems in all, 47 for version 2. |
| [K14](RESULT.md#k14--version-2-on-devnet-locked) | Version 2, on devnet, locked | Version 2 is one program for the registry and the seal. Nothing is written without a seal, the seal names the sender, and a proof enters a registry once for everyone. 28 records fit in one legacy transaction of 1,221 bytes. In the Solana VM, with 1,008 entries already there, they took 202,225 CU with Falcon-512 and 298,036 CU with ML-DSA-44. The program is tested on the host and in the VM, and its model is proved in 47 theorems. It runs on Solana devnet since December 22, 2026 at Hbbwe9sVaBj2XFKz3S6GBXme7CPZadNKi4ruuJ557Us3, with no upgrade key: 42 of 42 bad attempts were refused with the expected code. |

## When an entry is sealed

- **S1.** The check was made by qws-pq-seal (6nit2t… or Grau9…), the program that knows the pin.
- **S2.** The fourth account of the check is this registry.
- **S3.** The transaction succeeded.
- **S4.** Every UseProof of this registry in that transaction is a top-level instruction. The check does not see one made inside another program's call.
- **S5.** The sender is the one you expect.

All five together. Finding a seal check in the transaction is not enough.

## The limits

- **L1.** QWS-001 does not ask for the seal. An entry without S1 to S5 is an entry, not a sealed one.
- **L2.** A version 1 registry is open: any signer may enter any 32 bytes, so its places are shared.
- **L3.** The seal does not name the sender. The same sealed batch sent from another address counts as new entries.
- **L4.** The entry keeps no trace of the seal. The proof of sealing is the transaction, and devnet history may be reset; the records in this repository stay.
- **L5.** The epoch is a number in the instruction. It is not compared with the clock.
- **L6.** What a proof stands for is decided by the application. The program sees 32 bytes. The runs used test values and a test mint.
- **L7.** The chain does not say which registry is the official one, or which comes next. The issuer says it.
- **L8.** SHA-256, Falcon-512 and ML-DSA-44 are taken as published. Runs are tests, Lean proves a model. L2, L3 and S4 were read from the source, not run. No third-party security audit has been made.

QWS protects records, not wallets and not prices. The compute figures compare these builds under this rule; they do not rank the algorithms.

## Where to look

What a reader of a few files cannot see, and its place:

| Code | Question | Place |
|---|---|---|
| W1 | Were the 17 records the same for both seals? | [`pq6.ts`](qws-rs/devnet/pq6.ts) |
| W2 | What are the digests D themselves? | [`digests.json`](qws/digests.json), [`digests.test.mjs`](qws/digests.test.mjs) |
| W3 | What exactly do the registries hold? | [`digests.json`](qws/digests.json) |
| W4 | Where are the setup steps? | [`pq6-devnet-keeper.json`](qws-rs/devnet/pq6-devnet-keeper.json), [`pq6-devnet-6nit2t-keeper.json`](qws-rs/devnet/pq6-devnet-6nit2t-keeper.json) |
| W5 | Where is the capacity of 64? | [`pq6.ts`](qws-rs/devnet/pq6.ts), [`nullifier.rs`](qws-rs/qws-core/src/nullifier.rs) |
| W6 | Can another command of QWS-001 change a registry? | [`threshold.rs`](qws-rs/qws-core/src/threshold.rs), [`result.test.mjs`](qws/result.test.mjs) |
| W7 | Who makes the signatures? | [`host.rs`](qws-rs/qws-pq-seal/tests/host.rs), [`Cargo.toml`](qws-rs/qws-pq-seal/Cargo.toml) |
| W8 | Where are the 14,333 host refusals? | [`stress.rs`](qws-rs/qws-pq-mldsa/tests/stress.rs), [`host.rs`](qws-rs/qws-pq-seal/tests/host.rs) |
| W9 | Do the earlier seal programs use the same D? | [`lib.rs`](qws-rs/qws-pq-verify/src/lib.rs), [`lib.rs`](qws-rs/qws-pq-mldsa/src/lib.rs) |
| W10 | Which axioms do the theorems use? | [`Axioms.lean`](qws-lean/Axioms.lean), [`check.sh`](qws-lean/check.sh) |
| W11 | Can the scripts reach another network or show a key? | [`pq6.ts`](qws-rs/devnet/pq6.ts), [`README.md`](qws-rs/devnet/README.md) |
| W12 | Where is the WEN mint without keys? | [`wen-mint-snapshot.json`](qws-rs/tests-svm/wen-mint-snapshot.json), [`wen_custody.rs`](qws-rs/qws-core/src/wen_custody.rs) |
| W13 | Where are the questions of the record check? | [`record-check-2026-12-22.md`](qws/reviews/record-check-2026-12-22.md) |

## Programs of version 1

Version 2 is one program, `qws-sealed`: see [Version 2, on devnet, locked](#version-2-on-devnet-locked).


| Program | What it does | Key | Seal | 17 proofs + seal | Devnet program ID | Upgrade |
|---|---|---|---|---|---|---|
| **QWS-001** (`qws-rs/qws-program`) | the registry: one use per sender (`REPLAY 1`), a full registry evicts nothing (`FULL 2`) | — | — | — | `2GZEBjHFcYdE2s2gavz1uVA296meVqanWeSAWic7qo7C` | none |
| **qws-pq-verify** (PQ-3) | Falcon-512, general build, over D | 897 B | ≤ 666 B | 657,980 CU | `55v22TexRcutk6r7kc8U8LLZNkP36n3tfJxXpfXc99UG` | none |
| **qws-pq-mldsa** (PQ-5) | ML-DSA-44 with a prepared key, over D | 20,544 B | 2,420 B | 306,660 CU | `BM98jHBsE1aW8RYg4iniXhjvgFMgxYj9rPSSiQULRN1k` | none |
| **qws-pq-seal** (PQ-6) · Falcon-512 | prepared key, pinned to its registry | 1,024 B | 666 B | **223,143 CU** | `Grau9scRs5vrF1X8qXvb5hwNnnWKdSkyJgP7d7rvD2Zu` | none |
| **qws-pq-seal** (PQ-6) · ML-DSA-44 | prepared key, pinned to its registry | 20,544 B | 2,420 B | **319,121 CU** | `Grau9scRs5vrF1X8qXvb5hwNnnWKdSkyJgP7d7rvD2Zu` | none |
| **qws-pq-seal** · verifiable build | the same seal, deployed from the CI verifiable build; hash on chain = build `1d9f6df9…` | | | | `6nit2tURBFD5skeD6LL74G58TaWT2qpXXAFhmikp9Cni` | none |

All records in one readable file: [RECORDS.md](RECORDS.md). Every transaction of every run is recorded unchanged, with its signature and an explorer link, in `qws-rs/devnet/pq3-devnet-keeper.json`, `pq5-devnet-keeper.json`, `pq6-devnet-keeper.json` and `pq6-devnet-6nit2t-keeper.json`. Tests check each record.

## How it works

1. **The entry.** UseProof, an instruction of QWS-001, hashes the proof, its signer, the mint and the epoch, looks for a repeat, then for room, and writes 32 bytes.
2. **The digest D.** The seal program reads the UseProof instructions of its own transaction and rebuilds D: the program, the mint, the registry, the epoch, the count and every proof in order. Change one bit and D changes.
3. **The key pin.** The pin account at `["qws-pin", registry]` holds the algorithm and a hash of the exact key bytes. It is made once, only with the registry's signature (`0x45` without it, `0x44` for a second pin). The check looks at the pin before D, and another key gets `0x40`.
4. **The seal.** Falcon-512 or ML-DSA-44 is verified over D. Another batch, or a signature that does not verify over D, returns `4`. If any step fails, the whole transaction rolls back, and the entries written a moment earlier are gone.
5. **No upgrade key.** Every program is locked with `--final`. A fix is a new program at a new address.

Read an error code together with the program that returned it: QWS-001 `1, 2, 3, 10–16, 20` · qws-pq-verify `4, 0x10–0x12` · qws-pq-mldsa `4, 0x30–0x32` · qws-pq-seal `4, 0x40–0x46` · qws-sealed `0x50–0x5F`. `4` is shared by the three seal programs on purpose.

## Check it

The dates of all decisions, with one command and no package. With `--net` it asks NIST, Solana and Bitcoin themselves:

```bash
node qws/adoption/verify.mjs --net
```

```bash
npm install && npm test
bash qws-lean/check.sh
bash qws-lean/kernels.sh --negative   # six checkers and a false theorem, about 20 minutes: qws-lean/KERNELS.md
(cd qws-rs/qws-pq-seal && cargo test --release)
(cd qws-rs/qws-sealed && cargo test --release)
(cd qws-rs/qws-pq-mldsa && cargo test --release)
solana program show 6nit2tURBFD5skeD6LL74G58TaWT2qpXXAFhmikp9Cni --url devnet
solana-verify build qws-rs/qws-pq-seal --library-name qws_pq_seal --arch v3
solana-verify get-executable-hash qws-rs/qws-pq-seal/target/deploy/qws_pq_seal.so
solana-verify get-program-hash -u devnet 6nit2tURBFD5skeD6LL74G58TaWT2qpXXAFhmikp9Cni
```

The last two print the same hash, `1d9f6df9…b396`. `node --test qws/result.test.mjs` compares every constant above with the records and the source, with no network and no packages. To repeat a devnet run, follow [`qws-rs/devnet/README.md`](qws-rs/devnet/README.md): the scripts refuse any network except devnet, read a one-time CLI key locally, and never print it.

On the host, one seal was accepted and 14,333 altered batches or signatures were refused: 9,180 for ML-DSA-44 (`qws-rs/qws-pq-mldsa/tests/stress.rs`) and 5,153 for Falcon-512 (`qws-rs/qws-pq-seal/tests/host.rs`). How all the checks fit together, and questions readers ask: [DEVNET-STAGE.md](DEVNET-STAGE.md).

## Repository

```
RESULT.md   the result: constants K1–K14, conditions S1–S5, limits L1–L8, where to look W1–W13
RECORDS.md  the records of every run in one readable file
qws/        result.json, the JavaScript model, the specs QWS-001…007, and tests against real serialization and every devnet record
qws-rs/     the programs (qws-program, qws-core, qws-pq-verify, qws-pq-mldsa, qws-pq-seal, and qws-sealed: version 2), LiteSVM runs, devnet scripts and records
qws-lean/   the Lean 4 theorems (QWS.lean, Binding.lean, and Sealed.lean, Sorted.lean for version 2) and check.sh
```

## Version 2, on devnet, locked

[QWS-007](qws/specs/QWS-007-sealed-registry.md) is one program for the registry and the seal. Nothing is written without a seal, the seal names the sender, and a proof enters a registry once for everyone. The program is [`qws-sealed`](qws-rs/qws-sealed/src/lib.rs): tested on the host and in the Solana VM ([record](qws-rs/tests-svm/qws007-vm.json)), its model proved in Lean ([`Sealed.lean`](qws-lean/Sealed.lean), [`Sorted.lean`](qws-lean/Sorted.lean)), and every check in the code watched by a test ([`checks.json`](qws-rs/qws-sealed/checks.json)). It runs on Solana devnet at `Hbbwe9sVaBj2XFKz3S6GBXme7CPZadNKi4ruuJ557Us3` from the verifiable build, with no upgrade key: [what devnet itself says](qws-rs/devnet/sealed-on-chain.json), read once a week by CI. Mainnet is a separate decision, and nothing is deployed there: [what it would protect, and what it would not](MAINNET-SCOPE.md). Reviews are welcome at any time: [REVIEW.md](REVIEW.md).

**Before you build on it:** [notes for integrators](qws-rs/qws-sealed/README.md).
- **Fill the batch.** One seal is checked per transaction. A single record costs about 26 times the compute per entry of a full batch of 28 with Falcon-512, and about 27 times with ML-DSA-44.
- **The client builds legacy transactions, without a lookup table,** and does not switch by the number of records. The 30 records with a table in the specification come from serialization only; no such transaction has been run on devnet.
- **The same key bytes in a new account are the same authority, by design.** A new key means a new registry.
- **Every bad count and length has its own code,** decided before the seal is looked at. A code names the step that a call has reached; the table gives all of them in order.
- **The golden vectors name their byte layout,** version 0, field by field. Rust and JavaScript both walk it and hold the hash of the file.

## Beside us

On December 14, 2026, Squads approved a multisig transaction on Solana mainnet with two post-quantum signers, ML-DSA-44 and Falcon-512, using Blueshift's open verifiers. Their key protects **who acts**: a vote, an account. QWS protects **what is written**: one-time records, sealed by the same two lattices, with each key pinned to its registry. These are two layers of one future: a parallel of use, with no claimed connection. The verifiers inside `qws-pq-mldsa` and `qws-pq-seal` are Blueshift's `solana-ml-dsa` and `solana-falcon512` (MIT).

Layer by layer, with dates anyone can check: [what is theirs, what is ours](qws/notes/ours-and-theirs.md).

## Part of WEN

QWS is one part of a larger open world. The main site and its repository stay canonical; this repository mirrors the QWS code and records.

| Where | What |
|---|---|
| [wen-watt.github.io](https://wen-watt.github.io/) · [repository](https://github.com/wen-watt/wen-watt.github.io) | the Wen Almanac and the Wen Open Lab, where every QWS step is written first |
| [The key and the message](https://wen-watt.github.io/qws/key/) | the result in signs and constants, and the key to them |
| [Where to begin: three places](https://wen-watt.github.io/qws/key/#start) | for an engineer with ten minutes |
| [Keccak in a sealed batch](qws/notes/keccak-share.md) | why Falcon-512 has two prices in the VM, and what a Keccak syscall would touch |
| [Version 2 on devnet, the whole record](qws-rs/devnet/sealed-devnet-keeper.json) | 113 transactions with their bytes, logs and signatures; `node qws-rs/devnet/sealed-check.mjs` checks them without the network |
| [Which limits version 2 closes](qws/reviews/k14-answer-2026-12-22.md) | a public answer, word for word, read against the specification |
| [Two questions, two answers](qws/reviews/two-answers-2026-12-22.md) | what holds, what is open, who should look first; word for word, read against the record |
| [QWS live](https://wen-watt.github.io/qws/) | the web version for everyone: devnet read live, no wallet |
| [QWS page](https://wen-watt.github.io/lab/qws.html) | the whole model, live checks and the technology strip |
| [We Just Completed](https://wen-watt.github.io/posts/we-just-completed-two-post-quantum-seals-one-rule-22-of-22-refused.html) · [Part 1](https://wen-watt.github.io/posts/the-weight-of-every-line-ten-technologies-that-seal-what-is-written.html) · [Part 2](https://wen-watt.github.io/posts/ten-proofs-anyone-can-check-the-weight-given-openly.html) | the road to this result, in three posts |
| [Live proof](https://wen-watt.github.io/lab/live/qws-proof-live.html) | the digest D, digit by digit, in your browser |
| [Sources](https://wen-watt.github.io/sources.html) | every outside link, every devnet transaction |
| [wen-watt/skills](https://github.com/wen-watt/skills) | agent skills from the Wen Open Lab |
| [wen-crypto.com](https://wen-crypto.com/) | the short gateway, in 27 languages |
| The WEN mint | `WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk`: mint and freeze authority none |

## License

Code: Apache-2.0 ([LICENSE](LICENSE)). Texts: CC BY 4.0. Credits: [NOTICE](NOTICE). Open use and the safekeeping of WEN: [OPEN-USE.md](OPEN-USE.md). Agents: [AGENTS.md](AGENTS.md). AI use: learn from WEN, do not clone it ([AI-POLICY.md](AI-POLICY.md)). Security: [SECURITY.md](SECURITY.md).

*Art of Wen, made by a biological mind and a digital mind, a first important stage, material for open learning. Check it yourself… welcome to the world of WEN.*
