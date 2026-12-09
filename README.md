# ledger-wallet-actions

Shared GitHub Actions and reusable workflows for Ledger Wallet repositories.

## Layout

- Composite actions: `.github/actions/<name>/action.yml`, with their scripts, tests and README next to it.
- Reusable workflows: `.github/workflows/<name>-reusable.yml`.

```yaml
- uses: LedgerHQ/ledger-wallet-actions/.github/actions/<name>@main
```

## Refs

Callers pin `@main`, so a change here reaches every caller at once, including release and hotfix
branches whose code is older than the action. A change must keep working for all of them:

- New inputs are optional and have a default.
- Inputs and outputs are not renamed or removed until no caller uses them.
- A new step that relies on a repository file, script or Nx target is guarded on its presence.

## Tests

```sh
node --test ".github/actions/**/*.test.{js,mjs}"
```

CI also runs [zizmor](https://docs.zizmor.sh) at `--min-severity=high`: third-party actions are pinned to a
full SHA and `LedgerHQ/*` actions to a ref.

## Owners

[`.github/CODEOWNERS`](.github/CODEOWNERS) lists the team of each action. Anything unlisted is owned by
`@ledgerhq/platform`.
