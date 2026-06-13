# Nanba Base Payment Gateway

> A multi-token payment gateway for the Base network, combining an on-chain Solidity contract, an Express API with crypto and card payment support, a React frontend, and a set of standalone Python skills.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI/CD](https://github.com/gnanam1990/base-payment-gateway/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/gnanam1990/base-payment-gateway/actions)

## Overview

Nanba Base Payment Gateway is a multi-part project for accepting payments on the Base
L2 network. The core is a Solidity smart contract (`NanbaPaymentGateway`) that escrows
ERC-20 and native ETH payments, takes a configurable platform fee, and lets merchants
withdraw their balances. A Node/Express backend exposes a REST API that records crypto
payment intents, verifies on-chain payments, and creates card payment intents through a
third-party payment processor. A React frontend and several independent Python skills
(USDC operations, cross-chain escrow, treasury automation, SMS, and code assistance) round
out the repository. The contract and skills target Base Sepolia testnet by default.

## Features

- Multi-token on-chain payments: ERC-20 tokens (e.g. USDC) via `processPayment`, and native ETH via `processEthPayment`.
- Configurable platform fee in basis points (default 250 = 2.5%, capped at 10%), with owner-controlled fee updates.
- Per-merchant, per-token balance accounting and merchant `withdrawFunds` withdrawals.
- Refunds initiated by the contract owner or the paying merchant (`refundPayment`).
- Owner controls for adding/removing supported tokens and withdrawing accrued platform fees.
- Full event emission (`PaymentCreated`, `PaymentCompleted`, `PaymentRefunded`, etc.) for off-chain indexing.
- REST API for creating crypto payment intents, verifying on-chain payments, querying merchant balances, and creating card payment intents.
- Card payment support via a third-party payment processor, including a signature-verified webhook endpoint.
- API hardening with Helmet headers, CORS, request logging, and IP rate limiting.
- Standalone Python skills for USDC transfers, cross-chain escrow (Circle CCTP), multi-agent treasury automation, Twilio SMS/voice, and LLM-based code assistance.

## Tech stack

- Smart contracts: Solidity `^0.8.19`, OpenZeppelin Contracts v5 (`ReentrancyGuard`, `Ownable`, `IERC20`), Hardhat.
- Backend: Node.js, Express, ethers v6, a third-party payment SDK, Helmet, express-rate-limit, Morgan, Mongoose (declared), uuid.
- Frontend: React 18, RainbowKit, wagmi, viem, ethers, a third-party card-elements SDK, React Router, Axios, Create React App.
- Skills/tools: Python 3, `web3`, `requests`, `python-dotenv`, Twilio SDK, plus LLM provider SDKs.
- Networks: Base Sepolia (chain ID 84532) and Base Mainnet (chain ID 8453).

## Architecture

```
Frontend (React) ──▶ Backend API (Express) ──▶ NanbaPaymentGateway (Base L2)
       │                      │
       ▼                      ▼
   Wallet (RainbowKit)   Card processor (fiat)
```

- `contracts/` — Hardhat project with the `NanbaPaymentGateway` Solidity contract, deploy script, and tests.
- `backend/` — Express REST API; reads/writes on-chain state via ethers and creates card payment intents.
- `frontend/` — React (CRA) client; wallet connection and payment form components.
- `skills/` — Independent, self-contained Python skills (`usdc`, `ai-swarm-treasury`, `twilio`, `codex`), each with its own `SKILL.md` and `requirements.txt`.
- `cross-chain-escrow/` — Python cross-chain escrow skill (Circle CCTP) with its own docs.
- `tools/` — `coding_assistant.py`, a CLI LLM code-assistant utility.
- `docs/` — Additional guides (API, deployment, etc.).

## Getting started

### Prerequisites

- Node.js 18 (used by CI) and npm.
- Python 3.10+ (only if you use the skills under `skills/`, `cross-chain-escrow/`, or `tools/`).
- A funded Base Sepolia account and RPC access for deploying/testing the contract.

### Installation

Each part has its own dependencies; install per directory as needed.

```bash
# Contracts
cd contracts && npm install

# Backend
cd backend && npm install

# Frontend
cd frontend && npm install

# A Python skill (example)
cd skills/usdc && pip install -r requirements.txt
```

### Configuration

Set the following environment variables via a local `.env` file or your shell. Never commit
real secret values; `STRIPE_*`, `TELEGRAM_BOT_TOKEN`, `PRIVATE_KEY`, API keys, and similar
secrets must be supplied through the environment only.

Contracts (`contracts/.env`, see `contracts/.env.example`):

| Variable | Purpose |
|----------|---------|
| `PRIVATE_KEY` | Deployer private key (with `0x` prefix). Secret. |
| `BASE_SEPOLIA_RPC` | Base Sepolia RPC URL (defaults to `https://sepolia.base.org`). |
| `BASE_MAINNET_RPC` | Base Mainnet RPC URL (defaults to `https://mainnet.base.org`). |
| `BASESCAN_API_KEY` | Block-explorer API key for contract verification. Secret. |

Backend (`backend/.env`):

| Variable | Purpose |
|----------|---------|
| `PORT` | API port (defaults to `3001`). |
| `CONTRACT_ADDRESS` | Deployed `NanbaPaymentGateway` address the API reads from. |
| `BASE_SEPOLIA_RPC` | RPC URL for the ethers provider (defaults to `https://sepolia.base.org`). |
| `STRIPE_SECRET_KEY` | Card processor secret key. Secret. |
| `STRIPE_WEBHOOK_SECRET` | Webhook signing secret used to verify webhook events. Secret. |
| `NODE_ENV` | Environment label used in startup logging. |

Frontend (`frontend/.env`, Create React App `REACT_APP_*` convention). The current frontend
components do not yet wire these in, but the following are the intended configuration values
once the client is completed:

| Variable | Purpose |
|----------|---------|
| `REACT_APP_API_URL` | Base URL of the backend API. |
| `REACT_APP_CONTRACT_ADDRESS` | Deployed contract address. |
| `REACT_APP_STRIPE_PUBLIC_KEY` | Card processor publishable key. |

Python skills/tools read their own variables, including `TESTNET_PRIVATE_KEY`,
`AGENT_ADDRESS`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`,
`TELEGRAM_BOT_TOKEN`, and provider API keys. See each component's `SKILL.md` for the exact
list; all of these are secrets and must be set via the environment, never committed.

### Running

```bash
# Contracts: compile, test, and deploy
cd contracts
npm run compile
npm test
npm run deploy:base-sepolia      # or: npm run deploy:base-mainnet
npm run verify                   # explorer verification

# Backend: dev (nodemon) or production
cd backend
npm run dev                      # or: npm start

# Frontend (Create React App)
cd frontend
npm start                        # dev server; npm run build for production
```

The repository-root `package.json` also provides convenience scripts (`npm run compile`,
`npm test`, `npm run deploy`, `npm run verify`) that proxy to the Hardhat contract tasks.

## Usage

### Contract entry points

- `processPayment(merchant, amount, token, paymentId, metadata)` — pull an approved ERC-20 amount from the payer, deduct the platform fee, credit the merchant balance, and store the payment. Returns a `paymentHash`.
- `processEthPayment(merchant, paymentId, metadata)` — same flow for native ETH (`payable`); ETH is tracked as the zero address.
- `refundPayment(paymentHash)` — owner or merchant refunds a completed payment.
- `withdrawFunds(token, amount)` — merchant withdraws their accrued balance for a token (zero address = ETH).
- `addSupportedToken` / `removeSupportedToken` / `updatePlatformFee` / `withdrawPlatformFees` — owner-only administration.

The deploy script adds Base Sepolia USDC (`0x036CbD53842c5426634e7929541eC2318f3dCF7e`) as a supported token when deploying to `baseSepolia`.

### Backend API endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check. |
| `GET` | `/api/contract/info` | Configured contract address, network, and platform fee. |
| `POST` | `/api/payment/create` | Create a crypto payment intent (stored in memory). |
| `POST` | `/api/payment/verify` | Verify a payment on-chain by `paymentHash`. |
| `GET` | `/api/merchant/:address/balance` | Read a merchant's on-chain balance for a token. |
| `POST` | `/api/stripe/create-intent` | Create a card payment intent via the card processor. |
| `POST` | `/webhook/stripe` | Card processor webhook (raw body, signature-verified). |
| `GET` | `/api/payments/:merchantAddress` | List recorded payment intents for a merchant. |

## Testing

Contract tests are written with Hardhat and live in `contracts/test/NanbaPaymentGateway.test.js`.

```bash
cd contracts && npm test          # hardhat test
```

The backend declares a `jest` test script and the frontend uses the Create React App test
runner, but no test files are currently included for those parts. The CI workflow
(`.github/workflows/ci-cd.yml`) runs contract compile/test/coverage and runs the backend
lint/test steps non-blocking.

## Project structure

```
.
├── contracts/            # Hardhat project: NanbaPaymentGateway.sol, deploy, tests
├── backend/              # Express REST API (server.js)
├── frontend/             # React (CRA) client
├── skills/               # Standalone Python skills (usdc, ai-swarm-treasury, twilio, codex)
├── cross-chain-escrow/   # Python CCTP escrow skill
├── tools/                # coding_assistant.py CLI
├── docs/                 # Guides (API, deployment, etc.)
└── .github/workflows/    # CI/CD pipeline
```

## Status

Testnet-oriented project, mixed maturity:

- Smart contract: implemented with tests; not deployed in this repository (no on-chain addresses are recorded). Audit before any mainnet use.
- Backend: functional REST API. Crypto payment intents are stored in an in-memory map (not persisted), so they are lost on restart; Mongoose is a declared dependency but no database is wired up.
- Frontend: partial scaffold. It contains a few components (`Header`, `PaymentForm`) and helpers, but no application entry point or build wiring is included yet.
- Python skills/tools: standalone utilities, testnet-only by design; treat as examples and review before use.

## License

MIT — see [LICENSE](LICENSE).
