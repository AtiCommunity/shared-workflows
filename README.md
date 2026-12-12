# shared-workflows

Shared workflows of the AtiCommunity organization.

## `warden.yml`: the Warden

Waits for **every other check** on the commit (check runs and statuses) to finish, and fails if any of them fails. No list of names to maintain: it adapts to each project (tests, e2e, CodeQL, MegaLinter… only if they exist).

- It excludes itself, waits at least 60 s (so CodeQL can show up), and gives up after 40 min.
- Minimal permissions (`checks: read`, `statuses: read`), no third-party action.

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

- The Warden does not replace checks: it only waits for them. A project without any CI passes (only the 60 s grace period applies).
- A check started more than 60 s after the Warden may be missed; raise `GRACE` if needed.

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

Third-party actions are pinned by commit SHA. To change one, run the `Pin actions` workflow:
it prints the SHA of each tag, to copy into the files.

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
