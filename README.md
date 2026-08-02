# 🛡️ CardGuard (Visa Agentic Commerce)

> **Autonomous Corporate Purchasing Powered by Agentic Mandates & Visa Single-Use Credentials.**  
> An employee requests a purchase via text or web chat. CardGuard's deterministic policy engine evaluates limits, enforces WebAuthn passkey approval for high-value orders, and Prava mints a single-use virtual card locked to **one merchant, one amount, and one transaction**. A browser agent completes the checkout autonomously while keeping corporate payment credentials safe from exposure.

🌐 **Live Demo Dashboard**: [https://cufflink-caregiver-twitter.ngrok-free.dev/dashboard](https://cufflink-caregiver-twitter.ngrok-free.dev/dashboard)  
🏆 **Built for the Agentic Commerce Hackathon** · **Tracks**: Visa Intelligent Commerce & Linq iMessage  

---

## 🚀 The Problem

Companies lose thousands of hours and dollars getting manager approvals for low-value software tools, cloud top-ups, dev utilities, and team supplies. Getting manager approvals takes days, so employees either face bottlenecks or put purchases on personal cards to expense later.

Giving an AI agent a corporate credit card sounds ideal until the agent overspends, gets tricked by prompt injection, or leaks credentials.

**CardGuard solves this by decoupling spending authority from card credentials.** The AI agent never touches a static card. Instead, CardGuard issues a **Prava Single-Use Mandate Token** locked at the Visa network level to exact parameters.

---

## ⚡ How CardGuard Works

The core of CardGuard is a **Mandate**: a scoped, time-boxed, revocable grant of authority to move a specific amount of money to one merchant.

```
[Employee Request via iMessage / Dashboard]
                   │
                   ▼
  [1. Natural Language Extractor (LLM)]
                   │ (Extracts Intent & Amount)
                   ▼
   [2. Deterministic Policy Engine]
        ├── Refused (<$0 / Monthly Limit Exceeded / Refused Merchant)
        ├── Auto-Approved (<$25.00 Micro-purchase)
        └── Passkey Approval Required (>$25.00)
                   │
                   ▼
  [3. Prava Session & Passkey Authorization]
                   │ (WebAuthn / Passkey Verification)
                   ▼
 [4. Single-Use Network Token Minted (Prava)]
    (Locked: Single Merchant · Fixed Cap · Single Transaction)
                   │
                   ▼
 [5. Autonomous Browser Checkout (Browserbase / Stagehand)]
                   │
                   ▼
 [6. Card Network Settlement & Audit Ledger]
```

---

## ✨ Key Features

- **Zero-Trust Virtual Cards**: Money is minted on-demand via Prava and Visa network tokens. No static corporate card is ever stored or exposed.
- **Deterministic Policy Guardrails**: Spending limits, merchant whitelists, and monthly budgets are enforced strictly in code—not by prompt engineering.
- **Biometric Passkey Approvals**: High-value transactions generate a cryptographic WebAuthn passkey link delivered via Linq iMessage.
- **Autonomous Browser Agent**: Uses Browserbase and Stagehand to auto-navigate merchant carts, enter single-use card credentials, and capture execution evidence.
- **Real-Time Audit Ledger**: Full visibility into mandate lifecycles (`PENDING_APPROVAL` → `AUTHORIZED` → `EXECUTING` → `COMPLETED` / `REVOKED`) with mid-flight kill switches.

---

## 🌐 Live Application & API Endpoints

- **Live Dashboard**: [https://cufflink-caregiver-twitter.ngrok-free.dev/dashboard](https://cufflink-caregiver-twitter.ngrok-free.dev/dashboard)
- **Health Check & Integration Status**: `GET https://cufflink-caregiver-twitter.ngrok-free.dev/ready`
- **Mandate API**: `GET /api/mandates`, `POST /api/mandates`, `POST /api/reset`

---

## 💳 Prava & Visa Integration Details

CardGuard builds directly on **Prava's Mandate API** to deliver zero-trust corporate payments:

1. **Authorize Session (`POST /v1/sessions`)**: Initiates a mandate setup session. Issues no card credentials until human authorization occurs.
2. **Passkey Verification**: Approvers complete Prava's WebAuthn biometric passkey prompt embedded cleanly into CardGuard's authorization screen.
3. **Charge & Token Minting (`POST /v1/mandates/{id}/charge`)**: Mints a single-use Visa card token locked to the target merchant domain and amount limit.
4. **Network Settlement (`POST /v1/mandates/{id}/charges/{txn}/report`)**: Settles transaction outcomes (`APPROVED` or `DECLINED`) directly back to the card network with audit evidence (screenshots, DOM state, transaction refs).

---

## 🛠️ Quickstart & Local Setup

### Prerequisites
- Node.js ≥ 20.11
- npm

### Installation

```bash
git clone https://github.com/Harshittgupta/CardGuard.git
cd CardGuard
npm install
cp .env.example .env
```

### Environment Configuration

In `.env`, configure your environment variables:

```ini
PORT=3100
PUBLIC_BASE_URL=http://localhost:3100
CALLBACK_SIGNING_SECRET=your_32_byte_base64_secret

# Prava & Visa Sandbox Credentials
PRAVA_ENV=sandbox
PRAVA_API_KEY=sk_test_...

# AI & Browser Agent
OPENAI_API_KEY=sk-proj-...
BROWSERBASE_API_KEY=bb_live_...
BROWSERBASE_PROJECT_ID=...
```

### Running Locally

```bash
npm run dev
```

Visit `http://localhost:3100/dashboard` to view the spend ledger or issue test requests.

---

## 🧪 Testing & Verification

Run the test suite to verify system integrity and state machine gates:

```bash
npm run typecheck   # Typecheck TypeScript (strict mode)
npm test            # Run all unit and integration tests (67 passing)
```

The test suite covers:
- Money value object integer arithmetic (zero floating-point math)
- Deterministic policy enforcement & prompt-injection resistance
- HMAC authorization grant token validation
- Mandate state transition locks (`PENDING_APPROVAL` → `AUTHORIZED` → `PROVISIONED` → `EXECUTING`)
- Card credential scrubbing and zero PAN persistence

---

## 📁 Architecture Overview

```
src/
├── api/             # Express routes, Webhook handlers (Linq & Prava), Middleware
├── config/          # Environment validation (Zod), Spend policy rules, Merchant registry
├── domain/          # Mandate state machine, Money object, Domain errors
├── lib/             # HMAC signing, PAN redaction, HTTP client with retries
├── orchestrator/    # MandateOrchestrator core state execution & locking
├── services/
│   ├── checkout/    # Stagehand browser agent automation
│   ├── linq/        # iMessage notifications & passkey link delivery
│   ├── policy/      # Natural language intent extractor & deterministic engine
│   └── prava/       # Prava REST API client & mandate session lifecycle
├── store/           # MandateRepository interfaces & atomic storage drivers
└── web/             # SSR HTML components, CSS design tokens, Live Dashboard
```

---

## 📄 License

MIT License © 2026 CardGuard Team
