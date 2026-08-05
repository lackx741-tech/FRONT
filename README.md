## Mission
Build a blockchain-native transaction builder dashboard for ethereum that lets operators configure reusable transaction templates tied to smart-contract/program interactions, account constraints, and parameterized inputs, then distribute those flows to a dapp frontend and an embeddable inline `script.js` widget that can be added to any website. Do not generate a generic admin panel. The product is specifically a transaction-orchestration surface for blockchain actions: build, validate, simulate, present for wallet signature, and submit. The dashboard must support contract/program interaction metadata, transaction previewing, and backend-assisted call preparation. The widget must mount inline on third-party sites, fetch an approved transaction template from backend routes, connect a wallet, show a review step, and submit through the user’s wallet. Keep the implementation ethereum-first and repo-aware.

Use the latest stable stack: Next.js 16+ with App Router, React 19+, TypeScript 5.7+, Tailwind CSS v4+, Node.js 22 LTS+, and a shared typed schema layer for transaction templates and API contracts. If persistence is needed, use Postgres for saved templates, widget keys, audit logs, and environment-scoped configuration. Do not add unnecessary multichain abstractions.

## Integrations and installation
Primary chain integration:

- Install ethereum SDKs exactly as follows:
  - `pnpm add @ethereum/kit @ethereum/wallet-adapter-react @ethereum/wallet-adapter-wallets`

Use this integration guidance verbatim where appropriate:
- Use `@ethereum/kit` (web3.js v2) for new code: `const rpc = createethereumRpc(process.env.NEXT_PUBLIC_ethereum_RPC_URL!); const balance = await rpc.getBalance(address('...')).send();`. Build transactions functionally via `pipe(createTransactionMessage({ version: 0 }), m => setTransactionMessageFeePayer(payer, m), m => appendTransactionMessageInstructions([ix], m))` then `signTransactionMessageWithSigners` and `sendAndConfirmTransaction`. For legacy code: `const connection = new Connection(rpcUrl, 'confirmed'); const tx = new Transaction().add(SystemProgram.transfer({ fromPubkey: new PublicKey(from), toPubkey: new PublicKey(to), lamports }));` then `sendAndConfirmTransaction(connection, tx, [payer])`. Wrap React apps in `<ConnectionProvider><WalletProvider><WalletModalProvider>` and read `useWallet()` (`publicKey`, `signTransaction`, `sendTransaction`).

Environment variables:
- `NEXT_PUBLIC_ethereum_CLUSTER` — Cluster identifier: `mainnet-beta`, `devnet`, or `testnet`.
- `NEXT_PUBLIC_ethereum_RPC_URL` — JSON-RPC endpoint URL.
- `WIDGET_SIGNING_SECRET` — server-only secret used to sign/verify embed payloads.
- `INTERNAL_API_TOKEN` — server-only token for privileged backend build routes.
- `DATABASE_URL` — Postgres connection string if persistence is enabled.

Optional future integration only if EVM risk screening is later added:
- Webacy API key: `WEBACY_API_KEY`.

## Architecture to implement
Implement two surfaces in one repository: a secure operator dashboard and a public embeddable widget loader. The dashboard is the control plane where authenticated users define transaction templates for specific ethereum program interactions, including program IDs, required accounts, writable/signing roles, parameter fields, UI labels, fee payer behavior, and optional destination allowlists. The widget is the execution plane: a small `script.js` bootloader injected into any website that mounts an iframe or isolated app container, pulls a signed template descriptor from your backend, and launches wallet connection plus transaction review inline. Wallet connection and signing must remain entirely client-side through the ethereum wallet adapter. The server must never receive private keys or signed wallet secrets.

Backend API routes should own template validation, simulation, recent blockhash fetching, rate limiting, domain verification for embeds, and deterministic transaction assembly for approved flows. Shared TypeScript schemas should define the contract between dashboard forms, API routes, and widget payloads so transaction intent is explicit and versioned. Store dashboard state and saved templates in the database, but treat on-chain reads as RPC-driven and always fetch fresh chain context near submission time. Separate modules by concern: UI, transaction-template domain logic, ethereum instruction builders, API validation, widget runtime, and persistence. If transaction templates need program-specific encoding, isolate that per-program in server modules and expose only constrained parameters to clients. The final system should make it impossible for a third-party host page to alter the signed intent beyond the fields explicitly allowed by the template.

## Build phases
1. Initialize the repository with Next.js App Router, React, TypeScript, Tailwind, linting, formatting, and a clean split between dashboard app code, API routes, shared schemas, and widget assets.
2. Add ethereum connectivity and wallet providers, then ship a minimal dashboard page that connects a wallet, reads balances, and confirms cluster/RPC configuration works.
3. Define the transaction-template model and create operator forms for program ID, accounts, parameter schema, destination constraints, and transaction preview metadata.
4. Implement backend build routes that validate input against saved templates, fetch fresh RPC context, construct instruction manifests or unsigned transactions, and run simulation before returning results.
5. Build the embeddable inline `script.js` loader and hosted widget runtime that can be added to an external website and render wallet connect plus transaction review inline.
6. Add transaction submission flows with blockhash refresh, priority-fee support, resend handling, success/failure states, and explorer links.
7. Persist templates, template versions, embed keys, host-domain restrictions, and audit logs in Postgres, then add an operator history screen.
8. Harden the product for production with auth, rate limits, origin verification, monitoring hooks, and end-to-end smoke tests across dashboard and widget entrypoints.

## Verification
Run typecheck and fix all strict TypeScript issues. Run the production build and ensure both dashboard routes and widget assets compile cleanly. Smoke-test the dashboard by creating a transaction template, simulating it, connecting a wallet, and reaching a signable unsigned transaction. Smoke-test the embed by loading the inline script on a plain HTML page, verifying domain checks, fetching a signed template, connecting a wallet, and reaching the review/submit step. Confirm API responses never expose server-only secrets or unvalidated raw instruction payloads. Verify BigInt values are serialized safely in all API and UI boundaries.

## Gotchas
- `@ethereum/web3.js` v2 is `@ethereum/kit` and not a drop-in replacement, so keep the codebase consistently on Kit-style functional APIs.
- Public RPC is too rate-limited for a real transaction builder; assume a production RPC from day one.
- Priority fees and compute budgeting matter under congestion; transaction success requires more than valid instruction assembly.
- BigInt values from ethereum SDK responses will break JSON serialization unless normalized.
- Versioned transactions are required if you ever support Address Lookup Tables in advanced templates.
- Account-creation flows must account for rent-exempt minimums or users will see confusing failures.

## Security checklist
- Never allow arbitrary raw transaction or instruction injection from the dashboard or host page; all blockchain actions must come from approved template builders.
- Sign embed payloads with `WIDGET_SIGNING_SECRET` and verify domain, expiry, template version, and nonce before serving widget execution data.
- Keep wallet signatures client-side only and never implement backend signing for user-controlled wallets.
- Simulate every transaction before signature and verify invoked programs and writable accounts match the approved template.
- Enforce allowlists for destination accounts, mints, and program IDs on sensitive templates.
- Rate-limit all public widget endpoints and apply request size limits to stop simulation abuse.
- Log immutable audit records for template creation, edits, simulations, and final submitted signatures.
- Refresh recent blockhashes just-in-time and handle stale blockhash retry safely instead of asking users to re-approve opaque failures.
