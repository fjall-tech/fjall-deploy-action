# Fjall Deploy Action

A GitHub Action to deploy, destroy, or build [Fjall](https://fjall.io) applications on AWS.

This is a thin shim onto `fjall ci run` — it installs the CLI and delegates. The CLI owns command and flag validation, so an invalid combination (for example `mode` with `command: destroy`) fails with a directional error from `fjall` rather than being silently dropped.

A tier `target` (`organisation`, `platform`, or `account`) runs the tier's own command, such as `fjall org deploy` or `fjall platform deploy`, and accepts only the flags that tier honours (`force`, `verbose`, for `organisation` `no-cascade`, on a deploy `remediate` and `destruction-consent-digest`, and on a destroy, from fjall 45, `if-exists`). From fjall 39.0.12, an `account` or `platform` destroy is refused, because it destroyed every stack in the organisation, and from fjall 40 it removes only that tier's stack. Any app property, or one only an app deploy reads, paired with a tier target is refused at the plugin boundary rather than silently dropped. A `platform` or `account` deploy takes the consent pair from fjall 41, and fjall 40 refuses it there as an unknown option.

From fjall 45, an `account` or `platform` destroy also fails, before it changes anything, when the stack holds the role this job signs in as. That's so in the main Region of an account that wasn't connected with the Quick Create link. Deleting that role would end the job's own access part way. An administrator of the account runs the destroy with AWS keys for another role there.

## Quick Start

```yaml
name: Deploy
on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v4

      - uses: fjall-tech/fjall-deploy-action@v36
        with:
          target: my-app
          deploy-target: production-use1
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

The deploy token is also the deploy's AWS credential (Option 1 under [Authentication](#authentication)), so the job exports no AWS keys.

If the deploy job sets `timeout-minutes`, make it 360, the timeout `fjall ci setup` writes, GitHub's default, and the most a job on a GitHub-hosted runner may run: from fjall 40, a deploy waits out each database engine upgrade, which AWS has held for up to three hours. When a plan's upgrades could wait longer than 360 minutes, the plan warns before anything is upgraded (`database-engine-ci-job-limit`). Fjall cannot read the job's own `timeout-minutes`, so it reads 360 on a GitHub-hosted and a self-hosted runner alike. As of 2026-10-11 that has two costs: a lower `timeout-minutes` goes unwarned, and a job on a self-hosted runner that raised its `timeout-minutes` above 360 is still warned, and cannot silence the warning. A job stopped mid-upgrade leaves the upgrade running in RDS, and re-running the deploy waits for it and resumes.

## Runner Architecture

Fjall builds ECS images for `linux/arm64`, the platform its tasks run on, and a container Lambda's image for its `architecture`. Run the job on a runner of the architecture those images build for: `ubuntu-24.04-arm` on GitHub-hosted runners, which `fjall ci setup` writes from fjall 40. From fjall 40 it writes `ubuntu-24.04` only when the manifest a synth left in the app's `cdk.out` lists only x86_64 images. It stays on `ubuntu-24.04-arm` otherwise. When `cdk.out` holds no current list, a warning names the commands that write one and the rerun, and when the app builds both, a warning names each x86_64 Lambda. Fjall 39's `ci setup` writes `ubuntu-latest`, so in a workflow it generated for an app that builds arm64 images, change `runs-on` by hand.

On an x86 runner such as `ubuntu-latest`, an arm64 image's `RUN` steps can run only under emulation, which the action does not register. The default BuildKit image behind Fjall's `fjall` builder ships one (`buildkit-qemu-aarch64`, checked on BuildKit 0.33.1), and BuildKit documents that most builds need no manual QEMU setup. BuildKit also documents emulation as much slower than a native build, and advises against it for compiling. A `RUN` step can still fail when its container mixes binaries for several architectures. BuildKit's documented cure is to register QEMU on the host, which `docker/setup-qemu-action` does.

## Authentication

Two credentials are involved: a Fjall deploy token (`FJALL_API_KEY`) and AWS credentials.

### Fjall API Key

The CLI authenticates to Fjall via `FJALL_API_KEY` — an app-scoped `fjall_dk_` deploy token used to record the deployment, hold the app's deploy slot, and read organisation config. A deploy token is minted only in a signed in browser session of an owner or admin. From a checkout of the repository, run `fjall ci token create --app <app> --target <target>` (CLI 40.0.1 or later). You approve its request in your own browser session, because only the person whose Fjall credential opened a request can approve it. Then the command stores the token as the `FJALL_API_KEY` repository secret itself, through `gh`. Or mint one on **Settings → CI/CD Tokens** in the [Fjall dashboard](https://fjall.io), the page whose URL `fjall ci setup` prints. Tokens expire after at most 90 days. To rotate, run the command again, or re-mint from the same page and update the secret. Then revoke the old token with `fjall ci token revoke <id>`, because it goes on working until it expires. If you keep the token in environments, rotate it as [Keep the deploy token to `main`](#keep-the-deploy-token-to-main) says, because the command without `--print` stores it as a repository secret.

With CLI 41.0.0 or later, the step Warn of the key's expiry raises a warning on the job after the `fjall` command, whatever its result, for a token inside its last 14 days, one whose expiry the CLI couldn't read, and one the web app refused at sign in, as it refuses an expired token. A run that stops before the web app judges its token writes no notice, so the step logs no verdict rather than a pass. A tier target reads no notice. The step never changes the action's result.

Store the token as a repository secret named `FJALL_API_KEY` (`gh secret set FJALL_API_KEY`) and pass it in the step's `env:` block as in the Quick Start. Anybody who can push a branch can use a repository secret, so where your plan has environments, [keep it to `main`](#keep-the-deploy-token-to-main) instead. The token takes precedence over any credentials stored on the runner (`~/.fjall/auth.json`).

GitHub hands that env to every step of the action. Every step but Run Fjall takes the token and any AWS keys out of it. Check inputs, Setup Node.js, Warn of the key's expiry and Summarise image builds blank them in their `env:`, and Install Fjall CLI unsets them before it installs the CLI, which runs no package's install scripts. Run Fjall takes the token out of its own environment too, and hands it to the `fjall` command. That command runs your project's own code. Through fjall 44, that code is handed the token. From fjall 45 it isn't, but that isn't a wall between your build and `fjall`. So run this action only on code you've reviewed, and give the token no more access than the deploy needs. When the job grants `id-token: write`, the runner also sets GitHub's OIDC request token in every step, after the step's `env:`. Install Fjall CLI, Warn of the key's expiry and Summarise image builds remove it, while Check inputs, which runs no command but `mktemp`, and Setup Node.js keep it. The runner also gives the commit-pinned `actions/setup-node` step its own runtime token.

### AWS Credentials

The CLI resolves AWS credentials in a fixed order and **the first match wins**:

1. `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` in the step's environment
2. A Fjall-minted session, exchanged from your deploy token

Pick one path. With `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in the
step's environment the CLI uses them and never reaches the Fjall mint. With
fjall 39, an application deploy or destroy then runs in whatever account they
belong to, whatever target `deploy-target` or `environment` picks. A deploy runs
in `AWS_REGION` (else `AWS_DEFAULT_REGION`, else `us-east-2`) unless `region` is
set, and a destroy runs there even when it is. A tier step doesn't check the
keys first either. An account deploy deploys in their account. It refuses only
when that account is the one registered with Fjall as the organisation's
management or platform account, or when Fjall's list of accounts can't be read.
An organisation destroy records its start and reads AWS Organizations in their
account, creating an organisation there if it has none, before it checks the
account. An organisation deploy goes further before that check. It sets up the
organisation in their account, creating member accounts and organisational
units, and registers those accounts with Fjall. A platform deploy refuses keys
for another account, but only after it has recorded its start. From fjall 40,
the CLI first confirms they belong to the account the step acts on. If they
don't, fjall 40 refuses the step before it records or changes anything, and
names both accounts and the variables to unset. If they do, fjall 40 runs an
application step in the target's own region unless `region` is set. Running
`aws-actions/configure-aws-credentials` in a job meant to deploy through the
Fjall mint is the usual way to get this wrong.

#### Option 1: Fjall OIDC (recommended — no AWS setup)

Set `FJALL_API_KEY` and export no AWS credentials. The CLI exchanges your
deploy token with the Fjall API for a short-lived, Fjall-signed web-identity
token, then calls `sts:AssumeRoleWithWebIdentity` against the
`FjallDeploy<orgId>` role Fjall created when you connected your AWS account.
The deploy token _is_ the pipeline's AWS credential.

You need no IAM OIDC provider of your own, no deploy role, no AWS secrets, and
**no `id-token: write` permission** — the identity is minted by Fjall, not by
GitHub.

The session this path mints lasts one hour. From fjall 40, the CLI renews it
through the deploy token before it expires, so a deploy can run past the hour.
Fjall 39 and earlier renew no session on any path, so with them a deploy that
runs longer than an hour fails part-way on this path too.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v4

      - uses: fjall-tech/fjall-deploy-action@v36
        with:
          target: my-app
          deploy-target: production-use1
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

Every CI deploy token carries the `deploy:oidc:mint` scope in its base set, so
there is nothing extra to grant.

#### Option 2: AWS OIDC

Use GitHub's OIDC provider with `aws-actions/configure-aws-credentials` for
keyless authentication against a role you create and maintain. `id-token: write`
is required here, and the Fjall mint is not used:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/deploy
          aws-region: us-east-1

      - uses: fjall-tech/fjall-deploy-action@v36
        with:
          target: my-app
          deploy-target: production-use1
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

The CLI cannot renew a session it reads from the environment, so a deploy that
runs longer than the role session (one that upgrades database engines, for
example) fails when the session expires.

#### Option 3: Static IAM credentials

Pass long-lived keys as environment variables from GitHub Secrets. Least
preferred — these do not expire on their own:

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
    AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
    AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    AWS_REGION: us-east-1
```

The CLI cannot renew keys it reads from the environment, so when you pass
temporary session keys here instead (with `AWS_SESSION_TOKEN`), a deploy that
runs longer than their session (one that upgrades database engines, for
example) fails when they expire.

## Inputs

| Input                        | Required | Default       | Applies to         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------------- | -------- | ------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `command`                    | no       | `deploy`      | —                  | `deploy`, `destroy`, or `build`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `target`                     | **yes**  | —             | all                | Application name, or one of the tiers `organisation`, `platform` and `account`. App targets run the app, and tier targets run the tier's own command (`fjall org\|platform\|account deploy\|destroy`). From fjall 39.0.12 an `account` or `platform` destroy is refused, and from fjall 40 it removes only that tier's stack. `build` runs on app targets only                                                                                                                                                                                                                                                                                                             |
| `service`                    | no       | `-`           | deploy, build      | One service, from fjall 40 by its whole name, ignoring case. Fjall 39 also selects every service whose name ends with it. A deploy narrows to it only with `mode: deploy-only` or `image-tag`. Fjall 40 refuses it on any other deploy, and fjall 39 leaves it unread                                                                                                                                                                                                                                                                                                                                                                                                      |
| `mode`                       | no       | `full`        | deploy             | `full`, `infra-only`, or `deploy-only`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `environment`                | no       | `-`           | deploy             | Target environment (maps to the `-e` flag)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `deploy-target`              | no       | `-`           | app targets        | Deploy to a specific `fjall target list` target, e.g. `production-use1`; maps to `--target` (the credential where), distinct from `environment`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `verbose`                    | no       | `false`       | all                | Enable verbose output                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `skip-build`                 | no       | `false`       | deploy             | Skip a static-site or OpenNext build command when its output is already built; never skips a Docker build                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `no-cascade`                 | no       | `false`       | org deploy/destroy | Skip the platform/account cascade around an `organisation` deploy or destroy (rejected for any other target)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `region`                     | no       | `-`           | deploy             | Deploy to a specific region within the target's account                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `image-tag`                  | no       | `-`           | deploy             | Roll the app's services and container image functions to images already in the app's ECR repository, with no build and no template change. Takes precedence over `mode`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `plan`                       | no       | `false`       | deploy             | Compute and print the change plan, then stop before any mutation; not with `mode: deploy-only` or `image-tag`, which change no template                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `require-approval`           | no       | `false`       | deploy             | Engage the approval gate: refuse to mutate unless approved via `auto-approve` or `approval-token`; not with `mode: deploy-only` or `image-tag`, which change no template                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `auto-approve`               | no       | `false`       | deploy             | Approve the computed plan without prompting (use with `require-approval`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `approval-token`             | no       | `-`           | deploy             | Resume an approved plan from a prior `plan` run (digest re-verified before applying); not with `mode: deploy-only` or `image-tag`, which change no template                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `build-args`                 | no       | `-`           | deploy, build      | Newline-separated `KEY=VALUE` pairs, each passed via `--build-arg`. Never put a secret here. The job log shows what you write, as [What the job log shows](#what-the-job-log-shows) says                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `build-secrets`              | no       | `-`           | deploy, build      | Newline-separated `id=ID,ssm=PATH` (or `secretsManager=NAME` \| `env=VAR`) tokens (`--build-secret`). Name where the secret is kept, never its value. The job log shows what you write                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `remediate`                  | no       | `-`           | deploy             | A consent to each destructive change a withheld deploy names, as newline-separated `<name>=<verb>` pairs copied from the `--remediate` flags of its rerun hint. See [Exit Codes](#exit-codes)                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `destruction-consent-digest` | no       | `-`           | deploy             | Required with `remediate`. The `ticket digest:` value the withheld deploy printed, so the consents apply only while its destructive changes are unchanged                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `force`                      | no       | `false`       | deploy, destroy    | Deploy: deploy every stack, including those with no detected changes (CloudFormation leaves an unchanged stack as it is). Destroy: bypass the busy-stack guard and destroy while the target's stacks are mid-operation. App destroys skip destruction confirmation in CI regardless; a tier destroy still needs force to pass its non-interactive confirmation                                                                                                                                                                                                                                                                                                             |
| `force-untracked`            | no       | `false`       | deploy             | From fjall 42, and never with a tier target. Deploy even when fjall.io can't record the release, and exit 0. The job's log still says the deploy went ahead untracked, as it starts and again at its end, so `fjall rollback` can't return to it. Without it, an untracked deploy of an app that builds a container image stops before its build. An untracked `image-tag` deploy stops before it rolls anything, and from fjall 45 every untracked `mode: deploy-only` deploy stops too. Any other untracked deploy exits 5 and fails the step. It passes only a tracked deploy policy fjall.io confirms is optional, never an organisation that requires tracked deploys |
| `if-exists`                  | no       | `false`       | destroy            | An application takes it from fjall 44.1, and a tier target from fjall 45. Say that the target may already be gone, as in a clean up job. From fjall 45, a destroy that finds no stack fails without it, and still fails with it when a stack is in another Region your organisation uses or one of those Regions couldn't be read                                                                                                                                                                                                                                                                                                                                          |
| `expect-account`             | no       | `not-checked` | destroy            | From fjall 45.1, and never with a tier target. The 12 digit AWS account number the app has to be in, in quotes. The destroy is refused, before anything is deleted, when the target is in any other account. An empty value stops the action before anything is changed, and so does a `-`, which isn't accepted here, so check that the variable it comes from resolves. To go without the check, leave the input out, and the log says that no account was checked. Never set `not-checked` by hand                                                                                                                                                                      |
| `cli-version`                | no       | `45`          | —                  | Pin the published `fjall` CLI version. Defaults to this action's compatible major (floats across `45`.x, never crossing into the next major); `auto` derives the major from the app's pinned `@fjall/components-infrastructure`; `latest` installs the release npm's `latest` tag names                                                                                                                                                                                                                                                                                                                                                                                    |
| `working-directory`          | no       | `.`           | —                  | Folder that holds the project's `fjall/` folder, relative to the repository's checkout. `fjall` runs there                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `build-record`               | no       | `true`        | deploy, build      | Keep BuildKit's record of the run's image builds for a later step to upload. It holds every build arg value, each Dockerfile's whole source and each build step's log, unmasked, so read [Keeping the build record](#keeping-the-build-record) before you upload it. Needs buildx 0.23.0 or later. A destroy and a tier target keep no record                                                                                                                                                                                                                                                                                                                              |

Boolean inputs take `true` or `false`. Leave one out for its default, which is `false` for every one but `build-record`. Any other value stops the action at its first step, Check inputs, before Node or the CLI is installed, with an error naming the input: `'yes'`, `'True'`, `1`, `yes`, `no`, `on`, `off`, a padded value, or an expression that resolves to anything else.

An input of any kind given an empty value stops the action the same way. The action cannot tell an expression that came out empty (`image-tag: ${{ env.ROLLBACK_TAG }}` with the variable unset) from a value left blank on purpose, and reading it as the input left out would turn that rollback into a build and deploy. Leave the input out, give it a value, or, for an input without a default of its own, pass `-`, which means none. Those inputs are `service`, `environment`, `deploy-target`, `region`, `image-tag`, `approval-token`, `build-args`, `build-secrets`, `remediate` and `destruction-consent-digest`, which default to it. Every other input refuses `-`, `cli-version` and `working-directory` included. Pass `approval-token` the plan's output as it is, never with a `|| '-'` ending: a plan cancelled before it finished leaves the output empty, and the empty value stops the apply step. Handed `-`, the step runs with no token and could deploy with no reviewed plan, unless it sets `require-approval: true` without `auto-approve: true`. Never give `expect-account` that ending either. It refuses `-`, because a check that turned itself off when a variable was unset would be worse than none. A release of this action from before it took `expect-account` ignores it and checks no account, so don't pin one. The check is on only when the `fjall` command in the job's log has `--expect-account` in it. To pass an optional value to any other of those inputs in one step, end the expression with `|| '-'`:

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    image-tag: ${{ inputs.image-tag || '-' }}
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

The same ending closes a conditional value: `${{ <condition> && '<value>' || '-' }}`.

A plan and the approval gate cover a full or `infra-only` deploy. `mode: deploy-only` and `image-tag` change no template, so they have no plan, and a run of either with `plan`, `require-approval` or `approval-token` is refused before anything is deployed. Through CLI 39.0.8 such a run went ahead without either.

### What the job log shows

GitHub prints the inputs you give a step in the job log before the action starts, and the action can't stop it. GitHub hides only a value it knows as a secret, such as one you pass as `${{ secrets.NAME }}`. So write nothing in `build-args` or `build-secrets` that a reader of the log shouldn't see. Give a build its secrets with `build-secrets`, which names where each one is kept.

The `fjall` command the action prints shows a build arg's name and no value, or only its place in the list when its value is empty or it has no plain name. It shows no `build-secrets` line and no approval token. An approval token that you pass to a later step shows in that step's inputs. It works only for the plan it came from, and for 15 minutes.

## Outputs

| Output              | Description                                                                                                                                                                                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `result`            | `success`, `plan-pending` (exit code 2 — see below), `withheld` (exit code 4 on a deploy, from v32), `untracked` (exit code 5 on a deploy, from fjall 42), `not-fully-deployed` (exit code 6 on an organisation deploy, from fjall 45), or `failure`, which a run whose earlier step failed reports too |
| `duration`          | Command duration in seconds                                                                                                                                                                                                                                                                             |
| `approval-token`    | Token emitted by a `plan` run with pending changes; feed back via the `approval-token` input within 15 minutes                                                                                                                                                                                          |
| `build-record-path` | Path of the `.dockerbuild` record a run with `build-record: true` kept, for a later step to upload. Empty when none was kept                                                                                                                                                                            |

## Exit Codes

| Code | Meaning                                                                                                                                                                                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`  | Success (for `plan`: no changes detected)                                                                                                                                                                                       |
| `1`  | Error                                                                                                                                                                                                                           |
| `2`  | Stopped, failing the step: a plan with changes pending approval, one refused at the approval gate, or a run cancelled before it completed, which can follow a partial change. `approval-token` is set only for a pending change |
| `4`  | A deploy the CLI withheld, most often at its destruction consent until a destructive change is consented                                                                                                                        |
| `5`  | From fjall 42. The deploy changed the app, but fjall.io recorded no release for it, so `fjall rollback` can't return to it. `force-untracked` accepts an untracked deploy and exits 0                                           |
| `6`  | From fjall 45. An organisation deploy where nothing failed, but that left an account short of what it was asked to apply                                                                                                        |

The action propagates exit code 2, so a `plan` step with pending changes fails the job unless you set `continue-on-error: true` and branch on the `result` output.

Exit code 4 means the CLI withheld the deploy, most often at its destruction consent until a destructive change is consented. The log says why the deploy stopped, and what applied before the stop, if anything did. A destroy that exits 4 sets `failure` on every major, with no warning.

Exit code 5, from fjall 42, means the deploy went ahead, but fjall.io recorded no release for it, so `fjall rollback` can't return to it. It sets `result` to `untracked` and still fails the step, so a workflow that branches on `failure` to catch a deploy that didn't succeed should read `untracked` as well. The `force-untracked` input accepts an untracked deploy and exits 0.

Exit code 6, from fjall 45, means nothing failed, but the organisation isn't fully deployed. The log names each account the deploy left, why, and what to do next. It sets `result` to `not-fully-deployed` and still fails the step, so a workflow that branches on `failure` to catch a deploy that didn't succeed should read `not-fully-deployed` as well.

On v31 a deploy's exit code 4 sets `result` to `failure` and raises a warning naming the `remediate` and `destruction-consent-digest` inputs that consent. If the log prints a rerun hint, run again with `remediate` listing each `<name>=<verb>` the hint names and `destruction-consent-digest` set to the ticket's `ticket digest:` value. If it asks for a config change, make it in your own repository and commit it, since the job's checkout is discarded. A Node that fails to start with its own exit 4 raises the same warning and sets the same `result`.

On every run and every major, v31 included, the action hands the CLI `FJALL_CI_WITHHELD_FILE` in place of any the calling step exports. It names a file in a directory the action makes for each run and removes after it. CLI 41.0.0 or later writes a record there when it withholds a deploy, saying why. Action v32, published with fjall 41.0.0, reads it. Beside that record v32 sets `result` to `withheld` and raises the warning the record calls for.

- A destruction stop whose rerun hint names consents asks you to run again with `remediate` and `destruction-consent-digest`, as above.
- A destruction stop the CLI can't carry out yet names neither input.
- A stop at a pin remediation applied nothing. If the log asks for a config change, make it in your own repository and commit it.
- An exit code 4 no handler named points at the log.

A deploy's exit code 4 with no record, from a Node that fails to start or a CLI before 41.0.0, sets `failure` on v32 and raises no warning, and the log says why.

A cancelled run that ended on a failure the cancel didn't cause, such as a call AWS refused or a database a destroy left, sets `result` to `failure` and exits 1.

## Verifying a Deploy

The `result` output answers "did the step succeed". To confirm what actually shipped, the CLI's read commands work anywhere the same `FJALL_API_KEY` is available (including a follow-up step):

- `fjall deployments list` — your organisation's active and recent deployments: who triggered each, from where, and its current state
- `fjall releases <app>` — the app's recorded releases with their image tags: what is live now, and what a rollback can target
- `fjall status <app>` — the deployed infrastructure's current health

## Build summary

After the `fjall` command ends, the action's last step, Summarise image builds, writes one table of the run's image builds to the job's summary page. It runs whether the command passed, failed or stopped at `plan-pending`. It reads the build history of Fjall's `fjall` builder rather than anything the CLI prints, so it works with fjall 39 and 40. It never changes the action's result or exit code, and it adds at most about 30 seconds. A destroy skips it, and a run that built no image, such as a tier deploy or an `image-tag` roll, writes no table. The table needs buildx 0.21.0 or later on the runner.

Each row is one image, named `image 1`, `image 2` and so on in build order, with the platform it was built for in brackets, such as `image 1 (linux/arm64)`. The table shows the first 20 images and counts the rest. It names no service, Dockerfile, build stage or instruction, because those are text the app's authors wrote, and the action has no way to mask a secret inside them. Match a row to a service by build order, or by the CLI's log above it.

| Column        | What it shows                                                                                                                                                                                                     |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Image         | `image N`, in build order, with the image's platform                                                                                                                                                              |
| Built         | `native` when the image's platform is the runner's own, `emulated on <platform>` when the runner built it under QEMU on a host of the platform named, and `unknown` when the step couldn't tell                   |
| Total         | The whole build, as BuildKit timed it. It ends `, failed` for a build that failed and `, cancelled` for one that stopped before it finished, and reads `running` for one still running when the step read it      |
| Context       | Loading the build context, with how much was sent                                                                                                                                                                 |
| Cache lookup  | Looking up the registry cache, with what the lookup found, which is `found`, `none found` (a first build, or a cache nobody has written yet), `refused`, `failed`, or `not finished` when the build stopped first |
| Cache pull    | Pulling and unpacking the layers of the steps the cache answered                                                                                                                                                  |
| Rebuilt steps | Running the steps the cache didn't answer                                                                                                                                                                         |
| Cached        | The share of the Dockerfile's steps the cache answered, leaving out `FROM`, with a count of any step that failed or never finished                                                                                |
| Image push    | Pushing the image to its repository                                                                                                                                                                               |
| Cache export  | Writing the registry cache, with how many layers it wrote                                                                                                                                                         |

Each phase is a window on BuildKit's clock, and BuildKit runs work in parallel, so the windows overlap and can add up to more than Total. Cache pull is an upper bound, because a cached step's window holds time it spent waiting as well as pulling.

Under the table, each image lists its 3 slowest rebuilt steps of at least 1 second, and the first step the cache missed, which broke the cache for every step after it in its stage. A step reads `[n/m] KEYWORD`, such as `[4/9] RUN`, without its instruction, because BuildKit puts build arg values into a `RUN` step's name.

Notes follow the steps. An image built for a platform other than the runner's own was built under emulation, and its note names the runner that builds it natively, `ubuntu-24.04-arm` for `linux/arm64` and `ubuntu-24.04` for `linux/amd64` (see [Runner Architecture](#runner-architecture)). Each image also gets a `docker buildx history logs --builder fjall <ref>` command, which prints that build's whole BuildKit log from a later step of the same job. The job log carries the same commands, and one line saying where the table went.

### Keeping the build record

By default, with buildx 0.23.0 or later, the step also exports BuildKit's record of the run's image builds to one `.dockerbuild` file on the runner, and the `build-record-path` output gives its path. Docker Desktop 4.31 or later opens the file in its Builds view, with each step's timing and log, through Import builds or `docker buildx history import --file <file>`. The action uploads nothing itself, so add an `actions/upload-artifact` step after it, as below. Its `if:` uploads the record after a failed deploy too, and skips the upload when no record was kept.

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  id: deploy
  with:
    target: my-app
    deploy-target: production-use1
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}

