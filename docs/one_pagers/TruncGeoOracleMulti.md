# TruncGeoOracleMulti - One-Pager

Adaptive tick-cap oracle safeguarding Uniswap V4 pools

## 1. Purpose & Context

* **What** - Maintains a rolling tick-history and enforces a geometrically truncated "max-ticks-per-block" cap that auto-tunes to pool volatility.
* **Where** - Lives beside the Spot (FullRange) Hook; the Hook invokes it every swap, governance touches it only for setup/tuning.
* **Who**:
  * **Spot hook** - `initializeOracleForPool`, `recordObservation`, `updateCapFrequency`.
  * **Governance** - `refreshPolicyCache`, `setAutoTunePaused`.
  * **Read-path** - Off-chain indexers & tests (`getLatestObservation`, `getMaxTicksPerBlock`, `isOracleEnabled`).

## 2. Trust & Threat Model

| Actor | Trust | Abuse → Mitigation |
|-------|-------|-------------------|
| Governance owner | High | Mis-sets caps → `PolicyValidator.validate()` enforces bounds |
| PoolManager (hook) | Med | Swap spam → `maxTicksPerBlock` cap + `nonReentrant` |
| Liquidity provider | Low | Price manipulation → oracle truncates excess ticks |
| Random EOA / bot | None | All mutating funcs are `onlyOwner` or hook-gated |
| Miner / block-prod. | None | Time skew limited; oracle stamps `block.timestamp` internally |

## 3. Key Storage Layout

| Category | Variable(s) | Default / Range |
|----------|------------|-----------------|
| Ring buffer | `observations[id][65535]` (direct array) · `states[id]` | Empty |
| Adaptive cap | `maxTicksPerBlock[id]` | uint24 1 – 500 bps |
| Policy cache | `_policy[id]` (minCap, maxCap, stepPpm, budgetPpm, decayWindow, updateInterval) | All zero until validated |
| Auto-tune flags | `autoTunePaused[id]` bool, `_lastMaxTickUpdate[id]` uint32 | false, 0 |
| Constants | `ONE_DAY_PPM`, `CAP_FREQ_MAX`, `MAX_CARDINALITY_TARGET` | Compile-time |

## 4. External API (happy-path)

```solidity
function initializeOracleForPool(PoolKey calldata key, int24 initialTick) external;
function recordObservation(PoolId poolId, int24 tickToRecord) external;
function updateCapFrequency(PoolId poolId, bool capOccurred) external;
function refreshPolicyCache(PoolId pid) external;             // owner – syncs _policy from IPoolPolicy
function setAutoTunePaused(PoolId pid, bool paused) external; // owner – toggle auto-tune
function getLatestObservation(PoolId pid)
        external view returns (int24 tick, uint32 ts);
```

Spot calls `recordObservation` before swaps, liquidity additions and nonzero removals.
The oracle reads liquidity and may grow the ring before `write` checks the timestamp.
Repeated calls at that timestamp keep the first observation, even if capacity grows.

After each swap Spot checks the tick move and calls `updateCapFrequency` unless auto-tuning
is paused. Pausing auto-tuning leaves the fee manager notification active.
See the [swap flow](../AEGIS_Statement_of_Intended_Behavior.md#swap-flow).

## 5. Events Cheat-Sheet

| Event | Fired on | Why it matters |
|-------|----------|----------------|
| `OracleConfigured` | `initializeOracleForPool` | Confirms hook/oracle linkage |
| `PolicyCacheRefreshed` | `refreshPolicyCache` | Signals new policy params |
| `MaxTicksPerBlockUpdated` | Auto-tune step | Off-chain risk models listen |
| `TickCapParamChanged` | Upstream policy contract edit | Auditable config change |
| `AutoTunePaused` | Governance pause/unpause | Incident response flag |

## 6. Critical Invariants & Reverts

1. **Policy sanity** - `PolicyValidator.validate()` rejects zero/illogical caps.
2. **Hook exclusivity** - Only the hook can initialise a pool, record observations or update CAP frequency.
3. **Ring bounds** - Auto-growth stops at `MAX_CARDINALITY_TARGET` (1024), but manual growth can reach full array size (65535).
4. **Cap step-limit** - `maxTicksPerBlock` moves ≤ stepPpm per updateInterval.
5. **Re-entrancy** - `recordObservation` uses `nonReentrant`.

## 7. Governance / Upgrade Flow

1. Deploy new `IPoolPolicy` contract with fresh params.
2. Call `refreshPolicyCache(pid)` – caches & validates.
3. Leave auto-tune on for normal ops; pause via `setAutoTunePaused` during incidents.
4. Contract is non-upgradeable; future versions require redeploy + hook pointer update.

## 8. Dev & Ops Tips

* Test moves at and just beyond `maxTicksPerBlock` in both policy modes. Check the first
  observation and the next swap's dynamic fee at the same timestamp.
* Keep `MAX_CARDINALITY_TARGET` (1024) for efficient ring buffer operations.
* Index `MaxTicksPerBlockUpdated` to plot real-time volatility.
* Use `CAP_FREQ_MAX` to bound autotune gas in extreme markets.

## 9. Security Considerations

| Risk | Mitigation |
|------|------------|
| Oracle DoS via swap flood | Hard cap on autotune frequency (`CAP_FREQ_MAX`) + ring mask overflow-safe |
| Governance key compromise | Recommend timelock/multisig; invalid caps revert in validator |
| Tick precision overflow/underflow | SafeCast on every cast to int24 |
| Cross-chain replay | Storage keyed by PoolId; foreign chain IDs map to disjoint slots |
