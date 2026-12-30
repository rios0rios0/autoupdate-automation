# Autoupdate Automation Repository

This repository provides automated dependency and version management across multiple projects using the [autoupdate tool](https://github.com/rios0rios0/autoupdate). It is a configuration and automation repository containing a GitHub Actions workflow that runs the autoupdate tool five days a week to detect outdated dependencies and create Pull Requests to upgrade them.

## Working Effectively

### Bootstrap and Test the Repository
- Download and test autoupdate binary using the official install script:
  - `curl -fsSL https://raw.githubusercontent.com/rios0rios0/autoupdate/main/install.sh | sh -s -- --install-dir . --force` -- downloads and installs the binary
  - `./autoupdate --help` -- verify binary works

### Configuration Management
- The main configuration file is `.autoupdate.yaml` containing:
  - `exclude_forks: true` to skip forked repositories
  - **No** signing settings: the workflow writes `~/.gitconfig` so every commit is signed with the
    bot's SSH key (`gpg.format = ssh`)
  - **No** provider definitions. Every owner authenticates with its own token, so the workflow
    runs one matrix job per owner and appends a single-owner `providers` block (token reference
    plus organization list) to a copy of this file at runtime
- Token format supports inline values, `${ENV_VAR}` references, or file paths (the per-owner config the workflow renders uses a file path under `.secure_files/`)
- Validate configuration syntax: `yamllint .autoupdate.yaml` -- takes <1 second
  - There is no repo `.yamllint`, so default rules apply: expect a document-start warning and
    line-length errors on the long header comment lines

### Testing Workflow Components
- Test autoupdate processing:
  - `./autoupdate run --dry-run --config <rendered-config>` -- preview changes without creating PRs; `.autoupdate.yaml` alone has no `providers` block, so append a single-owner one to a copy first, as the workflow does
  - With valid credentials: discovers repos and scans dependencies
  - Without credentials: fails with authentication errors, which is expected

## Validation

### Configuration Validation Steps
- Validate YAML syntax: `yamllint .autoupdate.yaml`
- Test autoupdate config parsing: `./autoupdate run --dry-run --config <rendered-config>` (expect authentication errors without credentials)
- Check that token file paths or env var references correspond to configured repository secrets

## Common Tasks

### Repository Structure
```
.
├── .autoupdate.yaml         # Settings shared by every owner (exclusions); no providers
├── .changes/unreleased/     # Pending chlog fragments (compiled into CHANGELOG.md on release)
├── .editorconfig            # Editor configuration
├── .gitignore               # Shared ignore rules from rios0rios0/pipelines
├── .github/
│   ├── CODEOWNERS           # @rios0rios0 owns every path (required code-owner review)
│   ├── copilot-instructions.md
│   ├── pull_request_template/
│   │   ├── bump.md          # PR template for dependency bump PRs
│   │   └── default.md       # Default PR template
│   ├── pull_request_template.md  # Legacy PR template
│   ├── skills/
│   │   └── code-review/
│   │       └── SKILL.md         # GitHub Copilot code-review skill
│   └── workflows/
│       ├── autoupdate.yaml       # Automation workflow, every day but Monday and Wednesday
│       ├── checks.yaml           # PR gate: shared rebase + changelog-fragment checks
│       ├── claude-mention.yaml   # Claude Code assistant workflow
│       ├── claude-review.yaml    # Claude Code PR review workflow
│       └── release.yaml          # Release tagging workflow
├── AGENTS.md                # Instructions shared by every coding agent
├── CHANGELOG.md             # Release history (Keep a Changelog format)
├── CLAUDE.md                # Imports AGENTS.md (`@AGENTS.md`)
├── CONTRIBUTING.md          # Contribution guidelines
├── LICENSE                  # Project license
└── README.md                # Basic project description
```

### Key Configuration Files

#### .autoupdate.yaml
Holds only the settings shared by every owner:
```yaml
exclude_forks: true
```

The `Render Owner Configuration` step copies it to `${RUNNER_TEMP}/autoupdate.yaml` and appends
the owner currently being processed, producing the file `./autoupdate run --config` reads:
```yaml
providers:
  - type: 'github'
    token: '.secure_files/github_access_token.key'
    organizations:
      - 'medhub-life'
```

#### .github/workflows/autoupdate.yaml
GitHub Actions workflow that:
- Runs at 09:00 UTC / 6:00 AM BRT every day but Monday and Wednesday (`cron: '0 9 * * 0,2,4,5,6'`)
- Can be manually triggered via workflow_dispatch
- Fans out into one job per owner via `strategy.matrix.owner`, each entry pairing an owner name
  with the secret holding that owner's token. `fail-fast: false` keeps one owner's
  broken token from cancelling the others
- Declares `permissions: contents: read`: `GITHUB_TOKEN` only reads this repository for
  `actions/checkout`, and the latest autoupdate release and its build provenance attestation for
  the download step; autoupdate's own GitHub API work uses the per-owner PAT
- Installs Flutter via `subosito/flutter-action@v2` (stable channel, cache enabled) — the runner image has no Dart toolchain, and Flutter bundles the Dart SDK, so this puts both `flutter` and `dart` on the `PATH`
- Downloads the latest autoupdate release with `gh release download` (not by piping `install.sh`
  into `sh`), checks the archive against the release's `checksums.txt`, and verifies its build
  provenance attestation (`gh attestation verify`, signed by `go-binary.yaml` of
  `rios0rios0/pipelines`) before it runs
- Configures git to sign every commit with SSH as the bot (`gpg.format = ssh`, `user.signingkey`
  naming `.secure_files/signing_key`), with `GIT_USER_NAME` and `GIT_USER_EMAIL` as the identity
- Writes secrets to `.secure_files/` as owner-only files (SSH signing key and GitHub token)
- Checks that the signing key loads with `ssh-keygen -y` and no passphrase, and that the owner's
  token file is non-empty (token validity is only checked later, by `Assert Owner Was Reached`)
- Renders a single-owner config, then runs `./autoupdate run --config` (credentials are read from the file paths in that config)
- Asserts the owner was actually reached: AutoUpdate logs discovery/provider failures and still
  exits 0, so the `Assert Owner Was Reached` step fails the job when the log contains
  `Failed to discover repos in` or `Failed to initialize provider`, or shows no `Run complete:`
  summary; a non-zero error count parsed from that summary becomes a warning, not a failure
- Cleans up `.secure_files/` on completion (always, even on failure)

### Workflow Secrets Required
The workflow acts as the `rios0rios0-bot` machine user. It expects these repository secrets:
- `PERSONAL_ACCESS_TOKEN` - the bot's classic PAT (`repo`, `workflow`) for the `rios0rios0` account
- `MEDHUB_ACCESS_TOKEN` - the bot's fine-grained PAT for the `medhub-life` organization
- `MUNICIP_ACCESS_TOKEN` - the bot's fine-grained PAT for the `municip` organization (formerly
  `prefy`; until this secret exists the workflow falls back to `PREFY_ACCESS_TOKEN`, a temporary
  fallback that `README.md` says to remove once the new secret is set)
