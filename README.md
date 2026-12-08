[![Moov Banner Logo](https://user-images.githubusercontent.com/20115216/104214617-885b3c80-53ec-11eb-8ce0-9fc745fb5bfc.png)](https://github.com/moov-io)

Meta repository for Moov open-source projects. This repository also supplies organization-wide defaults (the [profile README](profile/README.md), [contributing guide](.github/CONTRIBUTING.md), [code of conduct](.github/CODE_OF_CONDUCT.md), [support guide](.github/SUPPORT.md), and issue and pull request templates) for `moov-io` repositories that do not define their own.

Join us in the [Moov Slack](https://slack.moov.io/) or open a GitHub issue in the project you're using.

## Contributing

We welcome contributions to this repository and to the rest of the `moov-io` organization. Please read the [contributing guide](.github/CONTRIBUTING.md) and the [code of conduct](.github/CODE_OF_CONDUCT.md) before you open a pull request.

If you need help, see the [support guide](.github/SUPPORT.md).

## Security

Report security bugs in Moov's open-source code to `security@moov.io`. See the [security policy](.github/SECURITY.md) for the full process. Do not open a public issue for a vulnerability.

## Agent instructions

Org-wide coding-agent defaults live in [`AGENTS.md`](AGENTS.md).

GitHub does **not** inject a root `AGENTS.md` from this repository into other `moov-io` projects. Coding agents (Copilot, Claude, Codex, Grok, and others) only read `AGENTS.md` from the repository they are working in.

What this repository *does* share:

| Path | Who sees it |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Canonical source. Copy or point to it from each project. |
| [`agents/moov.agent.md`](agents/moov.agent.md) | GitHub Copilot **custom agent**, available to pick in every `moov-io` repository. |
| [`.coderabbit.yaml`](.coderabbit.yaml) | Org-wide CodeRabbit review settings. CodeRabbit loads the copy in [`moov-io/coderabbit`](https://github.com/moov-io/coderabbit) for other repositories. |

To apply the defaults in another project, add a root `AGENTS.md` that links here and then lists only local commands and layout. A local `AGENTS.md` / `CLAUDE.md` always wins on conflict.

## CodeRabbit

The [CodeRabbit](https://coderabbit.ai) GitHub App is installed on every current and future `moov-io` repository. It reviews pull requests targeting the default branch (`master` or `main`). Drafts, `WIP` titles, Dependabot, and Renovate are skipped.

Org-wide review settings live in [`.coderabbit.yaml`](.coderabbit.yaml). CodeRabbit only auto-loads that file for *other* repositories when an identical copy is on the default branch of [`moov-io/coderabbit`](https://github.com/moov-io/coderabbit). Keep the two files in sync.

A repository that needs extra rules can add its own `.coderabbit.yaml` with `inheritance: true` so local `AGENTS.md` still applies:

```yaml
# yaml-language-server: $schema=https://coderabbit.ai/integrations/schema.v2.json
inheritance: true
```

Without `inheritance: true`, a local file replaces the org defaults. Comment `@coderabbitai configuration` on a pull request to see the resolved settings. Comment `@coderabbitai review` to review a draft.

## Shared workflows

Reusable GitHub Actions workflows live in [`.github/workflows/`](.github/workflows). Other `moov-io` repositories can call a reusable workflow instead of copying the job definition.

Only [`.github/workflows/zizmor.yml`](.github/workflows/zizmor.yml) is reusable (`workflow_call`). The automerge and markdown link check workflows run only in this repository.

### zizmor

[zizmor](https://docs.zizmor.sh) audits GitHub Actions workflows for security issues. Add this caller to each repo so it runs on every push and pull request. Pin the reusable workflow to a commit SHA:

```yaml
name: zizmor

on:
  push:
  pull_request:
  schedule:
    - cron: '17 6 * * 1'
  workflow_dispatch:

permissions: {}

jobs:
  zizmor:
    permissions:
      security-events: write
      contents: read
      actions: read
    uses: moov-io/.github/.github/workflows/zizmor.yml@86ab84718610b0e4093a5760ce32e6b32cdfec38
```

A [workflow template](.github/workflow-templates) is also available from the Actions tab when creating a new workflow.

Findings are uploaded to the repository's code scanning results and do not fail the job.

Callers do not pick up updates to this workflow automatically. After a change lands on `master`, update the SHA in each caller. This repository has no tags, so dependency update tools do not currently bump those pins on their own.

## Dependency updates

The target policy is that Dependabot updates GitHub Actions and Renovate updates all other dependencies, for example Go modules, Docker images and npm packages. After a repository migrates, its Renovate configuration turns off GitHub Actions version updates.

This is a rollout. Some repositories already follow that policy. Others, including `ach` and `iso8583`, still use Renovate for GitHub Actions updates and automerge.

A migrated repository has these files:

- `.github/dependabot.yml`. It checks GitHub Actions each week and puts all updates in one pull request. See [`.github/dependabot.yml`](.github/dependabot.yml) in this repository.
- `.github/workflows/dependabot-automerge.yml`. It turns on auto-merge for Dependabot pull requests that update GitHub Actions. This repository uses [`.github/workflows/automerge.yml`](.github/workflows/automerge.yml), which also covers Renovate pull requests.

Each migrated repository also needs the repository setting for auto-merge to be on. GitHub merges a pull request after the required checks pass. If the repository has no required checks, GitHub merges the pull request at once.
