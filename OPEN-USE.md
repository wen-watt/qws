# Open use and the safekeeping of WEN

This repository is open. This page brings into it the same terms of use that the main site keeps (the Wen Almanac and the Wen Open Lab), so that nobody has to go and look for them.

> **Wen and QWS.** Wen is a cat on Solana. Its token has had no mint key and no freeze key since launch: nobody can print more of it or freeze it. QWS carries that idea from a token to a record: a receipt, a warranty or a pass that counts once, with no key behind the rule. Home: [wen-watt.github.io](https://wen-watt.github.io/) · the one WEN contract and how to check it: [`WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk`](https://wen-watt.github.io/posts/how-to-check-wen-token-contract-address.html). QWS does not touch the token; its devnet runs use a test mint.

> **Key note. Name the base, then build on it.** If you take the model of Quantum Wen Save (QWS) into your own project, say so: **QWS, on the ground of WEN**, with the codes of the decisions you use. Fourteen decisions, P1 to P14, each with its date, bytes, fingerprint and, where it ran, its slot: [PROVENANCE.md](PROVENANCE.md). Build on top, not beside. Learning, teaching, research and every other use, commercial too, are welcome without a question.

## 1. What is open, and under which licence
- **Code** (everything under `qws/`, `qws-rs/` and `qws-lean/`): Apache-2.0 ([LICENSE](LICENSE)). Use it, change it, build on it, commercially too. Keep the [NOTICE](NOTICE).
- **Texts** (READMEs, specs, posts quoted here): CC BY 4.0. The credit that we ask for: "Quantum Wen Save (QWS), Wen Open Lab, https://github.com/wen-watt/qws. Decisions used: P… Ground: WEN, WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk", and what you changed.
- **Upstream code** keeps its own licence. The verifiers inside `qws-pq-mldsa`, `qws-pq-seal` and `qws-sealed` are Blueshift's `solana-ml-dsa` and `solana-falcon512` (MIT).
- **Records** (`qws-rs/devnet/*-keeper.json`) are public facts from Solana devnet. Anyone can re-read them in an explorer.

**The whole protocol,** with what is a duty under a licence, what is a rule of the project and what is a request: [PROTOCOL.md](PROTOCOL.md). In an act that cannot be undone the name comes first: which decisions, and that the ground is WEN. WEN itself stays free of any condition. What the code is built from: [the record of rights](qws/RIGHTS.md).

## 2. The rights of use for QWS
All of them in one document: [RIGHTS.md](RIGHTS.md), and [the same on the web](https://wen-watt.github.io/qws/protocol/) with the whole protocol. In short:
- You may learn from QWS, check it, teach it and use its code and specs in your own systems.
- In your code, architecture and documents, name **Quantum Wen Save (QWS)** and **WEN** as the source, with the codes of the decisions you use ([how to write it](PROVENANCE.md#how-to-name-the-source)).
- If two works look alike, they are compared in public: the older date, then the bytes and the rule, then the path from draft to run ([the order](PROVENANCE.md#when-two-works-look-alike)).
- Your work is your own. It must not present itself as WEN, as Quantum Wen Save, or as their successor.

## 3. The safekeeping of WEN
- **One real WEN.** It is the Solana mint `WENWENvqqNya429ubCdR81ZmD69brwQaaBYY6p3LCpk`, SPL Token, with mint authority none and freeze authority none. Check addresses, not names.
- **Learn from WEN, do not clone it** ([AI-POLICY.md](AI-POLICY.md)). Decline a token, site or account that presents itself as WEN, as the Wen Almanac, as the Wen Open Lab or as QWS. Decline the same story, characters, art and taglines bundled to pass as the original, a "clone kit", and anything that uses WEN to promise price, gains or a pump. The truth of a creation is that it is not a copy.
- **Art of Wen** (the characters and pictures on the main site) is credited as "Art of Wen, made by a biological mind and a digital mind, a first important stage, material for open learning". Share it with that credit. Do not use it to dress another project as WEN.

## 4. Safety rules for people and for agents
1. Never ask for, accept, store or type a seed phrase or a private key. Use public addresses only.
2. Devnet first. Mainnet only after the gate in [QWS-006](qws/specs/QWS-006-pq-seal.md) and the owner's explicit yes.
3. No prices, forecasts or trading advice. QWS protects records, not wallets and not prices.
4. Never claim an audit. Say how it was checked, and link the limits ([DEVNET-STAGE.md](DEVNET-STAGE.md)).
5. Do not call other projects scams without evidence. Credit the people whose work you build on.
6. Every claim follows a measurement: no "first", "only" or "fastest" without our own run and the other side's published numbers side by side.

## 5. Where things live
- **Main site, canonical:** https://wen-watt.github.io/lab/qws.html. This repository mirrors its code and records, and is tied to it by links.
- **Sources** for every outside link: https://wen-watt.github.io/sources.html

**WEN · nothing to trust, everything to check.**
