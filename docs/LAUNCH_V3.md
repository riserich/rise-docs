# Rise V3: Launch markets

"V3" is the name of Rise's launch mode. On-chain, a V3 token is a **launch market** of the Rise Pro program. It uses the same program, the same IDL and the same `Market` account as Rise Pro (v2) curve markets, and `Market.version` is still `2`. **What identifies it is `market_kind == 1`** (curve markets are `0`).

| | |
|---|---|
| **Program (Mainnet)** | `RiseP9yY3UnMxd1df7mgGJiR39frg9QGsr1ro3zxrDq` |
| **Program (Devnet)** | `9nJ9wghEHY8bnsJQYrqV77uC9y4ccFHcCT1XyJxAkBVR` |
| **IDL** | [`../idl/rise_pro.json`](../idl/rise_pro.json) |
| **Full reference** | [Launch markets in the Pro program guide](./PROGRAM_PRO.md#launch-markets) |

This page is the short version: the concept, what an integrator must get right, and the fields to read. Account tables, errors and edge cases are in the full reference.

---

## The concept

A V3 token lives in two stages.

**1. Bonding: a floor-backed token on Rise.**

- Fixed supply of **1,000,000,000** tokens (Token-2022, 9 decimals, mint ending in `rise`). Everything is minted at creation into the market's inventory, and the mint authority is revoked.
- **719,000,000** tokens (`sale_cap`) are sold from the inventory on an exponential curve, `P(x) = P0 · e^(k·x)`. The price goes ×10 from the first token to the last.
- Buys pay into the market's **vault**. Sells take tokens back into the inventory and pay out of the vault.
- **The floor.** Every market has a floor price (`floor_price`) that only goes up. The vault always holds at least `floor_price × tokens sold`, so every token in circulation can be sold back for at least the floor, before the sell fee (and before the transfer fee on a fee-bearing collateral). Buys never move the floor: it is raised after buys by the permissionless `raise_floor_preserve_area` (Rise's crank sends it), up to 70 % of the average price paid (vault balance / tokens sold).
- Collateral is **wSOL**, or another collateral Rise has enabled for launches (USDC, ZEC, cbBTC, xStocks such as NVDA and SPCX...).

**2. Graduation: a Raydium token.**

- The buy that sells the last token of `sale_cap` closes the sale (`launch_phase = 1`). Trading on Rise stops.
- Rise's crank then runs `graduate`, usually within seconds. The vault's collateral (on wSOL less a ≈ 0.2 SOL migration fee for Raydium's pool creation and rents) and the remaining **281,000,000** tokens go into a **Raydium CPMM pool**, and the LP tokens are **locked forever** (`launch_phase = 2`).
- On a non-wSOL collateral, graduation can be delayed for as long as the issuer pauses the collateral, or blocked if Raydium withdraws its whitelist for it (an xStock). The market then stays in phase `1`, with trading closed. See [Accepted risk](./PROGRAM_PRO.md#accepted-risk-a-full-market-stuck-before-graduation).
- From then on the token trades on Raydium like any other pool token. The Rise floor no longer applies.

**Graduation tiers.** The creator picks how much the sale raises (`R`, the vault balance when the cap is sold). Graduation market cap ≈ `3.558 · R`.

| Tier | wSOL | Other collateral |
|---|---|---|
| `0` | 85 SOL | not offered |
| `1` ("25k") | 100 SOL | set per collateral by Rise (≈ $7,026 raise on USDC) |
| `2` ("69k") | 277 SOL | set per collateral by Rise (≈ $19,392 raise on USDC) |

---

## Instructions

| Instruction | Who | What |
|---|---|---|
| [`init_launch_market`](./PROGRAM_PRO.md#11-init_launch_market) | Anyone (the creator) | Creates the token and its market. Args: vanity seed, name / symbol / uri, `graduation_tier`. No curve arguments: the curve is fixed by the collateral and the tier. |
| [`launch_buy`](./PROGRAM_PRO.md#12-launch_buy) | Traders | `launch_buy(cash_in, min_token_out)`: spend an exact collateral amount, fee included. |
| [`launch_sell`](./PROGRAM_PRO.md#13-launch_sell) | Traders | `launch_sell(token_in, min_cash_out, k_hint)`: sell an exact token amount. Pass `k_hint = None`. |
| `raise_floor_preserve_area` | Permissionless (Rise's crank sends it after buys) | `raise_floor_preserve_area(new_floor, new_x1)`: raises the floor. The new floor and band start (`ramp_start_x`) are solved off-chain; the program re-checks every constraint (curve area preserved, floor capped at 70 % of the average price paid, one raise per slot, bonding only). Accounts: `cranker` (signer), `market` (writable), `event_authority`, `program`. Emits `FloorRaisedEvent`: update the floor and curve fields when you see it. |
| `graduate`, `claim_lp_fees` | Rise's crank only | Migration to Raydium, then collection of the locked LP's fees. Integrators never build them. |

| Instruction | Discriminator |
|---|---|
| `init_launch_market` | `[60,8,52,165,149,222,130,152]` |
| `launch_buy` | `[207,238,3,20,23,255,115,170]` |
| `launch_sell` | `[72,99,58,220,83,244,8,82]` |
| `raise_floor_preserve_area` | `[22,74,16,160,109,11,103,49]` |

The curve-market instructions (`buy`, `sell`, `deposit`, `borrow`, `leverage_*`...) refuse a launch market (`NotForLaunchMarket`, 7012). Route on `market_kind`: `0` → `buy` / `sell`; `1` → `launch_buy` / `launch_sell`, only while `curve_kind == 3` and `launch_phase == 0`. A few old launch markets use a retired curve (`curve_kind == 2`): they are frozen and cannot be traded.

---

## What matters when integrating

1. **Check the phase.** Trade on Rise only while `launch_phase == 0`. In phase `1`, both instructions fail (`LaunchWrongPhase`, 7013). In phase `2`, route to the Raydium pool: its address is the PDA `["launch_pool", market]` of the Rise program, owned by Raydium CPMM (`CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` on mainnet).
2. **Create the accounts first.** The program creates no accounts. On a buy, the trader's token account (Token-2022 ATA of the mint) and collateral account must exist; on a sell, the trader's collateral account must exist. Add idempotent ATA creations before the instruction.
3. **wSOL markets: wrap and unwrap.** Before a buy, create the trader's wSOL ATA (idempotent), transfer `cash_in` lamports to it and `syncNative`. On other collaterals, the collateral account must already hold `cash_in`. After a buy or a sell, close the wSOL ATA to get native SOL back (on a cap-filling buy, this also returns the unused SOL). Other collaterals need no wrap.
4. **Pass the collateral's token program.** `token_program_main` is SPL Token or Token-2022, whichever owns `mint_main`. The market token itself is always Token-2022.
5. **The last buy is a partial fill.** A buy bigger than what is left under `sale_cap` buys exactly the remaining tokens and takes only the cash it needs. The rest stays in the buyer's account.
6. **Compute budget.** About 200k CU for a buy. Use **500k CU for a sell**: a sell that lands in the floor band recomputes the curve on-chain (worst measured ≈ 393k CU).
7. **Quote from the account, every time.** A floor raise (`FloorRaisedEvent`) or a sell landing in the floor band (`LaunchCurveRefitEvent`) rewrites `floor_price` and the curve fields, even between two trades. Never hardcode the SOL tier constants: non-wSOL markets store a different curve shape, in the collateral's own units and decimals.
   - **SDK status:** the published `@riserich/sdk` 0.6.x predates the program now on mainnet. Its launch quotes ignore floor raises and refits, its builders are wSOL-only, and its `launch_sell` lacks the `k_hint` byte, so it fails on mainnet. The up-to-date version (0.7.0) is not released yet. Until then, use the REST API `quote`, or the Rust [Jupiter crate](https://github.com/riserich/rise-jupiter-amm-sdk), which is bit-exact against the current program.
   - `launch_sell` data: `disc · token_in u64 LE · min_cash_out u64 LE · 0x00` (the last byte is `k_hint = None`).
8. **Read the vault too.** Quotes need the vault's token balance (raw collateral), not only the `Market` account.
9. **Transfer-fee collateral.** If the collateral is a Token-2022 mint with a transfer fee, the vault and the seller receive less than what is sent. See [Transfer-fee collateral](./PROGRAM_PRO.md#transfer-fee-collateral-launch-markets-only).

The Rise REST API handles all of this for you: `buyToken`, `sellToken` and `quote` work on launch markets and switch to the Raydium pool after graduation ([API guide](./API.md)).

---

## Price and collateral

**Price.** Read it from the market's current curve, never from constants:

- Base curve: `P(x) = P0 · e^(k·x)`, with `P0 = char_params[0]` (Q64.64) and `k = char_params[3]` (Q64.96), `x = token_supply` (raw tokens sold). `k` is the same on every launch market (price ×10 from 0 to `sale_cap`).
- Around the floor the effective curve is flat at `floor_price` up to `ramp_start_x`, then ramps back up to the base curve at `x2_cached` (`ramp_scalar`, `m_x1_cached` describe the ramp).
- Prices are in **raw collateral per raw token** (Q64.64). Convert with the collateral's decimals and the token's 9 decimals.
- Market cap = spot price × 1,000,000,000 tokens. Graduation market cap ≈ `3.558 · R`.
- For exact amounts, reproduce the program's fixed-point math (see the SDK status above).

**Collateral.** Each market is priced and settled in one collateral, `mint_main`:

- wSOL (SPL Token), or any mint Rise has listed (`CollateralConfig` at `["collateral", mint_main]`) and enabled for launches (at least one of its two tier raises, `CollateralConfig.launch_raise_raw`, is non-zero). Mainnet today: wSOL, USDC, ZEC, cbBTC, NVDA, SPCX.
- Can be SPL Token or Token-2022: pass its owner as `token_program_main`.
- Every amount (cash in, payout, raise, fees) is in raw `mint_main` units at **its** decimals (SOL 9, USDC 6, ZEC and cbBTC 8, xStocks 6). xStocks also carry a ScaledUiAmount multiplier: their UI amount is raw / 10⁶ × the mint's current multiplier. `token_decimals` is the token's (always 9), not the collateral's.
- Fees go to the creator (`["creator_claim", market]`) and to the team vault of that collateral (`["team_vault", mint_main]`).
- xStocks are Pausable Token-2022 mints: while paused, trades revert.

---

## The `Market` account: fields that matter

PDA `["market", mint_token]`, 725 bytes. Decode it with the IDL. The launch fields sit at fixed offsets, so you can also read them directly.

| Field | Offset / type | Meaning |
|---|---|---|
| `market_kind` | 679, u8 | **`1` = launch market (V3)**, `0` = curve market |
| `launch_phase` | 680, u8 | `0` bonding, `1` graduating, `2` graduated (trades on Raydium) |
| `sale_cap` | 681, u64 | Tokens sold on the curve at most: `719e15` raw (719M) |
| `curve_kind` | 10, u8 | `3` = live launch curve; `2` = retired launch curve, frozen |
| `graduation_tier` | 698, u8 | `0` = 85 SOL, `1` = 25k, `2` = 69k. Only meaningful when `launch_raise_raw != 0` |
| `launch_raise_raw` | 699, u64 | Target raise `R`, raw collateral units. `0` = not recorded (older wSOL markets): then `graduation_tier` also reads `0` whatever the tier, so derive the tier from `char_params[0]` against the three wSOL `P0` constants ([details](./PROGRAM_PRO.md#reading-a-launch-market)) |
| `token_supply` | u64 | Tokens sold so far (`x` on the curve) |
| `mint_token` | Pubkey | The V3 token |
| `mint_main` | Pubkey | The collateral (wSOL, USDC...). Its decimals come from its own mint, not from `token_decimals` |
| `vault` | Pubkey | Collateral raised. Its **token balance** is the amount raised |
| `collateral_vault` | Pubkey | The inventory: unsold tokens |
| `floor_price` | u128, Q64.64 | The floor, raw collateral per raw token |
| `char_params`, `hinge_x`, `ramp_start_x`, `ramp_scalar`, `x2_cached`, `m_x1_cached` | | The current curve. Quote from these |
| `buy_fee_mbps`, `sell_fee_mbps` | u32 | Trading fees (`1_000_000` = 100 %), split between team and creator |
| `graduated_slot` | u64 | Slot of the migration, `0` until graduated |

**Common reads**

- List every live V3 market: `getProgramAccounts` with filters `[{ dataSize: 725 }, { memcmp: { offset: 679, bytes: "2" } }, { memcmp: { offset: 10, bytes: "4" } }]` (`memcmp.bytes` is base58: `"2"` is the byte `1`, `"4"` the byte `3`).
- Progress bar: `vault balance / launch_raise_raw` (if `launch_raise_raw == 0`, use 85 / 100 / 277 SOL from the derived tier), or `token_supply / sale_cap`.
- Spot price and market cap: from the current curve fields, times the 1B total supply.

---

## Events

V3 markets reuse `BuyEvent`, `SellEvent` and `MarketInitializedEvent` (with `market_kind = 1`), and `FloorRaisedEvent` (floor raise), and add `LaunchCurveRefitEvent`, `LaunchReadyEvent` (sale cap filled), `MarketGraduatedEvent` (pool created) and `LpFeesClaimedEvent`. See [Launch events](./INDEXING_PRO.md#launch-events).
