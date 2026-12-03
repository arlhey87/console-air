# Security policy

## Reporting a vulnerability

Please **do not** open a public GitHub Issue for security-sensitive reports. Instead, use [GitHub's private vulnerability reporting](https://github.com/akash-network/console-air/security/advisories/new) so we can triage and patch before disclosure.

This fork does not run an automated `npm audit` workflow. To check dependencies locally, run
`npm audit --audit-level=high` from the repo root.

## Severity threshold: high and critical only

Only high and critical findings are treated as actionable. **Moderate and low findings are intentionally ignored**; they still appear in `npm audit` output.

### Accepted low-severity residuals

A subset of low-severity advisories cannot be eliminated upstream without dropping wallet functionality. They are documented here so reviewers don't try to "fix" them in isolation.

| Source chain | Why unfixable |
|---|---|
| `elliptic`, `tiny-secp256k1`, `bip32` | The `elliptic` advisory range is `*` — every published version is flagged. No alternative is wired into `@cosmjs/crypto` / `@keplr-wallet/crypto`. |
| `@cosmjs/{amino,crypto}` (under `@cosmsnap/snapper`) | Depend transitively on `elliptic`. |
| `@cosmsnap/snapper`, `@keplr-wallet/{common,cosmos,crypto}`, `@chain-registry/keplr` | Same. The "fix" npm suggests is downgrading `@cosmos-kit/keplr` to `0.32.x`, which removes current wallet integration. |
| `@cosmos-kit/{core,react,react-lite,cosmos-extension-metamask,cosmostation-extension,keplr,keplr-extension,keplr-mobile,walletconnect}` | All transitively flagged via the chain above. |

If any of these escalates to **high** or **critical** in the future, `npm audit --audit-level=high` will report it.

## Supply-chain hardening

- All workspace `package.json` files pin direct dependencies to exact versions (no `^` / `~`). See [`.npmrc`](.npmrc) which enforces `save-exact=true` for future `npm install <pkg>` calls.
- `npm ci` is used in CI so installs are reproducible from `package-lock.json`.
