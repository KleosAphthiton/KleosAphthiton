# Kleos

> *κλέος ἄφθιτον* — imperishable glory, built without a name.

**Builder handle:** `KleosAphthiton`  
**Focus:** Runtime smart contract defense, DeFi security research, Foundry benchmarks.  
**Contact:** KleosAphthiton@proton.me · X: https://x.com/kleosaphthiton_

---

## Current Project

### [SpinGlassGuard](https://github.com/KleosAphthiton/spinglass-guard)
Coupled-state runtime defense module for DeFi protocols. Replaces binary `pause()` switches with graduated cooling: as coupled state variables diverge from baseline, outflows are throttled; at critical stress, high-risk state transitions revert atomically inside the same transaction.

- **Status:** V1 prototype (2-variable), not audited.
- **Benchmark:** Mainnet fork against the real lo0p LendingHookV2 exploit (block 26,637,448) — unguarded borrow drains 62 ETH; guard crystallizes (`H = 127.13e18 >= H_CRIT`) and blocks the 60 ETH outflow atomically.
- **Docs:** [Threat Model](https://github.com/KleosAphthiton/spinglass-guard/blob/main/THREAT_MODEL.md) · [Litepaper](https://github.com/KleosAphthiton/spinglass-guard/blob/main/LITEPAPER.md)

---

## Principles

- Narrow, testable claims over security guarantees.
- Open-source modules, no custody, no TVL cut.
- Fork benchmarks against real historical exploits.
