# TruncatedOracle - One-Pager

## 1. Purpose & Context

* **What it does** - Records at most one observation per pool per timestamp for time-weighted queries (`observe`, `observeSingle`).
* **Where it lives** - [TruncGeoOracleMulti](TruncGeoOracleMulti.md) uses the library before swaps and liquidity changes.
* **Who calls it**:
  * Write-path: Spot → `recordObservation` → `write`
  * Read-path: DEX fee logic, TWAP helpers, external contracts -> `observe*`.

### Key Features
* **Tick Movement Capping** - Prevents oracle manipulation by limiting maximum tick movement between observations
* **Ring Buffer Storage** - The array holds 65,535 observations. Automatic growth stops at 1,024.
* **Time-Weighted Queries** - Supports TWAP calculations with binary search over historical data

## 2. Trust & Threat Model

| Actor | Trust Level | Possible Abuse / Mitigation |
|-------|-------------|------------------------------|
| **Hook / Pool** | Must provide monotonic timestamps & hard-capped `tick`s. | |
| **Block producer** | Can reorder txs but cannot forge timestamp gaps ≥ 900 s (EVM rule). | |
| **User / LP** | Only indirect influence via trades; cannot call oracle directly. | |
| **L1 re-org** | Out of scope; handled by canonical-chain finality. | |

## 3. Observation storage

Each [`Observation`](../../src/libraries/TruncatedOracle.sol) occupies two storage slots.
Slot numbers are relative to the start of each observation. Byte offsets start at zero in each slot.

| Slot | Byte offset | Field | Type |
|-----:|------------:|-------|------|
| 0 | 0 | `blockTimestamp` | `uint32` |
| 0 | 4 | `prevTick` | `int24` |
| 0 | 7 | `tickCumulative` | `int56` |
| 1 | 0 | `secondsPerLiquidityCumulativeX128` | `uint160` |
| 1 | 20 | `initialized` | `bool` |

[`TruncGeoOracleMulti`](../../src/TruncGeoOracleMulti.sol) stores `index`, `cardinality` and
`cardinalityNext` separately in `states[poolId]`.

## 4. External API

| Function | Gas (happy) | Reverts | Comment |
|----------|-------------|---------|---------|
| `initialize(uint32 time, int24 tick)` | ~5k | - | one-time setup |
| `write(uint32 ts, int24 tick, uint128 liq, uint24 maxTicks)` | ~25k (no cap) | `OracleCardinalityCannotBeZero` | inserts / rotates |
| `grow(uint16 current, uint16 next)` | O(next-current) | - | allocates buffer |
| `observe(uint32 nowTs, uint32[] calldata secondsAgos, …)` | O(n log c) | `TargetPredatesOldestObservation` | binary search |
| `observeSingle(uint32 nowTs, uint32 secondsAgo, …)` | O(log c) | same | thin wrapper |

## 5. Oracle Invariants

| ID | Property (holds after every write) | Why it matters |
|----|-----------------------------------|----------------|
| **I1** | `cardinality ≥ 1` | prevents division-by-zero & empty reads |
| **I2** | `index < cardinality` | always points to a valid slot |
| **I3** | `initialized == true` for slot at `index` | the latest observation is usable |
| **I4** | `obs[i].blockTimestamp` strictly increases modulo 2³² | ensures time monotonicity even across wrap |
| **I5** | `tickCumulative` is non-decreasing | required for TWAP maths (`Δcum / Δt`) |
| **I6** | `secondsPerLiquidityCumulativeX128` is non-decreasing | same as I5 for liquidity-weighted metrics |
| **I7** | `abs(prevTick - tick) ≤ 9126` (enforced pre-oracle) | bounds all arithmetic to 48-bit range |
| **I8** | For `cardinality == 1`, any query with `target < only.blockTimestamp` **reverts** | avoids phantom interpolation before first observation |
| **I9** | `write` returns before `transform` if the latest timestamp matches | preserves the first observation |
| **I10** | `observe*` never panics (overflow/underflow) for valid inputs | API guarantee for integrators |