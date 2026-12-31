# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot) when working with code in this repository.

## What This Repo Is

Configuration-only repository that runs [autoupdate](https://github.com/rios0rios0/autoupdate) five days a week via GitHub Actions. No source code to build — just YAML config and workflow files.

## Key Files

- `.autoupdate.yaml` — global autoupdate configuration: fork exclusion. It carries **no** `providers` block; the workflow appends a single-owner one per matrix job. It carries no signing settings either: the workflow writes `~/.gitconfig` so every commit is signed with the bot's SSH key.
- `.github/workflows/autoupdate.yaml` — runs at 09:00 UTC every day but Monday and Wednesday, one matrix job per owner (see below). Those two days belong to `autobump-automation` and to the documentation refresh of `config-automation`, so the three never open conflicting pull requests in one repository on the same day; check both before changing the cron. It installs Flutter because the runner image lacks the Dart SDK, which Flutter bundles. It installs a pinned Corepack, in a folder of its own ahead of the image's tools in `PATH`, because the image's Yarn 1 refuses a project whose `packageManager` names another version and the image has no pnpm.
- `.github/workflows/claude-mention.yaml` and `claude-review.yaml` — Claude Code assistant and PR review workflows (delegate to reusable workflows in `rios0rios0/pipelines`).
- `.github/workflows/release.yaml` — tags releases on push to `main` (delegates to reusable workflow in `rios0rios0/pipelines`).
- `.github/workflows/checks.yaml` — PR gate on `main`; delegates to the shared `rios0rios0/pipelines` checks (rebase status and the changelog-fragment rule). This is what fails a PR that omits its chlog fragment.

## Architecture: File-Based Secrets

AutoUpdate never reads credentials from environment variables. Instead:
1. The `Prepare Secrets` step writes the matrix job's owner token and `SSH_SIGNING_KEY` to `.secure_files/` as owner-only files (`umask 077`, which `ssh-keygen` requires of a private key); no later step receives the values. Its `OWNER_ACCESS_TOKEN` names every owner's secret and picks the one in `matrix.owner.secret`: GitHub cannot tell which secret a name computed from the matrix needs, and would hand the runner every secret of the repository.
2. The rendered config references the token file (`token: '.secure_files/github_access_token.key'`), and `~/.gitconfig` names the key file in `user.signingkey` with `gpg.format = ssh`, so AutoUpdate signs every commit through `ssh-keygen -Y sign`.
3. The cleanup step removes `.secure_files/` on every run (including failures).

## Architecture: One Job Per Owner

Every owner authenticates with its own token: rios0rios0-bot's classic PAT for `rios0rios0` (a
fine-grained PAT cannot reach a personal-account repository where its user is only a
collaborator) and, for each organization, the bot's fine-grained PAT, which is bound to that single
resource owner. The workflow therefore fans out with
`strategy.matrix.owner`, each entry pairing an owner with the secret holding its token, and
`fail-fast: false` so one broken token does not cancel the others. The `Render Owner
Configuration` step appends a single-owner `providers` block to a copy of `.autoupdate.yaml`.

AutoUpdate logs a discovery failure and still exits `0`, so the `Assert Owner Was Reached` step
fails the job when the log contains `Failed to discover repos in`/`Failed to initialize provider`
or shows no `Run complete:` summary. A non-zero error count in that summary is downgraded to a
warning, not a failure.

## Required Secrets and Variables (autoupdate workflow)

The workflow acts as the `rios0rios0-bot` machine user.

Secrets: `SSH_SIGNING_KEY`, the bot's passphrase-free OpenSSH private key, plus one token per owner —
`PERSONAL_ACCESS_TOKEN` (`rios0rios0`), the bot's classic PAT with the `repo` and `workflow` scopes,
and `MEDHUB_ACCESS_TOKEN` (`medhub-life`) and `MUNICIP_ACCESS_TOKEN` (`municip`), the bot's fine-grained
PATs with `Contents`, `Pull requests` and `Workflows` read and write and `Metadata` read. Every
fine-grained token's lifetime must be **366 days or less**; both organizations reject longer-lived
fine-grained tokens with a `403`.
`municip` was called `prefy`: until `MUNICIP_ACCESS_TOKEN` exists, the `Prepare Secrets` step falls
back to `PREFY_ACCESS_TOKEN`. The fallback is temporary; `README.md` lists the steps to remove it.

Variables: `GIT_USER_NAME` (`autoupdate[bot]`) and `GIT_USER_EMAIL`
(`368061565+rios0rios0-bot@users.noreply.github.com`, the bot's no-reply address: GitHub verifies a
signature only when the commit's email belongs to the account holding the key).

## Commands

```bash
# Install autoupdate binary locally
curl -fsSL https://raw.githubusercontent.com/rios0rios0/autoupdate/main/install.sh | sh -s -- --install-dir . --force

# Verify it works
./autoupdate --help

# Dry run against a single owner (will fail without credentials — expected).
# `.autoupdate.yaml` has no providers block, so append one first, as the workflow does.
./autoupdate run --dry-run --config /path/to/rendered-config.yaml

# Validate YAML syntax. There is no repo `.yamllint`, so default rules apply: expect a
# document-start warning and line-length errors on the long header comment lines
yamllint .autoupdate.yaml
```

## Conventions

- `CHANGELOG.md` is generated and never edited by hand — a change writes its own fragment with
  `chlog new --kind <Kind> --body '...'`, and the kinds are the
  [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) categories.
- Commit messages and branch names follow conventions in the [Development Guide](https://github.com/rios0rios0/guide/wiki).
- Release branches use `bump/x.x.x` naming.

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
