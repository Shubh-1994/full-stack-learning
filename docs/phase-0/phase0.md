# Phase 0 — Tooling and repo skeleton

> **Maintained by the assistant.** This is the technical record of what was
> built / decided / verified during Phase 0. For your personal learning
> notes, questions, and resources, see [`notes.md`](notes.md) in this folder.

## Goal

Have every required tool installed and a clean monorepo layout so future
phases just drop files into the right place.

## Branch

`main` (Phase 0 is foundation only — no feature branch needed).

## What was built

| Item | Details |
| --- | --- |
| Folder skeleton | `backend/`, `frontend/`, `infra/`, `docs/`, `.github/workflows/` (all empty for now) |
| `.gitignore` | Six categories: OS, IDE, Python, Node, env files, Terraform, GCP keys |
| `README.md` | Project goal, locked stack table, folder layout, 15-item progress checklist |
| `docs/phase-0/phase0.md` | This file — assistant-maintained technical record |
| `docs/phase-0/notes.md` | Your personal notes (you write into it) |

## Tools verified on this machine

| Tool       | Found version       | Required | Status |
| ---------- | ------------------- | -------- | ------ |
| Homebrew   | 5.1.0               | any      | OK     |
| Python     | 3.12.0              | 3.12+    | OK     |
| Node       | 22.12.0 (via nvm)   | 20+      | OK     |
| Docker     | 24.0.7 + Compose v2.23, daemon running | any | OK |
| git        | 2.50.1              | any      | OK     |
| gcloud     | not installed       | Phase 6+ | DEFER  |
| terraform  | not installed       | Phase 13+| DEFER  |

## Install commands saved for later (do NOT run now)

```bash
# Before Phase 6 — Google Cloud SDK
brew install --cask google-cloud-sdk
gcloud init
gcloud auth application-default login

# Before Phase 13 — Terraform
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

## GitHub remote wiring (Phase 0 housekeeping)

- Remote `origin` set to `https://github.com/Shubh-1994/full-stack-learning.git`
- Auth: HTTPS + Personal Access Token, cached in macOS Keychain via
  `git config --global credential.helper osxkeychain`. The token only needs
  to be pasted once per machine; future pushes are silent.

## Decisions logged

- **Monorepo** over polyrepo (frontend, backend, infra evolve together).
- **HTTPS + PAT** over SSH for GitHub auth (simpler today; SSH is an
  option later if preferred).
- **Defer `gcloud` and `terraform` installs** until the phase that
  actually uses them.

## Takeaways (canonical)

1. A clean monorepo skeleton + `.gitignore` from day one prevents three
   classes of accidental commits: secrets, build artefacts, infra state.
2. A `git commit` only writes to your local `.git/`. Nothing reaches
   GitHub until `git push`.
3. Tool installs are best deferred — install at the moment you need them
   so you remember what each one is for.
4. Empty folders are not tracked by git; they appear in the repo on
   GitHub only once a file is added inside them.

## Definition of done

- [x] Five folders exist.
- [x] `.gitignore` covers the six required categories.
- [x] `README.md` has goal, stack table, folder layout, progress checklist.
- [x] `docs/phase-0/phase0.md` exists (this file).
- [x] `docs/phase-0/notes.md` exists with personal-notes scaffolding.
- [x] All required tools verified; install commands captured for the
      deferred ones.
- [x] Remote `origin` configured and the initial push succeeded.