- uses: actions/upload-artifact@v7
  if: ${{ !cancelled() && steps.deploy.outputs.build-record-path != '' }}
  with:
    name: fjall-build-record
    path: ${{ steps.deploy.outputs.build-record-path }}
    retention-days: 7
```

`actions/upload-artifact` v6 and later run on Node 24 and need Actions Runner 2.327.1 or later. On an older self hosted runner use v4, and on GitHub Enterprise Server use the release the `actions/upload-artifact` README names for it, which was v3.2.2 on 12 November 2026.

The record holds all of this unmasked. It holds every build arg value, in its `BuildArgs` and inside the names of `RUN` steps. It holds each Dockerfile's whole source, every instruction as written and as run, with the environment each `RUN` step saw, the image's configuration and each build step's log. It also names the absolute paths of the build context and the Dockerfile on the runner. Anyone with read access to the repository can download an uploaded artifact, and on a public repository that's anyone signed in to GitHub. So pass a secret through `build-secrets`, never `build-args`, keep `retention-days` short, and upload the record only where every reader may see what the builds used. Set `build-record: false` to keep no record at all. On a repository GitHub doesn't report as private, the step prints a warning when the record is on. A tier target and a destroy keep no record whatever `build-record` says, because neither builds an image.

## Serialising Deploys

Fjall serialises deployments that touch the same infrastructure (the deploy slot): an application's deploys queue behind an in-flight deploy of the same application, of its account's infrastructure, or of the organisation, while unrelated applications deploy in parallel. Give every workflow that deploys the same app a shared concurrency group — the same shape `fjall ci setup` scaffolds — so overlapping runs queue instead of contending for the slot:

```yaml
concurrency:
  group: fjall-deploy-my-app
  cancel-in-progress: false
