# Qualcomm Reusable Workflows

This project contains the reusable workflow implementation for Qualcomm projects. Consumers call the orchestrator through the workflow shown under Usage, which is also provided by [qualcomm/qcom-actions](https://github.com/qualcomm/qcom-actions).

## Overview

The `qcom-reusable-workflows` repository provides a collection of reusable GitHub Actions workflows that can be incorporated into your Qualcomm projects. These workflows help ensure code quality, security, and compliance with Qualcomm standards.

## Workflow Components

The main orchestrator workflow is `reusable-qcom-preflight-checks-orchestrator.yml`, which coordinates the execution of several specialized workflows:

1. **[Semgrep Scan](https://github.com/semgrep/semgrep)** - Static code analysis for security vulnerabilities
2. **[Dependency Review](https://github.com/actions/dependency-review-action)** - Checks for vulnerabilities in dependencies
3. **[Dependency Confusion Scan](https://github.com/omni-line/omni-audit)** - Detects dependency confusion, typosquatted and known-malicious dependencies
4. **[Repository Policy Check](https://github.com/qualcomm/repo-policy-action)** - Reports repository policy violations with GitHub annotations
5. **[Copyright and License Check](https://github.com/qualcomm/copyright-license-checker-action)** - Verifies proper copyright and license notices
6. **[Commit Email Check](https://github.com/qualcomm/commit-emails-check-action)** - Validates commit author emails
7. **[Commit Message Check](https://github.com/qualcomm/commit-msg-check-action)** - Ensures commit messages follow standards (optional)
8. **[ARMOR Compatibility Checkers](https://github.com/qualcomm/armor-checkers)** - Ensures source code follows API and ABI backward compatibility (optional)


## Usage

Consumers call the orchestrator through the workflow shown below, which is also provided as [`qcom-preflight-checks` in qcom-actions](https://github.com/qualcomm/qcom-actions#qualcomm-preflight-checks).

Create a file `.github/workflows/qcom-preflight-checks.yml` in your repository:

```yml
name: QC Preflight Checks

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  preflight:
    name: Run QC Preflight Checks
    uses: qualcomm/qcom-reusable-workflows/.github/workflows/reusable-qcom-preflight-checks-orchestrator.yml@v2
    with:
      enable-semgrep-scan: true
      enable-dependency-review: true
      enable-dependency-confusion-scan: true
      enable-repo-policy-check: true
      enable-copyright-license-check: true
      enable-commit-email-check: true
      enable-commit-msg-check: false
      enable-armor-checkers: false
    permissions:
      contents: read
      security-events: write
```

## Workflow Configuration Options

### Semgrep Scan

[Semgrep](https://semgrep.dev/) is a lightweight static analysis tool for finding bugs and enforcing code standards. The scan runs [semgrep](https://github.com/semgrep/semgrep) from its official container image.

**Configuration Options:**
- `enable-semgrep-scan`: Boolean to enable/disable the scan (default: `true`)
- `semgrep-cli-options`: String containing CLI options for Semgrep (default: `--config auto`)

**Available Semgrep CLI Options:**

Semgrep supports numerous command-line options. Some commonly used options include:

- `--config <rules>`: Specify rules or rule sets (e.g., `--config p/owasp-top-ten`)
- `--severity <level>`: Filter by severity level (e.g., `--severity ERROR`)
- `--exclude <pattern>`: Exclude files/directories matching pattern
- `--include <pattern>`: Only include files/directories matching pattern
- `--max-target-bytes <n>`: Maximum file size to scan in bytes
- `--timeout <seconds>`: Maximum time to spend running a rule on a single file

For a complete list of options, visit the [Semgrep CLI Reference](https://semgrep.dev/docs/cli-reference).

**Ignoring Files and Folders:**

You can create a `.semgrepignore` file in your repository to specify files and folders that should be ignored during scanning. This file uses the same syntax as `.gitignore`.

Example `.semgrepignore` file:
```
# Ignore node_modules directory
node_modules/

# Ignore build artifacts
dist/
build/

# Ignore specific file types
*.min.js
*.test.js
```

For more information on ignoring files and folders, see the [Semgrep documentation](https://semgrep.dev/docs/ignoring-files-folders-code).

### Dependency Review

Dependency Review checks for vulnerabilities in your project dependencies when they change in pull requests using [dependency-review-action](https://github.com/actions/dependency-review-action).

**Configuration Options:**
- `enable-dependency-review`: Boolean to enable/disable the review (default: `true`)

The workflow automatically:
- Detects if dependency review is supported for your repository
- Runs the review on pull requests or pushes
- Fails on critical severity vulnerabilities

### Dependency Confusion Scan

The dependency confusion scan checks your dependency manifests with [omni-audit](https://github.com/omni-line/omni-audit) and reports the results as code scanning alerts in the repository's Security tab.

**Configuration Options:**
- `enable-dependency-confusion-scan`: Boolean to enable/disable the scan (default: `true`)
- `dependency-confusion-scan-options`: String of extra omni-audit CLI options, separated by whitespace (default: empty string)

The workflow:
- Runs on push, pull request and `workflow_dispatch` events in public repositories only, because the scan sends dependency names to the public registries and would disclose the internal package names of private and internal repositories. Pull requests and pushes from Dependabot are skipped.
- Reports dependencies whose name is not registered on the public registry, so anyone could publish it. It checks npm, PyPI, Maven, Go, Cargo, RubyGems, Composer and Conan manifests, and Docker Hub images in Dockerfiles and Compose files. NuGet is not supported.
- Also reports typosquats of popular packages, known-malicious packages from the [OpenSSF malicious packages](https://github.com/ossf/malicious-packages) database, and package manager settings that let a public package replace an internal one, such as `--extra-index-url`
- Uploads the results to code scanning (category `omni-audit`)
- Fails when open code scanning alerts of error severity remain, which are omni-audit's critical and high findings. To accept a risk or mark a false positive, dismiss the alert in the Security tab.
- Fails without uploading results when a manifest cannot be parsed or a registry cannot be reached, so an incomplete scan does not close open alerts
- Downloads a pinned omni-audit release and verifies its SHA-256 digest

Lockfile entries that resolve from public registries are not reported (`--no-sources`), because open source projects normally install from them.

**Example options:**
```yml
dependency-confusion-scan-options: '--exclude tests/fixtures --safe-namespace @my-org/* --ignore my-internal-*'
```
- `--exclude <path>`: Skip a directory or file, e.g., test fixtures with placeholder or invalid manifests
- `--safe-namespace <glob>`: Skip namespaces you own, e.g., an npm scope or a Maven group
- `--ignore <glob>`: Skip package names
- `--allow <name>`: Treat a package name as safe in the typosquat check
- `--no-sources=false --expected-host <host>`: Also report lockfile entries that resolve from hosts other than your registry

The options are split on whitespace and passed to omni-audit without quote processing. The output format, the exit behavior and `--strict` cannot be overridden. For all options, see the [omni-audit flags](https://github.com/omni-line/omni-audit#flags).

### Repository Policy Check

[Repository Policy Check](https://github.com/qualcomm/repo-policy-action) replaces Repolinter for Qualcomm repository policy validation. It automatically detects a local `repo-policy.json` or `repolint.json` override; otherwise, it uses the default Qualcomm ruleset.

**Configuration Options:**
- `enable-repo-policy-check`: Boolean to enable/disable the check (default: `true`)

The check uses `qualcomm/repo-policy-action` v0.2.0. Error-level violations are reported as GitHub annotations without blocking the calling workflow.

### Deprecated: Repolinter Check

[Repolinter](https://github.com/todogroup/repolinter) is deprecated and disabled by default. During a migration period, set `enable-repolinter-check: true` to opt in to the legacy check. Its `repolint-config-path` input remains available only for that legacy workflow.

### Additional Checks

- **Copyright and License Check**: Verifies proper copyright and license notices in files using [copyright-license-checker-action](https://github.com/qualcomm/copyright-license-checker-action)
  - **Configuration Options:**
    - `enable-copyright-license-check`: Boolean to enable/disable the check (default: `true`)
  - Runs only on pull requests and checks files changed in the PR

- **Commit Email Check**: Validates that commit author emails follow required patterns using [commit-emails-check-action](https://github.com/qualcomm/commit-emails-check-action)
  - **Configuration Options:**
    - `enable-commit-email-check`: Boolean to enable/disable the check (default: `true`)
  - Runs on both push and pull request events

- **Commit Message Check**: Ensures commit messages follow standards (disabled by default) using [commit-msg-check-action](https://github.com/qualcomm/commit-msg-check-action)
  - **Configuration Options:**
    - `enable-commit-msg-check`: Boolean to enable/disable the check (default: `false`)
    - `commit-msg-check-extra-options`: String containing JSON object with options (default: empty string)
      ```json
      {"body-char-limit": 60, "sub-char-limit": 50, "check-blank-line": true}
      ```
  - Runs only on pull request events

- **ARMOR Compatibility Checkers**: Ensures source-level (API) and binary-level (ABI) backward compatibility of source code using [armor-checkers](https://github.com/qualcomm/armor-checkers)
  - **Configuration Options:**
    - `enable-armor-checkers`: Boolean to enable/disable the check (default: `false`)
    - `armor-checker-options`: String containing JSON object with options (default: empty string). To view all available options, please see [armor-checkers](https://github.com/qualcomm/armor-checkers)
  - Runs on both push and pull request events

For detailed configuration options and default values for each action, please refer to their respective GitHub repositories.

## Distro Test Workflow

`reusable-test-distro.yml` runs LAVA boot and pre-merge tests for one build of one
distro, such as a [meta-qcom](https://github.com/qualcomm-linux/meta-qcom) (Yocto) or a
[qcom-deb-images](https://github.com/qualcomm-linux/qcom-deb-images) (Debian) build. It
renders the test jobs with [lava-test-plans](https://github.com/qualcomm-linux/lava-test-plans),
submits them with [lava-action](https://github.com/foundriesio/lava-action), cancels the
LAVA jobs a timed out or canceled run leaves behind, applies a list of known failures to
the pre-merge results and publishes a job summary with `test-job-summary`.

The build under test is given either as `build_id` and `distro_name`, the run holding one
`build-url_<machine>_<distro>` artifact per tested machine (meta-qcom), or as `build_url`,
one base URL for every machine (qcom-deb-images).

```yml
jobs:
  test-qcom-distro:            # meta-qcom
    uses: qualcomm/qcom-reusable-workflows/.github/workflows/reusable-test-distro.yml@<sha>
    permissions:
      contents: read
      actions: read
    secrets:
      LAVATOKEN: ${{ secrets.LAVATOKEN }}
    with:
      build_id: ${{ inputs.build_id }}
      distro_name: qcom-distro
      project_name: meta-qcom
      devices: qcs615-ride,rb3gen2-core-kit
      devices_premerge: rb3gen2-core-kit
      testkit_ref: testkit-2026.12.06
      kernel: linux-qcom-next
      known_failures_file: ci/known-failures/qcom-distro.yml
      known_failures_ref: ${{ inputs.pr_head_sha }}
      known_failures_base: ${{ inputs.pr_base_sha }}

  test-trixie:                 # qcom-deb-images
    uses: qualcomm/qcom-reusable-workflows/.github/workflows/reusable-test-distro.yml@<sha>
    permissions:
      contents: read
      actions: read
    secrets:
      LAVATOKEN: ${{ secrets.LAVATOKEN }}
    with:
      build_url: ${{ inputs.url }}
      build_id: ${{ inputs.build_id }}
      name: qcom-next-trixie
      project_name: qcom-deb-images
      boot_testplan: debian/boot
      premerge_testplan: debian/pre-merge
      os_info: debian
      premerge_on_booted: true
      devices: qcs6490-rb3gen2,qrb2210-rb1
      testkit_ref: testkit-2026.12.06
      kernel: qcom-next
      known_failures_file: .github/known-failures/trixie.yaml
      variables: |
        DEBIAN_RELEASE=trixie
      extra_metadata: |
        distro = "debian"
        suite = "trixie"
```

**Inputs** (see the workflow for the full descriptions):

| Input | Default | Description |
| ---- | ---- | ---- |
| `build_id` | | Run holding the `build-url_*` artifacts; recorded in the job metadata |
| `build_url` | | Base URL of the build, used for every machine instead of the artifacts |
| `devices` | required | Devices to run the boot tests on |
| `devices_premerge` | | Devices to run the pre-merge tests on |
| `premerge_on_booted` | `false` | `false`: pre-merge runs on `devices_premerge` only when every board booted. `true`: it runs on the boards of `devices_premerge` that booted, or on every board that booted when `devices_premerge` is empty |
| `distro_name`, `distro_suffix` | | meta-qcom distro, e.g. `qcom-distro` and `_linux-qcom-6.18` |
| `name` | `<distro_name><distro_suffix>` | Label used in artifact, result and summary names; unique per run |
| `project_name` | required | Project in lava-test-plans |
| `boot_testplan`, `premerge_testplan` | `<distro_name>/boot`, `<distro_name>/pre-merge` | Test plans |
| `testkit_ref` | required | Ref in qcom-linux-testkit |
| `lava_test_plans_ref`, `lava_test_plans_repository` | pinned revision | Render with another revision or a fork of lava-test-plans |
| `image_type`, `os_info` | | Image file name and `OS_INFO` |
| `lava_job_priority`, `lava_queue_timeout_minutes` | `50`, `90` | LAVA job priority and queue timeout |
| `variables`, `variables_files` | | Extra `KEY=VALUE` lines (`%MACHINE%` is substituted) and variable files of the calling repository |
| `checkout_ref` | event commit | Commit of the calling repository that `variables_files` and the known failures list are read from |
| `extra_metadata` | | Extra `key = "value"` job metadata lines |
| `kernel` | | Kernel flavour, filters the known failures |
| `known_failures_file`, `known_failures_ref`, `known_failures_base` | | Known failures list of the calling repository, and the pull request head and base to read it from |
| `fail_on_error` | `true` | Fail when a build URL is missing or a job fails to render |
| `submit` | `true` | `false` only renders (and validates) the jobs, takes every board as booted, and needs no LAVA token |
| `validity_container` | | LAVA server image to validate the rendered jobs with |
| `pr_number`, `pr_url` | | Recorded in the job metadata |
| `lava_url` | `lava.infra.foundries.io` | LAVA instance, without the scheme |
| `runner` | `ubuntu-latest` | Runner label of every job |

**Secrets:** `LAVATOKEN`, the API token jobs are submitted with. Required unless `submit` is false.

**Outputs:** `summary_id`, the ID of the test summary artifact.

The workflow records the build, source and test revisions and the board name (`machine`)
in the `EXTRA_METADATA` of every job. Known failures and the summary table are keyed by
that board name. The calling job has to grant `contents: read` and `actions: read`.

### Pinning

The `lava-test-plans` action and `lava-action` are pinned by the `uses:` lines of the
workflow, and `known-failures` and `test-job-summary` are used from this repository at the
revision of the workflow (`$/`). `uses:` accepts no expressions, so callers select a whole
set of tested revisions by pinning the ref of this workflow.

### Testing changes without a build

`test-reusable-test-distro.yml` renders and validates the jobs of a meta-qcom and a
qcom-deb-images configuration on every pull request that touches the workflow or its
actions; no build, LAVA lab or secret is needed. Run it by hand (workflow_dispatch) with
the URL of an existing, published build to submit real jobs to a LAVA instance, such as a
staging one.

## Branches

**main**: Primary development branch. Contributors should develop submissions based on this branch, and submit pull requests to this branch.

## Getting in Contact

* [Report an Issue on GitHub](../../issues)

## License

*qcom-reusable-workflows* is licensed under the [BSD-3-clause License](https://spdx.org/licenses/BSD-3-Clause.html). See [LICENSE.txt](LICENSE.txt) for the full license text.
