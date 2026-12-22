# Security

**Devnet only. No third-party security audit has been made** ([the result and its limits](RESULT.md#limits)). Nothing here holds or moves value, and no program in this repository is deployed to mainnet. Mainnet is a separate decision of the owner.

**Report a problem:** open an issue on this repository. If it is sensitive, open an issue that asks for a private channel and leave the details out. There is no bounty. Every confirmed finding is credited in the changelog and on the main site, with the reporter's consent.

**In scope:**
- the programs under `qws-rs/`: QWS-001 (`qws-program`), `qws-pq-verify`, `qws-pq-mldsa`, `qws-pq-seal` and `qws-sealed` (version 2, not deployed);
- the digest D, the key pin and the error codes;
- the Lean statements in `qws-lean/`.

**Out of scope:**
- the upstream verifiers (report to Blueshift);
- Solana itself;
- any wallet.

**What never happens here:** we never ask for a seed phrase or a private key. Our programs have no upgrade key (Authority: none), so a fix is a new program at a new address.