```

Keep `cancel-in-progress: false`: cancelling a deploy mid-run can interrupt an in-flight CloudFormation update.

## Deploy Modes

One action runs every kind of deploy, and its inputs choose which. Each row links to a worked example.

| Deploy                                                   | Inputs                                               | What it does                                                                                                                               | On a fresh runner                                                                                                                                                                       |
| -------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Full](#full-deploy-default)                             | Leave `mode` out, or `mode: full`                    | Deploys the app's stacks, and builds and rolls the checkout's images                                                                       | Runs                                                                                                                                                                                    |
| [Infrastructure only](#infrastructure-only)              | `mode: infra-only`                                   | Deploys the app's stacks, and builds and rolls the checkout's images only when the Compute stack deploys                                   | Runs, unless a static site or OpenNext app has no built output                                                                                                                          |
| [Code only](#code-only)                                  | `mode: deploy-only`                                  | Builds the app's images and rolls its services and container image functions to them, with no template change                              | From fjall 43, runs when nothing but code has changed since the last full or infrastructure only deploy. Through fjall 42, refused, unless a step earlier in the job wrote the assembly |
| [An image already built](#roll-back-to-a-previous-image) | `image-tag`                                          | Rolls the app's services and container image functions to images already in the app's ECR repository, with no build and no template change | Runs, unless the roll reaches a container image function, which needs the assembly                                                                                                      |
| [One service](#deploy-specific-service)                  | `service`, beside `image-tag` or `mode: deploy-only` | Narrows an `image-tag` roll or a code only deploy to that service                                                                          | As the row it narrows                                                                                                                                                                   |

Leave `mode` out when you set `image-tag`. The roll takes precedence over any `mode`, so `mode: infra-only` beside it deploys no infrastructure.

### Database Migrations

**If anybody has put this app's database back to an earlier time, made a restored copy of it, or undone a migration, by hand or with a tool, don't deploy or roll back yet.** Each can run a migration again, and change or delete your data. Pause this pipeline and anything else that deploys the app, take a snapshot of that database, and [check which migrations would run](https://docs.fjall.io/cli/releases#rollback-and-migrations). If one you don't want is waiting, we know no steps we trust yet for deploying. If you'd like help, email support@fjall.io.

**If anything since the app's last successful full deploy to the same account and region adds or edits a database migration, run a full deploy.** That includes an earlier commit whose deploy failed or never ran, because an image holds every commit before it. A full deploy to staging doesn't count for production. A code only deploy or an `image-tag` roll can put the new code live without running the migration.

**An `image-tag` roll can run database migrations, and rolling back runs the older version's.** Newer migrations stay applied, so the older code then runs against the newer database, and some migration tools fail there. What runs depends on `migrations.mode` in your `infrastructure.ts`.

- **Not set, or `init-container`.** Each new task runs the migrations of the image you roll to before the app starts.
- **`lifecycle-hook` or `post-deploy`.** From fjall 45, the roll runs the migration step of the image you roll to. Before that, it ran the step of the version you were leaving. With `post-deploy`, the step runs once the new code is live. If the migration fails, ECS should put the service back on the version it was running, unless your `infrastructure.ts` turns that off with `circuitBreaker`.

If `migrations.image` names an image outside the app's own repository, the roll runs that image's migrations instead. If you aren't sure which of these your app has, run a full deploy.

### Full Deploy (default)

Deploys infrastructure and application code:

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Infrastructure Only

Deploys the stacks that changed, or every stack with `force`, and builds and rolls the checkout's images only when the Compute stack is among them. It never runs a static site's or OpenNext build command. Where the checkout holds no built output, as on a fresh runner, it refuses such an app, so deploy that app in full.

**To release the code as well, use one [full deploy](#full-deploy-default) in place of this.** If you do run this one, make the app's next deploy to that account and region a full one. A code only deploy or an `image-tag` roll after it can put new code live without its database migration, even when the migration came in an earlier commit.

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    mode: infra-only
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Code Only

Builds the app's images and rolls its services and container image functions to them. It changes no template and can put new code live without its database migration, so **check first that you don't [need a full deploy](#database-migrations).**

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    mode: deploy-only
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

From fjall 45, a code only deploy first installs what `fjall/<app>/package.json` declares, if it's missing, as a full deploy does. Then it synthesises the app itself and compares every stack with the one CloudFormation holds. Fjall 43 and 44 synthesise and compare only on a runner with no assembly in `fjall/<app>/cdk.out`. Where a step earlier in the same job wrote one, a code only deploy through fjall 44 rolls from it and compares nothing. The new code can then go live without a migration, setting or permission it needs. So through fjall 44, run a full deploy there instead.

A deploy that compares refuses before it builds an image in either of these cases.

- **A stack differs, or Fjall can't read it.** Run a full deploy.
- **A service may bring a database migration.** That is a service with a deploy hook, with a container built from the app that another container waits for, or with a task definition Fjall can't read, such as one with a condition in it. Run a full deploy, which runs the migration. Fjall can tell there is no new one, and goes ahead, when it can read the task definitions of the service and its migration, the service connects to 1 relational database, 1 ClickHouse database or 1 of each, each declares `migrations:` with no `versionResolver`, the service doesn't set `schemaGate: false`, and the app's last full deploy ran on `@fjall/components-infrastructure` 43 or later. Any other service like that always needs a full deploy.

It compares with what the last full or infrastructure only deploy recorded, not with the database itself.

**If anybody has put this app's database back to an earlier time, made a restored copy of it, or undone a migration, by hand or with a tool, don't deploy or roll back yet.** Each can run a migration again, and change or delete your data. Pause this pipeline and anything else that deploys the app, take a snapshot of that database, and [check which migrations would run](https://docs.fjall.io/cli/releases#rollback-and-migrations). If one you don't want is waiting, we know no steps we trust yet for deploying. If you'd like help, email support@fjall.io.

An app that puts something into its templates that changes on every commit, such as the commit's SHA, always differs. For such an app, build the image first and roll it with `image-tag`, which compares nothing. The roll doesn't stop for a new database migration, so each time, check first that you don't [need a full deploy](#database-migrations).

The comparison reads what a full deploy's plan reads, so the step's AWS role needs the access a plan uses as well as the image push and the roll.

Through fjall 42, a code only deploy on a fresh runner is refused. There, use a full deploy. If no [database migration](#database-migrations) needs one, you can also use `image-tag` with an image already built, which rolls the services the app's Compute stack exports with no assembly. An app with a container image function in the roll needs the assembly for that too.

## Examples

### Plan Gate (a person approves before anything changes)

One job makes the plan. A second waits for a reviewer, then deploys.

This needs an environment with a required reviewer. Add one under **Settings → Environments** in your repository. On GitHub's Free, Pro and Team plans, required reviewers work only in public repositories. Without a reviewer, the second job doesn't wait for anybody, so see [Without required reviewers](#without-required-reviewers) instead.

```yaml
name: Deploy
on:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: fjall-deploy-my-app
  cancel-in-progress: false

