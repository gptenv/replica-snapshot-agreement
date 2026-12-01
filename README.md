# Replica Snapshot Agreement

Find shards with an expected-generation quorum of replicas reporting the same snapshot identifier, and flag stale or conflicting replicas.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/replica-snapshot-agreement) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/replica-snapshot-agreement/example) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/replica-snapshot-agreement/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/replica-snapshot-agreement/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Run locally

Use Node.js 22 or later. Run `npm ci` and `npm test`. The pure operation in `service.mjs` runs offline. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
