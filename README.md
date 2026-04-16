# Stablecoin Program

This repository contains a Solana stablecoin program built with Anchor and Token-2022.

The contract supports:
- one-time initialization of config and mint PDAs
- admin-managed minter permissions
- per-minter mint allowance tracking
- minting to user token accounts
- burning by token holders
- pause and unpause controls for minting

## Program

- Name: `stablecoin`
- Program ID: `rYXfi25x9JMgau82aGMJMVUokq7JzueqehiJUmwR97Q`

## Main Instructions

- `initialize`
- `configure_minter`
- `remove_minter`
- `mint_tokens`
- `burn_tokens`
- `pause`
- `unpause`

## Project Structure

- `programs/stablecoin/src/lib.rs` — on-chain program
- `programs/stablecoin/tests/test.rs` — integration tests (LiteSVM)
- `Anchor.toml` — Anchor config
- `Cargo.toml` — workspace config

## Run Locally

Build:

```bash
anchor build
```

Test:

```bash
cargo test -p stablecoin
```
