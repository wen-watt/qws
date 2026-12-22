# AGENTS.md: QWS

For AI coding agents and assistants working with this repository.

- Start with [RESULT.md](RESULT.md) and `qws/result.json`: the constants K1–K14, the conditions S1–S5 and the limits L1–L8, each with its source. The key to the signs: https://wen-watt.github.io/qws/key/
- Read [OPEN-USE.md](OPEN-USE.md) and [AI-POLICY.md](AI-POLICY.md) first. Learn from WEN; do not clone it.
- Never ask for, accept, store or type a seed phrase or private key. The devnet scripts read a one-time CLI key locally and never print it.
- Devnet only. Mainnet only after the QWS-006 gate and the owner's explicit yes.
- No prices or forecasts. Never write "audited". No "first", "only" or "fastest" claims.
- Keep NOTICE and the credits to Blueshift (MIT verifiers).

Run the checks:
```bash
npm install && npm test
bash qws-lean/check.sh
(cd qws-rs/qws-pq-seal && cargo test --release)
(cd qws-rs/qws-sealed && cargo test --release)
(cd qws-rs/qws-pq-mldsa && cargo test --release)
```
