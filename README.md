# Wevm Actions

This repository contains GitHub Actions that are shared across repos in the `wevm` GitHub org.

> [!WARNING]  
> These actions are not designed for use _outside_ of the `wevm` GitHub org.

## Releases

[Changesets](.changeset/README.md) maintains a manually reviewed version PR for the whole repository. Merging it approves an immutable `vX.Y.Z` tag and GitHub Release with changelog notes, only after full Vendor check success on the merge commit. There is no npm publishing. Consumers should keep full SHA pins and review their update proposals; independent upstream slots and major paths are retained.

## `github-sts`

Exchanges the workflow's GitHub OIDC token for a short-lived GitHub App token, scoped by a trust policy at `.github/sts/<policy>.sts.yaml` in the `scope` repository. The token is revoked automatically when the job finishes.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - id: sts
    uses: wevm/actions/.github/actions/github-sts@main
    with:
      policy: deploy
      ttl: 15m
      # scope: wevm/viem             # defaults to the current repository
      # host: staging.gh-sts.wevm.run # defaults to gh-sts.wevm.run
      # retry-timeout: 90

  - env:
      GH_TOKEN: ${{ steps.sts.outputs.token }}
    run: gh api "repos/${GITHUB_REPOSITORY}"
```

The service runs in the isolated Wevm STS account. The default host is `gh-sts.wevm.run`; select `staging.gh-sts.wevm.run` explicitly for staging. Callers pinned to an older action revision must update their pin and host before the old `.wevm.dev` services are retired.

Outputs: `token`, `expires-at`.

## `cloudflare-sts`

Exchanges GitHub OIDC for a short-lived, runner-IP-restricted Cloudflare token. Only the `wevm` application account is supported; the isolated STS hosting account is never a target. Policies are registered centrally in `wevm/cloudflare-sts`.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - id: cloudflare
    uses: wevm/actions/.github/actions/cloudflare-sts@<reviewed-commit-sha>
    with:
      policy: deploy-production
      ttl: 15m
      # host: staging.cf-sts.wevm.run # defaults to cf-sts.wevm.run

  - env:
      CLOUDFLARE_API_TOKEN: ${{ steps.cloudflare.outputs.token }}
      CLOUDFLARE_ACCOUNT_ID: ${{ steps.cloudflare.outputs.account-id }}
    run: pnpm exec wrangler deploy
```

Mint immediately before deployment, after builds and other preparation. The post-job hook revokes the token with a fresh OIDC assertion, including after a failed deployment. There is no fallback to a stored credential. Network and transient HTTP failures retry within a 90-second budget; authorization denials fail immediately. The service caps `ttl` at the policy limit (at most one hour) and sweeps expired tokens if a runner disappears before cleanup.

Outputs: `token`, `account-id`, `expires-at`. The client runs directly on Node 24 without installing dependencies. Test it with `node --test .github/actions/cloudflare-sts/*.test.mjs`.

## Vendored actions

Third-party action runtime files are copied at exact upstream commits; GitHub-owned actions remain upstream and SHA-pinned. Consumers use `wevm/actions/vendor/<owner>/<repo>/<slot>@<reviewed-sha>` with the same inputs as upstream. Older slots preserve compatibility while consumers migrate; the pnpm v6 slot includes the patched bootstrap update. Pin the **wevm/actions commit**, not the upstream commit listed below.

For consumer upgrades, use these shared entrypoints:

- `.github/actions/pnpm`: pnpm setup v6.1.0 and Node setup v6.4.0. Each repository's `packageManager` still selects its pnpm version; `skip-cache` remains supported.
- `vendor/pnpm/action-setup/v6`: the same pnpm setup without dependency installation, for callers that need a custom destination or `package_json_file`.
- `vendor/changesets/action/v1`: Changesets action v1.9.0 for repositories using Changesets CLI v2.
- `vendor/changesets/action/v2`: Changesets action v2.1.2 for repositories using Changesets CLI v3.
- `.github/workflows/lock-issue.yml`: lock-threads v6.0.2 with the existing 14-day policy.

