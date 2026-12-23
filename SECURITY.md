# Security

**Devnet only. No third-party security audit has been made** ([the result and its limits](RESULT.md#limits)). Nothing here holds or moves value, and no program in this repository is deployed to mainnet. Mainnet is a separate decision of the owner.

> **Wen and QWS.** Wen is a cat on Solana. Its token has had no mint key and no freeze key since launch: nobody can print more of it or freeze it. QWS carries that idea from a token to a record: a receipt, a warranty or a pass that counts once, with no key behind the rule. Home: [wen-watt.github.io](https://wen-watt.github.io/) · the one WEN contract and how to check it: [`WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk`](https://wen-watt.github.io/posts/how-to-check-wen-token-contract-address.html). QWS does not touch the token; its devnet runs use a test mint.

**Report a problem:** open an issue on this repository. If it is sensitive, use [private reporting](https://github.com/wen-watt/qws/security/advisories/new): only the maintainers see it. Never put a secret, a private key or a seed phrase into a report. There is no bounty. Every confirmed finding is credited in the changelog and on the main site, with the reporter's consent.

**What we publish, and when.** The code, the tests, the records and the limits are public, and so are our answers to questions about them: a rule that is only safe while it is hidden is not safe. One thing waits: a weakness that is new and not yet closed. We confirm it, prepare the fix, which here means a new program at a new address, and publish both together, with thanks to the finder.

**In scope:**
- the programs under `qws-rs/`: QWS-001 (`qws-program`), `qws-pq-verify`, `qws-pq-mldsa`, `qws-pq-seal` and `qws-sealed` (version 2);
- the digest D, the key pin and the error codes;
- the Lean statements in `qws-lean/`.

**Out of scope:**
- the upstream verifiers (report to Blueshift);
- Solana itself;
- any wallet.

**What never happens here:** we never ask for a seed phrase or a private key. Our programs have no upgrade key (Authority: none), so a fix is a new program at a new address.
