# Detection notes for CVE-2026-144982

Source: [HOL writeup](https://hol.org/blog/mint-144982-cert-validation). Defensive monitoring ideas only.

## Inventory

- Find Mint versions below 1.12.0 in `mix.lock` files across your services, including transitive use through Finch and Req.
- Flag any `:cacertfile` or `:cacerts` configuration that contains an end-entity certificate rather than a CA.

## After upgrading

- Watch for new TLS failures (unknown CA) on pinned clients. These point at configurations that relied on end-entity pinning and need to pin a CA instead.

## Limits

- A successful abuse would look like a normal, error-free connection on the client side. Logs on the client are unlikely to show it, which is why rotating credentials sent by exposed pinned clients is recommended.
- As of December 12, 2026 there are no reports of exploitation and the CVE is not on the CISA KEV list.
