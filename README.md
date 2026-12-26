<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/quay-lockup-on-dark.png">
    <img src="docs/brand/quay-lockup-on-light.png" alt="Quay" width="220">
  </picture>
</p>

<h1 align="center">Quay</h1>

<p align="center"><b>Pay a seller you don't know. If they ignore your order, you take your money back.</b></p>

<p align="center">
  <a href="https://quay-test.vercel.app"><b>Try it on testnet</b></a> ·
  <a href="#see-it-work-in-five-minutes"><b>See it work</b></a> ·
  <a href="#proof-on-the-ledger"><b>Proof</b></a> ·
  <a href="docs/BUYER-PROTECTED-PAYMENTS.md"><b>Buyer guide</b></a> ·
  <a href="docs/MERCHANT-PROTECTED-PAYMENTS.md"><b>Seller guide</b></a> ·
  <a href="docs/API.md#protected-payments"><b>API</b></a>
</p>

[![CI](https://github.com/determined-001/Quay/actions/workflows/ci.yml/badge.svg)](https://github.com/determined-001/Quay/actions/workflows/ci.yml)
[![Contracts](https://github.com/determined-001/Quay/actions/workflows/contracts.yml/badge.svg)](https://github.com/determined-001/Quay/actions/workflows/contracts.yml)

Quay is a USDC checkout on Stellar. A seller makes a payment link and shares it. With a **protected**
link, a Soroban contract holds the buyer's USDC until the seller accepts the order. If the seller
never does, the money can only go back to the wallet that paid, and neither the seller nor Quay has
to agree.

Built for **Stellar Hacks: Full Orbit**. Protected payments are the part built during the event;
[what came before is listed here](#what-was-built-during-the-event).

## At a glance

| | |
| --- | --- |
| **For** | People buying from a seller they have never dealt with, and sellers who need to earn that trust |
| **If the seller ignores the order** | The buyer takes back everything. Anyone can send the call, and the money only goes to the wallet that paid ([`reclaim.rs`](contracts/quay-protect/src/reclaim.rs)) |
| **Who can move held money** | Only the contract's rules. It has no admin, owner, pause, upgrade or sweep function, and CI fails if one is added ([`check-contract-surface.mjs`](scripts/check-contract-surface.mjs)) |
| **What Quay can sign** | Nothing. The API builds unsigned transactions, and CI fails if server code gains a signing path ([`check-no-server-signing.mjs`](scripts/check-no-server-signing.mjs)) |
| **What the buyer signs** | The page checks the function, order and amount against what is on screen before it opens the wallet ([`protected-tx.ts`](apps/web/lib/protected-tx.ts)) |
| **What the buyer sees first** | How many orders this seller accepted, refunded or left until the buyer took the money back ([how it is counted](docs/SELLER-RECORD.md)) |
| **Status** | Protected payments run on **testnet only**, and the contract is **not audited**. Direct payments have been live on mainnet since 2026-09-06 |
| **Contract** | [`CCJ7XUJW…CORFYF`](https://stellar.expert/explorer/testnet/contract/CCJ7XUJWIJT6EV4OI67PFJKDIENBJB4WN3QVEHIHKRZQTWWOFACORFYF) on Stellar testnet |

## The problem

Say a buyer in London wants sandals from a maker in Lagos they found online, and they have never
dealt with each other. A stablecoin payment is final: if the seller goes quiet, the buyer has no way
to get the money back. If the seller ships first, they carry the same risk.

An escrow company can hold the money in between, but then both sides have to trust that company and
wait for its decision.

## How a protected payment works

<table>
<tr>
<td width="33%"><img src="docs/screenshots/protected-pay.png" alt="The checkout for a 5 USDC protected order, listing the three steps and the seller's record"></td>
<td width="33%"><img src="docs/screenshots/protected-missed.png" alt="The seller did not accept in time, and the page offers Take back 5.00 USDC"></td>
<td width="33%"><img src="docs/screenshots/protected-back.png" alt="The money is back in the wallet that paid, and the seller's record shows one reclaimed order"></td>
</tr>
<tr>
<td>1. The buyer pays 5 USDC. The contract holds it.</td>
<td>2. The seller doesn't accept in time.</td>
<td>3. The buyer takes it back, and the seller's record shows it.</td>
</tr>
</table>

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Held: buyer pays
    Held --> Accepted: seller accepts in time
    Held --> Reclaimed: seller doesn't, buyer takes it back
    Held --> Refunded: seller refunds
    Accepted --> Released: buyer confirms, or the release window ends
    Accepted --> Refunded: seller refunds in full
    Reclaimed --> [*]
    Refunded --> [*]
    Released --> [*]
```

| Step | Who signs | Where the money goes |
| --- | --- | --- |
| Pay | Buyer | From the buyer into the contract |
| Accept | Seller, before the accept deadline | Stays in the contract |
| Take back | Anyone, after the accept deadline | Back to the wallet that paid |
| Refund, all or part | Seller, while the contract holds the money | Back to the wallet that paid |
| Confirm | Buyer, after accept | To the seller |
| Collect | Anyone, once the release window ends | To the seller |

The seller picks both windows when they create the link. On testnet each can be as short as one
minute, so you can watch the whole thing happen.

**Accepting is a promise, not proof of delivery.** Once a seller accepts, they can collect when the
release window ends, even if they never ship. Version 1 has no referee, and the checkout says so
before the buyer pays.

## See it work in five minutes

**From a terminal, with no wallet and no account.** This makes throwaway testnet keys, creates real
links on the hosted testnet API, and runs three orders on the ledger: one ignored, one accepted and
one partly refunded. Needs Node 22 and pnpm 9.

```bash
git clone https://github.com/determined-001/Quay.git && cd Quay
pnpm install
QUAY_API_URL=https://quay-api.onrender.com QUAY_WEB_URL=https://quay-test.vercel.app \n  pnpm demo:protected --run
```

It prints an explorer link for every transaction and checks both wallets' balances after each order.
The hosted API sleeps when idle, so the first request can take about a minute.

In a run on 2026-12-26, the ignored order was [paid](https://stellar.expert/explorer/testnet/tx/284c32fec5385aa2220570db0c16d5fbb64b7167369c1b1c6cbb1571af7bc40a)
and then [taken back](https://stellar.expert/explorer/testnet/tx/2572e349f7f6ab7c1908b1c96d50a417cd9924451cc71c202a863ee4b15b5c5f):
the buyer went from 20 USDC to 15, then back to 20.

**In a browser,** with a Stellar wallet set to testnet that holds test XLM and USDC:

1. Open the [testnet dashboard](https://quay-test.vercel.app/dashboard), sign in with your wallet and
   create a protected link with a one-minute accept window.
2. Open the link and pay it from a different wallet.
3. Don't accept. After a minute, choose **Take back** on the same page.

## What was built during the event

The event opened on 2026-12-14 at 16:00 UTC. Quay already existed: the first commit is from
2026-06-19, and payment links, the direct checkout, webhooks, invoices and the cash-out adapters came
before the event. The last commit before it opened is `2e1e680`, and it contains no protected-payment
code. [See everything since](https://github.com/determined-001/Quay/compare/2e1e680...dev).

New since then:

- **The [`quay-protect`](contracts/quay-protect) contract,** its [review checklist](docs/security/quay-protect-no-key.md) and its testnet deployment
- **The buyer's page:** pay, countdown, take back and confirm ([`ProtectedCheckout.tsx`](apps/web/app/components/ProtectedCheckout.tsx))
- **The seller's side:** accept, refund and collect ([`ProtectedOrdersView.tsx`](apps/web/app/components/dashboard/ProtectedOrdersView.tsx)), and email alerts ([`seller-alerts.ts`](apps/api/src/services/seller-alerts.ts))
- **The seller's public record,** totals only unless the seller chooses to list transactions
- **Receipts** that show where each part of a protected payment went
- **The API routes** that prepare and relay contract calls ([`protected.ts`](apps/api/src/routes/protected.ts)), and the watcher that reads the contract's events ([`protect-watcher.ts`](apps/api/src/worker/protect-watcher.ts))
- **[`quay-protect-v2`](contracts/quay-protect-v2),** a second contract for buyers on other chains (below)

Quay is open source, and several contributors worked on these pieces during the event. The
[merged pull requests](https://github.com/determined-001/Quay/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-14)
show who did what.

## Next: buyers on another chain

[`quay-protect-v2`](contracts/quay-protect-v2/README.md) is deployed on testnet at
[`CAZYU2RW…XLUO4F`](https://stellar.expert/explorer/testnet/contract/CAZYU2RWUUJ24US3JKYB2WUHL7YVMAAFKJVEBINQ7A2X3QSFHPXLUO4F).
**The Quay site doesn't use it yet.** It adds two things:

- **The buyer pays from their own chain, and refunds go back there,** through Circle's CCTP. The money
  is protected from the moment it reaches Stellar.
- **An optional referee,** agreed before payment, who can only split the money between that buyer and
  that seller, and only after the buyer asks.

On 2026-12-26 one 5 USDC order made the whole trip on testnet. The seller never accepted it:

| Step | Chain | Transaction |
| --- | --- | --- |
| The buyer sends 5 USDC | Arc | [`0x39eeaad0…`](https://explorer.testnet.arc.io/tx/0x39eeaad021acba9213211418531fca6443f1beb9b6b002f4c3d5a81ad71cd02e) |
| It arrives in the contract, held for the buyer | Stellar | [`06432a82…`](https://stellar.expert/explorer/testnet/tx/06432a82f1342f35d346b20d37f3483968788bbbac333ee4823e69f04d1c3fd6) |
| After the accept deadline, the refund is sent | Stellar | [`380aff72…`](https://stellar.expert/explorer/testnet/tx/380aff72c1ae163ebd99916e54ff149f957d70d6ba64876a7dc0c86de99a27ba) |
| All 5 USDC lands in the wallet that paid | Arc | [`0x1be19288…`](https://explorer.testnet.arc.io/tx/0x1be19288f3b51a23fa72b2d4367c0091297724e19db86188e75538d2169d62f4) |

These steps were run from scripts, and the last one was submitted by hand. Arrival on Stellar uses the
contract from [Xebra](https://github.com/determined-001/xebra), a separate project by the same
maintainer.

## Proof on the ledger

Contract [`CCJ7XUJWIJT6EV4OI67PFJKDIENBJB4WN3QVEHIHKRZQTWWOFACORFYF`](https://stellar.expert/explorer/testnet/contract/CCJ7XUJWIJT6EV4OI67PFJKDIENBJB4WN3QVEHIHKRZQTWWOFACORFYF),
wasm hash `c914d96908976c8bd7876a11ce31fd0da71a061675fc7df6c679409a72e87759`, recorded in
[`deployments/testnet.json`](deployments/testnet.json).

| Action | Transaction | What to look at |
| --- | --- | --- |
| `pay` | [`a3e45835…`](https://stellar.expert/explorer/testnet/tx/a3e458356a47491a82c87a7954dd245f9bc76935e8941b2b6ea1a4d6b4a71422) | The buyer's USDC moved into the contract |
| `reclaim` | [`7ca8647e…`](https://stellar.expert/explorer/testnet/tx/7ca8647ef2ef0b27c2c34d49140dc097f2cc38ce152faa297b1d4423b71be6e5) | The seller never accepted, so it went back to the address that paid |
| `accept` | [`5138c5c8…`](https://stellar.expert/explorer/testnet/tx/5138c5c890de7ce06be1673faf5142660fb46a764058be1ed7474281de18a9a2) | The seller committed to the order. No money moved |
| `refund` | [`ca0c7d9f…`](https://stellar.expert/explorer/testnet/tx/ca0c7d9fff5134b5db2853a44ddbebc5db0c0ec4981f99b5fd9d75babc4ee602) | Part of the money went back to the address that paid |
| `confirm` | [`a7ddb994…`](https://stellar.expert/explorer/testnet/tx/a7ddb994b2fc60fc2239700d794e6f81ee1b1d015b963a1ddfc6dd3fcb496216) | The buyer confirmed, and the rest went to the seller |
| `release` | [`d25e2e57…`](https://stellar.expert/explorer/testnet/tx/d25e2e57db6644480a5ca3bd429d6bfa63244c48d0a6af5153e1e012b76ddbbc) | The release window ended, and the money went to the seller |

`node scripts/check-proof-table.mjs` checks every row against Horizon. The second contract's
transactions are in [its README](contracts/quay-protect-v2/README.md#proof-on-testnet). Testnet
[resets from time to time](https://developers.stellar.org/docs/networks#testnet-and-futurenet-data-reset),
which wipes old transactions.

**Tests.** On the 2026-12-24 run of `dev`, CI passed 50 tests for `quay-protect`, 19 for
`quay-protect-v2`, 3,521 across the TypeScript packages and apps, 202 for the scripts, and 8 browser
tests. One contract test runs random sequences of calls and checks that no money is created or lost
([`properties.rs`](contracts/quay-protect/src/test/properties.rs)). The browser tests that run
protected orders on real testnet (`pnpm e2e:testnet`) are run by hand, not in CI.

## Limits

- **Not audited.** The contract was reviewed by its authors only. If it goes to mainnet, the plan is a
  50 USDC limit per payment.
- **No referee in version 1.** After accept, only the seller can send money back.
- **The record can be inflated.** A seller can pay their own links from another wallet. It counts
  events and is not a rating.
- **Real wallets are not fully tested.** The automated browser tests sign with a stand-in for
  Freighter. The [wallet matrix](docs/WALLET-MATRIX.md) is still empty.
- **A wallet must be able to receive USDC.** If the buyer removes their USDC trustline, a refund waits
  in the contract until they add it back.
- **USDC sent straight to the contract is lost.** Only the checkout's `pay` call opens an order.
- **Email alerts are built but off** on the hosted testnet API until a sending domain is set up.

## What is live where

| Piece | Mainnet | Testnet | Local default |
| --- | --- | --- | --- |
| Direct payments | Live | Live | On |
| **Protected payments** | Off, no contract deployed | **Live** | Off (`PROTECTED_PAYMENTS_ENABLED`) |
| **Seller record** | Off | **Live** | Off, same setting |
| Cash-out to local currency | Off (`OFFRAMP=none`) | Live, against Stellar's test anchor | Simulated (`OFFRAMP=mock`) |
| Invoices | Off | Live | On |
| Refunds of direct payments | Off | Off | Off (`REFUNDS_ENABLED`) |
| Pay in any asset | Off | Off | Off (`PATH_PAYMENTS_ENABLED`) |

Mainnet is at [quay-web.vercel.app](https://quay-web.vercel.app/dashboard), where payments are real.
The first one settled in ledger 64303816
([`3e8dfd1…`](https://stellar.expert/explorer/public/tx/3e8dfd13b18005971cba45a4565e16ea927ee9294f01b11a6e064801883edbef)),
from the buyer's wallet straight to the seller's.

[![API uptime](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/determined-001/Quay/status/docs/uptime-badge-mainnet-api.json)](https://github.com/determined-001/Quay/blob/status/docs/STATUS.md)
[![Web uptime](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/determined-001/Quay/status/docs/uptime-badge-mainnet-web.json)](https://github.com/determined-001/Quay/blob/status/docs/STATUS.md)
[![Synthetic check](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/determined-001/Quay/status/docs/uptime-badge-mainnet-synthetic.json)](https://github.com/determined-001/Quay/blob/status/docs/STATUS.md)

Uptime is checked by [`uptime.yml`](.github/workflows/uptime.yml). The 90-day history is on the
[`status`](https://github.com/determined-001/Quay/blob/status/docs/STATUS.md) branch.

## Run it locally

Requirements: Node 22 (what CI and the API's Docker image run) and pnpm 9. No accounts are needed: on
testnet the API makes a throwaway seller wallet on first start.

```bash
pnpm install
cp .env.example .env
```

Then, in two terminals:

```bash
# 1) API and ledger watcher, http://localhost:8787
PROTECTED_PAYMENTS_ENABLED=true \
PROTECT_CONTRACT_ID=CCJ7XUJWIJT6EV4OI67PFJKDIENBJB4WN3QVEHIHKRZQTWWOFACORFYF \
pnpm --filter @checkout/api dev

# 2) Web app, http://localhost:3000
NEXT_PUBLIC_PROTECTED_PAYMENTS_ENABLED=true NEXT_PUBLIC_ENABLE_WALLET_PAY=true \
pnpm --filter @checkout/web dev
```

Leave the settings out to run Quay with direct payments only. With both running:

```bash
pnpm demo:protected         # a seller, a buyer with test USDC and one open protected link
pnpm demo:protected --run   # also runs an ignored, an accepted and a refunded order
```

To run the tests:

```bash
pnpm typecheck
pnpm test                   # every TypeScript package and app
pnpm contracts:test         # both contracts; needs Rust, see contracts/quay-protect/README.md
```

Every setting is explained in [`.env.example`](.env.example).

## Code map

```
contracts/
  quay-protect/       The contract that holds protected payments. In use on testnet.
  quay-protect-v2/    Buyers on other chains, and an optional referee. On testnet, not used by the site.
packages/
  core/               The domain: order and link states, money in whole stroops, payment matching. No chain SDK.
  soroban/            Generated bindings for quay-protect, plus event and order readers.
  stellar/            Payment requests, the ledger watcher, and the checks run before a contract call.
  offramp/            Cash-out adapters: SEP-6 and SEP-24 anchors, a mock, and an off switch.
  widget/             The embeddable checkout button, served as widget.js.
apps/
  api/                Hono API, libSQL database and the ledger-watching worker.
  web/                Next.js dashboard, checkout, receipts and seller record.
examples/             A plain HTML shop page that uses the widget.
deployments/          Testnet contract addresses, settings and proof transactions.
scripts/              CI guards, contract deployment, probes and backups.
docs/                 Guides, API reference, runbook and threat model.
```

Start with these:

- [`contracts/quay-protect/src`](contracts/quay-protect/src), one short file per action
- [`protected-payment-service.ts`](apps/api/src/services/protected-payment-service.ts), which prepares and relays calls
- [`protected-tx.ts`](apps/web/lib/protected-tx.ts), the check before the wallet opens
- [`ProtectedCheckout.tsx`](apps/web/app/components/ProtectedCheckout.tsx), the buyer's page
- [`protected-flow.spec.ts`](apps/web/e2e/testnet/protected-flow.spec.ts), every outcome through the real pages

## Add it to a shop

Widget API reference: [packages/widget/README.md](./packages/widget/README.md). A static example shop page is in
[examples/protected-shop](./examples/protected-shop/).

**1. Install the widget**

Add the script to your page and attach it to any button:

```html
<!-- Include widget script -->
<script src="https://quay-web.vercel.app/widget.js"></script>

<!-- Pay button bound to link ID -->
<button data-stellar-checkout="lnk_123">Pay with USDC</button>

<!-- Or trigger programmatically in JavaScript -->
<script>
  StellarCheckout.open("lnk_123");
</script>
```

**Self-hosting the widget?** Point the script tag at your own deployment and
the widget infers the host from its own `<script src>` automatically - no
extra config needed. If you load `widget.js` some other way (bundled,
inlined, injected without a matching `<script src="...widget.js">` tag),
`Quay.open()` **can't detect the host and won't guess**, so pass it yourself:

```js
Quay.open({ linkId: "lnk_123", host: "https://checkout.your-domain.com" });
```

A widget that can't determine its host throws a clear error rather than
silently pointing at someone else's deployment.

**2. Create a link through the API**

Both write endpoints require authentication. Mint an API key from the dashboard
(**Developers → API keys**, after signing in with your Stellar wallet at `/dashboard`) and send it
as a bearer token — the plaintext key is shown once, at creation.

Keys are scoped. The default set (`links:read`, `links:write`,
`webhooks:manage`) covers everything in this quickstart; `offramp:initiate`
moves money and must be requested explicitly.

Generate a payment link from your backend server:

Use `http://localhost:8787` locally, or your own deployment's API URL for `$QUAY_API_URL`.

```bash
curl -X POST $QUAY_API_URL/links \
  -H "Authorization: Bearer ak_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "T-shirt",
    "amount": "10.50",
    "assetCode": "USDC"
  }'
```

For a protected link, add `"protection": { "acceptSecs": 86400, "releaseSecs": 604800 }` on a
deployment where protected payments are on ([API reference](docs/API.md#protected-endpoints)).

**Response (201 Created):**
```json
{
  "link": {
    "id": "lnk_123",
    "reference": "ref_abc",
    "status": "active",
    "title": "T-shirt",
    "amount": "10.50",
    "asset": { "code": "USDC", "issuer": "GBBD456..." },
    "destination": "GAHK789..."
  },
  "request": {
    "uri": "web+stellar:pay?destination=GAHK789...&amount=10.50&memo=ref_abc",
    "memo": "ref_abc",
    "memoType": "text"
  }
}
```

**3. Receive the webhook**

Register your endpoint to be told when a payment lands:

```bash
curl -X POST $QUAY_API_URL/webhooks \
  -H "Authorization: Bearer ak_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://your-domain.com/api/webhooks/checkout" }'
```

Verify incoming HMAC-SHA256 signatures (`x-checkout-signature: sha256=<hex>`) in your webhook route (supports multiple comma-separated signatures during secret rotation and prevents length mismatch errors):

```javascript
const crypto = require("crypto");

function verifyWebhookSignature(rawBody, signatureHeader, secret) {
  const expected = crypto.createHmac("sha256", secret).update(rawBody).digest("hex");
  return signatureHeader.split(",").some((part) => {
    const a = Buffer.from(part.trim());
    const b = Buffer.from(`sha256=${expected}`);
    return a.length === b.length && crypto.timingSafeEqual(a, b);
  });
}
```

## Custody model

"Non-custodial" should be a claim you can check, not one you have to trust.
This is everything the Quay server holds, where it lives in the code, and what
it can do — verify each row against the cited file:

| Held by the server | Where | Can it move a seller's funds? |
| --- | --- | --- |
| `SERVER_SIGNING_SECRET` — signs SEP-10 *login* challenges for the dashboard | [`apps/api/src/env.ts`](apps/api/src/env.ts) (`serverSigningSecret`), used in [`apps/api/src/services/container.ts`](apps/api/src/services/container.ts) | **No.** It is an identity key for authentication; it is not a signer on any seller account |
| `JWT_SECRET` — signs Quay session JWTs | [`apps/api/src/env.ts`](apps/api/src/env.ts) (`jwtSecret`) | **No** |
| Each seller's anchor SEP-10 JWT, AES-256-GCM encrypted at rest | `anchor_sessions.token_encrypted` in [`apps/api/src/db/schema.ts`](apps/api/src/db/schema.ts); encryption in [`apps/api/src/repos/index.ts`](apps/api/src/repos/index.ts) | **No.** See the paragraph below for exactly what it can do |
| Seller SEP-12 KYC fields, encrypted with `KYC_ENCRYPTION_KEY` | `seller_kyc.fields_encrypted` in [`apps/api/src/db/schema.ts`](apps/api/src/db/schema.ts) | **No** |
| Seller payout fields (bank details), AES-256-GCM encrypted at rest with `KYC_ENCRYPTION_KEY` | `sellers.payout_fields_encrypted` in [`apps/api/src/db/schema.ts`](apps/api/src/db/schema.ts) (legacy `payout_fields_json` is deprecated) | **No** |
| Webhook signing secrets (current and previous), encrypted | `webhooks.secret_encrypted` / `previous_secret_encrypted` in [`apps/api/src/db/schema.ts`](apps/api/src/db/schema.ts) | **No** |

The rule all of this adds up to: **no key on the server can sign a payment
from a seller's account or a withdrawal transfer — sellers sign with their own
wallet**, in the browser
([`apps/web/lib/wallet.ts`](apps/web/lib/wallet.ts), `sendAnchorTransfer`).

The one credential that deserves elaboration is the **anchor SEP-10 JWT**. It
can read and update the seller's KYC record at the anchor and *start* a
withdrawal (SEP-6), which yields payment instructions. It cannot move money:
the on-chain leg of a cash-out is a Stellar transaction that only the seller's
wallet can sign. The token is also never returned to the browser — the API
relays the anchor challenge for the seller's wallet to sign, then keeps the
resulting JWT server-side, encrypted
([`apps/api/src/routes/anchor-auth.ts`](apps/api/src/routes/anchor-auth.ts)).

You can check the core claim without trusting this README or this service:
the mainnet transaction linked under [What is live where](#what-is-live-where) shows the buyer's
wallet paying the seller's wallet directly, with no intermediate account. That
is the whole payment path — checkout pages expose the seller's own
`destination` address ([`apps/api/src/routes/links.ts`](apps/api/src/routes/links.ts),
`toCheckoutView`) and buyers pay it straight from their wallet.

**The protected payments contract** is not something the server holds. It has no admin key, no upgrade
path, no pause switch and no sweep function. Money can leave only to the seller after they accept, or
back to the wallet that paid. The [review checklist](docs/security/quay-protect-no-key.md) lists every
transfer in the code. A second reviewer has not signed it off yet.

Threat handling and reporting live in [`SECURITY.md`](SECURITY.md); the full
component and flow detail is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## More about Quay

<details>
<summary><b>Why it is shaped this way</b>: cash-out as a separate step, and swappable adapters</summary>

The link + checkout + on-chain payment is the easy, commodity part. The **off-ramp is the
hard 80% and the whole moat** — and it isn't a step you bolt on, it's a corridor walking back
in: FX rate risk in flight, KYC on the payout, reconciliation that proves local currency
landed, recovery when the anchor is down.

So two deliberate boundaries are baked into the architecture:

- **Off-ramp runs `seller_initiated`, not `inline`.** The seller receives the stablecoin to a
  wallet they control and cashes out as a separate, authorized action. Custody stays at the
  edges. `inline` mode (value routed through the anchor mid-flight, seller receives local
  currency directly) is what merchants ultimately want — and it is the mode that puts you in
  the money-transmission / custody box. The `OffRampPort` already models both modes; do not
  flip to `inline` until a licensed anchor relationship and a compliance story are real.

- **Ports-and-adapters everywhere.** The domain never imports a chain SDK. `RailPort`,
  `WatcherPort`, and `OffRampPort` are the seams. Today: a Stellar (SEP-7 + Horizon) rail and
  four off-ramp modes — a real anchor flow (SEP-10/12/38 plus SEP-6 or SEP-24, chosen per anchor), a mock
  for offline dev, and a disabled mode for mainnet. Tomorrow: the same `PaymentIntent` spine
  behind an `adapter-gateway` (Arc/Circle) or a different chain — without touching the domain or
  the worker.

</details>

<details>
<summary><b>What is real and what is stubbed</b>, piece by piece</summary>

| Piece | Status |
| --- | --- |
| SEP-7 payment-request URIs | **Real**, spec-correct (native vs issued asset, memo ≤28 bytes, %20 encoding, network passphrase). |
| Horizon payment watching + memo matching | **Real** logic against the Stellar SDK v16 API. Polling (restart-safe), idempotent via persisted cursor + processed-tx ledger. One Horizon request per page (`join=transactions` for the memo lookup, not one-plus-N), and a transaction-fetch failure retries the tick rather than silently parking a matchable payment as `no_memo`. Every Horizon call retries transient failures (3 attempts, exponential backoff + full jitter, honors `Retry-After` on 429) and can fail over to `HORIZON_URL_FALLBACK`; sustained failure shows up in `GET /health` instead of silently going idle. |
| Status lifecycle, webhooks (HMAC-SHA256 signed) | **Real**. |
| Persistence | **Real**, libSQL/SQLite — zero-config locally (`file:./local.db`), and the same `DATABASE_URL` points at Turso in production. Note this is libSQL specifically, not "any SQL": the schema is `drizzle-orm/sqlite-core` and the client is `@libsql/client`, so a `postgres://` URL does not work without porting the schema, the bootstrap DDL and the backup scripts. Tables self-initialize on boot. Encrypted backups (`pnpm db:backup`) and a tested restore path (`pnpm db:restore`) exist — see [the runbook](docs/RUNBOOK.md) for the honest RPO/RTO (nightly backups ⇒ up to 24h RPO, not continuous protection). |
| Account/trustline preflight | **Real.** `POST /links` checks the seller's wallet actually exists and (for USDC) has an authorized, under-limit trustline before the link goes live — `422 destination_cannot_receive` otherwise, with a SEP-7 deep link to add the trustline. Re-checked in `GET /health` so a revoked trustline shows up in ops, not as a dead checkout page. |
| Off-ramp (`@checkout/offramp`) | **Real, opt-in.** Set `OFFRAMP=testanchor` for a genuine SEP-10 → SEP-12 → SEP-38 → SEP-6 flow against the public Stellar testnet anchor (`https://testanchor.stellar.org`), or `OFFRAMP=anchor` for a production anchor; the withdrawal runs over SEP-6 or SEP-24 depending on what the anchor declares (`OFFRAMP_PROTOCOL`, default `auto`), and more anchors are added per corridor with `node scripts/anchors.mjs`. Defaults to `OFFRAMP=mock` (`MockAnchorOffRamp`, fake FX rate, no money moves) for offline dev — the dashboard labels the cash-out button "(simulated)" whenever mock mode is active. |
| Metrics | **Real.** `GET /metrics` (Prometheus text format, `METRICS_TOKEN`-gated) — payment/webhook/anchor counters, watcher-lag and latency histograms, a circuit breaker around the off-ramp adapter. See [`docs/API.md`](docs/API.md#get-metrics) and [`docs/grafana-dashboard.json`](docs/grafana-dashboard.json). |
| Embeddable widget (`/widget.js`) | **Real**, lightweight embeddable script rendering modal checkout. |
| Auth | **Real, and enforced.** SEP-10 wallet login (`GET/POST /auth`) issues a short-lived session JWT (`sub`, `sellerId`, `jti`, `exp` ≤ 24h) and sets it as an httpOnly cookie; seller-authenticated middleware gates every `/webhooks` route and every `/links` route except the public checkout reads and submit (`GET /links/:id`, `POST /links/:id/submit`) and `GET /r/:reference` (401 unauthenticated, 404 for another seller's link, so ids are not confirmed), `POST /auth/logout` revokes a token by `jti`. Wallet-connect is wired in the dashboard and is how a seller signs in: the address they authenticate with becomes both their identity and their payout destination, so `POST /links` sets `destination` from the authenticated seller rather than from configuration. See [`docs/API.md`](docs/API.md#authentication). |

</details>

<details>
<summary><b>Demo data</b>: fill the dashboard with real testnet payments</summary>

Instead of starting from a blank screen, seed the dashboard with real on-chain data in about a
minute. It reads `STELLAR_NETWORK` the same way the API does (defaulting to testnet), so it
works against a mainnet or self-hosted deployment too — not just testnet:

```bash
# With the API already running on http://localhost:8787:
pnpm demo:seed
```

Prerequisite: `DEFAULT_SELLER_SECRET` in `.env` (matching the `DEFAULT_SELLER_WALLET` the API
is running with). Since auth landed, every `/links` route is seller-authenticated, so the script
logs in as the configured demo seller via SEP-10 and creates the links under that same seller —
otherwise the dashboard you already know would have nothing to show.

What it does:

1. Generates a fresh buyer keypair. On testnet, funds it via Friendbot (XLM) and the testanchor
   USDC dispenser. On any other network neither exists, so this step is skipped with a clear
   message — fund the printed buyer address yourself, or the payment step below fails with the
   real Horizon error instead of an obscure one.
2. Authenticates as the demo seller (SEP-10 challenge → session token).
3. Creates several payment links via `POST /links` (flagged as demo data). The `/demo`
   storefront page's "Pay with Quay" button reads the first of these from `GET /demo/link`,
   so it points at a link that actually exists rather than a hardcoded id.
4. Submits real Stellar payments from the buyer to the seller wallet using each link's memo so
   the on-chain watcher can match them.
5. Waits for the watcher to mark the links **paid**, then triggers a cash-out on one so the
   dashboard shows an `offramp_settled` row.

Every seeded row is real on-chain data — nothing is written directly to the database. Demo rows
are labelled with a **demo** badge in the dashboard so they are easy to tell apart from links you
create yourself.

```bash
# Remove all demo-flagged rows:
pnpm demo:reset
```

`demo:reset` calls `POST /demo/reset` on the running API. It's testnet-only (returns 403 on
the public network) and requires a seller session, so the script logs in as the same demo
seller using `DEFAULT_SELLER_SECRET`.

</details>

<details>
<summary><b>Docker image</b> for the API</summary>

`apps/api/Dockerfile` is a 3-stage build (`deps` → `build` → `runtime`): the
runtime stage carries only apps/api's real npm production dependencies (all
workspace source is bundled into one compiled `dist/index.js` via esbuild -
see the `build` script in `apps/api/package.json`) and runs as the non-root
`node` user.

- **Base image** is pinned by digest (`node:22-alpine@sha256:...`, see the
  `ARG BASE_IMAGE` at the top of the Dockerfile) - bump it at least monthly,
  or immediately on a disclosed CVE, per that same comment.
- **Signals**: `tini` runs as PID 1 (`ENTRYPOINT`) so `SIGTERM` actually
  reaches the Node process, which drains in-flight HTTP requests before
  exiting (`apps/api/src/index.ts`).
- **Health**: `/health` is liveness (process is up); `/ready` is readiness
  (database is actually reachable) - the `HEALTHCHECK` and Render's
  `healthCheckPath` both use `/ready`.
- **Size target**: under 250 MB, enforced in CI (`.github/workflows/ci.yml`'s
  `docker` job fails the build if it isn't, checking against `BUDGET_MB=250`).
- **Security scanning**: the same CI job runs a Trivy scan, failing on any
  HIGH/CRITICAL finding.
- **Read-only root filesystem**: the app writes nothing to disk in
  production (remote Turso database, no local files), so the image is
  compatible with `docker run --read-only --tmpfs /tmp` or an orchestrator's
  equivalent read-only-root setting - Render's blueprint format has no field
  for this today, so it isn't set in `render.yaml`, but nothing in the image
  requires a writable root filesystem.

</details>

<details>
<summary><b>Before you go live</b>: the parts code cannot do</summary>

1. **Verify the USDC issuer.** `.env.example` ships Circle issuers for testnet and
   public. Confirm the current issuer for your network before relying on it — a wrong issuer
   silently matches nothing (or the wrong asset).
2. **Get a real anchor relationship first.** A checkout that dead-ends in USDC isn't the
   product. `packages/offramp/src/testanchor.ts` is a real SEP-10 → SEP-38 → SEP-6 adapter, but
   against Stellar's public *testnet reference sandbox* — not a licensed anchor. Fork its shape
   for a production adapter against a licensed Nigerian anchor's SEP endpoints, and validate the
   anchor will actually onboard you and pay out **before** building further.
3. **Don't enable `inline` off-ramp without legal review.** See the boundary note above.
4. **Multiple sellers / scale:** the default watcher polls per active destination account; for many
   sellers try the streaming `WatcherPort` implementation (`WATCH_MODE=stream`, opt-in until you have measured it).

> This README is engineering guidance, not legal advice. Money transmission is the box you do
> not want to back into by accident.

</details>

<details>
<summary><b>Screenshots</b> of the dashboard and the direct checkout</summary>

Taken from a local testnet run with the mock off-ramp.

| | Dark | Light |
|---|---|---|
| Dashboard (`/dashboard`) | ![Seller dashboard, dark theme](docs/screenshots/dashboard-dark.png) | ![Seller dashboard, light theme](docs/screenshots/dashboard-light.png) |
| Checkout (`/pay/:id`) | ![Checkout page, dark theme](docs/screenshots/checkout-dark.png) | ![Checkout page, light theme](docs/screenshots/checkout-light.png) |

</details>

## Docs & contributing

- **[Roadmap](ROADMAP.md)** — where this is going and why: the off-ramp as the actual product, who the buyer really is, and the parts that are built but undersold.
- **[Architecture](docs/ARCHITECTURE.md)** — package graph, the three ports, sequence diagrams for each flow, the status machine, and how to add a new chain/anchor/rail.
- **[Seller-signed anchor threat model](docs/THREAT-MODEL.md)** — assets, trust boundaries, implemented controls, failure paths, and open risks in anchor authentication and withdrawals.
- **[Triage & review SLAs](docs/TRIAGE.md)** — issue taxonomy, 48h labelling SLA, and the stale-issue policy.
- **[Cashing out: a merchant guide](docs/MERCHANT-CASH-OUT.md)** — connect to the anchor, verify identity, quote, cash out and send the transfer, step by step, with what each wallet signature can and cannot do.
- **[FAQ: who can move my money?](docs/FAQ.md)** — who can move held and direct payments, whether Quay can sign or change the contract, what happens if Quay disappears or the parties disagree, and when money can wait or be lost — each answer linked to the code.
- **[Protected payments: a buyer guide](docs/BUYER-PROTECTED-PAYMENTS.md)** — plain-language guide for buyers covering deadlines, reclaim steps, the no-arbiter v1 rule, trustline notes, and Stellar CLI recovery.
- **[HTTP API reference](docs/API.md)** — endpoints, request/response shapes, and webhook delivery.
- **[Runbook](docs/RUNBOOK.md)** — deploy, rollback, database backup/restore, key rotation, [anchor outage](docs/RUNBOOK.md#anchor-outage), [anchor incidents](docs/RUNBOOK.md#anchor-incidents), watcher-stuck, stuck off-ramp jobs, and the incident template.
- **[Mainnet cutover](docs/MAINNET.md)** — choosing a production anchor, generating and funding real keys, the public-network guardrails and why each refuses to boot, and the pre-announcement verification list.
- **[Anchor due diligence](docs/ANCHOR-DUE-DILIGENCE.md)** — custody, credential scope, seller data flows and storage, retention, and incident coordination for production anchors.
- **[Privacy notice & data map](docs/PRIVACY.md)** — NDPA 2023 compliance: data map, lawful bases, recipients, retention, rights, breach handling, and notice version.
- **[SCF Build proposal](docs/PROPOSAL.md)** — the problem, the wedge, milestones, budget, traction, and risk register.
- **[Contributing](CONTRIBUTING.md)** — setup, the check suite, and PR guidelines.
- **[Security policy](SECURITY.md)** — how to report a vulnerability privately.
- **[Code of conduct](CODE_OF_CONDUCT.md)**.

Licensed under the [Apache License 2.0](LICENSE).
