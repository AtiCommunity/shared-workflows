# shared-workflows

Shared workflows of the AtiCommunity organization.

## `warden.yml`: the Warden

Waits for **every other workflow run and check** on the commit (workflow runs of any event, checks from other apps, statuses) to finish, and fails if any of them fails. No list of names to maintain: it adapts to each project (tests, e2e, CodeQL, MegaLinter… only if they exist).

- No fixed delay: GitHub creates every workflow run of the event, CodeQL default setup included, before the Warden starts, so the set to wait for is known at once. It also waits for the "CodeQL" result check when a CodeQL run exists.
- Only the latest run of each workflow counts (a run cancelled by a newer push or a re-run is ignored). It excludes itself and gives up after 40 min.
- Minimal permissions (`actions: read`, `checks: read`, `statuses: read`), no third-party action.

### Enable it on every repository

1. Organization → **Settings** → **Rules** → **Rulesets** → **New branch ruleset**.
2. Name: `Protect main`; **Enforcement status**: `Active` (or `Evaluate` to try it first).
3. **Target repositories**: *All repositories* (or a selection).
4. **Target branches**: *Include default branch*.
5. Check **Require workflows to pass before merging** → **Add workflow**:
   - repository: `AtiCommunity/shared-workflows`
   - branch/ref: `main`
   - path: `.github/workflows/warden.yml`
6. Also check **Require a pull request before merging** and **Block force pushes**, then **Create**.

The `shared-workflows` repository must allow access to its workflows from the organization (Settings → Actions → General → Access).

### Limits

- The Warden does not replace checks: it only waits for them. A project without any CI passes at once.
- A check posted late by an external app (not GitHub Actions) may be missed: make it a required status check in the ruleset if it matters.

## `ci.yml`: the CI

Detects the project type and only runs what applies:

- MegaLinter (matching flavor), without spell checking (SPELL), copy-paste, grype, kics
  or zizmor (already run separately); a project can re-enable anything in its `.mega-linter.yml`;
- tests and e2e only if they exist;
- gitleaks, zizmor + actionlint (if the repository has workflows);
- dependency review (public repository, or variable `DEPENDENCY_REVIEW=true`);
- Trivy (if there is a Dockerfile). CodeQL stays on "default setup".

Add it to the ruleset like the Warden, with the path `.github/workflows/ci.yml`.
Disable it on a repository: Actions variable `SHARED_CI=off` (the former `CI_COMMUNE=off` still works), or exclude the repository from the ruleset.

Third-party actions are pinned by commit SHA: see `pin-actions.yml` below.

Details per project type:

- **Node**: version from `engines.node` (major), otherwise LTS. `typecheck`, `test` and `build` run if they exist as scripts in the root `package.json`.
- **PostgreSQL 18 test database**: enabled if the `test:all` script exists, or if the Actions variable `CI_POSTGRES=true` is set. It provides `TEST_DATABASE_URL`, and `test:all` replaces `test`.
- **e2e**: if the `e2e` script exists (Chromium, `E2E_BROWSERS=chromium`, `--trace off`), in a separate job; traces kept 7 days on failure.
- **MegaLinter**: if the repository has a `.mega-linter.yml`, it wins (no default setting is added, the whole codebase is validated); otherwise the CI defaults apply. Reports kept 7 days.

## `release-please.yml`: versions and release notes (reusable)

`workflow_call` workflow: release-please with the calling repository's `release-please-config.json` and `.release-please-manifest.json` (inputs `config-file` and `manifest-file` to change them).
Example call at the top of the file; the caller must grant `contents: write` and `pull-requests: write`, and the repository must allow "Allow GitHub Actions to create and approve pull requests". Reference it by commit SHA (zizmor).
The `shared-workflows` repository must allow access to its workflows from the organization (Settings → Actions → General → Access).

## License

Copyright (C) 2026 AtiCommunity.

This project is licensed under the [GNU Affero General Public License v3.0 or later](LICENSE) (`AGPL-3.0-or-later`).

## `pin-actions.yml`: pin actions automatically

Runs on every pull request that touches `.github/workflows/`, `.github/actions/` or `action.yml`, and by hand.
Every action or reusable workflow referenced by a tag or a branch (`owner/repo@v4`, `…@main`) is replaced by its commit SHA, the ref kept as a comment (`owner/repo@<sha> # v4`). Tags are resolved with an anonymous `git ls-remote`.

- **PR from this repository**: the fix is committed to the PR branch by a GitHub App, so the checks run again on the new commit.
- **PR from a fork**, or no app configured: nothing is pushed; the job fails and its summary shows the patch to apply.
- **Manual run**: only prints the patch.

`GITHUB_TOKEN` cannot be used: it cannot change workflow files, and its pushes do not trigger workflows. Set up the app once:

1. Organization → **Settings** → **Developer settings** → **GitHub Apps** → **New GitHub App** (e.g. `aticommunity-pin-actions`), webhook off, repository permissions **Contents: Read and write** and **Workflows: Read and write**, installable only on this account.
2. Note its **Client ID**, generate a **private key**, then **Install** it on the repositories.
3. Organization (or repository) → **Settings** → **Secrets and variables** → **Actions**: variable `PIN_APP_CLIENT_ID`, secret `PIN_APP_PRIVATE_KEY`.
