# FAQ: who can move my money?

Short answers, each with a link to the code or document behind it, so you can
check the claim instead of trusting it. Evidence links name the symbol to
look for rather than a line range, so they do not drift.

> **Status:** direct payments run on mainnet. Protected payments, where the
> [`quay-protect`](../contracts/quay-protect) contract holds the money, run on
> **testnet only**, and the contract is **not audited**. The answers about held
> money below were checked against its source.

## Who can move my money while it is held?

One answer per party, for money held by the contract:

- **Buyer:** can take the money back if the seller has not accepted by the
  deadline ([`reclaim`](../contracts/quay-protect/src/reclaim.rs)), and can
  send it to the seller after accept
  ([`confirm`](../contracts/quay-protect/src/confirm.rs)).
- **Seller:** can accept an order, then collect once the buyer confirms or
  the release window ends. Can refund all or part of it to the wallet that
  paid ([`refund`](../contracts/quay-protect/src/refund.rs)).
- **Quay:** cannot move it, because Quay's API only builds unsigned
  transactions ([decision 0002](decisions/0002-mainnet-soroban-rpc.md))
  and no server-held key signs a payment
  ([`scripts/check-no-server-signing.mjs`](../scripts/check-no-server-signing.mjs),
  [README: "Custody model"](../README.md#custody-model)).
- **The contract deployer:** cannot move it. There is no admin, owner,
  upgrade, pause or sweep function, and the settings are set once in
  `__constructor` ([review checklist](security/quay-protect-no-key.md)).
- **Anyone else:** cannot take it, because although anyone may call
  `reclaim` or `release` (see "What if Quay disappears?" below), the
  money still goes only to the paying address or the seller, never to
  the caller.

## Can Quay change the contract?

No. The contract has no upgrade function, so a fix means deploying a new
contract, and old orders stay under the old rules. CI fails if an upgrade,
admin or other unexpected function is added
([`scripts/check-contract-surface.mjs`](../scripts/check-contract-surface.mjs)),
and the [review checklist](security/quay-protect-no-key.md) shows the evidence.
A second reviewer has not signed the checklist off yet.

## Can Quay sign for me?

No. Every payment that moves a seller's funds, and every anchor login
challenge, is signed by the seller's own wallet in the browser
([`sendAnchorTransfer`, `signTransaction`](../apps/web/lib/wallet.ts)),
and the README's custody table lists every key the server holds and why
none of them can move a seller's funds
([README: "Custody model"](../README.md#custody-model)). This is enforced,
not just intended: [`scripts/check-no-server-signing.mjs`](../scripts/check-no-server-signing.mjs)
fails CI if a signing path appears under `apps/api/src` or
`packages/offramp/src` (its `SCANNED_DIRS` and `FORBIDDEN` lists).

## What if Quay disappears?

Held money does not need Quay. After the deadline, anyone can call `reclaim`
or `release` directly on the contract, and the money goes to the wallet that
paid or to the seller. The
[buyer guide](BUYER-PROTECTED-PAYMENTS.md#common-questions) has the command.
For direct payments there is nothing to recover: the money is already in
the seller's wallet (see below).

## What if the seller and I disagree?

There is no arbiter in v1. Nobody at Quay can decide the dispute, and
nobody at Quay can move the held money to either side
([`scripts/check-no-server-signing.mjs`](../scripts/check-no-server-signing.mjs),
[README: "Custody model"](../README.md#custody-model)). Before the seller
accepts, the buyer can wait for the deadline and take the money back. **After
the seller accepts, only the seller can refund it,** and they can collect it
when the release window ends. If they will not refund, Quay cannot fix that
for you.

## Is it audited?

No. The authors reviewed the contract, and nobody independent has. It is on
testnet only; the plan for mainnet is a limit of 50 USDC per payment. There is
a [threat model](THREAT-MODEL.md#protected-payments-quay-protect), and the
[security policy](../SECURITY.md) says how to report a problem.

## Where can I check all this?

Start with the [README custody table](../README.md#custody-model), which
lists every key the server holds with a link to the code for each row, and
the mainnet transaction linked in the
[README](../README.md#what-is-live-where), which shows a buyer's wallet paying a seller's
wallet directly. Then read
[`scripts/check-no-server-signing.mjs`](../scripts/check-no-server-signing.mjs)
for the no-server-signing guard and the [threat model](THREAT-MODEL.md),
whose evidence links name the symbol behind each claim. For protected
payments, the README lists a [testnet transaction for every
action](../README.md#proof-on-the-ledger), and the
[seller record page](SELLER-RECORD.md) says how each number is counted.

## Direct payments: where does the money go?

Straight from the buyer's wallet to the seller's own Stellar wallet, with
no intermediate account and nothing custodied in between
([README](../README.md)). The checkout page exposes the seller's own
`destination` address and buyers pay it directly from their wallet
([`toCheckoutView`](../apps/api/src/routes/links.ts),
[README: "Custody model"](../README.md#custody-model)). Quay's backend only
watches the ledger, matches the payment to the link by memo, and marks it
paid.

## Direct payments: what is a refund?

A refund is the seller paying the buyer back out of the seller's own
wallet: Quay prepares the transaction, and only the seller's wallet can
sign it, so Quay cannot refund on a seller's behalf
([merchant refunds guide](MERCHANT-REFUNDS.md)). Full and partial refunds
are supported, and the refund destination is the address the payment came
from. Plainly: refunds are built but **switched off on every deployment**
(`REFUNDS_ENABLED`, off by default) until the testnet end-to-end test
passes and a wallet-signed refund has been checked by hand
([merchant refunds guide](MERCHANT-REFUNDS.md)).

## When money can wait, or be lost

Three cases, all for protected payments. Read them before you pay.

1. If the buyer's USDC trustline is removed or frozen, `refund` and
   `reclaim` fail until the buyer can receive USDC again.
2. If the seller's USDC trustline is removed or frozen after accept,
   `confirm` and `release` fail and the buyer cannot reclaim, so the
   money waits until the seller can receive USDC again.
3. A plain USDC transfer sent straight to the contract address creates no
   order, and nobody can ever move it, because the contract has no sweep
   function by design.
