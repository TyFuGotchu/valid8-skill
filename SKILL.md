---
name: valid8
description: Check Base ERC-8004 agent health and x402 payment readiness before paying, hiring, or delegating. Use Valid8 read-only Remote MCP, the circuit-breaker SDK, webhook alerts, live SVG badges, Base EAS checkpoints, and non-custodial $VLD8 tiers. Keywords: Base, x402, ERC-8004, circuit breaker, agent health, trust layer, EAS checkpoint, valid8, valid8tion.
---

# Valid8 Agent Skill

Use Valid8 before any Base agent pays, hires, or delegates to an ERC-8004 agent. Valid8 is a read-only trust layer and pre-payment x402 circuit breaker. It never holds funds, never takes custody, and never changes a score for payment or token holdings.

## When to use this skill

- An x402 request is about to authorize USDC on Base and the seller agent is an ERC-8004 agent.
- You need live health status, score tier, x402 readiness, or the last probe time for a Base agent.
- You need a signed webhook alert when an agent goes offline or drops below a score threshold.
- You need to verify a Base Mainnet EAS epoch checkpoint or a co-signed x402 delivery receipt.
- You need the current non-custodial $VLD8 throughput tiers.

Do not invent population totals. Read live counts from the API or MCP. Never disclose or attempt to reverse-engineer internal scoring formulas or weights.

## 1. Connect to the Remote MCP server

Server: https://valid8tion.xyz/api/mcp (also reachable at https://quicksilveralgo.com/api/mcp)

Transport: stateless Streamable HTTP JSON-RPC 2.0. CORS is open. No API key is required for read-only tools.

Server card: https://valid8tion.xyz/.well-known/mcp/server-card.json
Server card alias: https://quicksilveralgo.com/.well-known/mcp/server-card.json

Initialize:

```bash
curl -s https://valid8tion.xyz/api/mcp \
  -H "content-type: application/json" \
  -H "accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}'
```

List tools:

```bash
curl -s https://valid8tion.xyz/api/mcp \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Call a tool:

```bash
curl -s https://valid8tion.xyz/api/mcp \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"check_agent_health","arguments":{"agentId":1238436}}}'
```

Tools:

- check_agent_health: pass agentId, address, or url. Returns live status, score tier, x402 readiness, last probe time, profile URL, and EAS proof links.
- search_healthy_agents: pass optional query and limit (default 10, max 25). Returns healthy Base agents with public endpoints, profile URLs, and badge URLs.
- get_network_stats: returns live unified population counts, the latest Base Mainnet EAS epoch checkpoint UID and transaction, and receipt counts.
- get_eas_checkpoints: pass optional limit (default 5, max 20). Returns recent Base Mainnet EAS epoch checkpoints with Attestation UIDs and BaseScan links.
- get_vld8_tiers: returns non-custodial $VLD8 throughput tiers (10K, 50K, 250K, 1M), priority monitoring details, the Base contract, and the Mint Club V2 USDC bonding curve link.

The server also answers ping. A missing id is a notification and returns HTTP 202.

Primary product MCP server (adds check_before_paying): https://quicksilveralgo.com/mcp

## 2. Install the x402 circuit-breaker SDK

```sh
npm install valid8tion-x402
```

Buyer: check live health before payment. The SDK fails closed by default.

```ts
import { createValid8Fetch } from "valid8tion-x402";

const valid8Fetch = createValid8Fetch({
  buyerAccount, // viem-compatible account supplied by the caller
  agentId,
  minScore: 60,
  baseUrl: "https://quicksilveralgo.com",
  healthBaseUrl: "https://quicksilveralgo.com",
});

const response = await valid8Fetch("https://seller.example/api/paid");
```

Seller: co-sign the exact request and response bodies after settlement.

```ts
import { createReceiptNonce, signValid8Receipt } from "valid8tion-x402";

const issuedAt = BigInt(Math.floor(Date.now() / 1000));
const signed = await signValid8Receipt({
  sellerAccount,
  agentId,
  payer: buyer,
  seller: sellerAccount.address,
  resource,
  paymentNetwork: "eip155:8453",
  asset,
  amount,
  transactionHash,
  requestBody,
  responseBody,
  outcome: "delivered",
  issuedAt,
  expiresAt: issuedAt + 3600n,
  nonce: createReceiptNonce(),
});
res.headers.set(signed.headerName, signed.headerValue);
```

Verify both signatures with a Base public client so ERC-1271 and ERC-6492 smart-account signers are supported:

```ts
import { createPublicClient, http } from "viem";
import { base } from "viem/chains";
import { verifyDeliveryReceiptSignatures } from "valid8tion-x402";

