# Mitigation for CVE-2026-144982

Source: [HOL writeup](https://hol.org/blog/mint-144982-cert-validation).

## 1. Upgrade

- Upgrade Mint to 1.12.0 or later in every application. Finch and Req depend on Mint, so it may already be present transitively. Check `mix.lock` and run `mix deps.update mint` where needed.
- Redeploy after the upgrade.

## 2. Fix certificate pinning

- Search configuration and code for `:cacertfile` and `:cacerts`.
- Any entry that lists only one server's own certificate is the exposed pattern. On 1.12.0 such connections will fail with an unknown CA error.
- If you need pinning, pin the CA that signed the server certificate, so hostname verification stays part of the validation path.
- Using the system CA store (`:public_key.cacerts_get/0`) is not affected.

## 3. Rotate exposed credentials

- If a pinned client on an affected version connected to a server you do not wholly control, treat any credentials or tokens it sent as compromised and rotate them. The client would have seen no errors.
