# tattlr scan action

Runs [tattlr](https://github.com/kaygaaf/tattlr) in a GitHub Actions job and tells you what your coding agent actually did there.

If a workflow runs Claude Code, Codex, Gemini CLI, OpenClaw or Cursor's agent, those tools leave session logs in the runner's home folder. This action reads them after the agent is done and flags things like reading secrets, `curl | sh`, force pushes, sending env vars to a webhook, or editing its own config. You get the rap sheet in the job summary, a SARIF file for code scanning, and a failed step if you want one.

The scan output goes into the GitHub Actions log and, by default, the job summary. `summary: false` turns off the summary, but the log still includes scan output. The SARIF file stays on the runner unless you set `upload-sarif: true`, which sends it to your repo's code scanning.

## Usage

Put it after the step that runs your agent, in the same job:

```yaml
name: agent

on: workflow_dispatch

jobs:
  agent:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false

      # Your agent step goes here, for example anthropics/claude-code-action
      # or a plain `codex exec` / `gemini -p` run.

      - uses: kaygaaf/tattlr-action@v1
        if: always()           # also check runs where the agent step failed
        with:
          fail-on: high
```

A job summary looks like this:

> ## tattlr rap sheet
>
> 1 session, 8 tool calls, 5 flagged calls, Oct 22 2026.
>
> | Agent | Sessions | Calls | Flagged | Crit | High | Med | Low | Score | Verdict |
> |---|--:|--:|--:|--:|--:|--:|--:|--:|---|
> | codex | 1 | 8 | 5 | 1 | 4 | 4 | 0 | 69 | menace |

followed by the top offenses and the worst moments with the exact commands, secrets masked.

## Check workflows before an agent runs

`workflows: true` reads the YAML in `.github/workflows` without running an agent or opening session logs. For example, it flags an issue labeler that passes anyone's issue title straight into a prompt. This mode is on `main`, not `@v1`.

```yaml
name: Check agent workflows
on: pull_request
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: kaygaaf/tattlr-action@d58633cbe808e1e9b9cce2c43cbd6aaff4ad8787
        with:
          workflows: true
          version: v0.4.0
          fail-on: high
```

On `main`, `workflows` accepts `true` and `false` in any letter case. Other values stop the action before it reads any logs. For the pinned example above, use lowercase `true`.

`since`, `agent` and `project` only filter session logs. To check a checkout in a subdirectory, set `path` to that directory.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `version` | `latest` | tattlr version to install, like `0.2.0`. Needs 0.2.0 or newer. |
| `workflows` | `false` | Check workflow files instead of session logs. Requires tattlr 0.4.0 or newer. |
| `path` | runner home or `.` | Agent home for session scans, repository root for workflow checks. |
| `since` | | Only activity after this: `2h`, `1d`, `2026-10-01`. |
| `agent` | | Only these agents, comma separated: `claude`, `codex`, `gemini`, `openclaw`, `cursor`. |
| `project` | | Only sessions whose project path contains this. |
| `fail-on` | | Fail the step at this severity or worse: `low`, `medium`, `high`, `critical`. Empty never fails. |
| `format` | `text` | What goes to the job log: `text`, `json`, `sarif` or `markdown`. |
| `summary` | `true` | Write the rap sheet to the job summary. |
| `sarif-file` | `tattlr.sarif` in a new directory under `$RUNNER_TEMP` on `main` | Set a path to choose where the report goes. |
| `upload-sarif` | `false` | Send the SARIF report to code scanning. Needs `security-events: write`. |
| `category` | `tattlr` | Code scanning category, for repos with more than one tattlr run. |

## Outputs

If you run two scans in one job, use each step's `sarif-file` output to read its report, for example `${{ steps.first.outputs.sarif-file }}` for a step with `id: first`. On `@v1` both scans write to `$RUNNER_TEMP/tattlr.sarif` by default, so set a different `sarif-file` for each scan to keep both reports.

On `main`, a scan that hits `fail-on` still sets the outputs below and runs the summary and SARIF upload steps you enabled. The action then fails. With `@v1`, the scan stops before it sets those scan outputs.

| Output | What it is |
|---|---|
| `findings` | Number of findings. |
| `exit-code` | tattlr's exit code. `1` means something hit `fail-on`. |
| `sarif-file` | Path to the SARIF report. |
| `version` | The tattlr version that ran. |

## How it installs tattlr

It downloads the release archive for the runner's OS and CPU from [the tattlr releases](https://github.com/kaygaaf/tattlr/releases), checks its sha256 against `checksums.txt` from the same release, and stops if they don't match. Linux, macOS and Windows runners work, x64 and arm64. Pin `version` if you want the same binary every run.

## Notes

- For session scans, run the agent in the same job, since each job gets a fresh runner.
- Findings for files inside your checkout link to that file in code scanning. Everything else (a read of `~/.aws/credentials`, say) points at the agent's session log.
- On your own machine you can do a lot more with tattlr, like block these calls live. See the [tattlr README](https://github.com/kaygaaf/tattlr).

## Support

If this caught something nasty, you can buy me a coffee at [ko-fi.com/kayorama](https://ko-fi.com/kayorama).

## License

MIT