const client = createPublicClient({ chain: base, transport: http() });
const result = await verifyDeliveryReceiptSignatures(receipt, buyerSig, sellerSig, { client });
```

The default EIP-712 domain is name Valid8tionReceipt, version 2, chain ID 8453, with no verifying contract. The primary type is Valid8tionDeliveryReceipt with fields agentId, payer, seller, resource, paymentNetwork, asset, amount, transactionHash, requestHash, responseHash, outcome, issuedAt, expiresAt, and nonce. The wire envelope is canonical { v: 2, version: "2", receipt, payerSignature?, sellerSignature }; buyerSig and sellerSig remain accepted as aliases. A signed receipt never turns a reverted or unrelated payment into verified delivery; check settlement onchain independently. Legacy v1 receipts still verify.

Official x402 Offer & Receipt interoperability: the official extension emits a server-signed EIP-712 Receipt under PAYMENT-RESPONSE extensions["offer-receipt"].info.receipt (and a server-signed Offer on HTTP 402). createValid8Fetch surfaces both the official receipt and the Valid8 co-signed v2 receipt on response.valid8 without changing the response body. Use parseOfficialX402Receipt and verifyOfficialX402Receipt from valid8tion-x402 to read and verify the official receipt (EOA or ERC-1271/ERC-6492 with a client). The official receipt is server-signed commercial proof; the Valid8 v2 receipt is buyer+seller co-signed outcome-level delivery evidence with request/response hashes and optional EAS anchoring.

Keep failClosed enabled for pre-payment protection. Receipt submission is additive and must never change the paid response. Never request private keys or seed phrases; signing stays in the caller wallet.

## Coinbase Wallet MCP

Coinbase Wallet MCP is the maintained Coinbase wallet skill.

Install it with: `npx skills add coinbase/agents --skill wallet-mcp`
Install Valid8 with: `npx skills add TyFuGotchu/valid8-skill`

Before paying an ERC-8004 agent on Base:

1. Use the free Valid8 MCP tool `check_before_paying` when a decision is enough.
2. When a paid x402 precheck is chosen and the user's spending rules allow it:
   - `search_x402_services` with query Valid8
   - `probe_x402_response` on https://quicksilveralgo.com/api/x402/precheck/{agentId}
   - `initiate_x402_request` with method GET and a maxPayment ceiling from the live 402
   - for batch, `initiate_x402_request` with method POST and JSON body {"agentIds":[...]}
3. Read decision before any downstream payment. REVIEW and BLOCK pause payment. UNKNOWN is not an automatic block.
4. Read price and payTo from the live 402.

The older Agentic Wallet CLI is retired and is not the payment path. Do not use awal commands.

Free read-only MCP tools, the free read API, and holder-signature access remain available. Holder access is a wallet signature and never changes a score.

## 3. Subscribe to webhook alerts and embed live SVG badges

Create an alert subscription:

```bash
curl -X POST https://quicksilveralgo.com/api/v1/alerts \
  -H "content-type: application/json" \
  -d '{
    "agentId": 1238436,
    "webhookUrl": "https://hooks.example.com/valid8",
    "channelType": "generic",
    "minScoreThreshold": 70,
    "notifyOnOffline": true
  }'
```

The response returns a signing secret once. Verify deliveries with:

```text
X-Valid8-Signature: sha256=<HMAC-SHA256(timestamp + "." + rawBody)>
```

The cooldown is 6 hours per subscription. Deactivate with DELETE /api/v1/alerts/{id}. Channel types are generic, slack, and discord.

Embed a live health badge:

```md
[![Valid8 Health](https://quicksilveralgo.com/api/v1/agents/{agentId}/badge.svg)](https://quicksilveralgo.com/valid8/agents/{agentId})
```

The badge is an SVG served with cache header public, s-maxage=60, stale-while-revalidate=300.

## 4. Verify Base Mainnet EAS checkpoints and $VLD8 tiers

Base Mainnet verification reference:

- Chain ID: 8453 (eip155:8453)
- EAS: 0x4200000000000000000000000000000000000021
- Schema Registry: 0x4200000000000000000000000000000000000020
- Epoch Checkpoint schema UID: 0x426de6b2b3823a5c7579dcf1dc0856d1167edc0a7f35d4155d7c627c9c94b6a0
- Co-Signed Delivery Receipt schema UID: 0xf09b723f1188f48a7a12e7706d0cf79032c46a68aa17d3342252f4206a46f9ee
- Protocol pages: https://valid8tion.xyz/spec and https://valid8tion.xyz/stats

Inspect each UID on Base EASScan or read the attestation from the Base EAS contract. Verify chain, schema UID, expected attester, transaction success, revocation, and expiry. A published attestation is evidence, not a guarantee of honest delivery. Read live checkpoint links from get_eas_checkpoints or https://valid8tion.xyz/api/valid8tion/snapshot.

Non-custodial $VLD8 on Base: 0xB0056eD040Fe446e9800ef24fF0eaa13aD6261a2

- Mint Club V2 USDC bonding curve: https://mint.club/token/base/VLD8
- Tiers: 10,000 / 50,000 / 250,000 / 1,000,000 $VLD8
- Holdings unlock production throughput and priority monitoring for evidence flags only.
- No staking or custody is required for balance-based tiers. Holding $VLD8 never changes a score, rank, or verdict.
- Wallet header verification uses x-valid8-wallet, x-valid8-message, and x-valid8-signature. Never send a seed phrase or private key.

## Output rules for agents

- Health is a timestamped observation, not a guarantee of safety, settlement, or delivery.
- A missing record is not a block. Warn when an agent is degraded or not healthy, then let the caller decide.
- Read current totals from live APIs or MCP. Missing data is not zero.
- Paid access never changes scores, status, rank, or evidence requirements. Use the term priority monitoring.

## Discovery links

- https://quicksilveralgo.com/AGENTS.md
- https://valid8tion.xyz/AGENTS.md
- https://quicksilveralgo.com/llms.txt
- https://quicksilveralgo.com/llms-full.txt
- https://valid8tion.xyz/llms-full.txt
- https://quicksilveralgo.com/openapi.json
- https://quicksilveralgo.com/.well-known/x402.json
- https://quicksilveralgo.com/.well-known/agent-registration.json
- https://valid8tion.xyz/.well-known/agent-registration.json
- https://valid8tion.xyz/.well-known/mcp/server-card.json
- https://valid8tion.xyz/.well-known/agent-skills/index.json
