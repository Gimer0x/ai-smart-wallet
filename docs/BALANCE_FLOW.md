# Wallet Balance Flow (Chat + Agent + Tools)

This document explains the exact flow when a user asks in chat to check wallet balance (for example: "What is my USDC balance?").

---

## 1. High-Level Architecture

```text
┌─────────────────┐     POST /api/chat      ┌─────────────────┐     Circle API
│   Frontend      │  { message, walletId }  │   Backend       │     (wallet,
│   ChatInterface │ ──────────────────────► │   chat.routes   │     balances)
│                 │ ◄────────────────────── │   + agent.ts    │         ▲
│   (React)       │  { response }           │   + tools       │         │
└─────────────────┘                         └─────────────────┘         │
                                          tools call getWalletBalance() ┘
```

- Frontend sends the user message to `/api/chat`.
- Backend resolves the active wallet and runs the agent (`processMessage` in `agent.ts`).
- Agent calls `check_wallet_balance` tool.
- Tool calls Circle balance API using the current session user's `userToken`.
- Backend returns final response text to frontend.

---

## 2. Where `agent.ts` Is Called

The call happens in `backend/src/routes/chat.routes.ts`:

1. `POST /api/chat` receives `{ message, walletId? }`.
2. Middleware verifies user/session (`requireAuth` then `requireCircleUser`).
3. Route resolves `activeWalletId`:
   - Uses `walletId` from request if it belongs to the current user.
   - Otherwise uses the first wallet from that user.
4. Route creates tools with `createUserWalletTools(userToken)`.
5. Route calls:
   - `processMessage(message, activeWalletId, allTools)` from `backend/src/agent/agent.ts`.

That is the exact moment `agent.ts` starts running for each chat turn.

---

## 3. End-to-End Flow for "Check Balance"

### Step 1: User sends a chat message

In `frontend/src/components/ChatInterface.tsx`:

- User types a message and submits.
- `handleSend` calls `chatApi.sendMessage(message, walletId)`.

In `frontend/src/services/api.ts`:

- `chatApi.sendMessage` does `POST /api/chat` with cookies (`credentials: 'include'`).

### Step 2: Backend validates and selects wallet

In `backend/src/routes/chat.routes.ts`:

- Validates `message` is a string.
- Reads `userToken` from server session.
- Calls `listWallets(userToken)` to ensure wallet ownership.
- Chooses `activeWalletId`.

### Step 3: Backend runs agent

Still in `chat.routes.ts`:

- Builds tools: `createUserWalletTools(userToken)`.
- Calls `processMessage(...)` in `backend/src/agent/agent.ts`.

In `agent.ts`, `processMessage`:

1. Builds system prompt (with primary wallet context).
2. Sends user text to model.
3. If model asks for tools, executes them and re-invokes model (loop, max 5 turns).

### Step 4: Agent calls `check_wallet_balance`

In `backend/src/agent/tools/userWallet.tools.ts`:

- Tool name: `check_wallet_balance`.
- Input schema: `{ walletId: string }`.
- Tool calls `getWalletBalance(userToken, walletId)`.
- It searches for `USDC` or `USDC-TESTNET` in token balances.
- Returns a text result like:
  - `Wallet balance: 12.5 USDC. Token ID: ...`
  - or `No USDC balance found...`
  - or `Error checking balance: ...`

### Step 5: Agent crafts final natural-language response

Back in `agent.ts`:

- Model receives tool output as `ToolMessage`.
- Model writes the final reply for user.
- `processMessage` returns `{ response }` (no pendingAction for pure balance checks).

### Step 6: Frontend renders response

In `ChatInterface.tsx`:

- Frontend appends the assistant message to chat.
- User sees current balance answer.

---

## 4. Sequence Diagram (Balance Only)

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant FE as Frontend (ChatInterface)
  participant API as Backend /api/chat
  participant AG as agent.ts (processMessage)
  participant T as check_wallet_balance tool
  participant C as Circle API

  U->>FE: "What's my balance?"
  FE->>API: POST /api/chat { message, walletId? }
  API->>API: Validate session + resolve activeWalletId
  API->>AG: processMessage(message, activeWalletId, tools)
  AG->>T: invoke check_wallet_balance(walletId)
  T->>C: getWalletBalance(userToken, walletId)
  C-->>T: tokenBalances
  T-->>AG: "Wallet balance: X USDC. Token ID: ..."
  AG-->>API: final response text
  API-->>FE: { success, data: { response, timestamp } }
  FE-->>U: Render assistant message
```

---

## 5. Key Notes

- `agent.ts` is invoked on every chat request after auth/wallet checks.
- The agent does not directly talk to Circle; tools do.
- The balance tool is scoped to the current user via session `userToken`.
- For balance checks, no signing flow is triggered and no `pendingAction` is returned.

