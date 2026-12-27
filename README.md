# Yi Pai

**Founder & Lead Security Researcher — Balance_Star**

*Independent DeFi Protocol Security Auditing, Adversarial Research & Formal Verification*

`Taichung, Taiwan (UTC+8) · Remote-First (APAC & Global)`

---

## About Balance_Star

Balance_Star is an independent security auditing firm focused on DeFi protocols. Most production failures sit at the intersection of EVM internals, state transitions, and economic incentives—not in checklist items. We audit adversarially: map trust boundaries, model MEV and economic attack surfaces, and prove or disprove exploitability with executable evidence rather than narrative review.

### Audit scope

| Domain | Attack surfaces & verification focus |
| --- | --- |
| **Concentrated Liquidity AMMs & Hooks** | Uniswap v4 hooks, custom accounting, dynamic fee curves, LVR/MEV and toxic flow |
| **Vaults & Yield Systems** | ERC-4626 share inflation, donation and rounding edge cases, accounting and strategy solvency |
| **Lending, Collateral & Oracles** | TWAP/spot manipulation, liquidation edge cases, bad-debt cascades, oracle staleness |
| **EVM & Cancun Internals** | EIP-1153 transient storage (`TSTORE`/`TLOAD`) persistence, read-only reentrancy, Yul/assembly, storage-slot packing |

---

## Audit methodology

| Stage | What we do |
| --- | --- |
| **01 · Threat modeling & invariant specification** | Trust boundaries, economic and MEV attack-surface mapping, formal invariant extraction |
| **02 · Manual line-by-line & bytecode review** | EVM storage and transient-storage semantics, assembly edge cases, cross-protocol composability |
| **03 · Adversarial PoCs, fuzzing & symbolic verification** | Executable Foundry exploit PoCs, stateful invariant campaigns, Halmos symbolic proofs |
| **04 · Mitigation review & verification** | Patch verification, regression test suites, severity-ranked remediation guidance |

---

## Public security research & engineering

### [`defi-security-pocs`](https://github.com/yi-pai/defi-security-pocs)

Solidity `0.8.28` (Cancun EVM), Foundry — **6 test suites / 13 passing tests**, **256-run** fuzz campaigns.

Four executable PoC and mitigation modules:

| Module | Focus |
| --- | --- |
| `01-eip1153-tstore-hook-persistence` | Cross-call transient storage persistence in Uniswap v4-style hooks |
| `02-erc4626-inflation-defense` | First-depositor share inflation attack and virtual shares/assets mitigation |
| `03-amm-readonly-reentrancy-guard` | AMM callback read-only reentrancy and locked-state defense |
| `04-twap-oracle-manipulation-defense` | Single-block spot manipulation and TWAP/deviation-bounded defense |

### [`dynamic-lvr-fee-hook`](https://github.com/yi-pai/dynamic-lvr-fee-hook)

Solidity `0.8.26` (Cancun EVM), Uniswap v4 (`v4.0.0`). Single-slot `uint256` packed pool state with measured hook overhead of **`+25,969` gas** (new-block first swap) and **`+26,298` gas** (same-block consecutive swap) vs. baseline pools.

Verification: **18** unit/fuzz tests (**512** runs each), **8,192** stateful invariant calls (**0** reverts), Halmos symbolic verification (`check_ewmaBounded` proved across **8** paths). Specification and threat model: [`docs/SPEC.md`](https://github.com/yi-pai/dynamic-lvr-fee-hook/blob/main/docs/SPEC.md), [`docs/THREAT_MODEL.md`](https://github.com/yi-pai/dynamic-lvr-fee-hook/blob/main/docs/THREAT_MODEL.md).

---

## Hiring — build Balance_Star with us

Balance_Star is research-first, remote across APAC and globally, with direct technical ownership and minimal process overhead. We are looking for senior engineers who ship adversarial evidence, not slide decks.

**Open roles**

- **Senior Smart Contract Security Researcher / Auditor** — Deep Solidity and EVM internals, executable Foundry PoCs, DeFi protocol and economic attack vectors
- **Protocol & Formal Verification Engineer** — Foundry stateful fuzzing and invariant suites, Halmos/symbolic execution, Yul/assembly optimization

**Apply directly to the founder.** Send your GitHub, public PoCs, or audit write-ups to `uchihaitach0202@gmail.com` or X DM `@yi_pai2929` — no HR screening hoops.

---

## Connect & audit inquiries

**Stack:** `Solidity (0.8.26–0.8.28, Cancun) · Foundry · Halmos · Yul / EVM Assembly · Uniswap v4 · EIP-1153`

| | |
| --- | --- |
| **Email** | [uchihaitach0202@gmail.com](mailto:uchihaitach0202@gmail.com) |
| **X** | [@yi_pai2929](https://x.com/yi_pai2929) |
| **LinkedIn** | [in/yi-pai](https://www.linkedin.com/in/yi-pai) |

DeFi protocol audit inquiries and direct engineering introductions are welcome.