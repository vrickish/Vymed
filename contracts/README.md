# Stellar Smart Contracts & Scripts

This directory contains scripts for interacting with the Stellar blockchain for the Vymed pharmaceutical provenance platform.

## Overview

Vymed leverages Stellar's native blockchain features rather than traditional smart contracts. The core logic is implemented through:

- **Asset Minting**: Creating unique assets for each drug batch
- **Fee Bump Transactions**: Manufacturer-sponsored verification fees
- **Clawback Operations**: Batch-level recalls

## Prerequisites

- Python 3.11+
- Stellar SDK (`pip install stellar-sdk`)
- Stellar Testnet account (for development)

## Scripts

### `mint_batch.py`
Creates a new batch asset on the Stellar network with clawback flags.

```bash
python scripts/mint_batch.py \
  --asset-code "BATCH001" \
  --issuer-secret "SC..." \
  --amount 1000
```

### `setup_sponsorship.py`
Configures Fee Bump sponsorship for a manufacturer account.

```bash
python scripts/setup_sponsorship.py \
  --sponsor-secret "SC..." \
  --sponsored-key "GC..."
```

### `clawback_recall.py`
Executes a batch recall using Stellar's clawback mechanism.

```bash
python scripts/clawback_recall.py \
  --asset-code "BATCH001" \
  --issuer-secret "SC..."
```

## Stellar Asset Configuration

| Property | Value |
|----------|-------|
| Asset Code | 4-12 alphanumeric characters |
| Issuer Flags | AUTH_CLAWBACK_ENABLED |
| Network | Testnet (dev) / Mainnet (prod) |