`pnpm-v4` is a compatibility alias for `.github/actions/pnpm`, forwarding `node-version` and `skip-cache`. The old `vendor/pnpm/action-setup/v4` and `viem-wagmi` paths retain their original snapshots but no longer track updates; use `v6` for new pins. Both shared pnpm entrypoints are smoke-tested with pnpm 12.16.1. Upgrading the setup action does not change a repository's `packageManager` pin.

Changesets has one tracked action per CLI compatibility line. The old `abitype`, `ox`, `v1.7.0`, `viem`, and `wagmi` paths are frozen compatibility snapshots; new pins use `v1` or `v2` according to the repository's locked CLI major. Moving from action v1 to v2 also requires v2's input/output names and an explicit `github-token` input for custom tokens. It is not a CLI upgrade.

The `lock-issue-v5.yml` and other older vendor paths remain available while consumers migrate.

<!-- vendored-actions:begin -->
| Action | Version | Description |
|--------|---------|-------------|
| [`Swatinem/rust-cache/v2.8.2`](https://github.com/Swatinem/rust-cache/blob/d1527c8f67ef9af357290475d4af4b0fab8f12e0/README.md) | v2.9.3 (`d1527c8`) | A GitHub Action that implements smart caching for rust/cargo projects with sensible defaults. |
| [`Swatinem/rust-cache/v2.9.2`](https://github.com/Swatinem/rust-cache/blob/d1527c8f67ef9af357290475d4af4b0fab8f12e0/README.md) | v2.9.3 (`d1527c8`) | A GitHub Action that implements smart caching for rust/cargo projects with sensible defaults. |
| [`Swatinem/rust-cache/v2.9.3`](https://github.com/Swatinem/rust-cache/blob/d1527c8f67ef9af357290475d4af4b0fab8f12e0/README.md) | v2.9.3 (`d1527c8`) | A GitHub Action that implements smart caching for rust/cargo projects with sensible defaults. |
| [`andresz1/size-limit-action/v1.8.0`](https://github.com/andresz1/size-limit-action/blob/94bc357df29c36c8f8d50ea497c3e225c3c95d1d/README.md) | v1.8.0 (`94bc357`) | size-limit action |
| [`astral-sh/setup-uv/rev-d0cc045d04cc`](https://github.com/astral-sh/setup-uv/blob/d0cc045d04ccac9d8b7881df0226f9e82c39688e/README.md) | v6.8.0 (`d0cc045`) | Set up your GitHub Actions workflow with a specific version of uv. |
| [`autofix-ci/action/v1.3.2`](https://github.com/autofix-ci/action/blob/c5b2d67aa2274e7b5a18224e8171550871fc7e4a/README.md) | v1.3.4 (`c5b2d67`) | Automatically fix formatting/lint issues in pull requests |
| [`awalsh128/cache-apt-pkgs-action/rev-553a35bb8ebd`](https://github.com/awalsh128/cache-apt-pkgs-action/blob/553a35bb8ebd9fcabcb1c9451aa4c98e1b4ca8a9/README.md) | latest (`553a35b`) | Install APT based packages and cache them for future runs. |
| [`benchmark-action/github-action-benchmark/v1.22.2`](https://github.com/benchmark-action/github-action-benchmark) | v1.22.2 (`4322e57`) | Continuous Benchmark using GitHub pages as dash board for keeping performance |
| [`browser-actions/setup-chrome/v1.7.3`](https://github.com/browser-actions/setup-chrome/blob/c785b87e244131f27c9f19c1a33e2ead956ab7ce/README.md) | v1.7.3 (`c785b87`) | Install and setup Google Chrome and Chromium |
| [`changesets/action/abitype`](https://github.com/changesets/action/blob/ae32849d5ba541f9ae29e40e22a623bc13562f51/README.md) | `ae32849` | A GitHub action to automate releases with Changesets |
| [`changesets/action/ox`](https://github.com/changesets/action/blob/e0145edc7d9d8679003495b11f87bd8ef63c0cba/README.md) | `e0145ed` | A GitHub action to automate releases with Changesets |
| [`changesets/action/v1`](https://github.com/changesets/action/blob/a45c4d594aa4e2c509dc14a9f2b3b67ba3780d0d/README.md) | v1.9.0 (`a45c4d5`) | A GitHub action to automate releases with Changesets |
| [`changesets/action/v1.7.0`](https://github.com/changesets/action/blob/6a0a831ff30acef54f2c6aa1cbbc1096b066edaf/README.md) | `6a0a831` | A GitHub action to automate releases with Changesets |
| [`changesets/action/v2`](https://github.com/changesets/action/blob/ae32849d5ba541f9ae29e40e22a623bc13562f51/README.md) | v2.1.2 (`ae32849`) | A GitHub action to automate releases with Changesets |
| [`changesets/action/viem`](https://github.com/changesets/action/blob/06245a4e0a36c064a573d4150030f5ec548e4fcc/README.md) | `06245a4` | A GitHub action to automate releases with Changesets |
| [`changesets/action/wagmi`](https://github.com/changesets/action/blob/a45c4d594aa4e2c509dc14a9f2b3b67ba3780d0d/README.md) | `a45c4d5` | A GitHub action to automate releases with Changesets |
| [`cloudflare/wrangler-action/rev-9acf94ace14e`](https://github.com/cloudflare/wrangler-action) | v3.15.0 (`9acf94a`) | Deploy your Cloudflare projects from GitHub using Wrangler |
| [`cloudflare/wrangler-action/v3.14.1`](https://github.com/cloudflare/wrangler-action) | v3.15.0 (`9acf94a`) | Deploy your Cloudflare projects from GitHub using Wrangler |
| [`cloudflare/wrangler-action/v4.0.0`](https://github.com/cloudflare/wrangler-action/blob/953926a2e2182532811c01a25e53647d93bf07c0/README.md) | v4.1.3 (`953926a`) | Deploy your Cloudflare projects from GitHub using Wrangler |
| [`cloudflare/wrangler-action/v4.1.3`](https://github.com/cloudflare/wrangler-action/blob/953926a2e2182532811c01a25e53647d93bf07c0/README.md) | v4.1.3 (`953926a`) | Deploy your Cloudflare projects from GitHub using Wrangler |
| [`codecov/codecov-action/rev-fb8b3582c8e4`](https://github.com/codecov/codecov-action/blob/303a32d7a59b442fa8d48b6a1cc6825c09c847a5/README.md) | v7.1.1 (`303a32d`) | GitHub Action that uploads coverage reports for your repository to codecov.io |
| [`codecov/codecov-action/v4.6.0`](https://github.com/codecov/codecov-action/blob/b9fd7d16f6d7d1b5d2bec1a2887e65ceed900238/README.md) | v4.6.0 (`b9fd7d1`) | GitHub Action that uploads coverage reports for your repository to codecov.io |
| [`codecov/codecov-action/v5.5.1`](https://github.com/codecov/codecov-action/blob/0fb7174895f61a3b6b78fc075e0cd60383518dac/README.md) | v5.5.5 (`0fb7174`) | GitHub Action that uploads coverage reports for your repository to codecov.io |
| [`codecov/codecov-action/v7.1.1`](https://github.com/codecov/codecov-action/blob/303a32d7a59b442fa8d48b6a1cc6825c09c847a5/README.md) | v7.1.1 (`303a32d`) | GitHub Action that uploads coverage reports for your repository to codecov.io |
| [`davelosert/vitest-coverage-report-action/v2.13.1`](https://github.com/davelosert/vitest-coverage-report-action/blob/74c2d9210b4fc44c84d8213f61d7ec99837b7aa0/README.md) | v2.13.2 (`74c2d92`) | Provide a Vitest Test Coverage Report as Step-Summary and comment in Pull Requests |
| [`denoland/setup-deno/v2`](https://github.com/denoland/setup-deno/blob/22d081ff2d3a40755e97629de92e3bcbfa7cf2ed/README.md) | v2.0.5 (`22d081f`) | Setup Deno by installing, downloading, and adding it to the path. |
| [`dessant/lock-threads/v5`](https://github.com/dessant/lock-threads/blob/1bf7ec25051fe7c00bdd17e6a7cf3d7bfb7dc771/README.md) | v5.0.1 (`1bf7ec2`) | Lock closed issues, pull requests and discussions after a period of inactivity |
| [`dessant/lock-threads/v6`](https://github.com/dessant/lock-threads/blob/89ae32b08ed1a541efecbab17912962a5e38981c/README.md) | v6.0.2 (`89ae32b`) | Lock closed issues, pull requests and discussions after a period of inactivity |
| [`docker/login-action/v4.6.0`](https://github.com/docker/login-action/blob/8aa5831fb8d48d8f76594c7ddde61ae58019f550/README.md) | v4.8.0 (`8aa5831`) | GitHub Action to login against a Docker registry |
| [`docker/setup-buildx-action/v4.2.0`](https://github.com/docker/setup-buildx-action/blob/f87e5991a6d7451dcb8d9637bfbc97413f497069/README.md) | v4.4.1 (`f87e599`) | Set up Docker Buildx |
| [`dtolnay/rust-toolchain/rev-6c977a6ca407`](https://github.com/dtolnay/rust-toolchain/blob/6c977a6ca4077a0ceb28ffbe03f59d46e9ac8772/README.md) | `6c977a6` | Install the Rust toolchain |
| [`dtolnay/rust-toolchain/rev-b725eda52536`](https://github.com/dtolnay/rust-toolchain/blob/39008827e6b4319a349e9a42dfc90579dd25f1ca/README.md) | stable (`3900882`) | Install the Rust toolchain |
| [`foundry-rs/foundry-toolchain/v1.5.0`](https://github.com/foundry-rs/foundry-toolchain/blob/dba66c27052e63476d886f22216e119ba7e615bf/README.md) | v1.9.2 (`dba66c2`) | Install Foundry |
| [`foundry-rs/foundry-toolchain/v1.6.0`](https://github.com/foundry-rs/foundry-toolchain/blob/dba66c27052e63476d886f22216e119ba7e615bf/README.md) | v1.9.2 (`dba66c2`) | Install Foundry |
| [`foundry-rs/foundry-toolchain/v1.9.2`](https://github.com/foundry-rs/foundry-toolchain/blob/dba66c27052e63476d886f22216e119ba7e615bf/README.md) | v1.9.2 (`dba66c2`) | Install Foundry |
| [`ikalnytskyi/action-setup-postgres/v8`](https://github.com/ikalnytskyi/action-setup-postgres/blob/c4dda34aae1c821e3a771b68b73b13af3198a7ee/README.md) | v8 (`c4dda34`) | Setup a preinstalled PostgreSQL server. |
| [`jdx/mise-action/v4.2.5`](https://github.com/jdx/mise-action/blob/c2a87611a18de5b3828c5652fe268e992400cb5c/README.md) | v4.3.0 (`c2a8761`) | Actions for working with mise runtime manager |
| [`marocchino/sticky-pull-request-comment/v2.9.4`](https://github.com/marocchino/sticky-pull-request-comment/blob/773744901bac0e8cbb5a0dc842800d45e9b2b405/README.md) | v2.9.4 (`7737449`) | Create comment on pull request, if exists update that comment. |
| [`nick-fields/retry/rev-ad984534de44`](https://github.com/nick-fields/retry/blob/ad984534de44a9489a53aefd81eb77f87c70dc60/README.md) | v4.0.0 (`ad98453`) | Retry a step on failure or timeout |
| [`nick-fields/retry/v3.0.2`](https://github.com/nick-fields/retry/blob/ce71cc2ab81d554ebbe88c79ab5975992d79ba08/README.md) | v3.0.2 (`ce71cc2`) | Retry a step on failure or timeout |
| [`ossf/scorecard-action/v2.4.1`](https://github.com/ossf/scorecard-action/blob/23f22cd43608bae7a1f1fa2603d7314dee9538a5/README.md) | v2.6.0 (`23f22cd`) | Run OSSF Scorecard checks and output results in SARIF, JSON, or in-toto format |
| [`ossf/scorecard-action/v2.5.0`](https://github.com/ossf/scorecard-action/blob/23f22cd43608bae7a1f1fa2603d7314dee9538a5/README.md) | v2.6.0 (`23f22cd`) | Run OSSF Scorecard checks and output results in SARIF, JSON, or in-toto format |
| [`oven-sh/setup-bun/v2.2.0`](https://github.com/oven-sh/setup-bun/blob/0c5077e51419868618aeaa5fe8019c62421857d6/README.md) | v2.2.0 (`0c5077e`) | Download, install, and setup Bun to your path. |
| [`peter-evans/create-pull-request/v8.1.1`](https://github.com/peter-evans/create-pull-request/blob/15733dbdfeedb4f7fdb73d13c6f5ac83b710fab8/README.md) | v8.1.2 (`15733db`) | Creates a pull request for changes to your repository in the actions workspace |
| [`planetscale/setup-pscale-action/rev-b6a50ee45b4b`](https://github.com/planetscale/setup-pscale-action/blob/b6a50ee45b4b24944e1d8de6e57b3a5f6476a1af/README.md) | v1 (`b6a50ee`) | Installs the PlanetScale CLI |
| [`pnpm/action-setup/v4`](https://github.com/pnpm/action-setup/blob/a7487c7e89a18df4991f7f222e4898a00d66ddda/README.md) | `a7487c7` | Install pnpm package manager |
| [`pnpm/action-setup/v6`](https://github.com/pnpm/action-setup/blob/73e46992e05b19abd31f2f3c20e0e7370d762115/README.md) | v6.1.1 (`73e4699`) | Install pnpm package manager |
| [`pnpm/action-setup/viem-wagmi`](https://github.com/pnpm/action-setup/blob/b906affcce14559ad1aafd4ab0e942779e9f58b1/README.md) | `b906aff` | Install pnpm package manager |
| [`preactjs/compressed-size-action/2.8.0`](https://github.com/preactjs/compressed-size-action/blob/f322c295dde06a1cb7ccaef105732dd8a726d1d9/README.md) | 2.10.0 (`f322c29`) | Get compressed size differences for every PR |
| [`re-actors/alls-green/v1.2.2`](https://github.com/re-actors/alls-green/blob/b5b5b37504aa4183270bd3d855c52a67f212be35/README.md) | v1.3.0 (`b5b5b37`) | GitHub Action for checking that the test matrix jobs are all successful before proceeding. To be used in branch protection |
| [`rust-lang/crates-io-auth-action/rev-3268eb413133`](https://github.com/rust-lang/crates-io-auth-action/blob/3268eb413133e2960fa4ae0e963ca76380c54cd9/README.md) | v1.0.6 (`3268eb4`) | Retrieve a temporary crates.io access token using trusted publishing. |
| [`stefanzweifel/git-auto-commit-action/v6.0.1`](https://github.com/stefanzweifel/git-auto-commit-action/blob/778341af668090896ca464160c2def5d1d1a3eb0/README.md) | v6.0.1 (`778341a`) | Automatically commits files which have been changed during the workflow run and push changes back to remote repository. |
| [`taiki-e/install-action/v2.86.1`](https://github.com/taiki-e/install-action/blob/073e1fd0bc889c9aee68dbaaa927cde1b5653a83/README.md) | v2.90.11 (`073e1fd`) | GitHub Action for installing development tools |
| [`zizmorcore/zizmor-action/v0.5.4`](https://github.com/zizmorcore/zizmor-action/blob/45d7276c9ca790aabd705e31ca99c6185c3e76dd/README.md) | v0.8.1 (`45d7276`) | Run zizmor from GitHub Actions 🌈 |
| [`zizmorcore/zizmor-action/v0.7.0`](https://github.com/zizmorcore/zizmor-action/blob/45d7276c9ca790aabd705e31ca99c6185c3e76dd/README.md) | v0.8.1 (`45d7276`) | Run zizmor from GitHub Actions 🌈 |
<!-- vendored-actions:end -->

See [vendor/README.md](vendor/README.md) for imports, verification, updates, and the STS rollout prerequisites. Vendoring controls when upstream code changes enter our workflows; it does not sandbox actions or eliminate vulnerabilities in a pinned version. Other third-party actions are not yet migrated, so org-wide enforcement must wait. The issue-labeled workflow uses the runner's GitHub CLI to post the reproduction request and close the issue as `not_planned`, with `issues: write` permission.
