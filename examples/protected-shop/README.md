# Example shop page

One static HTML file with two products: a normal payment link and a protected one, both opened with
the Quay widget. No build step.

## Run it

1. Create two links in your testnet dashboard.
2. Put their ids and your checkout address in the `CONFIG` block of `index.html`.
3. Serve the folder: `npx serve examples/protected-shop`, or
   `python3 -m http.server -d examples/protected-shop`.

## Protected links work on testnet only

Create the second link with protection turned on, in the
[testnet dashboard](https://quay-test.vercel.app/dashboard). Protected payments are off on mainnet, and
the contract is not audited.
