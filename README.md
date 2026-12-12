# CVE-2026-144982: Mint certificate pinning skips the hostname check (defensive notes)

Defensive companion to the HOL writeup: **[CVE-2026-144982: Mint certificate pinning skips the hostname check](https://hol.org/blog/mint-144982-cert-validation)**

This repository contains no exploit code or reproduction steps. It summarizes the public advisory and the checks and fix from the HOL post.

## Summary

| Field | Value |
| --- | --- |
| CVE | CVE-2026-144982 |
| Product | Mint, the Elixir HTTP client used under Finch and Req |
| Affected versions | 0.1.0 up to, but not including, 1.12.0 |
| Fixed version | 1.12.0 (released to Hex on December 12, 2026) |
| Severity | CVSS 4.0 9.1 (Critical), from the Erlang Ecosystem Foundation as CNA |
| Who is exposed | Only clients that put a server's end-entity certificate directly in `:cacertfile` or `:cacerts` (pinning). The default system CA store is not affected. |
| Known exploitation | No reports of exploitation; not on the CISA KEV list |

Mint's default partial chain handler could treat a trusted end-entity certificate as if it were a CA anchor. When that happened, the hostname check never ran, so a pinned client could accept a connection meant for a different host and send it credentials. Mint 1.12.0 only accepts real CA or self-signed certificates as anchors.

## What to do now

1. Upgrade Mint to 1.12.0 everywhere. It is often a transitive dependency of Finch or Req, so check `mix.lock`, not just `mix.exs`.
2. Search for `:cacertfile` and `:cacerts` options that contain a single server certificate. After the upgrade those connections will fail, so pin the issuing CA instead.
3. If a pinned client talked to a server you do not fully control, treat credentials it sent as compromised and rotate them.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## How HOL Guard helps

AI coding agents install dependencies, edit configuration, and pin versions on your behalf. HOL Guard sits between the agent and your machine and checks risky steps before they run, such as adding or keeping a dependency version with a known critical CVE. Guard can flag or block the step that pulls in a Mint version below 1.12.0, so you can review it first.

- Guard record: https://hol.org/guard/security/cves/CVE-2026-144982-default-partialchain-handler-skips-the-hostname
- Download HOL Guard (free and open source): https://hol.org/guard/install

## References

- HOL writeup: https://hol.org/blog/mint-144982-cert-validation
- HOL Guard CVE record: https://hol.org/guard/security/cves/CVE-2026-144982-default-partialchain-handler-skips-the-hostname

Maintained by [Hashgraph Online (HOL)](https://hol.org).
