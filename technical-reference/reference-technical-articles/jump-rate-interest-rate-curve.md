# Jump Rate Interest Rate Curve

## Overview

The **Jump Rate Model** is the interest rate model that prices borrowing and supplying in most Venus **Core pool** markets on BNB Chain. It sets a market's per-block borrow rate as a function of a single input — **utilization** (how much of the supplied liquidity is currently borrowed) — using a two-slope ("kinked") curve:

- Below a configured utilization threshold (the **kink**), the borrow rate rises gently along a shallow slope, keeping borrowing cheap while liquidity is plentiful.
- Above the kink, the rate rises along a much steeper slope (the **jump**), so that as the market approaches full utilization borrowing becomes expensive fast. This protects suppliers' ability to withdraw by pushing utilization back down.

The supply rate is then derived from the borrow rate: it is the borrow interest that flows to suppliers, scaled by utilization and by the share left after the protocol takes its reserve cut.

Everything below is grounded in the deployed implementation at `contracts/InterestRateModels/JumpRateModel.sol` in the [venus-protocol](https://github.com/VenusProtocol/venus-protocol) repository, and the worked example is cross-checked against a live model contract on BNB Chain (see [Worked numeric example](#worked-numeric-example)).

## Parameters

The model is configured once in its constructor with four *per-year* economic parameters plus a block-count assumption, and stores the rate parameters *per block* (dividing each annual figure by `blocksPerYear`). Venus markets accrue interest per block, so per-block rates are what the vToken actually uses.

| Parameter | Constructor input (per year) | Stored value (per block) | Meaning |
| --- | --- | --- | --- |
| Base rate | `baseRatePerYear` | `baseRatePerBlock` | The y-intercept of the curve — the borrow rate at 0% utilization. |
| Multiplier | `multiplierPerYear` | `multiplierPerBlock` | Slope of the curve **below** the kink. How fast the borrow rate climbs with utilization in the normal range. |
| Jump multiplier | `jumpMultiplierPerYear` | `jumpMultiplierPerBlock` | Slope of the curve **above** the kink. Usually much larger than the multiplier, producing the steep "jump". |
| Kink | `kink_` | `kink` | The utilization point (a mantissa in `[0, 1e18]`, i.e. `1e18` = 100%) at which the slope switches from the multiplier to the jump multiplier. |
| Blocks per year | `blocksPerYear_` | `blocksPerYear` | The assumed number of blocks mined per year, used to convert the annual parameters into per-block values. |

All rate values are **mantissas scaled by `1e18`** (so a value of `0.2e18` represents 20%), and utilization is likewise a mantissa in `[0, 1e18]`.

```solidity
constructor(
    uint baseRatePerYear,
    uint multiplierPerYear,
    uint jumpMultiplierPerYear,
    uint kink_,
    uint blocksPerYear_
) public {
    blocksPerYear = blocksPerYear_;
    baseRatePerBlock = baseRatePerYear.div(blocksPerYear_);
    multiplierPerBlock = multiplierPerYear.div(blocksPerYear_);
    jumpMultiplierPerBlock = jumpMultiplierPerYear.div(blocksPerYear_);
    kink = kink_;
}
```

> Note: because each annual value is divided by `blocksPerYear` with integer (floored) division, the effective annual rate implied by the stored per-block value is very slightly below the nominal input. This rounding is negligible in practice.

## Utilization rate

Every rate is a function of utilization `u`, the fraction of the market's liquidity that is currently borrowed:

```
u = borrows * 1e18 / (cash + borrows - reserves)
```

- `cash` — underlying tokens currently held by the market (available liquidity).
- `borrows` — underlying currently borrowed.
- `reserves` — the portion of the market set aside as protocol reserves.

When `borrows == 0` the function short-circuits and returns `0` (avoiding a divide-by-zero). The result is a mantissa in `[0, 1e18]`.

> This is the **Core pool** `JumpRateModel`. Unlike the Isolated-pools interest rate models, its utilization formula does **not** include a `badDebt` term — the denominator is exactly `cash + borrows - reserves`.

## Borrow rate

Let `b = baseRatePerBlock`, `m = multiplierPerBlock`, `j = jumpMultiplierPerBlock`, and `k = kink`. The borrow rate per block is a piecewise-linear (kinked) function of utilization `u`:

**Below or at the kink** (`u <= k`) — one shallow slope from the base rate:

```
borrowRate = u * m / 1e18 + b
```

**Above the kink** (`u > k`) — the rate accrued up to the kink, plus the steep jump slope applied to the excess utilization:

```
normalRate = k * m / 1e18 + b
borrowRate = (u - k) * j / 1e18 + normalRate
```

The two branches meet continuously at `u = k` (both evaluate to `k * m / 1e18 + b`), so the curve has no discontinuity — only a change of slope. This matches the implementation exactly:

```solidity
function getBorrowRate(uint cash, uint borrows, uint reserves) public view returns (uint) {
    uint util = utilizationRate(cash, borrows, reserves);
    if (util <= kink) {
        return util.mul(multiplierPerBlock).div(1e18).add(baseRatePerBlock);
    } else {
        uint normalRate = kink.mul(multiplierPerBlock).div(1e18).add(baseRatePerBlock);
        uint excessUtil = util.sub(kink);
        return excessUtil.mul(jumpMultiplierPerBlock).div(1e18).add(normalRate);
    }
}
```

## Supply rate

Suppliers earn the borrow interest, minus the protocol's reserve share, and only in proportion to how much of the pool is actually lent out (utilization). With `reserveFactor = reserveFactorMantissa`:

```
oneMinusReserveFactor = 1e18 - reserveFactor
rateToPool            = borrowRate * oneMinusReserveFactor / 1e18
supplyRate            = u * rateToPool / 1e18
```

Equivalently: `supplyRate = u * borrowRate * (1 - reserveFactor)`. The two factors that make the supply rate lower than the borrow rate are (1) utilization `u` — idle liquidity earns nothing — and (2) the reserve factor — the slice of interest the protocol keeps. This matches the implementation:

```solidity
function getSupplyRate(uint cash, uint borrows, uint reserves, uint reserveFactorMantissa)
    public view returns (uint)
{
    uint oneMinusReserveFactor = uint(1e18).sub(reserveFactorMantissa);
    uint borrowRate = getBorrowRate(cash, borrows, reserves);
    uint rateToPool = borrowRate.mul(oneMinusReserveFactor).div(1e18);
    return utilizationRate(cash, borrows, reserves).mul(rateToPool).div(1e18);
}
```

## From per-block to APR

The model returns rates **per block**. A simple (non-compounded) annualized rate is:

```
APR = ratePerBlock * blocksPerYear / 1e18
```

Displayed APYs additionally compound per block, but the per-block figure above is the value the protocol accrues on-chain.

## Worked numeric example

The figures below are taken from a real Core-pool Jump Rate Model deployed on **BNB Chain (bscmainnet)** at address [`0x1D5F9752bA40cF7047db2E24Cb6Aa196E3c334DA`](https://bscscan.com/address/0x1D5F9752bA40cF7047db2E24Cb6Aa196E3c334DA). Its parameters (read on-chain):

| Parameter | Per year | Per block (stored) |
| --- | --- | --- |
| Base rate | `0` (0%) | `0` |
| Multiplier | `0.2e18` (20%) | `2853881278` |
| Jump multiplier | `3.0e18` (300%) | `42808219178` |
| Kink | — | `0.5e18` (50%) |
| Blocks per year | — | `70,080,000` (~0.45s/block) |

The stored per-block values are the annual values floored-divided by `blocksPerYear`, e.g. `0.2e18 / 70,080,000 = 2,853,881,278`.

### Below the kink — utilization 40%

Take `cash = 6,000,000`, `borrows = 4,000,000`, `reserves = 0`, and a reserve factor of `0.25e18` (25%).

```
u = 4,000,000 * 1e18 / (6,000,000 + 4,000,000 - 0) = 0.4e18   (40%)
```

Since `40% <= 50%` (the kink), the shallow branch applies:

```
borrowRate = u * m / 1e18 + b
           = 0.4e18 * 2,853,881,278 / 1e18 + 0
           = 1,141,552,511  per block
           ≈ 8.0% APR   (1,141,552,511 * 70,080,000 / 1e18)
```

Sanity check: 40% utilization × 20% multiplier = 8% — exactly the shallow-slope contribution, with a 0% base rate.

```
oneMinusReserveFactor = 1e18 - 0.25e18 = 0.75e18
rateToPool = 1,141,552,511 * 0.75e18 / 1e18 = 856,164,383  per block
supplyRate = 0.4e18 * 856,164,383 / 1e18   = 342,465,753   per block
           ≈ 2.4% APR
```

Sanity check: 8% borrow APR × 40% utilization × (1 − 25%) = 2.4%.

### Above the kink — utilization 90%

Take `cash = 1,000,000`, `borrows = 9,000,000`, `reserves = 0`, same 25% reserve factor.

```
u = 9,000,000 * 1e18 / (1,000,000 + 9,000,000 - 0) = 0.9e18   (90%)
```

Since `90% > 50%`, the jump branch applies. First the rate accrued up to the kink, then the steep slope on the 40% of utilization above it:

```
normalRate = k * m / 1e18 + b
           = 0.5e18 * 2,853,881,278 / 1e18 + 0 = 1,426,940,639  per block   (≈10% APR)

excessUtil = u - k = 0.9e18 - 0.5e18 = 0.4e18

borrowRate = excessUtil * j / 1e18 + normalRate
           = 0.4e18 * 42,808,219,178 / 1e18 + 1,426,940,639
           = 17,123,287,671 + 1,426,940,639
           = 18,550,228,310  per block
           ≈ 130% APR
```

Sanity check: (50% × 20%) + (40% × 300%) = 10% + 120% = 130%. The jump multiplier turns a 30-percentage-point rise in utilization into a 122-percentage-point rise in the borrow APR — the mechanism that defends the last slice of liquidity.

```
rateToPool = 18,550,228,310 * 0.75e18 / 1e18 = 13,912,671,232  per block
supplyRate = 0.9e18 * 13,912,671,232 / 1e18  = 12,521,404,108  per block
           ≈ 87.75% APR
```

Sanity check: 130% borrow APR × 90% utilization × (1 − 25%) = 87.75%.

All per-block borrow/supply values above were confirmed by calling `getBorrowRate` / `getSupplyRate` / `utilizationRate` directly on the contract on bscmainnet.

## What the design deliberately leaves out

- **Only utilization drives the rate.** The model has no notion of asset volatility, oracle price, market cap, or time. Risk is expressed purely through the choice of parameters and through separate mechanisms (collateral factors, caps, the oracle). Two markets with identical Jump Rate parameters price borrowing identically regardless of how risky their collateral is.
- **Parameters are fixed at construction.** `baseRatePerBlock`, `multiplierPerBlock`, `jumpMultiplierPerBlock`, `kink`, and `blocksPerYear` are set in the constructor and have no setters on this contract. Re-pricing a market means deploying a new model contract and pointing the market at it via governance (a VIP), not mutating an existing one.
- **`blocksPerYear` is an assumption, not a measurement.** If the chain's real block cadence drifts from the assumed value, the *realized* annual rate drifts with it. This is why redeployments accompany BNB Chain block-time changes (the assumed value has moved as BSC block times fell; the example contract assumes ~0.45s blocks).
- **Integer rounding always floors.** Every `div` floors, so realized rates sit a hair below the nominal parameters. Negligible per block, but it is a systematic downward bias, never upward.
- **Who absorbs the extremes.** At very high utilization borrowers pay punitive rates by design — that cost is the tool that pulls utilization back down and protects suppliers' right to withdraw. Suppliers, conversely, earn nothing on idle liquidity: at low utilization the supply rate is small even when the borrow rate is not.

## Smart contract reference

- [Jump Rate Model contract (Core pool, BNB Chain)](../reference-core-pool/interestratemodels/jumpmodel.md) — the generated Solidity API reference for this contract.
- [Two Kinks Interest Rate Curve](two-kinks-interest-rate-curve.md) — a related model that adds a second kink for finer control.
- Source: `contracts/InterestRateModels/JumpRateModel.sol` in the [venus-protocol](https://github.com/VenusProtocol/venus-protocol) repository.

## Sources

- Implementation: `venus-protocol/contracts/InterestRateModels/JumpRateModel.sol` (venus-protocol repository, `main` branch, read for this article).
- Live parameters and worked-example rates: Core-pool `JumpRateModel` at `0x1D5F9752bA40cF7047db2E24Cb6Aa196E3c334DA` on BNB Chain (bscmainnet), read via `baseRatePerBlock()`, `multiplierPerBlock()`, `jumpMultiplierPerBlock()`, `kink()`, `blocksPerYear()`, `utilizationRate(...)`, `getBorrowRate(...)`, and `getSupplyRate(...)` as of block-current state, August 2026.
- Related conceptual page: `risk/interest-rate-model.md` in this repository.