- `SSH_SIGNING_KEY` - the bot's passphrase-free OpenSSH private key for commit signing (written to
  `.secure_files/signing_key`); its public half is registered on `rios0rios0-bot` as a signing key

The matrix job writes its own owner's token to `.secure_files/github_access_token.key`. The
`rios0rios0` leg needs a classic PAT because a fine-grained PAT cannot reach a personal-account
repository where its user is only a collaborator. A fine-grained PAT is bound to a single
resource owner, so each organization has its own, with `Contents`, `Pull requests` and
`Workflows` read and write and `Metadata` read, and every fine-grained token's lifetime must be
**366 days or less**: both organizations reject longer-lived fine-grained tokens with `403 ...
forbids access via a fine-grained personal access tokens if the token's lifetime is greater than
366 days`. To add an owner, add a matrix entry, create its secret, and name that secret in
`OWNER_ACCESS_TOKEN` of the `Prepare Secrets` step. No other configuration changes, but the docs
that list the owners (`README.md`, `AGENTS.md`, this file) and a chlog fragment ship in the same
change.

And these repository variables:
- `GIT_USER_NAME` - Git committer name, `autoupdate[bot]`
- `GIT_USER_EMAIL` - Git committer email, the bot's no-reply address
  `368061565+rios0rios0-bot@users.noreply.github.com`; GitHub verifies a signature only when the
  commit's email belongs to the account holding the key

### Common Failure Scenarios
- **"at least one provider must be configured"**: autoupdate read `.autoupdate.yaml` directly; pass `--config` a copy with a single-owner `providers` block appended. Do not add providers to `.autoupdate.yaml` itself — the workflow appends its own `providers:` key, and a second one would duplicate it
- **"providers[0].token is required"** / **"providers[0].organizations must have at least one entry"**: the rendered `providers` block is incomplete; compare it with the `Render Owner Configuration` step
- **"ERROR: the 'SSH_SIGNING_KEY' secret is empty or not set"**: create the secret from the bot's private key file
- **"ERROR: the 'SSH_SIGNING_KEY' secret is not a passphrase-free OpenSSH private key"**: the secret holds a public key, a truncated key or a key protected by a passphrase; store the whole private key file
- **"ERROR: the '<SECRET>' secret is empty or not set"**: the matrix owner's token secret is missing, or `OWNER_ACCESS_TOKEN` in the `Prepare Secrets` step does not name it
- **`403 ... forbids access via a fine-grained personal access tokens`**: the owner's token was minted with a lifetime over 366 days; re-mint it with 366 days or less
- **Commits show as "Unverified"**: the key's public half is not registered on `rios0rios0-bot` as a *signing* key, or `GIT_USER_EMAIL` is not the bot's no-reply address
- **Missing secrets**: Workflow will fail if the owner's token or the `SSH_SIGNING_KEY` secret is not configured

### Making Changes
- Validate configuration changes with `yamllint .autoupdate.yaml`, and check that autoupdate parses a rendered config with `./autoupdate run --dry-run --config <file>`
- Owner reachability needs the owner's PAT, so the workflow's `Assert Owner Was Reached` step checks it on every run; it cannot be verified locally
- No build process required - this is a pure configuration repository

### Integration Points
- Main autoupdate tool repository: https://github.com/rios0rios0/autoupdate
- Managed repositories discovered via GitHub API from configured organizations
- GitHub Actions for automation scheduling

### Debugging
- Use `--dry-run` flag to preview changes without creating PRs
- Use `--verbose` flag for detailed logging
- Test configuration changes in a fork before applying to main repository

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
