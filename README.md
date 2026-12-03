# parallel-blitz

**Deterministic Jest-to-Vitest migration engine with behavioral equivalence proofs.**

AST codemods, not guesses. One pull request moves your suite to Vitest, and the conversion is plain code that does the same thing every time. Every run is checked by six gates. Every release also passes a seventh: differential mutation testing across five real open-source repositories.

Up to 81% faster test runs. Zero application source edits. No API key needed. If your CI isn't green, you get 100% of your money back.

[**Migrate a repository: $49 flat**](mailto:shouteckie@gmail.com?subject=Migrate%20my%20repository) · [**Company monorepo? Get in touch**](mailto:shouteckie@gmail.com?subject=Company%20monorepo)

## What you get

One pull request that moves your whole Jest 29 or 30 suite to Vitest 4. Code does the conversion, the same way every time. You see every changed line.

Only tests, test setup, snapshots, configuration and package metadata can change. Your application source can't: a gate rejects the run if it does.

## No key, no model

Run it with no API key and it is 100% deterministic: the conversion and all six gates are plain code on your machine, using zero tokens.

- **Privacy guarantee:** without a key, no request is made to any AI model, ever. The network is used only for what you'd expect: your package registry, and GitHub if you ask it to open the pull request.
- **Often that's all you need.** Three of the five repositories below were migrated with zero model calls by the released package, running without a key: coverage-monitor-action, quadtree-ts and add-jira-info.
- **If a test file still fails the gates,** for example one with complex mocks, it's put back as it was and listed in a draft. Nothing is guessed.
- **A key is optional.** Add an Anthropic Console API key and those files can be repaired: one file at a time, at most twice each. An interactive run asks for the key only at that point; CI never waits for one.

## The Seven Gates

Gates 1–6 run on every migration, on your repository. A pull request is marked ready only when all six pass. Otherwise it stays a draft that lists what stopped and why.

| Gate | What it proves |
|---|---|
| 1. Vitest exits clean | The migrated suite runs and passes. |
| 2. Per-test parity | Every Jest test is still there, with the same result. |
| 3. Assertion signature | No test lost an assertion or gained a skip. |
| 4. Scope | No file outside the migration changed. |
| 5. Typecheck ratchet | No new TypeScript error in any tsconfig. |
| 6. Snapshots | None added, updated or orphaned. |

Gate 7 runs on every release, not on your repository:

| Gate | What it proves |
|---|---|
| 7. Differential mutation testing | Faults injected into the application code get the same reaction from the original Jest suite and the converted Vitest suite. A single behavioral difference blocks the release. |

Your own Prettier and ESLint run on the changed files too. A new lint or format error keeps the pull request a draft.

**$49, or nothing.** If the migration pull request doesn't pass your CI, you get a 100% refund.

## Your code stays yours