jobs:
  plan:
    runs-on: ubuntu-24.04-arm
    # No reviewer here, so this runs at once, with a token that can deploy. So
    # protect main, and review each change before it gets there.
    environment: production-plan
    outputs:
      result: ${{ steps.plan.outputs.result }}
    steps:
      - uses: actions/checkout@v4

      - uses: fjall-tech/fjall-deploy-action@v36
        id: plan
        continue-on-error: true
        with:
          target: my-app
          deploy-target: production-use1
          plan: true
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}

      - name: Fail unless the plan finished
        if: steps.plan.outputs.result != 'success' && steps.plan.outputs.result != 'plan-pending'
        run: exit 1

  apply:
    needs: plan
    if: needs.plan.outputs.result == 'plan-pending'
    runs-on: ubuntu-24.04-arm
    # Add a required reviewer to this environment in the repository's settings
    # first. Without one, this job deploys straight after the plan.
    environment: production
    steps:
      - uses: actions/checkout@v4

      - uses: fjall-tech/fjall-deploy-action@v36
        with:
          target: my-app
          deploy-target: production-use1
          require-approval: true
          auto-approve: true
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

- **Protect `main`, so that nothing reaches it without a review.** The `plan` job runs your project's code with a token that can deploy, before anybody approves. So whoever can push to `main` can deploy without the reviewer.
- **The reviewer approves the commit, after reading its plan** in the `plan` job's log. A plan that was cancelled also gives `plan-pending`, so approve only one that finished.
- **The `apply` job plans again before it deploys.** Its plan can differ if something in AWS changed while it waited, or if a newer CLI came out. If it does, the job deploys the new plan and asks nobody again. To rule out a newer CLI, pin `cli-version` ([Pin CLI Version](#pin-cli-version)).
- **Approving can be enough to delete or replace something.** Read every destructive line of the plan first. Some of those changes need a consent of their own as well, and they stop the `apply` job. Its log names the `remediate` and `destruction-consent-digest` inputs that give it.
- **A run that waits holds up the next one.** Reject it if a newer commit has to go out first.
- **To need a second person,** turn on **Prevent self-review** in the environment. Without it, a reviewer can approve their own push.

#### Keep the deploy token to `main`

A reviewer guards this workflow and not the token. Anybody who can push a branch can use a repository secret in a workflow of their own, even when `main` is protected. So keep the token in the 2 environments instead. That works in a public repository on any plan, and in a private one on GitHub Pro, Team or Enterprise.

1. **Protect `main`,** so that nothing reaches it without a review. Anybody who can push to it can use the token, because `production-plan` has no reviewer.
2. **Create the environments** `production` and `production-plan`, and limit each to `main` under **Deployment branches and tags**.
3. **Make a new token,** with `fjall ci token create --app <app> --target <target> --print` at a terminal. Store it in both environments, with `gh secret set FJALL_API_KEY --env production` and then `gh secret set FJALL_API_KEY --env production-plan`.
4. **If you sign in to AWS yourself,** store those keys in the environments as well, and delete them from the repository in step 6. If you use a role, add the environments to its trust policy first, because GitHub tells AWS the environment and not the branch once a job names one.
5. **Give every job that deploys an environment,** the ones in your other workflows included, and set each environment up the same way. A job reads an environment's secret only when it names that environment.
6. **Delete the repository secret** `FJALL_API_KEY`, and revoke the old token with `fjall ci token revoke <id>`. Until you do both, any branch can still use the old one.

To replace the token later, repeat step 3 for each environment that holds it, then revoke the old one. Always pass `--print`. Without it, `fjall ci token create` stores the new token as a repository secret again.

In a private repository on the Free plan, give write access only to people you'd trust to deploy. On any plan, never run this workflow for a pull request.

#### Without required reviewers

Review the change on its pull request, before it reaches `main`. Then deploy on each push to `main`, as in the [Quick Start](#quick-start).

- **In a public repository, or on GitHub Pro, Team or Enterprise,** protect `main`, so that nothing reaches it unreviewed, and [keep the deploy token to it](#keep-the-deploy-token-to-main). For that, give the Quick Start's `deploy` job `environment: production`, with no reviewer.
- **In a private repository on the Free plan,** neither of those is available, so nothing enforces the review. Agree with your team that nobody pushes to `main` directly, and give write access only to people you'd trust to deploy.

#### The approval token

A plan with changes also gives an `approval-token`. A deploy given that token goes ahead only while the plan is still the same. **It lasts 15 minutes** from when the plan finished, so it suits a deploy that follows straight away, and not one that waits for a person. Don't rely on it to notice a change in your application's code.

### Roll Back to a Previous Image

`image-tag` rolls the app's services and container image functions to images already built, with no build and no template change. Each rolls to its own image with the same tag ending, so `api-sha-4f9c2ab0d1e3` rolls a `worker` service to `worker-sha-4f9c2ab0d1e3`. Each of those images must already be in the app's ECR repository in the target account and region.

The shared ending holds only where the services run the same image, because a tag's ending comes from its image's digest. Where they run different images, the roll is refused and no service rolls. Roll each service in a step of its own instead, with `service` and its own tag (Deploy Specific Service, below).

**If anybody has put this app's database back to an earlier time, made a restored copy of it, or undone a migration, by hand or with a tool, don't deploy or roll back yet.** Each can run a migration again, and change or delete your data. Pause this pipeline and anything else that deploys the app, take a snapshot of that database, and [check which migrations would run](https://docs.fjall.io/cli/releases#rollback-and-migrations). If one you don't want is waiting, we know no steps we trust yet for deploying. If you'd like help, email support@fjall.io.

Even if none of that has happened, a rollback can run a database migration. [Database Migrations](#database-migrations) says which ones a roll runs.

**Never add this to a workflow that runs on a push,** or each push puts the old image back live. Put it in a workflow of its own that a person starts, with `workflow_dispatch` as its only trigger.

```yaml
# Only in a workflow a person starts, never one that runs on a push.
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    image-tag: "api-sha-4f9c2ab0d1e3"
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

Find valid tags with `fjall releases my-app` (each release records the image tags it shipped), from the original deploy's output, or from the app's ECR repository. An image-tag rollback re-pins application code only — it does not revert infrastructure changes or roll back database migrations. An image that has never been live may need a new migration, which a roll isn't for, so check first that you don't [need a full deploy](#database-migrations).

### Build-Time Args and Secrets

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    build-args: |
      GIT_SHA=${{ github.sha }}
      PUBLIC_API_URL=https://api.example.com
    build-secrets: |
      id=npm-token,ssm=/ci/npm-token
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Destroy with Force

This deletes the app from AWS and asks nobody first. Never add it to a workflow that runs on a push. Put it in one a person starts, with `workflow_dispatch` as its only trigger, and in an environment with a required reviewer where your plan offers one.

```yaml
# Only in a workflow a person starts, never one that runs on a push.
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    command: destroy
    target: my-app
    deploy-target: production-use1
    force: true
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Deploy Specific Service

`service` narrows an `image-tag` roll, or a code only deploy, to one service. From fjall 40 it selects the service by its whole name, ignoring case, so `service: worker` rolls `worker`, never `scan-worker`, and a name that matches no service is refused, listing the services there are. Fjall 39 also selects every service whose name ends with the name given, so with it `service: worker` rolls `scan-worker` too. Through fjall 42 a code only deploy is refused on a fresh runner ([Code Only](#code-only)), so there roll an image already built.

Neither is for a new database migration, so check first that you don't [need a full deploy](#database-migrations). A full deploy covers every service. Before you roll to an older image, read the warnings under [Roll Back to a Previous Image](#roll-back-to-a-previous-image).

```yaml
# Never leave a fixed tag in a workflow that runs on a push, or each push puts that image back live.
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    service: api
    image-tag: "api-sha-4f9c2ab0d1e3"
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Deploy a Tier

A tier `target` routes to the noun-verb tier command. This runs `fjall org deploy --non-interactive --no-cascade` (the organisation root stack without its platform/account cascade):

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: organisation
    no-cascade: true
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Pin CLI Version

To pin an exact CLI release, put a version that `npm view fjall versions` lists in place of the placeholder.

```yaml
- uses: fjall-tech/fjall-deploy-action@v36
  with:
    target: my-app
    deploy-target: production-use1
    cli-version: "<exact version>"
  env:
    FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

### Staging to Production Promotion

The production job starts as soon as staging has deployed. To have a person approve it first, add a required reviewer to the `production` environment, where your plan offers one ([Plan Gate](#plan-gate-a-person-approves-before-anything-changes)).

```yaml
name: Deploy
on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  staging:
    runs-on: ubuntu-24.04-arm
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: fjall-tech/fjall-deploy-action@v36
        with:
          target: my-app
          environment: staging
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}

  production:
    needs: staging
    runs-on: ubuntu-24.04-arm
    # Starts as soon as staging has deployed, unless this environment has a
    # required reviewer.
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: fjall-tech/fjall-deploy-action@v36
        with:
          target: my-app
          environment: production
        env:
          FJALL_API_KEY: ${{ secrets.FJALL_API_KEY }}
```

The production job builds what it deploys. `skip-build` would not reuse what staging built: it skips only a static-site or OpenNext build command, never a Docker build.

A step that names only `environment` needs exactly one connected account on that stage. Where a stage has more, name the target with `deploy-target`, as `fjall target list` prints it.

## Versioning

Two pins interact, and they move together:

- **The action ref** — `fjall-tech/fjall-deploy-action@v36` is a moving major tag, repointed at the latest 36.x release on each republish; pin an exact tag (`@v36.0.0`) to keep the action itself the same. The CLI it installs still moves within its major, so pin `cli-version` as well.
- **`cli-version`** — the `fjall` CLI the action installs per run; it defaults to the action major's compatible CLI major.

Upgrade majors deliberately. A new action major either defaults to a new CLI major, or changes the action's own contract on the same CLI major, as v30 did: read its entry under [Breaking changes](#breaking-changes) before moving the ref, and when the CLI major changes, move any explicit `cli-version` pin in the same change.

## Breaking changes

### v36.0.0

v36 comes with fjall 45.0.0, and installs CLI 45 by default. Nothing else about how the action runs has changed since the last v35 release. A workflow pinned to `@v35` with no `cli-version` keeps CLI 44 until its owner moves the pin. A workflow on `@main` moves to v36 when v36 is published. A workflow that sets `cli-version` to a major or an exact version keeps that CLI. On every action major, `latest` moves to 45 once npm's `latest` is 45.0.0, and `auto` follows the app's `@fjall/components-infrastructure`.

Read the fjall 45.0.0 release note before you move, since 45.0.0 has breaking changes of its own. If your app runs ClickHouse on Fjall, its first deploy on 45.0.0 replaces the database's server, so read the top of that note first. These are some of the changes that can stop a workflow that passes today.

- **A build script that uses the Fjall deploy token.** CLI 45 doesn't give it to your project's code.
- **A destroy that finds no stack.** It fails unless the step sets `if-exists: true`.
- **An untracked `mode: deploy-only` deploy.** It stops, as an untracked deploy that builds an image already does.

Rollback: don't start by pinning `v35`, because it installs CLI 44, which can shorten how long your logs are kept without asking, and AWS then deletes the older ones for good. Follow the steps for going back on the 45.0.0 upgrade page, in their order. The workflow's owner pins `v35` last, once every app, account and organisation it deploys is back on 44.x. In the same change, they take out a `cli-version` of `45`, a 45 release or `latest`, which overrides the default.

### v35.0.0

v35 comes with fjall 44.0.0, and installs CLI 44 by default. Nothing else about how v35.0.0 runs has changed since the last v34 release. In a later 35.x release, `result` reads `failure` when a step before the deploy fails, where it was empty, and the `fjall` command the action prints shows no build arg's value, no `build-secrets` line and no approval token. A workflow pinned to `@v34` with no `cli-version` keeps CLI 43 until its owner moves the pin. A workflow on `@main` moves to v35 when v35 is published. A workflow that sets `cli-version` to a major or an exact version keeps that CLI. On every action major, `latest` moves to 44 once npm's `latest` is 44.0.0, and `auto` follows the app's `@fjall/components-infrastructure`.

Read the fjall 44.0.0 release note before you move, since 44.0.0 has breaking changes of its own. If the workflow deploys an organisation, read that note's first section. A deploy that runs as Fjall's own role now uses your Fjall deploy token to sign in to each member account, so allow the token every account and environment the deploy covers. It no longer goes into an account connected for scans only.

Rollback: first read the rollback lines in the fjall 44.0.0 release note, even if no deploy with 44.0.0 has finished. If you've connected an account to Fjall for scans only, turn off this organisation deploy before you pin `v34`, because 43.0.0 can deploy into that account. Then the workflow's owner pins the previous major, `v34`, which installs CLI 43 by default. In the same change, they take out a `cli-version` of `44`, a 44 release or `latest`, which overrides the default. If the project's `@fjall/components-infrastructure` is on 44, they pin it to the latest 43.x release.

### v34.0.0

v34 comes with fjall 43.0.0, and installs CLI 43 by default. Nothing else about how the action runs has changed since the last v33 release. A workflow pinned to `@v33` with no `cli-version` keeps CLI 42 until its owner moves the pin. A workflow on `@main` moves to v34 when v34 is published. A workflow that sets `cli-version` to a major or an exact version keeps that CLI. On every action major, `latest` moves to 43 once npm's `latest` is 43.0.0, and `auto` follows the app's `@fjall/components-infrastructure`.

Read the fjall 43.0.0 release note before you move, since 43.0.0 has breaking changes of its own. Some of them stop a deploy with nobody there to approve it, where 42.0.0 went on.

Rollback: the workflow's owner pins the previous major, `v33`, which installs CLI 42 by default. In the same change, they take out a `cli-version` of `43`, a 43 release or `latest`, which overrides the default. If the project's `@fjall/components-infrastructure` is on 43, they pin it to the latest 42.x release. If the workflow has already deployed an app, an organisation, a platform or an account with 43.0.0, first read the rollback lines in the fjall 43.0.0 release note for what it uses.

### v33.0.0

v33 is published with fjall 42.0.0, and installs CLI 42 by default. That's its only change from the last v32 release. A workflow pinned to `@v32` with no `cli-version` keeps CLI 41 until its owner moves the pin. A workflow on `@main` moved to v33 when v33 was published. A workflow that sets `cli-version` to a major or an exact version keeps that CLI. On every action major, `latest` moves to 42 once npm's `latest` is 42.0.0, and `auto` follows the app's `@fjall/components-infrastructure`.

Read the fjall 42.0.0 release note before you move, since 42.0.0 has breaking changes of its own.

Rollback: the workflow's owner pins the previous major, `v32`, which installs CLI 41 by default. In the same change, they take out `force-untracked`, which CLI 41 refuses, and a `cli-version` of `42`, a 42 release or `latest`, which overrides the default. If the project's `@fjall/components-infrastructure` is on 42, they pin it to the latest 41.x release, since CLI 41 refuses a project built on 42. If the workflow has already deployed an app, an organisation, a platform or an account with 42.0.0, first read the rollback lines in the fjall 42.0.0 release note for what it uses.

### v32.0.0

v32 is published with fjall 41.0.0, and installs CLI 41 by default. A workflow pinned to `@v31` keeps v31's results and warnings until its owner moves the pin. A workflow on `@main` moves to v32 when v32 is published. Every v31 release keeps those results and warnings, including any published after this entry was written.

- **A withheld deploy's result:** a deploy the CLI withholds, exit code 4, now sets the `result` output to `withheld`, where v31 sets `failure`. It does so only beside the withheld record that CLI 41.0.0 or later writes. A workflow that branches on `failure` to catch a deploy that didn't succeed should branch on `withheld` as well. A destroy that exits 4 still sets `failure`.
- **A withheld deploy's warning:** the warning now follows the CLI's withheld record, and only a destruction stop whose rerun hint names consents names `remediate` and `destruction-consent-digest`. That hint needs CLI 41.0.0 or later. A deploy's exit code 4 with no record, from a Node that fails to start or a CLI before 41.0.0, sets `failure` and raises no warning, where v31 raises its consent warning on every deploy exit code 4. So a workflow that moves to v32 but pins a CLI before 41.0.0 gets neither the `withheld` result nor the warning.

Rollback: the workflow's owner pins the previous major, `v31`, which sets `failure` and raises its consent warning for every deploy exit code 4.

### v30.0.0

v30 is a new action major, so a workflow pinned to `@v29` keeps the old behaviour until its owner moves the pin. A workflow on `@main` runs the action's `main` branch, which moved to v30 when v30 was published and moves to v31 with the fjall 40 release. v30 installs the same CLI major as v29, 39; v31 carries these changes with the CLI 40 default.

An input given an empty value, and a boolean that is not exactly `true` or `false`, now stops the action at its first step, Check inputs, before Node or the CLI is installed, with an error naming the input and never repeating the value. Before, an empty value read as the input left out, or worse (an empty `cli-version` installed the newest release of any major), and a boolean spelled any other way took the false arm: a step asked to plan deployed, an approval gate was dropped, an organisation deploy or destroy cascaded. An input left out takes its default as before, and `-` means none for every input without a default of its own.

- **An empty value of any input:** an expression that came out empty (`${{ env.ROLLBACK_TAG }}` with the variable unset), or a value left blank on purpose, now stops the action. Leave the input out, give it a value, or, for an input without a default, end the expression with `|| '-'` (`image-tag: ${{ inputs.image-tag || '-' }}`), which also closes `<condition> && '<value>'`. Pass `approval-token` the plan's output as it is: with `|| '-'`, an apply after a cancelled plan runs with no token and could deploy with no reviewed plan, unless the step sets `require-approval: true` without `auto-approve: true`.
- **A plan step's token handed to an apply step:** after a plan with no changes the `approval-token` output is empty, so the apply step now stops. Run the apply step only when the plan's `result` output is `plan-pending`.
- **A false not written as `false`:** quoted `'False'`, `'no'` or `'0'`; unquoted `0`, `no`, `off` or `n`; a padded value; or an expression that resolves to one of these. These read as false, and now stop the action. Write `false`, or leave the input out.
- **A true not written as `true`:** quoted `'True'` or `'yes'`; unquoted `1`, `yes`, `on` or `y`. These ran the false arm before. Write `true`, and check what earlier runs did. Unquoted `True` and `TRUE` reach the action as `true`.
- **`-`:** the inputs with no value of their own (`service`, `environment`, `deploy-target`, `region`, `image-tag`, `approval-token`, `build-args`, `build-secrets`) now declare `-` as their default in `action.yml`, in place of `""`, and read it as left out, as the Buildkite plugin does. Every other input refuses it in Check inputs, `cli-version` and `working-directory` included, which handed it to npm as a version and to the Run Fjall step as its directory.
- **Caller variables in the CLI:** the CLI, and with it `infrastructure.ts` and the image build, saw an `INPUT_*` variable for each input but `cli-version` and `working-directory` (`INPUT_TARGET`, `INPUT_ENVIRONMENT` and the rest), holding the action's own value whether or not the calling step exported that name. It also saw the action's own value of `LOG_FILE`, `START` and `TIER_NOUN`, which Run Fjall set for itself before running the CLI, when the calling step exported the same name, and, when the step exported `ARGS`, no `ARGS` at all, nor on a tier target `INCOMPATIBLE`. It now sees each of those upper-case names as the calling step exported it, and no `INPUT_*` variable the step did not export: code that read one must read a variable the calling step sets in its own `env:` instead. Run Fjall's own names are now lower-case, so a calling step's variable that shares one it sets before running the CLI (`argv_file`, `arg`, `log_file` or `start`) reaches the CLI with the action's value, or, for `args`, not at all.
- **The CLI install:** the CLI now installs with `--ignore-scripts`. On a runner whose npm configuration omits optional dependencies (`omit=optional`), esbuild's install script used to fetch its binary; now the CLI fails the first time it needs esbuild. Let npm install optional dependencies.
- **Check inputs and setup-node:** validation runs in a new first step, Check inputs, and Setup Node.js now runs `actions/setup-node` v4.4.0, pinned by commit.

Rollback: the workflow's owner pins the previous major, `v29`, which keeps the old behaviour.

## Caching

The action restores no cache: it installs the CLI with `npm install -g` on every run, which on a GitHub-hosted runner downloads the whole CLI each time. What a restored cache holds decides what runs in a job that has `FJALL_API_KEY` and AWS credentials, and any workflow run on the default branch that a push, a schedule or a dispatch started can write an entry the deploy job would restore, with contents GitHub does not verify (GitHub's [dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) docs, read 2026-10-15).

npm's own cache is no exception: npm checks a package against the integrity its metadata names, and reads that metadata from the same cache. Measured on npm 11.17.0 (2026-10-15), metadata and a tarball planted in npm's cache made `npm install -g` install a version the registry never published, and run its install script. This action installs with `--ignore-scripts`, so no install script runs here, but the CLI a planted entry installs is the one Run Fjall then runs, holding the token. With `--prefer-online`, npm asked the registry, which answered the ETags the planted entries carried with 304 Not Modified, and npm kept the planted copies. So put no npm cache into a job that runs this action: no `actions/cache` step over `~/.npm`, and on an `actions/setup-node` step no `cache` input and, from setup-node v5, `package-manager-cache: false`. A self-hosted runner that keeps its home directory between jobs keeps npm's cache too, and every workflow it runs can write it: a runner that runs untrusted workflows should not run deploys.

## Troubleshooting

### Blocked deploy slot

> Blocked: Jane has been deploying my-app from CI since 03/08/2026, 14:02:11 (deployment cmd0a1b2c…). View progress in the Fjall dashboard: …

Fjall serialises deployments that touch the same infrastructure. An application deploy or destroy that starts while a conflicting deployment is in flight — the same application, its account's infrastructure, or the organisation — first queues behind it: the step re-claims the slot every 30 seconds for up to 20 minutes, logging who holds it, and only then fails with the message above. Tier targets (`organisation`, `platform`, `account`) route to the noun-verb commands and are not queued: they fail immediately on a held slot. Wait for the active deployment to finish (or cancel it from the dashboard), then retry. `fjall deployments list` shows your organisation's active deployments. Prevent the contention with a concurrency group ([Serialising Deploys](#serialising-deploys)).

### "This deployment requires a newer fjall CLI"

The Fjall API refuses deploys from a CLI older than the app's engine floor. The refusal suggests `npm install -g fjall@latest` — correct for a workstation, wrong here: the action installs the CLI per run from `cli-version`, so nothing on the runner needs upgrading. Fix it in the workflow instead:

- bump `cli-version` to the required major (or a newer exact version), or
- set `cli-version: auto` to derive the major from the app's pinned `@fjall/components-infrastructure`, or
- move to a newer action major (each action major defaults `cli-version` to its compatible CLI major).

### Authentication failures

Two different credentials can fail — the error tells you which:

- **Fjall API errors** (401/403 from the Fjall API) mean `FJALL_API_KEY` is missing, expired, or revoked. Deploy tokens live at most 90 days. Run `fjall ci token create` again for a replacement, or mint one in the dashboard (**Settings → CI/CD Tokens**) and update the secret wherever you keep it. If that's in environments, pass `--print` and update each of them ([Keep the deploy token to `main`](#keep-the-deploy-token-to-main)). A job that names an environment without the secret finds it missing too.
- **AWS SDK errors** (`ExpiredToken`, `AccessDenied`, credential-chain failures naming AWS services) mean the workflow's AWS credentials are wrong — see [Authentication](#authentication).

### Build summary missing or partial

Summarise image builds prints one line in the job log for each thing that stopped it, naming the cause and the cure. The deploy's result never depends on it.

- **buildx older than 0.21.0.** The step prints a line naming 0.21.0 and writes no table. Update Docker on a self hosted runner, or move the job to a GitHub hosted one.
- **buildx older than 0.23.0, with `build-record` on, as it is by default.** The table still appears, and a line naming 0.23.0 says why no record was kept. Update buildx.
- **No image build found.** A run that built no image, such as a tier deploy or an `image-tag` roll, writes no table. If the CLI's log shows a build, the Docker daemon's clock may run more than 5 seconds behind the runner's, which makes this run's builds look older than the run. Sync the clock of the daemon's host.
- **Builds left out.** The step keeps a build only when its context is inside the repository's checkout, and the notes count the builds it left out. That leaves out a build another job ran on the same self hosted runner, and a build whose record names no context. Keep each image's build context inside the checkout.
- **Images missing from the end of the table.** The step reads for at most 30 seconds, then shows what it read and counts the rest, and keeps no record when no time is left. Run `docker buildx history ls --builder fjall` in a later step of the same job to list every build.
- **A line saying the build history couldn't be read.** buildx answered in a shape the step doesn't know, or `docker` isn't on the runner. The step's reading of buildx has been checked against buildx 0.37.2 only. Run `docker buildx history ls --builder fjall` in a later step to see what buildx answers, and update buildx.

## License

MIT
