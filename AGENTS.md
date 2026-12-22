# AGENTS.md — Sinar/onboarding

## What this repo is

Zensical (Material theme) documentation site, published at
https://onboarding.sinarproject.org via GitHub Actions → GitHub Pages.
Content under `docs/` is the source of truth.

## Commands

- `uv sync` — install dependencies
- `uv run zensical serve` — live preview at http://127.0.0.1:8000/
- `uv run zensical build` — static build into `site/` (gitignored)

Run a build before committing content changes.

## Prerequisites

- [uv](https://docs.astral.sh/uv/) — build tool, see Commands
- [gh CLI](https://cli.github.com/manual/installation) — authenticated
  via `gh auth login` with a token that has `repo`, `read:org` and
  `project` scopes; the org-level GraphQL workflows in this file
  (project membership, issue fields) fail without the `project` scope
- `gh` resolves the repo from the git remote — commands run as
  `Sinar/onboarding` by default

## CI/CD conventions

- `.github/workflows/deploy.yml`: PRs → build-only; push to `main` →
  build + deploy-pages. Path-filtered to `docs/**`, `zensical.toml`,
  `pyproject.toml`, the workflow itself — README/template-only PRs
  correctly get no CI run
- Pages: source = GitHub Actions, custom domain
  `onboarding.sinarproject.org` (first-time setup in README Deployment)

## Testing

- This repo has **no unit-test framework** — it is a Zensical docs
  site; validation is functional, performed by the build itself
- `uv run zensical build` validates all internal links and footnotes
  by default (unresolved references, invalid links and anchors)
- Local preview (`uv run zensical serve`) runs the same build +
  validation, plus manual visual checks; CI runs the identical build
- Only the deploy job is CI-exclusive — it skips PRs by design and
  is validated post-merge on push to `main`
- **External links are not validated** — the build never fetches
  external URLs; verify them manually (or via a link-checking pass)
  when adding content, and never carry over URLs from source
  documents unverified
- **Verify external links sandboxed** — when checking external
  (especially possibly-hijacked) URLs, use server-side fetch tools
  or sandboxed environments; avoid raw local fetches
  (curl/wget/local link checkers) against untrusted domains
- PR checklist "tests" items: point at build/CI evidence — for
  workflow changes, cite the run that validates the change (build
  pre-merge, deploy post-merge); never leave a checklist box
  unchecked with only an "(n/a)" note

## Content conventions

- Every content page follows the structure in CONTRIBUTING.md
  ("Writing a content page"): key concept → how it works/participate →
  Videos / Slides / Core reading → See also. Omit empty sections
- Sections need an `index.md` to serve at their path (`/culture/`,
  `/open-knowledge/`); child pages at `/<section>/<page>/`
  (Zensical `use_directory_urls`)
- Content issue work: use the `Content page` issue template
  (`.github/ISSUE_TEMPLATE/content_page.md`)
- Source documents (`*.docx`, `*.pptx`) are local-only, gitignored —
  never commit them; content derived from them goes in `docs/`
- `docs/culture/code-of-conduct.md` mirrors the repo's
  `CODE_OF_CONDUCT.md` — update both together. Exception: the page's
  Enforcement section deliberately defers to the Get Involved page
  for contact (no email on the site, pending a spam-resistant
  reporting channel)

## GitHub conventions

- Issue/PR bodies follow the repo's templates
  (`.github/ISSUE_TEMPLATE/`) even when created via `gh` CLI
- Issue/PR comments must be **self-contained**: inline the full
  content in the comment. Never reference drafts that exist only in
  a working session or untracked files ("as approved/drafted
  earlier" points nowhere for issue readers)
- GitHub issue/PR content must link files with their GitHub web
  (blob) URL — e.g.
  `https://github.com/Sinar/onboarding/blob/main/README.md` — never
  the non-web form (`.../onboarding/main/README.md`) or a bare repo
  path, so every link resolves for issue readers
- Issue #4 (open-culture flow structure) is type **Feature**, tracked
  in org project **Site content Project Management** (#12); follow-up
  comments on it are styled as feature updates
- Commit style: conventional prefixes — `docs:`, `ci:` (see git log)
- Fill PR tracking fields on creation, regardless of who (or what)
  creates the PR: labels matching the change type (`bug` /
  `documentation` / `enhancement`, or `ci` for workflow/config
  changes), the milestone inherited from the resolved issue (or the
  current repo milestone), and project 12 membership — set via
  `gh api` (REST/GraphQL); `gh pr edit` is broken for these fields
  (Projects-classic deprecation)