- **Runs on your machines.** Your laptop or your own CI runner. There is no parallel-blitz server, and nothing is uploaded to us.
- **Your own key, only if you want repairs.** Model repairs require an Anthropic Console API key ([how to get one](https://platform.claude.com/docs/en/get-api-key)). A Claude subscription login doesn't work. Calls go from your runner straight to Anthropic on your account, and the key is never saved.
- **Your application source never leaves.** With a key, when a test file needs repair, only that test file, runner output scrubbed down to it, and the matching repair rule are sent.
- **Fails closed.** Every outgoing request is scanned for secrets first. A hit stops that file instead of sending it.
- **No agent loose in your repository.** The model gets one file and returns one file. It can't browse, search or run anything.

## Measured results

Measured with v1.0.2: the same tests, medians of nine runs alternating Jest and Vitest on one machine, coverage off on both sides.

| Repository | Tests | Jest | Vitest | Change | Gates |
|---|---:|---:|---:|---:|---:|
| [zpao/qrcode.react](https://github.com/zpao/qrcode.react) | 54 | 2.71 s | 0.99 s | **-63%** | 6/6 |
| Blind holdout 9 (undisclosed) | 9 | 3.79 s | 0.79 s | **-79%** | 6/6 |
| [slavcodev/coverage-monitor-action](https://github.com/slavcodev/coverage-monitor-action) | 77 | 7.33 s | 1.43 s | **-80%** | 6/6 |
| [timohausmann/quadtree-ts](https://github.com/timohausmann/quadtree-ts) | 105 | 5.02 s | 2.18 s | **-57%** | 6/6 |
| [contractify/add-jira-info](https://github.com/contractify/add-jira-info) | 55 | 5.67 s | 1.09 s | **-81%** | 6/6 |

Every Jest suite here runs through ts-jest, which type-checks while it tests. Vitest strips types without checking them, so part of the gain comes from that. Gate 5 proves the migration adds no type errors in any tsconfig you have, but if ts-jest was your only type check on tests, add a `tsc` step.

These are local runs on public repositories. Their maintainers aren't customers and haven't endorsed this. Your result depends on your suite. The four other repositories we calibrate on ran 39% faster, 35% faster, 9% slower and 20% slower (medians of five runs).

## Golden 5 benchmark (v1.0.8)

Five open-source repositories, converted with no API key. Every run passes all six gates, and mutation testing finds **0 behavioral differences** between Jest and Vitest.

| Repository | Gates 1–6 | Thrown-error mutants, same result | Literal mutants, same result | Gate 7 |
|---|---:|---:|---:|---|
| [kyeotic/raviger](https://github.com/kyeotic/raviger) | 6/6 | 10/10 | 2/2 | equivalent |
| [modelcontextprotocol/mcpb](https://github.com/modelcontextprotocol/mcpb) | 6/6 | 10/10 | 5/5 | equivalent |
| [zpao/qrcode.react](https://github.com/zpao/qrcode.react) | 6/6 | 10/10 | 3/3 | equivalent |
| [timolins/react-hot-toast](https://github.com/timolins/react-hot-toast) | 6/6 | 10/10 | – | equivalent |
| [neurosity/neurosity-sdk-js](https://github.com/neurosity/neurosity-sdk-js) | 6/6 | 10/10 | 5/5 | inconclusive ¹ |

- react-hot-toast passes every gate but stays a draft. Its CI workflow passes Jest's `--ci` flag to the test script, and workflows are never edited. The pull request explains the one-line fix.
- ¹ The original Jest suite catches only 1 of the 10 thrown-error mutants. Both runners agree on all 10, but agreement on so few caught faults proves little, so this result is reported as inconclusive.

These are local runs on public repositories. Their maintainers aren't customers and haven't endorsed this.

## Migrate your repo

Add a workflow to the repository you want to migrate, then run it from the Actions tab:

```yaml
name: Migrate to Vitest
on: workflow_dispatch
permissions:
  contents: write
  pull-requests: write
jobs:
  migrate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shouteck/parallel-blitz-action@v1.0.8
        with:
          license-key: ${{ secrets.PARALLEL_BLITZ_LICENSE_KEY }}
          # Optional, for one-file repairs:
          # model-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

It opens or updates a pull request. Need help with a large or unusual codebase? [Request an assisted enterprise migration](mailto:shouteckie@gmail.com?subject=Parallel%20Blitz%20Assisted%20Migration).

## Get a run

Email [shouteckie@gmail.com](mailto:shouteckie@gmail.com?subject=Migrate%20my%20repository) with your repository's package manager, Jest version and test count. No code needed. We'll tell you whether it fits, and send you the runner to use on your own machine or CI. An Anthropic key is optional.

**Fits:** single-package TypeScript repositories on Jest 29 or 30, with npm, pnpm or Yarn (node_modules), and Node 20, 22 or 24+. Anything else is refused up front, with the reason, before any model call.

**Company monorepos:** not self-serve yet. [Email us about yours](mailto:shouteckie@gmail.com?subject=Company%20monorepo).
