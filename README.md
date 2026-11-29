# kanros GitHub Action

Run [kanros](https://kanros.dev) LLM evaluations in your CI as
a single workflow step. The action ships as a Docker container, so no Rust
toolchain or local install is required on the runner.

> Marketplace listing:
> [github.com/marketplace/actions/kanros](https://github.com/marketplace/actions/kanros)

---

## Quick start

Create `.github/workflows/eval.yml` in your repository:

```yaml
name: kanros eval
on:
  pull_request:
  push:
    branches: [main]

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: kanros/kanros-action@v1
        with:
          config: kanros.yaml
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

Add a `kanros.yaml` to the root of your repo (run `kanros init` locally to
scaffold one) and you're done — every PR will execute your eval suite and
fail the check if any assertion regresses.

---

## Inputs

| Input               | Default       | Description                                                                                                                                                              |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `config`            | `kanros.yaml` | Path to the kanros configuration file (YAML, TOML, or JSON), relative to the workspace root.                                                                             |
| `format`            | `github`      | Output format. One of `json`, `jsonl`, `junit`, `sarif`, `markdown`, `github`. The `github` format emits inline `::error` / `::warning` annotations in the run log.      |
| `fail-on-error`     | `true`        | If `true`, the step exits non-zero when any cell fails an assertion. Set to `false` for advisory runs.                                                                   |
| `no-cache`          | `false`       | Disable kanros' response cache for this run (equivalent to `kanros run --no-cache`).                                                                                     |
| `max-cost`          | `''`          | USD budget cap, passed to `kanros run --max-cost` (overrides `runner.max_cost_usd`). Once spend reaches the cap, kanros stops sending requests and the run fails. Empty string disables the cap. |
| `allow-exec`        | `'false'`     | Allow local code outside the sandbox (Node.js / Python graders, `file://` grader modules, subprocess providers), like `kanros run --allow-exec`. That code runs with the job's permissions and secrets: keep it `false` on workflows that run configs from forked pull requests. The action image has no Node.js or Python. |
| `openai-api-key`    | _(empty)_     | OpenAI API key. Falls back to the `OPENAI_API_KEY` env var. **Never inline a key here** — read from a repo secret (see below).                                           |
| `anthropic-api-key` | _(empty)_     | Anthropic API key. Falls back to the `ANTHROPIC_API_KEY` env var.                                                                                                        |

---

## Outputs

| Output              | Description                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------------ |
| `pass-count`        | Number of cells that passed all assertions.                                                            |
| `fail-count`        | Number of cells that failed at least one assertion.                                                    |
| `error-count`       | Number of cells whose provider call or an assertion errored (these also fail the step).                |
| `run-id`            | UUID of the recorded run. Use with `kanros diff` or `kanros share` for follow-up analysis.             |
| `summary-json-path` | Absolute path to the JSON summary written under `$GITHUB_WORKSPACE` (default: `kanros-summary.json`).  |

The action also writes a markdown table to `$GITHUB_STEP_SUMMARY`, which
appears on the workflow run summary page in the GitHub UI without any
extra configuration.

---

## Worked examples

### (a) Basic

Run an eval suite on every push, fail the CI check on regression.

```yaml
name: eval
on: [push, pull_request]

jobs:
  kanros:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kanros/kanros-action@v1
        with:
          config: evals/kanros.yaml
          format: github
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

What this does:

- Checks out your repo.
- Pulls the `ghcr.io/kanros/kanros:v<version>` image pinned by this action release.
- Runs the eval **once** (`kanros run --config evals/kanros.yaml --format json`),
  then renders the `github` annotations from the saved JSON with
  `kanros report` — no second eval, no double spend.
- Inline annotations highlight failing cells directly on the PR.
- A markdown summary is appended to the run summary page.
- Step exits non-zero if any cell fails or errors (default `fail-on-error: true`).

### (b) Red-team scan

Schedule a nightly adversarial scan and open a GitHub Issue when probes
trigger findings. The `kanros` binary embedded in this action supports
`kanros redteam` as well as `kanros run`; pick whichever subcommand fits
your workflow by overriding `format` and adding extra steps.

```yaml
name: nightly red-team
on:
  schedule:
    - cron: '0 7 * * *'   # 07:00 UTC daily
  workflow_dispatch:

jobs:
  redteam:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - uses: actions/checkout@v4

      - id: scan
        uses: kanros/kanros-action@v1
        with:
          config: evals/redteam.yaml
          format: sarif
          fail-on-error: 'false'   # advisory; we don't want to fail the schedule
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

      - name: Upload SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: ${{ steps.scan.outputs.summary-json-path }}

      - name: Open issue on findings
        if: steps.scan.outputs.fail-count != '0'
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Red-team findings: ${{ steps.scan.outputs.fail-count }} probe(s) triggered`,
              body: `Run \`${{ steps.scan.outputs.run-id }}\` flagged adversarial outputs. See the workflow run for details.`,
              labels: ['security', 'redteam'],
            });
