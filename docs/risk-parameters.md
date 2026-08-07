# Core Pool Risk Parameters

This page enumerates the risk and interest-rate parameters that govern the Venus **Core pool** — the original, cross-collateral market managed by the Diamond Comptroller (`Unitroller`) on BNB Chain. Each parameter below is annotated with the contract field it maps to in the [`venus-protocol`](https://github.com/VenusProtocol/venus-protocol) repository, the bound the protocol enforces on it, and its scaling, so the page stays verifiable against source.

{% hint style="info" %}
**Core pool vs. Isolated pools.** The Core pool is a single shared pool where every listed market can back borrows of every other market. It is identified on-chain by `corePoolId = 0` (`contracts/Comptroller/Diamond/facets/FacetBase.sol`). Isolated pools (the `PoolRegistry` / `Comptroller` deployments from `@venusprotocol/isolated-pools`) reuse the same *concepts* but store and enforce them in different contracts and are out of scope for this page.
{% endhint %}

{% hint style="warning" %}
Every parameter here is **governance-controlled**: values are set and changed only through Venus Improvement Proposals (VIPs) or, where an `AccessControlManager` role is granted, by an authorized role such as a Risk Steward. This page describes what each parameter *is* and the bounds the contracts enforce — it does **not** list per-asset values, which are set per market and evolve through governance.
{% endhint %}

### Scaling convention

Unless stated otherwise, ratio parameters are **mantissas scaled by 1e18** (`EXP_SCALE`): `1e18` represents `1.0` (100%), `0.75e18` represents 75%, and so on. Rate parameters on the interest-rate model are expressed **per block**.

## Parameter summary

| Parameter | On-chain field | Scaling | Enforced bound |
| --- | --- | --- | --- |
| Collateral Factor | `Market.collateralFactorMantissa` | 1e18 | `<= 1e18`; requires a non-zero oracle price to set non-zero |
| Liquidation Threshold | `Market.liquidationThresholdMantissa` | 1e18 | `>= collateralFactor`, `<= 1e18`, and `LT * LI < 1e36` |
| Liquidation Incentive | `Market.liquidationIncentiveMantissa` | 1e18 | `>= 1e18`, and `LT * LI < 1e36` |
| Close Factor | `closeFactorMantissa` | 1e18 | `>= 0.05e18` and `<= 0.9e18` |
| Reserve Factor | `VToken.reserveFactorMantissa` | 1e18 | `<= 1e18` |
| Supply Cap | `supplyCaps[vToken]` | underlying / vToken units | `0` blocks all minting |
| Borrow Cap | `borrowCaps[vToken]` | underlying units | `0` blocks all borrowing |
| Base rate (per block) | `JumpRateModel.baseRatePerBlock` | 1e18/block | derived from per-year input |
| Multiplier (slope 1) | `JumpRateModel.multiplierPerBlock` | 1e18/block | derived from per-year input |
| Jump multiplier (slope 2) | `JumpRateModel.jumpMultiplierPerBlock` | 1e18/block | derived from per-year input |
| Kink | `JumpRateModel.kink` | 1e18 | utilization breakpoint |
| Blocks per year | `JumpRateModel.blocksPerYear` | blocks | chain-dependent constant |
| Liquidator treasury share | `Liquidator.treasuryPercentMantissa` | 1e18 | `<= 1e18` (applied to bonus only) |

## Collateral & liquidation parameters

These four parameters are per-market and, in the current Diamond Comptroller, live in the `Market` struct (`contracts/Comptroller/ComptrollerStorage.sol`) keyed by `(poolId, vToken)`. For the Core pool `poolId` is always `0`.

### Collateral Factor (max LTV)

- **Field:** `Market.collateralFactorMantissa`
- **What it controls:** the maximum fraction of a supplied asset's value that counts toward an account's borrowing power. A collateral factor of `0.75e18` means $750 of borrowing power per $1,000 supplied.
- **Set by:** `SetterFacet.setCollateralFactor` → `__setCollateralFactor` (`contracts/Comptroller/Diamond/facets/SetterFacet.sol`).
- **Bounds enforced:** `collateralFactor <= 1e18`; and setting a non-zero collateral factor requires a non-zero oracle price for the market (`SET_COLLATERAL_FACTOR_WITHOUT_PRICE`).
- **Used in:** the borrow/redeem liquidity check, which weights collateral by the collateral factor (via `getHypotheticalAccountLiquidity` with the `USE_COLLATERAL_FACTOR` weighting strategy, `contracts/Lens/ComptrollerLens.sol`).

### Liquidation Threshold

- **Field:** `Market.liquidationThresholdMantissa`
- **What it controls:** the loan-to-value ratio at which a position becomes eligible for liquidation. The Core pool separates this from the collateral factor: you can borrow up to the collateral factor, but you are only liquidated once your debt crosses the (higher-or-equal) liquidation threshold — the gap between the two is a safety buffer.
- **Set by:** `__setCollateralFactor` (both are updated together).
- **Bounds enforced:** `liquidationThreshold <= 1e18`; `liquidationThreshold >= collateralFactor`; and `ensureSafeLiquidationParams` requires `liquidationThreshold * liquidationIncentive < 1e36` (i.e. the real product `LT · LI < 1`).
- **Used in:** the liquidation shortfall check, which weights collateral by the liquidation threshold (`getHypotheticalAccountLiquidity` with `USE_LIQUIDATION_THRESHOLD`).

{% hint style="info" %}
**Why `LT · LI < 1`?** If the product reaches or exceeds 1, a liquidation stops reducing an account's shortfall and can drain collateral while leaving residual debt. The comment in `ensureSafeLiquidationParams` expresses this as `ΔS = r·(LT·LI − 1) >= 0`.
{% endhint %}

### Liquidation Incentive

- **Field:** `Market.liquidationIncentiveMantissa`
- **What it controls:** the discount (bonus collateral) a liquidator receives. `1.1e18` means the liquidator seizes collateral worth 110% of the debt they repay. In the current Comptroller it is stored **per collateral market**, not as a single global value.
- **Set by:** `SetterFacet.setLiquidationIncentive` → `__setLiquidationIncentive`.
- **Bounds enforced:** `liquidationIncentive >= 1e18`; and `ensureSafeLiquidationParams` requires `LT * LI < 1e36`.
- **Used in:** the seize-token math (`ComptrollerLens.liquidateCalculateSeizeTokens`). An effective incentive that can be boosted per borrower (e.g. Venus Prime) is read via `getEffectiveLiquidationIncentive`.

### Close Factor

- **Field:** `closeFactorMantissa` (pool-level, single value)
- **What it controls:** the maximum fraction of an outstanding borrow that a single liquidation call may repay. `0.5e18` means a liquidator can repay at most 50% of the borrow balance in one transaction.
- **Set by:** `SetterFacet.setCloseFactor` → `__setCloseFactor`.
- **Bounds enforced:** `closeFactorMinMantissa = 0.05e18` (5%) and `closeFactorMaxMantissa = 0.9e18` (90%), both constants in `FacetBase.sol`.
- **Used in:** `PolicyFacet.liquidateBorrowAllowed`, which rejects a repay exceeding `closeFactorMantissa * borrowBalance`.

## Market economic parameters

### Reserve Factor

- **Field:** `VToken.reserveFactorMantissa` (`contracts/Tokens/VTokens/VTokenInterfaces.sol`)
- **What it controls:** the fraction of borrow interest that is diverted to the market's reserves (protocol income) instead of being paid to suppliers. It directly reduces the supply rate — see the [interest-rate curve](#interest-rate-model-parameters) below.
- **Set by:** `VToken._setReserveFactor` → `_setReserveFactorFresh` (`contracts/Tokens/VTokens/VToken.sol`).
- **Bounds enforced:** `reserveFactorMantissa <= reserveFactorMaxMantissa`, where `reserveFactorMaxMantissa = 1e18`.

### Supply Cap and Borrow Cap

- **Fields:** `supplyCaps[vToken]` and `borrowCaps[vToken]` (`contracts/Comptroller/ComptrollerStorage.sol`)
- **What they control:** per-market ceilings on total supply and total borrows, denominated in the underlying (borrow) / vToken accounting units used by the hooks.
- **Set by:** `SetterFacet.setMarketSupplyCaps` / `setMarketBorrowCaps` (→ `__setMarketSupplyCaps` / `__setMarketBorrowCaps`).
- **Enforced in:** `PolicyFacet.mintAllowed` (`nextTotalSupply <= supplyCap`) and `PolicyFacet.borrowAllowed` (`nextTotalBorrows <= borrowCap`).

{% hint style="warning" %}
A cap of **`0` does not mean "unlimited"** in the Core pool. `mintAllowed` reverts with `"market supply cap is 0"` and `borrowAllowed` reverts with `"market borrow cap is 0"` — so a zero cap fully blocks that action. To effectively disable a cap, governance sets it to a very large value (commonly `type(uint256).max`), not `0`.
{% endhint %}

### Interest Rate Model parameters

The Core pool's variable rate is produced by a `JumpRateModel` (`contracts/InterestRateModels/JumpRateModel.sol`) attached per market. Its parameters:

- `baseRatePerBlock` — the y-intercept of the borrow-rate curve at 0% utilization.
- `multiplierPerBlock` — slope 1, the rate of increase below the kink.
- `jumpMultiplierPerBlock` — slope 2, the (steeper) rate of increase above the kink.
- `kink` — the utilization breakpoint (mantissa) at which the slope switches from slope 1 to slope 2.
- `blocksPerYear` — the assumed number of blocks per year; the constructor derives all per-block values from per-year inputs (`baseRatePerBlock = baseRatePerYear / blocksPerYear`, etc.).

The `reserveFactorMantissa` above feeds the supply-rate formula. For the full two-slope curve, the utilization definition, and worked examples, see the companion write-up **"JumpRateModel Interest Rate Curve"** and the existing [Interest Rate Model](../risk/interest-rate-model.md) page.

### Liquidator treasury share

- **Field:** `Liquidator.treasuryPercentMantissa` (`contracts/Liquidator/Liquidator.sol`)
- **What it controls:** the portion of the liquidation **bonus** (the incentive above 100% of the repaid debt) that the protocol captures rather than leaving to the liquidator. It is routed to the protocol share reserve.
- **Set by:** `Liquidator.setTreasuryPercent` (access-controlled).
- **Bounds enforced:** `treasuryPercentMantissa <= 1e18` (`validateTreasuryPercentMantissa`). Governance is additionally expected to keep it `<= liquidationIncentiveMantissa - 1e18` so the protocol never takes more than the bonus itself.
- **Applied in:** `_splitLiquidationIncentive`, which computes the bonus portion of the seized amount as `seizedAmount * (LI - 1e18) / LI` and takes `treasuryPercentMantissa` of *that* — the liquidator always keeps the full principal-equivalent and the remainder of the bonus.

The mechanics of how a position becomes liquidatable, how the seize amount is computed, and how the split is applied are covered in the companion write-up **"Liquidation Mechanism"**.

## Sources

All references are to the `venus-protocol` repository (BNB Chain Core pool contracts) at the working checkout for this change:

- `contracts/InterestRateModels/JumpRateModel.sol` — interest-rate parameters and formulas.
- `contracts/Comptroller/ComptrollerStorage.sol` — `Market` struct (collateral factor, liquidation threshold, liquidation incentive), `closeFactorMantissa`, `supplyCaps`, `borrowCaps`.
- `contracts/Comptroller/Diamond/facets/SetterFacet.sol` — `__setCollateralFactor`, `__setCloseFactor`, `__setLiquidationIncentive`, `ensureSafeLiquidationParams`, `__setMarketSupplyCaps`, `__setMarketBorrowCaps`.
- `contracts/Comptroller/Diamond/facets/FacetBase.sol` — `corePoolId = 0`, `closeFactorMinMantissa = 0.05e18`, `closeFactorMaxMantissa = 0.9e18`.
- `contracts/Comptroller/Diamond/facets/PolicyFacet.sol` — `mintAllowed`, `borrowAllowed`, `liquidateBorrowAllowed`.
- `contracts/Tokens/VTokens/VTokenInterfaces.sol` & `contracts/Tokens/VTokens/VToken.sol` — `reserveFactorMantissa`, `reserveFactorMaxMantissa = 1e18`, `_setReserveFactorFresh`.
- `contracts/Lens/ComptrollerLens.sol` — `liquidateCalculateSeizeTokens`, `getHypotheticalAccountLiquidity`.
- `contracts/Liquidator/Liquidator.sol` — `treasuryPercentMantissa`, `_splitLiquidationIncentive`, allowlist.
