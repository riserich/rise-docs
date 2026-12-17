# Rise Pro (v2) — Program

| | |
|---|---|
| **Program (Mainnet)** | `RiseP9yY3UnMxd1df7mgGJiR39frg9QGsr1ro3zxrDq` |
| **Program (Devnet)** | `9nJ9wghEHY8bnsJQYrqV77uC9y4ccFHcCT1XyJxAkBVR` |
| **IDL (JSON)** | [`../idl/rise_pro.json`](../idl/rise_pro.json) (its `address` is the mainnet id; on devnet, override it with the devnet id) |

A single Anchor program owns the bonding curve, the floor, lending, leverage, floor raises, the reflection reward system and [launch markets](#launch-markets) (fixed-supply tokens on SOL or any launch-enabled listed collateral, that migrate to Raydium). One cash vault per market holds two book-entry ledgers (`floor_reserve`, `price_reserve`); sells always exit at or above the floor value (Law 1).

This page documents the instructions an integrator or user wallet actually builds. Protocol-operated instructions (floor raises, reflection epochs, admin/config) are in the [IDL](../idl/rise_pro.json) and their effects are documented as events in [Indexing (Pro)](./INDEXING_PRO.md). The exceptions are the launch-market crank and admin instructions, documented under [Launch markets](#launch-markets).

---

## Summary

| # | Instruction | What it does |
|---|---|---|
| 1 | [`buy`](#1-buy) | Buy tokens with collateral |
| 2 | [`sell`](#2-sell) | Sell tokens back — always exits at or above the floor |
| 3 | [`deposit`](#3-deposit) | Lock tokens as collateral |
| 4 | [`withdraw`](#4-withdraw) | Unlock collateral |
| 5 | [`borrow`](#5-borrow) | Borrow cash against your collateral |
| 6 | [`repay`](#6-repay) | Pay back debt |
| 7 | [`leverage_buy`](#7-leverage_buy) | Buy with borrowed cash on top of your own, in one transaction |
| 8 | [`leverage_sell`](#8-leverage_sell) | Unwind a leveraged position — sell, repay the debt, pocket the rest |
| 9 | [`init_market`](#9-init_market) | Create a new token market |
| 10 | [`claim_creator_fees`](#10-claim_creator_fees) | Collect the creator's share of trading fees |
| 11 | [`init_launch_market`](#11-init_launch_market) | Create a launch market (fixed 1B supply, migrates to Raydium) |
| 12 | [`launch_buy`](#12-launch_buy) | Buy on a launch market's curve |
| 13 | [`launch_sell`](#13-launch_sell) | Sell back into a launch market's curve |
| 14 | [`open_reflection_epoch`](#14-open_reflection_epoch) | Reflection: open a distribution epoch |
| 15 | [`distribute_reflection`](#15-distribute_reflection) | Reflection: pay holders |
| 16 | [`close_reflection_epoch`](#16-close_reflection_epoch) | Reflection: close an epoch |

The crank-only launch instructions (`graduate`, `claim_lp_fees`) are covered in [Graduation and LP fees (crank)](#graduation-and-lp-fees-crank), and the admin instruction `set_collateral_launch_params` in [Listing a collateral for launch markets (admin)](#listing-a-collateral-for-launch-markets-admin).

---

## PDA seed reference

All PDAs derive under the Rise Pro program id.

| Account | Seeds | Scope |
|---|---|---|
| `config` | `["config"]` | global singleton (admin, immutable `team_wallet`) |
| `fee_config` | `["fee_config", version:u32 LE]` | per published fee version |
| `collateral_config` | `["collateral", mint_main]` | per collateral |
| `team_vault` | `["team_vault", mint_main]` | per collateral, shared by every market |
| `mint_token` | `["mint", vanity_seed:u64 LE]` | per market (ground vanity seed) |
| `market` | `["market", mint_token]` | per market |
| `vault` | `["vault", market]` | per market — the single cash vault (`floor_reserve` and `price_reserve` are ledgers pointing into it) |
| `collateral_vault` | `["collateral_vault", market]` | per market — deposited market tokens (on a launch market: the token **inventory**) |
| `creator_claim` | `["creator_claim", market]` | per market |
| `reflection_vault` | `["reflection_vault", market]` | per market |
| `position` | `["position", market, owner]` | per wallet per market |
| `launch_pool` | `["launch_pool", market]` | per launch market — its Raydium CPMM pool after graduation |
| `pool_authority` | `["pool_auth", market]` | per launch market — creates the Raydium pool, owns the locked LP's fee NFT |
| `support_mint` | `["support_mint", mint_main]` under the **Raydium CP-Swap program** (`CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` mainnet, `DRaycpLY18LhpbydsBWbVJtxpNv9oXPgjRSfpF2bWpYb` devnet), **not** Rise | per collateral — Raydium's whitelist for a Token-2022 collateral CP-Swap does not pool by default (see [Token-2022 collateral and xStocks](#token-2022-collateral-and-xstocks)) |
| `event_authority` | `["__event_authority"]` | Anchor event-CPI |

---

## Trading

### 1. `buy`

Buy with an exact cash amount. Quotes by bisection on the exact forward cost, splits obligation-first, and asserts Law 1 before moving anything.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `cash_in` | `u64` | Collateral to spend, raw units of `mint_main`. Fees + reflection come off this amount first. |
| `min_token_out` | `u64` | Slippage gate on tokens received (raw). Checked after fees. |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `buyer` |  |  | ✓ | The buyer - signs and pays `cash_in` from `buyer_cash` |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market being bought into - PDA derived from `[MARKET_SEED, mint_token]`, signs the mint CPI and holds the reserves ledger updated by … |
| 2 | `vault` |  | ✓ |  | Pinned by an `address` check against the key `Market` stored at creation, so a substituted account is rejected. |
| 3 | `creator_claim` |  | ✓ |  | Creator claim account - receives the creator's leg of the buy fee. Pinned by an `address` check against the key `Market` stored at creation. |
| 4 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | **Global per collateral** — shared by every market on this mint. |
| 5 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  | on reflection markets; on a `reflection_bps == 0` market (incl. every pre-upgrade market) it may not exist and is never touched. |
| 6 | `mint_token` |  | ✓ |  | Market token mint - `token_out` is minted from it to the buyer. Validated to match `market.mint_token`, so a foreign mint is rejected. |
| 7 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - buyer pays in this token. Validated to match `market.mint_main`; needed for `transfer_checked` decimals. |
| 8 | `buyer_cash` |  | ✓ |  | Source of `cash_in`: any account of `mint_main` the buyer can spend from (owner or delegate). |
| 9 | `buyer_token` |  | ✓ |  | Receives `token_out`. Any **existing** token account of `mint_token` — the buyer's ATA or another wallet's (any owner). Not created by the program: create it first (e.g. `createAssociatedTokenAccountIdempotent`). The market's own accounts are refused (`ProtocolAccountAsReceiver`, 7018). |
| 10 | `token_program_main` |  |  |  | Token program for base-currency transfers (vault, creator and team legs). |
| 11 | `token_program` |  |  |  | Token program for the market token - used by the mint CPI and `buyer_token`. |
| 12 | `associated_token_program` |  |  |  | Unused — kept so the account list does not change. |
| 13 | `system_program` |  |  |  | Unused — kept so the account list does not change. |
| 14 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 15 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 2. `sell`

Sell tokens back into the curve. The exit is unconditional (Law 1): the payout never reverts for an insufficient book — it clamps to what the ledgers can cover (`floor_reserve` + `price_reserve`), with the floor-attributable share always guaranteed.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `token_in` | `u64` | Market tokens to sell, raw units. |
| `min_cash_out` | `u64` | Slippage gate on the net payout (raw collateral), checked after fees/reflection and the exit clamp. |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `seller` |  |  | ✓ | Seller - signs the burn of the tokens in `seller_token` |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market being sold into - PDA derived from ["market", mint_token]. Vault authority: signs every payout leg out of the vault. |
| 2 | `vault` |  | ✓ |  | Market vault holding both cash ledgers (floor reserve + above-floor book). Validated to match `market.vault` - source of every payout leg. |
| 3 | `creator_claim` |  | ✓ |  | Creator claim account - receives the creator's fee leg, swept later via `claim_creator_fees`. Validated to match `market.creator_claim`. |
| 4 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | **Pinned by seeds**, not left bare. This account receives the team fee leg, and on the vault-funded paths that leg is paid out by the … |
| 5 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  | on reflection markets; on a `reflection_bps == 0` market (incl. every pre-upgrade market) it may not exist and is never touched. |
| 6 | `mint_token` |  | ✓ |  | Market token mint - the sold tokens are burned against it, shrinking supply. Validated to match `market.mint_token`. |
| 7 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - seller is paid in this token. Validated to match `market.mint_main`. |
| 8 | `seller_cash` |  | ✓ |  | Receives the payout. Any **existing** token account of `mint_main` — the seller's ATA or another wallet's (any owner). Not created by the program: create it first (e.g. `createAssociatedTokenAccountIdempotent`). The market's own accounts are refused (`ProtocolAccountAsReceiver`, 7018). |
| 9 | `seller_token` |  | ✓ |  | The burn source: any account of `mint_token` the seller can burn from (owner or delegate). |
| 10 | `token_program_main` |  |  |  | Token program for base currency transfers (vault payouts). |
| 11 | `token_program` |  |  |  | Token program for the market token (the burn). |
| 12 | `associated_token_program` |  |  |  | Unused — kept so the account list does not change. |
| 13 | `system_program` |  |  |  | Unused — kept so the account list does not change. |
| 14 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 15 | `program` |  |  |  | This program — target of the event self-CPI. |

---

## Lending

### 3. `deposit`

Lock market tokens as collateral.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `amount` | `u64` | Market tokens to lock as collateral (raw). |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `owner` |  | ✓ | ✓ | Depositor - signs the token transfer and pays rent if the position is created. |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market being deposited into - its `total_collateral` is increased. PDA derived from ["market", mint_token]. |
| 2 | `position` | `["position", market, owner]` | ✓ |  | Per-user lending position - tracks this owner's collateral and debt. Created on first deposit (init_if_needed, rent paid by owner). |
| 3 | `collateral_vault` | `["collateral_vault", market]` | ✓ |  | Market collateral vault - receives the deposited tokens. PDA derived from ["collateral_vault", market]. |
| 4 | `mint_token` |  |  |  | Market token mint - validated to match `market.mint_token`. |
| 5 | `owner_token` |  | ✓ |  | Owner's market-token account - source of the deposit. Constraints pin it to `mint_token`. |
| 6 | `token_program` |  |  |  | Token program for market-token transfers. |
| 7 | `system_program` |  |  |  | System program for position account creation. |
| 8 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 9 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 4. `withdraw`

Release collateral. **Ungateable** — reads no flag and no pause.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `amount` | `u64` | Collateral tokens to release (raw). Capped so remaining collateral still covers the debt at the floor. |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `owner` |  | ✓ | ✓ | Position owner - must match `position.owner` (has_one). |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market - holds the floor price `F` for the release bound and signs the vault transfer as `collateral_vault` authority. |
| 2 | `position` | `["position", market, owner]` | ✓ |  | Owner's lending position - its collateral is reduced. PDA derived from ["position", market, owner]; has_one pins the owner. |
| 3 | `collateral_vault` | `["collateral_vault", market]` | ✓ |  | Market collateral vault - source of the released tokens. PDA derived from ["collateral_vault", market]. |
| 4 | `mint_token` |  |  |  | Market token mint - validated to match `market.mint_token`. |
| 5 | `owner_token` |  | ✓ |  | Owner's market-token account - receives the released collateral. Constraints pin it to `mint_token`. |
| 6 | `token_program` |  |  |  | Token program for market-token transfers. |
| 7 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 8 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 5. `borrow`

Draw cash against locked collateral, capped at `F × collateral`.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `amount` | `u64` | Debt to take on (raw collateral units). The borrow fee is deducted from the payout; debt rises by the full amount. Cap: debt ≤ floor × collateral. |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `owner` |  | ✓ | ✓ | Borrower - must own the position (has_one). Pays rent if `owner_cash` is created. |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market lending the cash - holds the reserves, debt totals, and the floor price `F`; signs the vault payouts as vault authority. |
| 2 | `position` | `["position", market, owner]` | ✓ |  | Borrower's lending position - collateral backs the draw, debt is increased. |
| 3 | `vault` |  | ✓ |  | Market cash vault - source of the borrowed cash and all fee legs. Validated to match `market.vault`. |
| 4 | `creator_claim` |  | ✓ |  | Creator fee escrow - receives the creator leg of the origination fee. Validated to match `market.creator_claim`. |
| 5 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | **Pinned by seeds**, not left bare. This account receives the team fee leg, and on the vault-funded paths that leg is paid out by the … |
| 6 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - validated to match `market.mint_main`. |
| 7 | `owner_cash` | `[owner, token_program_main, mint_main]` | ✓ |  | Receives the borrowed cash — created on the fly if the borrower has never held the collateral (init_if_needed, rent paid by the borrower). |
| 8 | `token_program_main` |  |  |  | Token program for base currency transfers. |
| 9 | `associated_token_program` |  |  |  | Associated token program - needed to create `owner_cash` on the fly. |
| 10 | `system_program` |  |  |  | System program for account creation. |
| 11 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 12 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 6. `repay`

Repay principal. **Ungateable** — reads no flag and no pause.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `amount` | `u64` | Principal to repay (raw collateral units). |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `owner` |  | ✓ | ✓ | The position owner, and only them. The design doc (ix 17) proposed a permissionless repay for v1 parity; the founder overrode that — a … |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market owed the debt - its reserves and `total_debt` are updated. PDA derived from ["market", mint_token]. |
| 2 | `position` | `["position", market, owner]` | ✓ |  | Owner's lending position - its debt is reduced. PDA derived from ["position", market, owner]; has_one pins the owner. |
| 3 | `vault` |  | ✓ |  | Market cash vault - receives the repaid cash. Validated to match `market.vault`. |
| 4 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - validated to match `market.mint_main`. |
| 5 | `owner_cash` |  | ✓ |  | Owner's base-currency account - source of the repayment. Constraints pin it to `mint_main`. |
| 6 | `token_program_main` |  |  |  | Token program for base currency transfers. |
| 7 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 8 | `program` |  |  |  | This program — target of the event self-CPI. |

---

## Leverage

### 7. `leverage_buy`

Borrow, buy, and lock the result as collateral, atomically. The borrowed cash never leaves the vault — the borrow's payout and the buy's payment cancel — so this costs the same three transfers as a plain buy.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `cash_in` | `u64` | The user's own cash leg (raw collateral). |
| `borrow_amount` | `u64` | Debt drawn atomically and spent into the buy alongside `cash_in`. |
| `min_token_out` | `u64` | Slippage gate on tokens bought with cash + borrow (raw). |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `buyer` |  | ✓ | ✓ | Buyer - signs, funds `cash_in`, and pays rent for the position on first use. |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market being levered into - holds every ledger and signs the vault-funded legs and the mint. PDA derived from ["market", mint_token]. |
| 2 | `position` | `["position", market, buyer]` | ✓ |  | Buyer's loan position - tracks collateral and debt. |
| 3 | `vault` |  | ✓ |  | Main cash vault - receives `cash_in` and pays the fee legs. |
| 4 | `collateral_vault` | `["collateral_vault", market]` | ✓ |  | The bought tokens are minted straight here. |
| 5 | `creator_claim` |  | ✓ |  | Creator claim account - receives the creator fee legs. Pinned by an `address` check against the key stored at creation. |
| 6 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | **Pinned by seeds**, not left bare. This account receives the team fee leg, and on the vault-funded paths that leg is paid out by the … |
| 7 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  | on reflection markets; on a `reflection_bps == 0` market (incl. every pre-upgrade market) it may not exist and is never touched. |
| 8 | `mint_token` |  | ✓ |  | Market token mint - the bought tokens are minted from it into the collateral vault. Validated to match `market.mint_token`. |
| 9 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - the buyer pays in this token. Validated to match `market.mint_main`. |
| 10 | `buyer_cash` |  | ✓ |  | Buyer's cash account - pays `cash_in`. Paying accounts must already exist (never `init_if_needed`); constrained to the `mint_main` mint. |
| 11 | `token_program_main` |  |  |  | Token program for base currency transfers. |
| 12 | `token_program` |  |  |  | Token program for the market token - used for the mint into the collateral vault. |
| 13 | `system_program` |  |  |  | System program for position account creation. |
| 14 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 15 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 8. `leverage_sell`

Sell collateral without releasing it, repay the debt from the proceeds, and pay out the remainder. Closes a position whose debt exceeds the holder's free cash.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `collateral_in` | `u64` | Locked collateral tokens to sell (raw). |
| `decrease_debt_by` | `u64` | Debt repaid out of the proceeds before any payout (raw collateral units). |
| `min_cash_out` | `u64` | Slippage gate on the net payout to the owner (raw). |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `owner` |  | ✓ | ✓ | Position owner - signs, receives the residual payout, and pays rent for `owner_cash` if it does not exist yet. |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  | Rise market being unwound - holds every ledger and signs the burn and the vault payouts. PDA derived from ["market", mint_token]. |
| 2 | `position` | `["position", market, owner]` | ✓ |  | Owner's loan position - tracks collateral and debt. |
| 3 | `vault` |  | ✓ |  | Main cash vault - every payout leaves from here. |
| 4 | `collateral_vault` | `["collateral_vault", market]` | ✓ |  | Collateral vault PDA - holds the locked tokens; `collateral_in` is burned straight out of it, never released to the owner. |
| 5 | `creator_claim` |  | ✓ |  | Creator claim account - receives the creator fee leg. Pinned by an `address` check against the key stored at creation. |
| 6 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | **Pinned by seeds**, not left bare. This account receives the team fee leg, and on the vault-funded paths that leg is paid out by the … |
| 7 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  | on reflection markets; on a `reflection_bps == 0` market (incl. every pre-upgrade market) it may not exist and is never touched. |
| 8 | `mint_token` |  | ✓ |  | Market token mint - the burn target. Validated to match `market.mint_token`. |
| 9 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - all payouts are in this token. Validated to match `market.mint_main`. |
| 10 | `owner_cash` | `[owner, token_program_main, mint_main]` | ✓ |  | Receives the residual payout — created on the fly if the owner has never held the collateral (init_if_needed, rent paid by the owner). |
| 11 | `token_program_main` |  |  |  | Token program for base currency transfers. |
| 12 | `token_program` |  |  |  | Token program for the market token - used for the collateral burn. |
| 13 | `associated_token_program` |  |  |  | Associated token program - creates `owner_cash` on first use. |
| 14 | `system_program` |  |  |  | System program for account creation. |
| 15 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 16 | `program` |  |  |  | This program — target of the event self-CPI. |

---

## Market lifecycle

### 9. `init_market`

Permissionless market creation. Mint + vaults + curve params + snapshot.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `args` | `InitMarketArgs` |  |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `creator` |  | ✓ | ✓ | Market creator - pays rent for every account created here and is recorded as `market.creator` (the initial claimant of creator fees). |
| 1 | `config` | `["config"]` |  |  | Global config PDA - read for `current_fee_config_version` to pin the fee config below. Seeds guarantee it is the program's singleton. |
| 2 | `fee_config` | `["fee_config", fee_config.version]` |  |  | Pinned at creation and frozen for the market's life. |
| 3 | `collateral_config` | `["collateral", mint_main]` |  |  | The allowlist gate. Its mere existence is the permission: no `CollateralConfig`, no market — and this account is read here, once, then … |
| 4 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - the market's cash side. |
| 5 | `mint_token` | `["mint", arg:args.vanity_seed]` | ✓ |  | Token-2022 metadata extension, and we deliberately allocate the *maximum* so a CTO metadata rewrite never needs a realloc. |
| 6 | `market` | `["market", mint_token]` | ✓ |  | Rise market state being created - the immutable snapshot of curve, fee and glide parameters. |
| 7 | `vault` | `["vault", market]` | ✓ |  | The single cash vault. `floor_reserve` and `price_reserve` are ledgers on `Market` pointing into this one account, never separate vaults. |
| 8 | `creator_claim` | `["creator_claim", market]` | ✓ |  | Claimable only by whoever is *currently* `market.creator`, so a CTO hands the market over with its unclaimed earnings. |
| 9 | `collateral_vault` | `["collateral_vault", market]` | ✓ |  | not exist yet when Anchor evaluates constraints. |
| 10 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  | Reflection-reward vault (collateral). Created for every market — holds the reflection tax until distribution; stays empty on a … |
| 11 | `token_program_main` |  |  |  | Token program owning `mint_main` (Token or Token-2022) - used for the cash vault and creator claim accounts. |
| 12 | `token_program` |  |  |  | Always Token-2022: the market mint carries the metadata extension. |
| 13 | `system_program` |  |  |  | System program for account creation. |
| 14 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 15 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 10. `claim_creator_fees`

Sweep a market's accrued creator fees. Signed by whoever is **currently** `market.creator`, so a CTO hands the market over with its unclaimed earnings.

**Args** — none

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `creator` |  | ✓ | ✓ | Whoever is **currently** `market.creator`. |
| 1 | `market` | `["market", market.mint_token]` |  |  | Market whose fees are being claimed - source of truth for `creator` and vault authority. PDA derived from ["market", mint_token]. |
| 2 | `creator_claim` | `["creator_claim", market]` | ✓ |  | Creator-fee vault - accumulates the creator's fee share for this market; the market PDA is its transfer authority. |
| 3 | `mint_main` |  |  |  | Base currency mint (e.g., USDC) - validated to match `market.mint_main`, so the vault, destination, and `transfer_checked` all agree on the … |
| 4 | `destination` | `[creator, token_program_main, mint_main]` | ✓ |  | The creator's canonical collateral ATA — created on the fly on the first claim (init_if_needed, rent paid by the creator). |
| 5 | `token_program_main` |  |  |  | Token program for base currency transfers. |
| 6 | `associated_token_program` |  |  |  | Associated token program - required to create `destination` on first claim. |
| 7 | `system_program` |  |  |  | System program for account creation (destination ATA rent). |
| 8 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 9 | `program` |  |  |  | This program — target of the event self-CPI. |

---

## Launch markets

> Launch markets are Rise **V3**. For a short overview and integration checklist, see [Rise V3: launch markets](./LAUNCH_V3.md).

A launch market (`market_kind = 1`) is a fixed-supply token on SOL or on any listed collateral the admin has enabled for launches. It sells on a fixed exponential curve until a sale cap is filled, then migrates automatically to a Raydium CPMM pool whose LP is locked forever. The collateral (`mint_main`) and the graduation tier (the raise) are picked at creation. Three instructions are user-facing: [`init_launch_market`](#11-init_launch_market), [`launch_buy`](#12-launch_buy) and [`launch_sell`](#13-launch_sell). Migration (`graduate`) is run by Rise's crank. Nobody else can call it, and nothing is needed from the integrator.

The classic instructions (`buy`, `sell`, `deposit`, `borrow`, `leverage_*`, `raise_floor_excess_liquidity`, reflection) reject a launch market with `NotForLaunchMarket` (7012). The permissionless `raise_floor_preserve_area` does work on launch markets: it is the only thing that raises their floor (Rise's crank sends it after buys). `claim_creator_fees` works as on any market.

### At a glance

| | |
|---|---|
| Collateral | **wSOL** (`So11111111111111111111111111111111111111112`, SPL Token), or **any collateral listed with `set_collateral_config` whose launch raises are set** with [`set_collateral_launch_params`](#listing-a-collateral-for-launch-markets-admin). The collateral can be an SPL Token or a Token-2022 mint (see [Token-2022 collateral and xStocks](#token-2022-collateral-and-xstocks)). Trades go through the trader's collateral account; on wSOL that means wrap before a buy and unwrap after, on any other collateral there is no wrap. |
| Token | Token-2022, **9 decimals**, vanity mint address ending in `rise`, inline metadata. On non-wSOL collateral the token's 9 decimals can differ from the collateral's (USDC 6, xStocks 6, ZEC and cbBTC 8): `token_decimals` is not the collateral's decimals there. |
| Total supply | **1,000,000,000** tokens (`1e18` raw). All of it is minted once into the market's inventory at creation, then the **mint authority is revoked**. |
| Sale cap (`sale_cap`) | **719,000,000** tokens (`719e15` raw), sold on the curve. The other **281,000,000** tokens seed the Raydium pool. |
| Curve | `P(x) = P0 · e^(k·x)`, where `x` = tokens sold (`market.token_supply`, raw). It is **×10** from the first token to the cap (`k · sale_cap = ln 10`), with the same `k` (`LAUNCH_CURVE_K_Q96` = 253_726_823_297) on every launch market. No creator parameters: `P0` is fixed by the collateral and tier. **wSOL:** `char_params = [P0, P0·k, P0, k]` with the tier constants `LAUNCH_CURVE_P0_Q64` = 557_934_140_483 (tier 0), `LAUNCH_CURVE_P0_25K_Q64` = 656_393_106_450 (tier 1) and `LAUNCH_CURVE_P0_69K_Q64` = 1_818_208_904_868 (tier 2). **Other collateral:** the pure form `char_params = [P0, 0, P0, k]` with `P0 = floor(R · LAUNCH_CURVE_K_Q96 / (9 · 2^32))` (`p0_from_raise`), `R` = the tier's raise. `P0` is frozen in the market at creation. |
| Raise (graduation tier) | The collateral the vault holds when the cap is sold, picked per market with `args.graduation_tier` (see the tier table below). Start market cap ≈ `0.3558 · R`, graduation market cap ≈ `3.558 · R`. |
| Price (tier 0, wSOL) | 3.0246e-8 SOL per token at launch (≈ 30.2 SOL market cap) and 3.0246e-7 at the cap (≈ 302 SOL market cap). Other tiers and collaterals scale with `R`. |
| Floor (`floor_price`) | Starts at `P0`. Buys never move it: only `raise_floor_preserve_area` raises it, capped at **70 % of `vault collateral / tokens sold`** (`LaunchFloorCapExceeded`, 7017). Trades price on the effective curve (floor band, ramp, curve); sells are paid the curve value and never below the floor. |
| Fees | `buy_fee_mbps` / `sell_fee_mbps` are snapshotted from the current fee config at creation. The fee splits team / creator only: `fees_floor = 0` and there is no reflection. Fees, and the LP fees collected after graduation, are paid in the market's collateral. |
| Flags | `CAN_BUY \| CAN_SELL \| CAN_RAISE_FLOOR` |

**Graduation tiers.** `R` is in raw units of `mint_main`.

| Tier | wSOL | Other collateral |
|---|---|---|
| `0` | **85 SOL** (84.9996 SOL net of fees fills the cap) | not offered (`LaunchTierUnavailable`, 7019) |
| `1` ("25k") | **100 SOL** | `collateral_config.launch_raise_raw[0]`; `0` = not offered |
| `2` ("69k") | **277 SOL** | `collateral_config.launch_raise_raw[1]`; `0` = not offered |

Example on USDC (6 decimals): raises `7_025_800_000` and `19_392_000_000`, i.e. 7,025.8 USDC (≈ 25k USDC market cap at graduation) and 19,392 USDC (≈ 69k). The wSOL tiers are constants, the same on mainnet and devnet.

### Phases (`market.launch_phase`)

| Phase | Name | What happens |
|---|---|---|
| `0` | Bonding | `launch_buy` / `launch_sell` trade on the curve. |
| `1` | Graduating | The buy that fills the last token of the sale cap sets this phase and emits `LaunchReadyEvent`. Trading on the program stops: both instructions fail with `LaunchWrongPhase` (7013). Rise's crank runs `graduate` within seconds. There is no way back to bonding and no refund path: on non-wSOL collateral a third party can block graduation (see [Accepted risk](#accepted-risk-a-full-market-stuck-before-graduation)). |
| `2` | Graduated | The vault collateral (minus the migration fee on wSOL; the whole vault on other collateral) and the 281M tokens are in a Raydium CPMM pool. The LP is locked and `MarketGraduatedEvent` is emitted. **Trade on Raydium from now on**: the pool address is the PDA `["launch_pool", market]` of this program, owned by Raydium CPMM (`CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` on mainnet, `DRaycpLY18LhpbydsBWbVJtxpNv9oXPgjRSfpF2bWpYb` on devnet). |

On wSOL the migration fee (Raydium's pool-creation fee plus the pool account rents) is taken from the raise, never from the creator or the traders. `MarketGraduatedEvent.migration_fee` reports it. Lamports cannot be taken out of another collateral, so on other collateral the whole vault goes into the pool, the crank pays that cost (≈ 0.2 SOL) and `migration_fee` is `0`.

### Reading a launch market

Decode the `Market` account with the IDL. The fields a script needs:

| Need | Read |
|---|---|
| Is it a launch market? | `market_kind == 1` (u8 at account offset **679**). To list them, `getProgramAccounts` with `dataSize = 725` and `memcmp { offset: 679, bytes: "2" }` (base58 of the byte `1`). |
| Phase | `launch_phase` (u8 at offset **680**) |
| Tokens sold (`x`) | `token_supply` |
| Sale cap | `sale_cap` (u64 at offset **681**) |
| Curve | `char_params` (at creation `[P0, P0·k, P0, k]` on wSOL, `[P0, 0, P0, k]` on other collateral; `P0` Q64.64 raw `mint_main` per raw token, `k` Q64.96 per raw token, `curve_kind = 3`), plus `hinge_x`, `ramp_start_x`, `ramp_scalar`, `x2_cached`, `m_x1_cached`. A sell can rewrite them (`LaunchCurveRefitEvent`), so **always quote from the account's current fields**. |
| Floor | `floor_price` (Q64.64 raw `mint_main` per raw token) |
| Collateral in the vault | The **token balance of `vault`**, raw `mint_main` (u64 at offset 64 of the token account, for SPL Token and Token-2022 accounts alike). `floor_reserve` mirrors it after every launch trade. |
| Graduation slot | `graduated_slot` (0 until phase 2) |
| Collateral | `mint_main`; its decimals come from the mint (or its `CollateralConfig`), not from `token_decimals` |
| Graduation tier | `graduation_tier` (u8 at offset **698**): `0` = 85 SOL, `1` = 25k, `2` = 69k |
| Target raise | `launch_raise_raw` (u64 at offset **699**, raw `mint_main`): 85e9 / 100e9 / 277e9 on wSOL, `collateral_config.launch_raise_raw[tier − 1]` elsewhere. Use it for progress bars (`vault balance / launch_raise_raw`). |

The account size (725) and every other offset are unchanged by these two fields. **`launch_raise_raw == 0` on a launch market means "not recorded"** (created before the upgrade, always wSOL), not tier 0: such a market also reads `graduation_tier == 0` whatever its tier. Derive the tier from `char_params[0]` (`P0`) against the three wSOL constants instead.

`curve_kind = 2` marks a market from a retired launch curve. Those markets are frozen and cannot be traded.

**Quoting.** A buy first takes the fee off `cash_in` (`fee = ceil(cash_in × buy_fee_mbps / 1e6)`), then fills the net amount along the effective curve (floor band, ramp, curve) built from the market's current fields. An off-chain quote must reproduce the program's fixed-point math to land on the exact raw amount. The published [SDK](https://github.com/riserich/SDK) (`@riserich/sdk` 0.6.x) predates the program now on mainnet: its launch quotes (`v2.quoteLaunchBuy`, `v2.quoteLaunchSell`, `v2.launchSpotPrice`) ignore floor raises and refits, its builders are wSOL-only, and its `launch_sell` lacks the `k_hint` byte. Until SDK 0.7.0 is released, use the REST API quote or the Rust [Jupiter crate](https://github.com/riserich/rise-jupiter-amm-sdk), which is bit-exact against the current program.

The pure curve form (`char_params[1] == 0`, `m == 0`) is stored at creation only on non-wSOL markets, and every amount and price there is in raw `mint_main` at the collateral's decimals. An off-chain mirror that hardcodes the SOL tier constants, the 85 SOL raise or the `[P0, P0·k, …]` shape will misquote those markets: read `char_params` and `launch_raise_raw` from the account. The program's parity vectors (`VEC25K` and `VEC69K` for the wSOL tiers, `VECUSDC25K` and `VECUSDC69K` for the pure form, in `programs/rise/src/instructions/launch/mod.rs`) are the reference to test a mirror against. Check that your SDK version's launch mirror handles the pure form before quoting non-wSOL markets.

### Building the transactions

On wSOL:

| Step | `launch_buy` | `launch_sell` |
|---|---|---|
| 1 | Create the trader's wSOL ATA and token ATA (idempotent), transfer `cash_in` lamports to the wSOL ATA, `syncNative` | Create the trader's wSOL ATA (idempotent) |
| 2 | `launch_buy(cash_in, min_token_out)` | `launch_sell(token_in, min_cash_out, None)` |
| 3 | Close the wSOL ATA to unwrap. On a cap-filling buy this also **refunds the unused SOL**. | Close the wSOL ATA to unwrap the payout |

On any other collateral:

| Step | `launch_buy` | `launch_sell` |
|---|---|---|
| 1 | Create the trader's token ATA (idempotent). The trader's collateral account (ATA of `mint_main` under the collateral's token program) must already hold `cash_in` | Create the trader's collateral ATA under the collateral's token program (idempotent) |
| 2 | `launch_buy(cash_in, min_token_out)` | `launch_sell(token_in, min_cash_out, None)` |
| 3 | Nothing: no wrap, no `syncNative`, no close. On a cap-filling buy the unused collateral simply stays in the account. | Nothing: the payout lands in the collateral account |

Pass the collateral's token program (SPL Token or Token-2022) as `token_program_main`. A paused Token-2022 collateral (xStocks are Pausable) makes buys and sells revert until the issuer unpauses it.

Use 200k CU for a buy and **500k CU for a sell** (a sell landing in the floor band recomputes the curve on-chain; worst measured ≈ 393k CU). The program creates no accounts: the receiving account must already exist. Every account below is a fixed derivation from the mint, so no lookup is needed beyond the market account.

---

### 11. `init_launch_market`

Create a launch market. This is the same flow as `init_market` (vanity mint with inline metadata, vault, creator claim, fee snapshot, `MarketInitializedEvent` with `market_kind = 1`), but there are no curve arguments: the curve is fixed by the collateral and the graduation tier. The whole supply is minted into the inventory and the mint authority is revoked. To make the creator's first buy, append a `launch_buy` to the **same transaction**, so nobody can buy before them.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `args.vanity_seed` | `u64` | Seed of the mint PDA `["mint", vanity_seed (u64 LE)]`. Grind it so the derived mint address (base58) **ends with `rise`**; otherwise the instruction fails with `InvalidVanitySuffix` (6301). |
| `args.metadata.name` | `string` | 1–32 bytes. `rise`, `riserich` and `risedotrich` are reserved (`ReservedName`, 6302). |
| `args.metadata.symbol` | `string` | 1–10 bytes, same reserved list. |
| `args.metadata.uri` | `string` | ≤ 200 bytes, the metadata JSON URL. |
| `args.graduation_tier` | `u8` | `0` = 85 SOL, `1` = 25k, `2` = 69k (see [Graduation tiers](#at-a-glance)). Trailing and **optional on the wire**: a payload that ends after `uri` reads as `0`. Tier `0` is only offered on wSOL; on other collateral tiers `1` and `2` need a non-zero raise in the collateral's `launch_raise_raw`. Otherwise `LaunchTierUnavailable` (7019). |

Data layout (Borsh): `disc [60,8,52,165,149,222,130,152]` · `vanity_seed u64 LE` · `name` · `symbol` · `uri` · `graduation_tier u8` (optional). Each string is a `u32 LE` length followed by UTF-8 bytes.

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `creator` |  | ✓ | ✓ | Pays rent for every account created here; recorded as `market.creator`. |
| 1 | `config` | `["config"]` |  |  | Global config. `current_fee_config_version` is the u32 at account offset 105. |
| 2 | `fee_config` | `["fee_config", version:u32 LE]` |  |  | Must be the **current** version (`config.current_fee_config_version`); otherwise `StaleFeeConfig` (6305). |
| 3 | `collateral_config` | `["collateral", mint_main]` |  |  | The collateral's listing. Also sets `min_trade_amount`. On non-wSOL collateral its launch raises must be set (`set_collateral_launch_params`). |
| 4 | `mint_main` |  |  |  | The collateral mint: wSOL or any listed collateral (no longer pinned to wSOL). |
| 5 | `mint_token` | `["mint", args.vanity_seed]` | ✓ |  | The new Token-2022 mint (created here). |
| 6 | `market` | `["market", mint_token]` | ✓ |  | The new market. |
| 7 | `vault` | `["vault", market]` | ✓ |  | Collateral vault (token account of `mint_main`). Holds the raise until graduation. |
| 8 | `creator_claim` | `["creator_claim", market]` | ✓ |  | Creator-fee account (token account of `mint_main`). |
| 9 | `inventory` | `["collateral_vault", market]` | ✓ |  | Market-token account owned by the market PDA; receives the 1B supply. Same seeds as a curve market's `collateral_vault`. |
| 10 | `token_program_main` |  |  |  | The token program that owns `mint_main`: SPL Token (`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`, the owner of wSOL) or Token-2022 (`TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`). |
| 11 | `token_program` | `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` |  |  | Token-2022 (the market mint). |
| 12 | `system_program` | `11111111111111111111111111111111` |  |  |  |
| 13 | `event_authority` | `["__event_authority"]` |  |  | Anchor event-CPI authority. |
| 14 | `program` |  |  |  | This program. |

**Remaining accounts:** `[0]` optional Raydium `support_mint` whitelist (`["support_mint", mint_main]` under CP-Swap). Required for a Token-2022 collateral with extensions CP-Swap does not support, e.g. the xStocks SPCX (`DNXemJve6PSP5XZEpAR571i6tpLkdrVbj3NjZGnrKidc`) and NVDA (`7q8YuLKZrKXtdkPwohw81NcuBREC1GEcSTFKJkAknYec`) on mainnet. Omit it for wSOL, SPL Token and other poolable collateral. See [Token-2022 collateral and xStocks](#token-2022-collateral-and-xstocks).

**Errors:** `MetadataTooLong` 6300, `InvalidVanitySuffix` 6301, `ReservedName` 6302, `NoFeeConfigPublished` 6304, `StaleFeeConfig` 6305, `MetadataEmpty` 6315, `LaunchTierUnavailable` 7019, `LaunchCollateralNotPoolable` 7020 (Raydium cannot pool the collateral: unsupported extension and no valid whitelist), `InvalidSupportMintAccount` 7023 (remaining `[0]` is not the whitelist for this collateral).

---

### 12. `launch_buy`

Buy with an exact collateral amount (raw `mint_main`), while the market is bonding.

1. The fee comes off the top, split team / creator.
2. The net amount fills the effective curve (floor band, ramp, curve).
3. Tokens are **transferred from the inventory**, not minted. The floor does not move.

**Partial fill at the cap.** If `cash_in` buys more than the tokens left under `sale_cap`, the buy fills **exactly** the remaining tokens. Only the cash that fill needs is taken (cost grossed up for the fee). The rest of `cash_in` stays in the buyer's collateral account (on wSOL the closing unwrap returns it). `BuyEvent.cash_in` reports the cash actually used. That buy sets `launch_phase = 1` and emits `LaunchReadyEvent`.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `cash_in` | `u64` | Collateral to spend, raw `mint_main` (lamports on wSOL), fee included. Must be ≥ `market.min_trade_amount`. |
| `min_token_out` | `u64` | Slippage gate on tokens received (raw, 9 decimals). |

Data: `disc [207,238,3,20,23,255,115,170]` · `cash_in u64 LE` · `min_token_out u64 LE`.

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `buyer` |  |  | ✓ | **Read-only signer**: signs and pays from `buyer_cash` (owner or delegate). |
| 1 | `market` | `["market", mint_token]` | ✓ |  | Must be a launch market in phase 0. |
| 2 | `vault` | `["vault", market]` | ✓ |  | Receives the net collateral. |
| 3 | `inventory` | `["collateral_vault", market]` | ✓ |  | Source of the tokens. |
| 4 | `creator_claim` | `["creator_claim", market]` | ✓ |  | Creator fee leg. |
| 5 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | Team fee leg (shared by every market on this collateral). |
| 6 | `mint_main` | `market.mint_main` |  |  | The collateral mint. |
| 7 | `mint_token` | `market.mint_token` |  |  | Read-only: nothing is minted. |
| 8 | `buyer_cash` |  | ✓ |  | Any collateral account (`mint_main`) the buyer can spend from. **Must already exist and hold `cash_in`**: on wSOL, wrap first. |
| 9 | `buyer_token` |  | ✓ |  | Receives the tokens. Any **existing** token account of `mint_token`, any owner. Not created by the program: create it first (idempotent ATA). The market's own accounts are refused (`ProtocolAccountAsReceiver`, 7018). |
| 10 | `token_program_main` | owner of `mint_main` |  |  | The collateral's token program (SPL Token or Token-2022). |
| 11 | `token_program` | Token-2022 |  |  |  |
| 12 | `associated_token_program` | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` |  |  | Unused — kept so the account list does not change. |
| 13 | `system_program` | `11111111111111111111111111111111` |  |  | Unused — kept so the account list does not change. |
| 14 | `event_authority` | `["__event_authority"]` |  |  |  |
| 15 | `program` |  |  |  | This program. |

**Events:** `BuyEvent` (on launch markets `floor_reserve` = vault balance after the trade and `price_reserve` = 0), and `LaunchReadyEvent` on the cap-filling buy.

**Errors:** `LaunchWrongPhase` 7013 (not a launch market, or not bonding), `LaunchCapReached` 7014, `ProtocolAccountAsReceiver` 7018, `TradeBelowMinimum` 6401, `DustTrade` 6403, `DustOutput` 6404, `SlippageExceeded` 6405.

---

### 13. `launch_sell`

Sell tokens back into the curve while the market is bonding. The tokens **return to the inventory** (nothing is burned). The payout is the effective-curve value (floor band, ramp, curve, rounded down), clamped so the tokens still out stay fully backed at the floor. That makes the payout never below the floor value of the tokens sold. The sell fee is taken from the payout.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `token_in` | `u64` | Tokens to sell (raw, 9 decimals). |
| `min_cash_out` | `u64` | Slippage gate on the collateral received (raw `mint_main`), after the fee. |
| `k_hint` | `Option<u128>` | Optional: pass `None` and the program computes it on-chain. |

Data: `disc [72,99,58,220,83,244,8,82]` · `token_in u64 LE` · `min_cash_out u64 LE` · `k_hint` (Borsh option: `0` for `None`).

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `seller` |  |  | ✓ | **Read-only signer**: signs the transfer from `seller_token` (owner or delegate). |
| 1 | `market` | `["market", mint_token]` | ✓ |  | Must be a launch market in phase 0. |
| 2 | `vault` | `["vault", market]` | ✓ |  | Source of the payout. |
| 3 | `inventory` | `["collateral_vault", market]` | ✓ |  | Receives the tokens sold. |
| 4 | `creator_claim` | `["creator_claim", market]` | ✓ |  | Creator fee leg. |
| 5 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | Team fee leg. |
| 6 | `mint_main` | `market.mint_main` |  |  | The collateral mint. |
| 7 | `mint_token` | `market.mint_token` |  |  |  |
| 8 | `seller_cash` |  | ✓ |  | Receives the payout. Any **existing** token account of `mint_main`, any owner. Not created by the program: create it first (idempotent ATA under the collateral's token program). The market's own accounts are refused (`ProtocolAccountAsReceiver`, 7018). On wSOL, close it afterwards to unwrap. |
| 9 | `seller_token` |  | ✓ |  | Source of `token_in`: any account of `mint_token` the seller can spend from. |
| 10 | `token_program_main` | owner of `mint_main` |  |  | The collateral's token program (SPL Token or Token-2022). |
| 11 | `token_program` | Token-2022 |  |  |  |
| 12 | `associated_token_program` | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` |  |  | Unused — kept so the account list does not change. |
| 13 | `system_program` | `11111111111111111111111111111111` |  |  | Unused — kept so the account list does not change. |
| 14 | `event_authority` | `["__event_authority"]` |  |  |  |
| 15 | `program` |  |  |  | This program. |

**Events:** `SellEvent`. `book_shortfall` is the part of the curve value removed by the backing clamp. `LaunchCurveRefitEvent` when the sell updates the market's curve fields.

**Errors:** `LaunchWrongPhase` 7013, `ProtocolAccountAsReceiver` 7018, `DustTrade` 6403, `SupplyUnderflow` 6501 (`token_in` > tokens sold), `DustOutput` 6404, `TradeBelowMinimum` 6401 (gross below `min_trade_amount`), `SlippageExceeded` 6405.

---

### Graduation and LP fees (crank)

`graduate` and `claim_lp_fees` are signed by Rise's crank key only (`NotCrank`, 7015). Integrators never build them; the tables below are there to recognise these transactions. Addresses shown are mainnet (the devnet build pins the devnet crank, CP-Swap, lock and fee accounts; read them from a devnet IDL).

- **`graduate`** (disc `[45,235,225,181,17,218,64,130]`, no args) moves a filled market (phase `1`) into its Raydium CPMM pool and locks the LP. It emits `MarketGraduatedEvent` with `emit!` (see [Indexing](./INDEXING_PRO.md#launch-events)). The collateral side uses the collateral's token program (`token_program_main`), the market token side uses Token-2022, and the LP mint and fee NFT use SPL Token (`spl_token_program`, new, right after `token_program`). **Remaining accounts:** `[0]` optional Raydium `support_mint` whitelist; the program re-checks it and forwards it to CP-Swap `initialize_v2` as its only remaining account.
- **`claim_lp_fees`** (disc `[72,86,212,142,60,38,74,75]`, no args) collects the locked LP's fees, swaps the token half back into the collateral and splits it between the collateral's `team_vault` and the market's `creator_claim`. It emits `LpFeesClaimedEvent`. New `spl_token_program` right after `token_program`.

#### `graduate` accounts

| # | Account | Seeds / address | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `crank` | Rise crank key | ✓ | ✓ | The crank (mainnet `6MiYw9XyBhQmvhEW2X1N8JY6tQGuyeDZF4zCin3iQsFB`). |
| 1 | `market` | `["market", market.mint_token]` | ✓ |  |  |
| 2 | `vault` |  | ✓ |  | The market vault (collateral). Emptied into the pool. |
| 3 | `inventory` |  | ✓ |  | Token inventory `["collateral_vault", market]`. |
| 4 | `mint_token` |  |  |  |  |
| 5 | `mint_main` |  |  |  | The collateral mint. |
| 6 | `pool_authority` | `["pool_auth", market]` | ✓ |  | Pool creator and payer of the Raydium rents; owns the fee NFT. |
| 7 | `pool` | `["launch_pool", market]` | ✓ |  |  |
| 8 | `fee_nft_mint` | `["launch_nft", market]` | ✓ |  |  |
| 9 | `raydium.amm_config` |  |  |  |  |
| 10 | `raydium.cpmm_authority` |  |  |  |  |
| 11 | `raydium.lp_mint` |  | ✓ |  |  |
| 12 | `raydium.creator_lp_token` |  | ✓ |  |  |
| 13 | `raydium.token_0_vault` |  | ✓ |  |  |
| 14 | `raydium.token_1_vault` |  | ✓ |  |  |
| 15 | `raydium.create_pool_fee` | `DNXgeM9EiiaAbaWvwjHj9fQQLAX5ZsfHyvmYUNRAdNC8` | ✓ |  |  |
| 16 | `raydium.observation_state` |  | ✓ |  |  |
| 17 | `raydium.cpmm_program` | `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` |  |  |  |
| 18 | `lock.lock_authority` |  |  |  |  |
| 19 | `lock.fee_nft_account` |  | ✓ |  |  |
| 20 | `lock.locked_liquidity` |  | ✓ |  |  |
| 21 | `lock.locked_lp_vault` |  | ✓ |  |  |
| 22 | `lock.metadata_account` |  | ✓ |  |  |
| 23 | `lock.metadata_program` | `metaqbxxUerdq28cj1RbAWkYQm3ybzjb6a8bt518x1s` |  |  |  |
| 24 | `lock.lock_program` | `LockrWmn6K5twhz3y9w1dQERbmgSaRkfnTeTKbpofwE` |  |  |  |
| 25 | `token_program_main` |  |  |  | The collateral's token program (SPL Token or Token-2022): the vault side. |
| 26 | `token_program` |  |  |  | Token-2022: the market mint. |
| 27 | `spl_token_program` | `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` |  |  | **New.** SPL Token: the LP mint, the fee NFT and their ATAs, whatever the collateral. |
| 28 | `associated_token_program` | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` |  |  |  |
| 29 | `system_program` | `11111111111111111111111111111111` |  |  |  |
| 30 | `rent` | `SysvarRent111111111111111111111111111111111` |  |  |  |

#### `claim_lp_fees` accounts

| # | Account | Seeds / address | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `payer` | Rise crank key | ✓ | ✓ | The crank. |
| 1 | `market` | `["market", market.mint_token]` |  |  |  |
| 2 | `pool_authority` | `["pool_auth", market]` |  |  |  |
| 3 | `mint_token` |  |  |  |  |
| 4 | `mint_main` |  |  |  |  |
| 5 | `pool` | `["launch_pool", market]` | ✓ |  |  |
| 6 | `raydium.cpmm_program` | `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` |  |  |  |
| 7 | `raydium.cpmm_authority` |  |  |  |  |
| 8 | `raydium.amm_config` |  |  |  |  |
| 9 | `raydium.creator_fee_share` |  |  |  |  |
| 10 | `raydium.lp_mint` |  | ✓ |  |  |
| 11 | `raydium.token_0_vault` |  | ✓ |  |  |
| 12 | `raydium.token_1_vault` |  | ✓ |  |  |
| 13 | `raydium.observation_state` |  | ✓ |  |  |
| 14 | `raydium.memo_program` | `MemoSq4gqABAXKb96qnH8TysNcWxMyWCqXgDLGmfcHr` |  |  |  |
| 15 | `lock.lock_authority` |  |  |  |  |
| 16 | `lock.fee_nft_account` |  | ✓ |  |  |
| 17 | `lock.locked_liquidity` |  | ✓ |  |  |
| 18 | `lock.locked_lp_vault` |  | ✓ |  |  |
| 19 | `lock.lock_program` | `LockrWmn6K5twhz3y9w1dQERbmgSaRkfnTeTKbpofwE` |  |  |  |
| 20 | `cash_landing` |  | ✓ |  | **`pool_authority`'s ATA of `mint_main` under the collateral's token program.** Created by CP-Swap on the first claim. |
| 21 | `token_landing` |  | ✓ |  | `pool_authority`'s ATA of the market token (Token-2022). |
| 22 | `team_vault` | `["team_vault", mint_main]` | ✓ |  | Receives the team share (collateral). |
| 23 | `creator_claim` |  | ✓ |  | Receives the creator share (collateral). |
| 24 | `token_program_main` |  |  |  | The collateral's token program (SPL Token or Token-2022). |
| 25 | `token_program` |  |  |  | Token-2022: the market token. |
| 26 | `spl_token_program` | `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` |  |  | **New.** SPL Token: the LP mint and the fee NFT, whatever the collateral. |
| 27 | `associated_token_program` | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` |  |  |  |
| 28 | `system_program` | `11111111111111111111111111111111` |  |  |  |
| 29 | `event_authority` |  |  |  |  |
| 30 | `program` |  |  |  |  |

---

### Listing a collateral for launch markets (admin)

Both steps are admin instructions, signed by `config.admin`. wSOL needs neither: its tiers are constants.

1. **List the collateral** with `set_collateral_config(min_trade_amount)`, as for curve markets. This runs the Token-2022 extension screen and creates the collateral's team vault. Unchanged.
2. **Set its launch raises** with `set_collateral_launch_params(raise_25k_raw, raise_69k_raw)`.

**`set_collateral_launch_params`**

Data: `disc [21,213,82,107,76,136,241,25]` · `raise_25k_raw u64 LE` · `raise_69k_raw u64 LE`.

| Name | Type | Meaning |
|---|---|---|
| `raise_25k_raw` | `u64` | Raise `R` of tier 1, raw units of the collateral. `0` = tier not offered. |
| `raise_69k_raw` | `u64` | Raise `R` of tier 2, raw units of the collateral. `0` = tier not offered. |

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `admin` |  |  | ✓ | Must be `config.admin`. Pays nothing. |
| 1 | `config` | `["config"]` |  |  | Validates the admin. |
| 2 | `mint_main` |  |  |  | The collateral mint; its owner program decides whether Raydium can pool it. |
| 3 | `collateral_config` | `["collateral", mint_main]` | ✓ |  | The existing listing (step 1 comes first). |
| 4 | `event_authority` | `["__event_authority"]` |  |  | Anchor event-CPI authority. |
| 5 | `program` |  |  |  | This program. |

**Remaining accounts:** `[0]` optional Raydium `support_mint` whitelist, for a Token-2022 collateral CP-Swap only pools through it (see below).

Rules:

- `0` turns a tier off; `0, 0` turns launch markets off on this collateral. `0, 0` skips the poolable check, so launches can always be turned off, even after Raydium closes a whitelist.
- A non-zero raise must be within `[1_000_000, 10_000_000_000_000]` raw (`LAUNCH_MIN_RAISE_RAW`, `LAUNCH_MAX_RAISE_RAW`); otherwise `InvalidLaunchRaise` (7021).
- wSOL is refused with `LaunchParamsNotForWsol` (7022).
- A collateral Raydium cannot pool fails with `LaunchCollateralNotPoolable` (7020); a remaining `[0]` that is not this collateral's whitelist fails with `InvalidSupportMintAccount` (7023).
- Emits `CollateralLaunchParamsSetEvent { mint_main, raise_25k_raw, raise_69k_raw }`.
- Only markets created afterwards are affected: `P0` and `launch_raise_raw` are frozen in each market at creation. `set_collateral_config` never writes the raises, so retuning `min_trade_amount` keeps them. Every collateral listed before the upgrade reads `[0, 0]` (launches off) until the admin sets its raises.

The raises live in `CollateralConfig.launch_raise_raw: [u64; 2]` (tier 1 = `[0]`, tier 2 = `[1]`), carved out of `reserved` (32 → 16 bytes); the account size is unchanged.

---

### Token-2022 collateral and xStocks

A launch market that fills but cannot graduate has to be refused up front, so the program checks that Raydium CP-Swap can pool the collateral in `set_collateral_launch_params`, in `init_launch_market` and again in `graduate`:

- **SPL Token mint**: accepted.
- **Token-2022 mint whose every extension CP-Swap supports**: accepted. After Rise's own collateral screen only MetadataPointer, TokenMetadata and ScaledUiAmount can occur, plus TransferFeeConfig on launch markets (see [Transfer-fee collateral](#transfer-fee-collateral-launch-markets-only)).
- **Any other Token-2022 mint** (for example the xStocks: PermanentDelegate, Pausable, DefaultAccountState, ConfidentialTransferMint, TransferHook, ScaledUiAmount): accepted only through **Raydium's per-mint whitelist**.

**Raydium's `support_mint` whitelist.** CP-Swap keeps a `SupportMintAssociated` account at PDA `["support_mint", mint]` under the CP-Swap program (`CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` on mainnet, `DRaycpLY18LhpbydsBWbVJtxpNv9oXPgjRSfpF2bWpYb` on devnet). Layout: 8-byte discriminator, `bump: u8`, `mint: Pubkey`, padding (105 bytes). Pass it as the **first remaining account** of `set_collateral_launch_params`, `init_launch_market` and `graduate`. The program checks its address, owner (CP-Swap), discriminator and stored mint: a wrong account fails with `InvalidSupportMintAccount` (7023); a missing whitelist, or one Raydium never created or has since closed, fails with `LaunchCollateralNotPoolable` (7020). Collateral that needs no whitelist takes no remaining account.

Mainnet whitelists:

| Mint | `support_mint` PDA |
|---|---|
| SPCX `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | `DNXemJve6PSP5XZEpAR571i6tpLkdrVbj3NjZGnrKidc` |
| NVDA `NVDAVuiB7hwd3m5Wa1JuHNovPaPG6BH1QNztbKFxNjv` | `7q8YuLKZrKXtdkPwohw81NcuBREC1GEcSTFKJkAknYec` |

**Issuer powers carry over to launch markets.** The admin decides which issuers to trust when listing.

- **Pausable**: while the mint is paused every transfer fails, so buys, sells, graduation and fee claims revert until it is unpaused. No funds move.
- **Permanent delegate**: the issuer can move collateral out of the market's vault, or out of the Raydium pool after graduation. The curve then promises more than the vault holds, and the last sells revert.
- **Freeze authority** (if retained): the issuer can freeze the market's vault or the pool's accounts.
- **Whitelist removal**: Raydium can close a `support_mint` account. Markets on that collateral that have not graduated can no longer graduate.

---

### Transfer-fee collateral (launch markets only)

A Token-2022 collateral with the `TransferFeeConfig` extension can back a **launch market**. Token-2022 withholds `fee(amount) = min(ceil(amount · bps / 10⁴), maximum_fee)` at the destination of every transfer, using the fee schedule of the current epoch.

- **Where it is accepted:** `set_collateral_config` and `init_launch_market` accept such a mint. `init_market` still refuses it with `CollateralExtensionNotAllowed`, so a curve market never sits on a fee mint. A mint cannot gain an extension after it is created. No new instruction, account or event field: the IDL is unchanged.
- **`launch_buy`:** the buyer bears the fee. The vault leg (`cash_in − creator leg − team leg`) arrives less its transfer fee, and the curve is filled on what actually reaches the vault. When a buy fills the sale cap, the program grosses the cost up so the vault still receives enough, and leaves the rest in the buyer's account. The creator and team legs also arrive less their own fee; their counters stay gross, and the claims pay out the real balances.
- **`launch_sell`:** the payout leaves the vault and the seller receives it less the transfer fee. `min_cash_out` is checked on **what the seller receives**.
- **`graduate`:** Raydium receives the vault less the transfer fee, so the pool opens that much under the last curve price. `MarketGraduatedEvent.sol_amount` is the amount sent. A vault holding withheld fees cannot be closed, so it stays open and the crank pays its rent. Only the mint's withdraw-withheld authority (the issuer) can collect those fees.
- **`claim_lp_fees`:** the swap minimum is taken after the transfer fee.
- **Quotes:** read the mint's `TransferFeeConfig` and pick the schedule for the current epoch (newer schedule from its epoch on, older one before). The Rust Jupiter crate and the backend quotes already do this.

**Accepted issuer power.** The fee authority can raise the fee, up to 100%, effective two epochs later. Buyers are protected by `min_token_out` and sellers by `min_cash_out`.

---

### Accepted risk: a full market stuck before graduation

This risk is accepted by design; the program does not guard against it.

Once the sale cap is sold the market is in phase `1`. From then on `launch_buy` and `launch_sell` are refused (`LaunchWrongPhase`, 7013) and `graduate` is the only exit. There is no refund path and no way back to bonding.

On wSOL nothing outside Rise and Raydium can block `graduate`. On any other collateral a third party can make it fail, for a while or for good:

- **Raydium** closes the collateral's `support_mint` whitelist (`graduate` fails with `LaunchCollateralNotPoolable`), or changes CP-Swap so it no longer accepts the mint;
- **the issuer** switches the mint's default account state to frozen, sets a transfer hook, or freezes the market's vault, so the pool's token accounts or the transfer into them fail;
- **the issuer** pauses the mint: every transfer fails until it is unpaused.

While the block lasts, the whole raise sits in the market's vault and buyers hold tokens they can neither sell back to the curve nor trade in a pool. If the block is permanent, the raise has no exit for anyone. The program itself loses nothing: the vault and the inventory stay intact, and `graduate` succeeds as soon as the block is lifted.

Mitigation is operational only: Rise lists for launch only collaterals whose issuer and Raydium status it trusts, monitors the whitelist and mint state of every launch-enabled collateral, and turns launches off with `set_collateral_launch_params(0, 0)` at the first sign of trouble. That stops new markets but does not unstick markets already in phase `1`.

**For integrators:** prefer wSOL markets, or collateral that needs no Raydium whitelist, and surface this risk to users on other collateral.

---

## The `Market` account

PDA seed: `["market", mint_token]`. The fields an integrator or indexer reads:

### Identity (frozen at creation)

| Field | Type | Notes |
|---|---|---|
| `version` | u8 | `2` |
| `curve_kind` | u8 | `0` = Linear, `1` = HingedExponential, `3` = LaunchExponential (launch markets), `2` = retired launch curve (not tradeable) |
| `token_decimals` | u8 | Equal to **both** mints' decimals on curve markets (v2 invariant). **Not** on launch markets: the token always has 9 decimals, whatever the collateral's (USDC 6, xStocks 6, ZEC and cbBTC 8). |
| `flags` | u16 | See the flag table below |
| `creator` | Pubkey | Reassignable via `update_market` |
| `mint_token` | Pubkey | The market token mint (PDA seed) |
| `mint_main` | Pubkey | Collateral mint (any listed collateral) |
| `vault` | Pubkey | Single cash vault (holds both ledgers) |
| `collateral_vault` | Pubkey | Locked collateral tokens |
| `creator_claim` | Pubkey | Creator-fee accrual account |

**Flags** (`flags` bitfield): `CAN_BUY` (1), `CAN_SELL` (2), `CAN_BORROW` (4), `CAN_RAISE_FLOOR` (64), `CAN_DEPOSIT` (128), `SELF_HEALING` (256). `SELF_HEALING` is set only at creation and is immutable (excluded from the writable mask). There is no bit for `withdraw`/`repay`.

### Economics (snapshotted from the pinned FeeConfig at creation)

| Field | Type | Unit |
|---|---|---|
| `buy_fee_mbps`, `sell_fee_mbps`, `borrow_fee_mbps` | u32 | **mbps** (`1_000_000` = 100 %). 1.25 % = `12500`. |
| `fees_team`, `fees_creator`, `fees_floor` | u16 | **bps of the fee**. `fees_floor = 10_000 − fees_team − fees_creator` (computed, never supplied). |
| `min_trade_amount` | u64 | raw collateral |
| `q_max_bps` | u16 | stress depth, bps of supply (default 200 = 2 %) |
| `reflection_bps` | u16 | `0` / `100` / `300`. Immutable. |

### Curve parameters

| Field | Type | Format |
|---|---|---|
| `char_params` | [i128; 4] | Linear: `(p0, m, _, _)`. HingedExp: `(p0, m, g2, k)` with `g2 = 2q/k²`. `p0`/`g2` are **Q64.64**; `m`/`k` are **Q64.96** (see [Q64 conversion](./INDEXING_PRO.md#q6464-fixed-point-conversion)). |
| `hinge_x` | u64 | Raw supply where the exponential ignites (0 for linear). |

### Live overlay state

| Field | Type | Format |
|---|---|---|
| `floor_price` | u128 | **Q64.64**. The ratchet — monotone non-decreasing, forever. |
| `ramp_start_x` | u64 | `x1`, raw supply units. |
| `ramp_scalar` | u128 | `s`, **Q64.64**. Flagship `s = 2.0` (`2 << 64`). |
| `x2_cached` | u64 | Memo. `0` = degenerate ramp; `u64::MAX` = floor-above-characteristic sentinel. |
| `m_x1_cached` | u128 | **Q64.64** memo = `M̃(x1)`. |
| `y_shift` | i128 | **Q64.64** signed curve translation (self-healing; `0` on legacy markets). |
| `y_ref` | i128 | **Q64.64** reference shift the self-healing spread is measured against. Frozen for the whole sell descent (buys no longer reset it); reset to `y_shift` by a preserve-area raise or a landing at zero supply. |
| `heal_low_x` | u64 | Low-water mark of the current sell descent, raw supply units. `0` = fresh descent. Tokens below it are valued against `y_ref`, tokens bought back since against `y_shift`. |
| `heal_locked` | u64 | Floor cash credited by self-healing sales and not yet consumed by a raise. A later seller's glide share cannot draw it. |

### Ledgers & analytics

| Field | Type | Notes |
|---|---|---|
| `token_supply` | u64 | Circulating supply = `x` |
| `floor_reserve`, `price_reserve` | u64 | The two ledgers inside `vault` |
| `total_debt`, `total_collateral` | u64 | Lending aggregates |
| `debt_from_price` | u64 | Part of `total_debt` drawn from the price reserve — excluded from the floor backing (`floor_reserve + total_debt − debt_from_price`) |
| `cum_net_inflow` | u128 | Glide progress key |
| `state_seq` | u64 | Monotone write counter — **the ordering key** for last-write-wins indexing |

### Launch state

All `0` on classic curve markets. See [Launch markets](#launch-markets).

| Field | Type | Notes |
|---|---|---|
| `market_kind` | u8 | `0` = curve market, `1` = launch market |
| `launch_phase` | u8 | `0` bonding, `1` graduating, `2` graduated |
| `sale_cap` | u64 | Tokens sold on the curve (raw); `719e15` |
| `pool_authority_bump` | u8 | Bump of the pool-authority PDA `["pool_auth", market]` |
| `graduated_slot` | u64 | Slot of the migration; `0` until graduated |
| `graduation_tier` | u8 | Offset 698. `0` = 85 SOL, `1` = 25k, `2` = 69k |
| `launch_raise_raw` | u64 | Offset 699. Target raise `R`, raw `mint_main` (85e9 / 100e9 / 277e9 on wSOL). Informational; no on-chain logic reads it. **`0` = not recorded** (launch market created before the upgrade): derive the tier from `char_params[0]` against the wSOL `P0` constants. |

---

## The curve model

Normative definition: the on-chain `curve/hinged_exp.rs`, mirrored bit-for-bit in the TypeScript SDK/indexer.

**Characteristic** (kind 1, hinged exponential). With hinge `h = hinge_x`, `d = max(x − h, 0)`, `u = k·d`:

```
M(x) = p0 + m·x + g2·(e^u − 1 − u)          g2 = 2q/k²
A(x) = p0·x + m·x²/2 + g3·(e^u − 1 − u − u²/2)   g3 = 2q/k³
```

Below the hinge (`d = 0`) the growth term is identically zero, so `M(x) = p0 + m·x` exactly — the curve **is** the line there. Kind 0 (linear) is just `M(x) = p0 + m·x`. All maths is Q64.64 unsigned in u128 with floored multiplies/divides; `e^u` is defined for `0 ≤ u ≤ 32`, beyond which a buy reverts `MathOverflow` (sells at a given supply always work).

In code (`char_params = [p0, m, g2, k]`; `p0`/`g2` Q64.64, `m`/`k` Q64.96):

```ts
const Q64 = 2n ** 64n;
// M(x) as a Q64.64 price. x = supply (raw), hingeX from the init_market args.
function M(x: bigint, [p0, m, g2, k]: bigint[], hingeX: bigint): bigint {
  const base = p0 + (m * x >> 32n);               // p0 + m·x (m Q64.96 → >>32)
  if (x <= hingeX) return base;                   // below hinge: the line, exactly
  const u = (k * (x - hingeX)) >> 32n;            // u = k·d
  return base + ((g2 * (expQ64(u) - Q64 - u)) >> 64n); // + g2·(e^u − 1 − u)
}
```

(`expQ64` = `e^u` in Q64.64, from `curve/hinged_exp.rs`; the full price feed and overlay are in the SDK. See [Computing prices](./INDEXING_PRO.md#computing-prices--market-cap) for the practical integrator snippets.)

**The overlay** composes three bands over the shifted characteristic `M̃ = M + y_shift`:

- **Floor band** (`x < x1`): price pinned at `floor_price` (F).
- **Ramp / shoulder** (`x1 ≤ x < x2`): `F + s·(M̃(x) − M̃(x1))`.
- **Main** (`x ≥ x2`): the shifted characteristic `M̃(x)`.

`x2` is where the ramp rejoins the main (cached in `x2_cached`). Two special values:
- `x2_cached == 0` → degenerate ramp (`x2 ≤ x1`), the overlay is the bare characteristic.
- `x2_cached == u64::MAX` → **sentinel**: the floor sits above the characteristic everywhere, the ramp never rejoins the main. This is a legitimate, reachable state (a deep sell pulls `x1` down, then a raise ratchets the floor past `M̃(x1)`); the curve is never evaluated at the sentinel.

**Price vs floor.** `floor_price` is a hard, monotone floor. Spot price is the overlay-effective price at `token_supply`. A self-healing market buys on the shifted main alone (so a floor raise can never brick a buy); a legacy market buys on the same overlay it sells on.

---

## Fees

Rate per market in **mbps** (`1_000_000` = 100 %), snapshotted at creation. The split, taken on the fee:

```
total   = ceil(base × rate_mbps / 1_000_000)
creator = floor(total × fees_creator / 10_000)
team    = floor(total × fees_team    / 10_000)
floor   = total − creator − team          // remainder → floor
```

Default: **1.25 % trade fee**, split **75 % team / 10 % creator / 15 % floor** (`fees_team = 7500`, `fees_creator = 1000`, `fees_floor = 1500`). Any leg may be zero. The floor always takes the rounding remainder, so the three legs sum to `total` exactly.

## Reflection

### 14. `open_reflection_epoch`

Open a reflection distribution epoch: skim the gas reserve to the treasury, freeze the (net) pool, and size the paid bitmap to the snapshot's holders.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `epoch_id` | `u64` | Free-form epoch identifier chosen by the admin (the backend uses the day number). |
| `holder_count` | `u32` | Number of holders in this epoch's snapshot — sizes the paid bitmap. |
| `gas_reserve` | `u64` | Lamports skimmed for distribution gas (SOL-collateral markets only). |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `admin` |  | ✓ | ✓ |  |
| 1 | `config` | `["config"]` |  |  |  |
| 2 | `market` | `["market", market.mint_token]` |  |  |  |
| 3 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  | The reflection pool. Skim source; frozen (net) into the epoch below. |
| 4 | `mint_main` |  |  |  |  |
| 5 | `admin_destination` | `[admin, token_program_main, mint_main]` | ✓ |  | The admin's own ATA for `mint_main`: receives the `gas_reserve` skim so the admin (who pays the distribution gas out of its own SOL) is … |
| 6 | `unwrap_holding` | `["reflection_unwrap", market]` | ✓ |  | Transient collateral holding account, created and closed within this instruction. |
| 7 | `reflection_epoch` | `["reflection_epoch", market, arg:epoch_id]` | ✓ |  |  |
| 8 | `token_program_main` |  |  |  | Token program of the collateral mint. |
| 9 | `associated_token_program` |  |  |  | Required for `init_if_needed` ATAs. |
| 10 | `system_program` |  |  |  | Account creation / rent. |
| 11 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 12 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 15. `distribute_reflection`

Pay a batch of holders from the reflection vault. Bitmap-idempotent and bounded by the frozen epoch pool. Holder ATAs ride in `remaining_accounts`.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `epoch_id` | `u64` | Epoch being paid. |
| `entries` | `Vec<ReflectionPayout>` | Batch of `{index, amount}` payouts; each index is marked in the paid bitmap before transfer (replay-safe). |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `admin` |  |  | ✓ |  |
| 1 | `config` | `["config"]` |  |  |  |
| 2 | `market` | `["market", market.mint_token]` |  |  |  |
| 3 | `reflection_vault` | `["reflection_vault", market]` | ✓ |  |  |
| 4 | `reflection_epoch` | `["reflection_epoch", market, arg:epoch_id]` | ✓ |  |  |
| 5 | `mint_main` |  |  |  |  |
| 6 | `token_program_main` |  |  |  | Token program of the collateral mint. |
| 7 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 8 | `program` |  |  |  | This program — target of the event self-CPI. |

---

### 16. `close_reflection_epoch`

Close a finished reflection epoch, returning its rent to the admin.

**Args**

| Name | Type | Meaning |
|---|---|---|
| `epoch_id` | `u64` | Epoch to close once fully settled; rent returns to the admin. |

**Accounts**

| # | Account | Seeds / source | W | S | Notes |
|---|---|---|---|---|---|
| 0 | `admin` |  | ✓ | ✓ |  |
| 1 | `config` | `["config"]` |  |  |  |
| 2 | `market` | `["market", market.mint_token]` |  |  |  |
| 3 | `reflection_epoch` | `["reflection_epoch", market, arg:epoch_id]` | ✓ |  | Closed here; its rent lamports return to `admin`. |
| 4 | `event_authority` |  |  |  | Anchor event-CPI self-invoke authority (fixed PDA). |
| 5 | `program` |  |  |  | This program — target of the event self-CPI. |

---

## Reflection tax

`reflection_bps ∈ {0, 100, 300}` (0 / 1 / 3 %), pinned at creation, immutable. It is an extra leg **on top of** the trade fee, routed to a separate `reflection_vault` PDA (`["reflection_vault", market]`) — it never enters `floor_reserve` / `price_reserve`.

- **Buy**: `reflection = ceil(cash_in × reflection_bps / 10_000)`, removed from the top (with the fee) **before** the curve quote — so the buyer receives fewer tokens.
- **Sell**: `reflection = ceil(gross × reflection_bps / 10_000)`, carved out of the **payout** — so the seller receives less cash.

Accrued reflection is later distributed to holders pro-rata across epochs (`open` → `distribute` → `close`). When quoting a trade on a reflection market, apply the leg exactly as above or the quote will overstate the fill by the reflection percentage.

---

## See also

- [**Indexing & Events (Pro)**](./INDEXING_PRO.md) — event layouts, parsing, Q64 conversion.
- [IDL (JSON)](../idl/rise_pro.json)
