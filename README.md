# PayPerPrompt

[![Checks](https://github.com/yuvraj-del/payperprompt/actions/workflows/tests.yml/badge.svg)](https://github.com/yuvraj-del/payperprompt/actions/workflows/tests.yml)

**An AI agent with its own Solana wallet that pays for each answer it gets, and stops at a spending cap.** For developers who want software to buy API calls without accounts, cards or API keys. [Try it live](https://payperprompt.onrender.com) on Solana devnet (free hosting, so the first visit can take about a minute to wake up).

[![Ten paid requests on the live dashboard. Click for the video.](docs/dashboard.jpg)](https://youtu.be/_Q8L6GngaW4)

[Watch the 1:38 demo video](https://youtu.be/_Q8L6GngaW4). Payments are real devnet transactions. The live demo runs without an AI key, so its answers are placeholders.

**10 of 10 on-chain payments confirmed, averaging 4.0 seconds each, for one cent in total** (test USDC, one burst on the live demo, December 28, 2026).

## How it works

1. The agent asks a question. The API replies `402 Payment Required` with a price and a unique reference.
2. The agent checks its budget. Over the cap, it refuses and sends nothing.
3. It sends 0.001 USDC on Solana, tagged with that reference.
4. The server verifies the payment on-chain, marks the reference as used so it can't be replayed, and returns the answer.

**Stack:** TypeScript, Next.js, Solana Pay, SPL tokens, Claude API

## Run it

```bash
npm install
npm run setup     # generates devnet keypairs + writes .env.local; prints the agent pubkey
# devnet RPC airdrops are closed: fund the agent pubkey at https://faucet.solana.com, then:
npm run setup     # creates the test USDC mint, token accounts, mints 100 to the agent
# optional: add ANTHROPIC_API_KEY=... to .env.local (without it, answers are mocked)
# recommended for demos: add RPC_URL=<free devnet RPC from Helius/QuickNode>; the public devnet RPC rate-limits (429) under bursts
# optional: add DASHBOARD_PASSWORD=... to put the dashboard and agent controls behind Basic auth (set it if others can reach the app)
npm run dev       # http://localhost:3000
```

---

# Details

## Why Solana

| | Card | Solana |
|---|---|---|
| Fee on a $0.001 payment | About $0.30 fixed + 2.9% (300x the price) | 0.000005 SOL base fee, a fraction of a cent |
| Settlement | Days | Seconds |
| Who can pay | People with a card | Any program with a keypair |

A $0.001 request can't work on cards, because the fee is far bigger than the sale. On Solana the base fee stays under a cent. It is still noticeable next to a $0.001 price, so batching payments would help at scale.

## Payment flow

```mermaid
sequenceDiagram
    participant A as Agent (devnet wallet)
    participant S as /api/ask
    participant C as Solana devnet
    participant L as Claude
    A->>S: POST question
    S-->>A: 402 + quote (recipient, amount, reference)
    A->>A: budget check (refuse if over cap)
    A->>C: SPL transfer + reference
    C-->>A: confirmed
    A->>S: retry with reference
    S->>C: findReference + validateTransfer
    S->>S: mark reference used (replay protection)
    S->>L: prompt
    L-->>S: answer
    S-->>A: 200 answer
```

## Things to try

1. Open the dashboard, ask a question: watch 402, pay, confirm, answer, with an explorer link for the transaction.
2. Click **Burst x10**: ten paid requests for one cent, each on-chain with its own latency.
3. Lower the budget cap below current spend and ask again: the agent refuses to overspend, no transaction sent.

## Limits and next steps

- State is in-memory (payments feed, used references); a restart resets it. Next: a database.
- Devnet only, and the token is a test mint, not real USDC.
- The cap is enforced by the agent process. Next: enforce it on-chain with an SPL token delegate `approve`, so even a compromised agent cannot exceed it.
- Multiple paid tools with competitive per-call pricing, so agents shop for the cheapest capable API.
- Align the 402 flow with the x402 standard so any agent or client can use it.
