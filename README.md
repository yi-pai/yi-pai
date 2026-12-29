# Yi Pai

**Founder — Balance_Star**

*DeFi Protocol Engineering & Adversarial Security Auditing*

`Taichung, Taiwan (UTC+8) · Remote-First (APAC & Global)`

**Official website:** [https://yi-pai.github.io](https://yi-pai.github.io)

[GitHub](https://github.com/yi-pai) · [X (@yi_pai2929)](https://x.com/yi_pai2929) · [LinkedIn](https://www.linkedin.com/in/yi-pai) · [uchihaitach0202@gmail.com](mailto:uchihaitach0202@gmail.com)

---

## About Balance_Star

Balance_Star designs, implements, and adversarially reviews DeFi protocol systems. The firm operates on two core pillars: protocol engineering that ships production contracts, and security research that proves or disproves exploitability with executable evidence.

Value at risk in DeFi concentrates at the intersection of EVM internals, state transitions, and economic incentives. Engineering and auditing share one technical bar: specify the invariants, then write and review code that survives hostile execution.

### Two core pillars

| Pillar | Scope |
| --- | --- |
| **DeFi Protocol Engineering & Development** | Architecture, design, and production implementation of concentrated liquidity AMMs, Uniswap v4 hooks, ERC-4626 vaults, lending/oracle systems, and gas-optimized Cancun/EVM smart contracts. |
| **Adversarial DeFi Security Auditing** | Threat modeling, line-by-line and bytecode review, executable Foundry exploit PoCs, stateful invariant fuzzing, and Halmos symbolic verification. |

### Protocol engineering

| Domain | Engineering focus |
| --- | --- |
| **Concentrated Liquidity AMMs & Hooks** | Uniswap v4 hook permissions, custom accounting, dynamic fee curves, packed pool state, LVR/MEV-aware fee overlays |
| **Vaults & Yield Systems** | ERC-4626 share accounting, virtual offsets, rounding discipline, strategy solvency |
| **Lending, Collateral & Oracles** | TWAP construction, liquidation paths, collateral accounting, oracle freshness bounds |
| **EVM & Cancun Internals** | EIP-1153 transient storage (`TSTORE`/`TLOAD`), storage-slot packing, Yul/assembly, gas-optimized hot paths |

### Audit methodology

| Stage | What we do |
| --- | --- |
| **01 · Threat modeling & invariant specification** | Trust boundaries, economic and MEV attack-surface mapping, formal invariant extraction |
| **02 · Manual line-by-line & bytecode review** | EVM storage and transient-storage semantics, assembly edge cases, cross-protocol composability |
| **03 · Adversarial PoCs, fuzzing & symbolic verification** | Executable Foundry exploit PoCs, stateful invariant campaigns, Halmos symbolic proofs |
| **04 · Mitigation review & verification** | Patch verification, regression test suites, severity-ranked remediation guidance |

---

## Public engineering & security research

### [`defi-invariants`](https://github.com/yi-pai/defi-invariants)

Public reference library of **38** defensive invariants.

Each invariant states the property, why it matters, and a Foundry-style check sketch. Coverage: exchanges (**9**), vaults (**10**), lending (**10**), oracles (**9**). MIT licensed. Files: [`exchanges.md`](https://github.com/yi-pai/defi-invariants/blob/main/exchanges.md), [`vaults.md`](https://github.com/yi-pai/defi-invariants/blob/main/vaults.md), [`lending.md`](https://github.com/yi-pai/defi-invariants/blob/main/lending.md), [`oracles.md`](https://github.com/yi-pai/defi-invariants/blob/main/oracles.md).

### [`dynamic-lvr-fee-hook`](https://github.com/yi-pai/dynamic-lvr-fee-hook)

Protocol engineering artifact: Uniswap v4 dynamic LP-fee hook.

Solidity `0.8.26` (Cancun EVM), Uniswap v4 (`v4.0.0`). Single-slot `uint256` packed pool state with measured hook overhead of **`+25,969` gas** (new-block first swap) and **`+26,298` gas** (same-block consecutive swap) vs. baseline pools.

Verification: **18** unit/fuzz tests (**512** runs each), **8,192** stateful invariant calls (**0** reverts), Halmos symbolic verification (`check_ewmaBounded` proved across **8** paths). Specification and threat model: [`docs/SPEC.md`](https://github.com/yi-pai/dynamic-lvr-fee-hook/blob/main/docs/SPEC.md), [`docs/THREAT_MODEL.md`](https://github.com/yi-pai/dynamic-lvr-fee-hook/blob/main/docs/THREAT_MODEL.md).

### [`defi-security-pocs`](https://github.com/yi-pai/defi-security-pocs)

Adversarial security research: four Foundry modules.

Solidity `0.8.28` (Cancun EVM), Foundry — **6 test suites / 13 passing tests**, **256-run** fuzz campaigns.

| Module | Focus |
| --- | --- |
| `01-eip1153-tstore-hook-persistence` | Cross-call transient storage persistence in Uniswap v4-style hooks |
| `02-erc4626-inflation-defense` | First-depositor share inflation attack and virtual shares/assets mitigation |
| `03-amm-readonly-reentrancy-guard` | AMM callback read-only reentrancy and locked-state defense |
| `04-twap-oracle-manipulation-defense` | Single-block spot manipulation and TWAP/deviation-bounded defense |

---

## Hiring — build Balance_Star with us

Balance_Star is hiring across both pillars. The firm is remote-first across APAC and globally. Applications receive **direct technical review by the founder**.

**Open roles**

- **Senior DeFi Protocol Engineers** — Architecture, design, and production implementation of concentrated liquidity AMMs, Uniswap v4 hooks, ERC-4626 vaults, lending/oracle systems, and gas-optimized Cancun/EVM smart contracts
- **Senior Smart Contract Security Researchers / Auditors** — Threat modeling, line-by-line and bytecode review, executable Foundry exploit PoCs, stateful invariant fuzzing, and Halmos symbolic verification

Send your GitHub, public protocol work, PoCs, or audit write-ups to `uchihaitach0202@gmail.com` or X DM `@yi_pai2929`.

---

## Connect & inquiries

**Stack:** `Solidity (0.8.26–0.8.28, Cancun) · Foundry · Halmos · Yul / EVM Assembly · Uniswap v4 · EIP-1153`

| | |
| --- | --- |
| **Website** | [https://yi-pai.github.io](https://yi-pai.github.io) |
| **GitHub** | [github.com/yi-pai](https://github.com/yi-pai) |
| **X** | [@yi_pai2929](https://x.com/yi_pai2929) |
| **LinkedIn** | [in/yi-pai](https://www.linkedin.com/in/yi-pai) |
| **Email** | [uchihaitach0202@gmail.com](mailto:uchihaitach0202@gmail.com) |

Protocol engineering engagements, audit inquiries, and direct technical introductions are welcome.
