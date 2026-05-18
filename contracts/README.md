pl# Stellar Smart Contracts & Scripts

This directory contains the on-chain code and off-chain scripts that power
the Vymed pharmaceutical provenance platform.

## Structure

| Path | Description |
|------|-------------|
| `batch_registry/` | **Soroban smart contract** — on-chain batch provenance |
| `scripts/` | **Python scripts** — asset minting, fee bump setup, clawback |
| `tests/` | Python unit tests for the legacy scripts |

---

## 🧬 Soroban Smart Contract: `batch_registry`

A [Soroban](https://soroban.stellar.org) smart contract that maintains an
on-chain registry of drug batches, their provenance events, and recall
status.

### Features

- **Batch Registration** — Manufacturers register new drug batches with
  metadata (drug name, expiry, total units).
- **Provenance Recording** — Supply-chain actors record handoff events
  (Manufactured → Shipped → Received → Dispensed).
- **Recall Management** — Manufacturers can recall batches; verification
  apps read this status to alert patients 🚨.
- **Query Interface** — Anyone can look up a batch's status and full
  provenance chain (read-only, no fee).

### Prerequisites

| Tool | Install |
|------|---------|
| **Rust** | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` |
| **Soroban CLI** | `cargo install soroban-cli` |
| **wasm target** | `rustup target add wasm32-unknown-unknown` |

### Build

```bash
cd contracts/batch_registry
cargo build --release --target wasm32-unknown-unknown
```

### Test

```bash
cd contracts/batch_registry
cargo test
```

### Deploy

```bash
export STELLAR_ACCOUNT_SECRET="SC..."
bash contracts/batch_registry/deploy.sh
```

### On-Chain Contract (Testnet)

The `batch_registry` contract has been deployed to **Stellar Testnet**.

| Property | Value |
|----------|-------|
| **Network** | Stellar Testnet (Protocol 26) |
| **Contract ID** | `CBKTEK7AAJGECTHHJAGTJBC72ZDZWA6FEPNETI7HKFIWY2QY6NJ42Y7H` |
| **Deployer** | `GDTDFSZ6Q7E6ESW42Y2HFHIVSL5LBQPZ7HY6YSBHV4IDHGMG7BMQ2MA7` |
| **WASM Hash** | `6fbc1e86f4c2ca9a35ea15980a8e1b16fac370313fef7c7bb6ca74787abbf62d` |
| **Explorer** | [Stellar Expert](https://stellar.expert/explorer/testnet/contract/CBKTEK7AAJGECTHHJAGTJBC72ZDZWA6FEPNETI7HKFIWY2QY6NJ42Y7H) |
| **Lab** | [Stellar Lab](https://lab.stellar.org/r/testnet/contract/CBKTEK7AAJGECTHHJAGTJBC72ZDZWA6FEPNETI7HKFIWY2QY6NJ42Y7H) |
| **WASM Binary** | `batch_registry.optimized.wasm` (14,821 bytes) |

### Contract Interface

| Function | Auth | Description |
|----------|------|-------------|
| `register_batch` | Manufacturer | Register a new batch |
| `record_event` | Any actor | Append a provenance event |
| `recall_batch` | Owner only | Recall a batch |
| `complete_batch` | Owner only | Mark batch as completed |
| `get_batch_info` | — | Get batch metadata |
| `get_batch_status` | — | Get current status |
| `get_owner` | — | Get manufacturer address |
| `get_provenance` | — | Get full event history |
| `batch_exists` | — | Check if batch ID exists |

### Integrating With The Frontend / Backend

Once deployed, use the **Soroban JS SDK** (`@stellar/stellar-sdk`) in the
frontend or `soroban-client` in Python to call the contract:

```javascript
import { SorobanRpc, Contract, nativeToScVal } from '@stellar/stellar-sdk';

const contract = new Contract('CONTRACT_ID');
// ... construct and submit transactions via SorobanRpc
```

---

## 🐍 Python Scripts (Stellar SDK — Legacy)

These scripts interact with Stellar using the classic **stellar-sdk**
(Python). They handle asset creation, Fee Bump sponsorship, and clawback.

### Prerequisites

- Python 3.11+
- `pip install stellar-sdk`
- Stellar Testnet account (for development)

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

---

## Stellar Asset Configuration

| Property | Value |
|----------|-------|
| Asset Code | 4-12 alphanumeric characters |
| Issuer Flags | `AUTH_CLAWBACK_ENABLED` |
| Network | Testnet (dev) / Mainnet (prod) |

## Running Python Tests

```bash
pytest contracts/tests/
```