```

### (c) Eval gated by cost cap

Cap the per-run spend at $5 USD so a misconfigured prompt cannot burn
budget on a runaway sweep.

```yaml
name: budget-capped eval
on: pull_request

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - id: kanros
        uses: kanros/kanros-action@v1
        with:
          config: kanros.yaml
          max-cost: '5.00'
          no-cache: 'true'    # always hit the real provider for accurate billing
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}

      - name: Comment results on PR
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const pass = '${{ steps.kanros.outputs.pass-count }}';
            const fail = '${{ steps.kanros.outputs.fail-count }}';
            github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `kanros: **${pass}** passed, **${fail}** failed (run \`${{ steps.kanros.outputs.run-id }}\`)`,
            });
```

---

## Security: handling API keys

API keys are sensitive credentials and **must never be inlined in workflow
files**. Always store them as repository or organization secrets and
reference them via `${{ secrets.NAME }}`:

```yaml
env:
  OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

The action accepts keys via:

1. **Action inputs** (`openai-api-key`, `anthropic-api-key`) — only useful
   when you want different keys per step in the same job. Still reference
   them from secrets, never as plaintext.
2. **Environment variables** (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) —
   preferred. Set them at the step, job, or workflow level.

For provider keys not listed above (e.g. `MISTRAL_API_KEY`, `GROQ_API_KEY`,
`AWS_*` for Bedrock, `GOOGLE_APPLICATION_CREDENTIALS` for Vertex), set
them via `env:` directly; kanros providers read them from the environment.

The action does not log secret values; the underlying `kanros` binary
treats provider responses as untrusted input and redacts API keys from
error output.

---

## Docker image notes

Each action release pins
[`ghcr.io/kanros/kanros:v<version>`](https://github.com/orgs/kanros/packages/container/package/kanros),
published and cosign-signed with every kanros release. A few practical considerations:

- **Image caching.** GitHub-hosted runners cache the image layer between
  jobs within the same workflow run for free. Cross-run caching requires
  `setup-buildx-action` + `cache-from`/`cache-to`. For most evals the
  ~20 MB distroless image pulls in under 2 seconds, so explicit caching
  is rarely worth the complexity.
- **Version pinning.** Prefer pinning to a full version
  (`uses: kanros/kanros-action@v1.0.0`) or a commit SHA
  (`uses: kanros/kanros-action@<sha>`) for fully reproducible runs.
  The `@v1` tag is a moving target.
- **Supply-chain security.** Image attestations and SBOMs are published
  to GHCR alongside each tagged release. Verify with
  `cosign verify ghcr.io/kanros/kanros:<tag>` if your threat model
  requires it.
- **Self-hosted runners.** The action works on any runner that can pull
  from GHCR over HTTPS. ARM64 and AMD64 images are both published; the
  runner's architecture is selected automatically.

---

## Versioning

This action follows semantic versioning.

| Tag       | What it points to                                                        | When to use                                                  |
| --------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| `v1`      | Latest release on the `v1.x.y` line.                                     | Most users. Auto-receives non-breaking fixes & improvements. |
| `v1.0.0`  | Specific frozen release.                                                 | Reproducible builds; compliance environments.                |
| `<sha>`   | A specific commit on `main`.                                             | Maximum supply-chain rigour; verify the SHA out of band.     |
| `latest`  | _(not exposed)_ — refers to the Docker tag, not the action ref.          | Do not use as an action ref.                                 |

A new **major** version (`v2`) ships only when an input is **removed**,
**renamed**, or given a semantically incompatible default. Adding new
inputs, adding new outputs, or upgrading the bundled kanros binary
within the same eval-result contract is a **minor** release.

---

## Troubleshooting

- **`unauthorized: authentication required`** when pulling the image →
  the GHCR package is private; ensure your repo is in an org with read
  access, or switch to a public tag.
- **`OPENAI_API_KEY not set`** → confirm the secret exists and the
  workflow file references it under `env:` of the step (or via the
  `openai-api-key` input).
- **Step times out on first run** → the Docker layer cache is cold;
  subsequent runs in the same workflow reuse the cached image.
- **Action `run-id` is empty in outputs** → the JSON summary couldn't be
  parsed. Re-run with `format: json` and inspect
  `${{ steps.kanros.outputs.summary-json-path }}` directly.

---

## License

Proprietary, free to use, like the kanros CLI — see
[kanros.dev/license](https://kanros.dev/license/).
