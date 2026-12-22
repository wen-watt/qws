# QWS · Quantum Wen Save

**One-time records on Solana under a post-quantum seal, with no key behind the rules.**
A receipt, a warranty or a pass is written once, sealed by Falcon-512 or ML-DSA-44 over exactly the batch its transaction records, and no program instruction can rewrite it. **WEN · nothing to trust, everything to check.**

**See it live, as anyone can:** [wen-watt.github.io/qws](https://wen-watt.github.io/qws/) reads Solana devnet from your browser, with no wallet: the programs, the registries and their pinned keys.

Canonical home: [wen-watt.github.io/lab/qws.html](https://wen-watt.github.io/lab/qws.html) · the whole road in one post: [One Seal, Two Lattices](https://wen-watt.github.io/posts/one-seal-two-lattices-falcon-512-and-ml-dsa-44-over-the-same-batch.html) · **devnet only** · [how it was checked, and the limits](DEVNET-STAGE.md)

## We just completed (Solana devnet, December 21, 2026)

- **Falcon-512 + ML-DSA-44.** One locked rule accepted two post-quantum seals over the same batch. Falcon-512 sealed 17 one-time proofs in **223,143 CU** and ML-DSA-44 in **319,121 CU**, each in one 1,230-byte transaction.
- **Key pin.** Each post-quantum key is pinned to its registry, once, and only with the registry's own signature. Any other key is refused with `0x40` before a single lattice operation.
- **S1 on chain.** 22 forgeries and wrong keys were sent; **all 22 were refused**, each with its own code, and nothing was written. On December 22 the same suite ran on the program from the verifiable build, `6nit2t…`: again **22 of 22**, 44 in all.
- **ML-DSA-44, naive vs prepared.** The naive path spent all 1,400,000 CU and failed; the prepared key passed at 306,660 CU.
- **Lean 4.** The binding is proved: if the seal accepts a batch, it is the signed batch, and a key that is not pinned is refused. **30 theorems**, standard axioms only.
- **Authority: none.** Every program of the run is locked. Nobody, including us, can change the rules.
- **SIMD-0742.** From real serialization, an 8,192-byte transaction holds **61 proofs**. The limit is the 64-instruction trace, not the bytes.

## Programs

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

1. **The digest D.** D = SHA-256 of `"QWS-PQ1/batch/v0"`, the program, the mint, the registry, the epoch, the count and every proof in order. Change one bit and D changes.
2. **One seal, one batch, one transaction.** The checking program reads the UseProof instructions of its own transaction, rebuilds D and checks the seal over D. Any mismatch returns `4` (BAD_DIGEST). The whole transaction fails and no proof is recorded.
3. **The key pin (PQ-6).** The pin account at `["qws-pin", registry]` holds the algorithm and a hash of the exact key bytes. It is made once, only with the registry's signature (`0x45` without it, `0x44` for a second pin). Verify checks the pin first: any other key gets `0x40`.
4. **Zero keys.** Every program is locked with `--final`. A fix is a new program at a new address.

Error codes are kept apart by program: QWS-001 `1, 2, 3, 10–16, 20` · qws-pq-verify `4, 0x10–0x12` · qws-pq-mldsa `4, 0x30–0x32` · qws-pq-seal `4, 0x40–0x46`.

## Proved, tested, measured

| | What | Where |
|---|---|---|
| **Lean 4** | 30 theorems: the batch bound (`batch_bound`, `refuses_23`), the registry (`no_replay`, `never_evict`), the binding (`binding`, `code4`, `nothing_written`) and the pin (`pin_binds`, `unpinned_refused`, `pin_once`); standard axioms only | `qws-lean/` · `bash qws-lean/check.sh` |
| **S1 on the host** | ML-DSA-44: 1 accepted, 9,180 refused, plus 64 other keys refused. Falcon-512: 1 accepted, 5,153 refused | `qws-rs/qws-pq-mldsa/tests/stress.rs` · `qws-rs/qws-pq-seal/tests/host.rs` |
| **S1 on devnet** | 22 of 22 refusals with the expected code, on two deployments | `qws-rs/devnet/pq6.ts` · `pq6-devnet-keeper.json` · `pq6-devnet-6nit2t-keeper.json` |
| **Constants from bytes** | B = 22 in a legacy transaction; 17 with the seal (1,230 of 1,232 B); 61 at 8,192 B (trace binds) | `qws/batch-constant.mjs` · `qws/pq6-sizes.mjs` |
| **The divisor** | CU per proof at 17: Falcon prepared 13,126 · ML-DSA prepared 18,771 | `qws/pq6-record.test.mjs` |
| **In the Solana VM, 49 and 61 proofs** | ML-DSA-44 401,775 CU at 49 (8,199 per proof), 433,195 at 61; Falcon-512 296,113–306,150 at 49, 327,283–337,318 at 61 (three CI runs) | `qws-rs/tests-svm/pq6-vm-ci.json` · `measure` workflow |
| **Verifiable build** | `solana-verify` in CI, hash `1d9f6df9…`; `6nit2t…` on devnet was deployed from it and has the same hash | `measure` workflow, job `verifiable` |

## Repository

```
qws/        the JavaScript model, the specs QWS-001…006, and tests against real serialization and every devnet record
qws-rs/     the programs (qws-program, qws-core, qws-pq-verify, qws-pq-mldsa, qws-pq-seal), LiteSVM runs, devnet scripts and records
qws-lean/   the Lean 4 theorems (QWS.lean, Binding.lean) and check.sh
```

## Run it

```bash
npm install && npm test
bash qws-lean/check.sh
(cd qws-rs/qws-pq-seal && cargo test --release)
(cd qws-rs/qws-pq-mldsa && cargo test --release)
solana program show Grau9scRs5vrF1X8qXvb5hwNnnWKdSkyJgP7d7rvD2Zu --url devnet
solana-verify get-program-hash -u devnet 6nit2tURBFD5skeD6LL74G58TaWT2qpXXAFhmikp9Cni   # = 1d9f6df9…, the verifiable build
```

To repeat a devnet run, follow [`qws-rs/devnet/README.md`](qws-rs/devnet/README.md). The scripts refuse any network except devnet, read a one-time CLI key locally, and never print it.

## Questions readers ask

Is the registry a ring? How does a 2,420-byte signature fit in 1,230 bytes? Does Lean prove the Rust program? What does "used once" mean? How do the checks work together? Answered from the code in [DEVNET-STAGE.md](DEVNET-STAGE.md#questions-readers-ask-answered-from-the-code).

## Next: version 2 (design)

[QWS-007](qws/specs/QWS-007-sealed-registry.md) is one program that is both the registry and the seal check. Nothing is written without a seal, the seal names the sender, and each proof enters once for everyone. By serialization it holds 28 records in one sealed legacy transaction, against 17 now. The program is not written yet.

## Beside us

On December 14, 2026, Squads approved a multisig transaction on Solana mainnet with two post-quantum signers, ML-DSA-44 and Falcon-512, using Blueshift's open verifiers. Their key protects **who acts**: a vote, an account. QWS protects **what is written**: a batch of one-time records, sealed by the same two lattices, with each key pinned to its registry. These are two layers of one future: a parallel of use, with no claimed connection. The verifiers inside `qws-pq-mldsa` and `qws-pq-seal` are Blueshift's `solana-ml-dsa` and `solana-falcon512` (MIT).

## What we do not claim

- Not "the first", not "the only path", not "faster than everyone". The Falcon and ML-DSA numbers compare these builds under this rule; they are not a ranking of the algorithms.
- Devnet only. No third-party security audit has been made; what was checked, and what was not: [DEVNET-STAGE.md](DEVNET-STAGE.md).
- The seal covers transactions that include the seal check; QWS-001 does not ask for it itself.
- One use is counted per sender: the registry entry names the sender, the seal does not.
- The Lean binding rests on two named assumptions: the digest has no collision, and the signature cannot be forged.
- No prices, no forecasts. QWS protects records, not wallets and not prices.

## Before mainnet

The gate is written in [QWS-006](qws/specs/QWS-006-pq-seal.md): devnet run ✓, records ✓, Lean ✓, lock ✓, a one-page scope ✓ ([MAINNET-SCOPE.md](MAINNET-SCOPE.md)), a verifiable build ✓ and a deployment from it ✓ (Dec 21: `6nit2tURBFD5skeD6LL74G58TaWT2qpXXAFhmikp9Cni`, hash on chain = build `1d9f6df9…b396`, locked), the scope of the seal settled ✓ (Dec 22), the owner's yes ✓. The same 22 of 22 refusals on `6nit2t…` ✓ (Dec 22): the devnet stage is closed. The mainnet deployment itself is a separate decision. How the devnet stage was checked, why we do not wait, and the limits: [DEVNET-STAGE.md](DEVNET-STAGE.md). Reviews are welcome at any time: [REVIEW.md](REVIEW.md).

## Part of WEN

QWS is one part of a larger open world. The main site and its repository stay canonical; this repository mirrors the QWS code and records.

| Where | What |
|---|---|
| [wen-watt.github.io](https://wen-watt.github.io/) · [repository](https://github.com/wen-watt/wen-watt.github.io) | the Wen Almanac and the Wen Open Lab, where every QWS step is written first |
| [QWS live](https://wen-watt.github.io/qws/) | the web version for everyone: devnet read live, no wallet |
| [QWS page](https://wen-watt.github.io/lab/qws.html) | the whole model, live checks and the technology strip |
| [We Just Completed](https://wen-watt.github.io/posts/we-just-completed-two-post-quantum-seals-one-rule-22-of-22-refused.html) · [Part 1](https://wen-watt.github.io/posts/the-weight-of-every-line-ten-technologies-that-seal-what-is-written.html) · [Part 2](https://wen-watt.github.io/posts/ten-proofs-anyone-can-check-the-weight-given-openly.html) | the December 21 results, ten technologies, ten proofs |
| [Live proof](https://wen-watt.github.io/lab/live/qws-proof-live.html) | the digest D, digit by digit, in your browser |
| [Sources](https://wen-watt.github.io/sources.html) | every outside link, every devnet transaction |
| [wen-watt/skills](https://github.com/wen-watt/skills) | agent skills from the Wen Open Lab |
| [wen-crypto.com](https://wen-crypto.com/) | the short gateway, in 27 languages |
| The WEN mint | `WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk`: mint and freeze authority none |

## License

Code: Apache-2.0 ([LICENSE](LICENSE)). Texts: CC BY 4.0. Credits: [NOTICE](NOTICE). Open use and the safekeeping of WEN: [OPEN-USE.md](OPEN-USE.md). Agents: [AGENTS.md](AGENTS.md). AI use: learn from WEN, do not clone it ([AI-POLICY.md](AI-POLICY.md)). Security: [SECURITY.md](SECURITY.md).

*Art of Wen, made by a biological mind and a digital mind, a first important stage, material for open learning. Check it yourself… welcome to the world of WEN.*
