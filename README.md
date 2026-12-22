# Onboarding — Sinar Project

> General-purpose civic tech onboarding hub — guided introductions to projects,
> communities, and workflows for contributors and organizations.

This repository contains the source of the Sinar Project onboarding site,
built with [Zensical](https://zensical.org). Content lives under `docs/` and is
published at: **[onboarding.sinarproject.org](https://onboarding.sinarproject.org)**

## What is this?

The onboarding hub provides guided paths for newcomers to civic tech —
getting up to speed on projects, tools, communities, and workflows. The
content is open and reusable: any civic tech organization can adapt it for
their own onboarding needs.

The hub also hosts the **[Sinar Civic Tech Meetups community
handbook](https://onboarding.sinarproject.org/handbook/)** —
a Community of Practice introduction to civic tech in Malaysia.

Content sections in progress — **Open culture** and **Open knowledge** —
are being tracked in
[issue #4](https://github.com/Sinar/onboarding/issues/4).

## Key features

- Guided onboarding paths for civic tech projects, communities, and workflows
- Open and reusable — any civic tech organization can adapt the content
- Fast, searchable docs site built with [Zensical](https://zensical.org)

## Local development

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync                 # install dependencies (pyproject.toml + uv.lock)
uv run zensical serve   # live preview at http://127.0.0.1:8000/
uv run zensical build   # build the static site into site/
```

## Project structure

```
.
├── docs/                    # site content (Markdown pages)
│   ├── index.md             # home page
│   ├── culture/             # open culture, code of conduct,
│   │                        #   community, getting started
│   ├── open-knowledge/      # open source, open content,
│   │                        #   open standards
│   └── handbook/            # community handbook
├── .github/                 # issue & PR templates
│   └── workflows/           # build & deploy workflow
├── zensical.toml            # site configuration
└── pyproject.toml          # project & dependency configuration
```

## Content sources

Content under `docs/` is the source of truth for the site. The
original source documents (`*.docx`, `*.pptx`) are local-only and
gitignored — never committed; content derived from them lives in
`docs/`. External links are not validated by the build — see
[AGENTS.md](AGENTS.md#testing) for the verification conventions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a page and for local
preview steps. Please also read our [Code of Conduct](CODE_OF_CONDUCT.md).

## Deployment

Merges to `main` are automatically built and deployed to GitHub Pages
(custom domain `onboarding.sinarproject.org`) via GitHub Actions.
Pull requests run a build-only validation.

First-time setup (already applied — only needed if recreating the site):

- Repo Settings → Pages → Build and deployment → Source: **GitHub Actions**
- Custom domain: `onboarding.sinarproject.org`, then enforce HTTPS once
  the certificate issues
- DNS (Cloudflare, `sinarproject.org` zone): `CNAME` `onboarding` →
  `sinar.github.io`

## Adapting this site

This hub is open and reusable — any civic tech organization can run
their own onboarding site. To adapt it:

- `zensical.toml` — replace site name, URL, author, repo URL, copyright
- `README.md` — replace title, links, credits, and the custom domain
  in Deployment
- `CONTRIBUTING.md` and `.github/ISSUE_TEMPLATE/` — replace org
  channels and contribution guidelines
- Licenses stay: code is AGPL-3.0, and documentation content is
  CC BY-SA 4.0 — attribution and share-alike are required when reusing
  the content
- Enable GitHub Pages: Settings → Pages → Source: **GitHub Actions**,
  add your custom domain, and point DNS at your org's Pages host —
  see the first-time setup note in Deployment

## License

This repository is dual-licensed:

- **Code & configuration** — [AGPL-3.0](LICENSE)
- **Documentation content** under `docs/` —
  [CC-BY-SA-4.0](LICENSE-CONTENT.md)

## Credits

Initial content adapted from
[Sinar's onboarding doc](https://docs.google.com/document/d/1_lN_PvuHXsP4tpgCNV_TJTDlrnK3X2Cjbq7GCX6VY3s/edit?usp=sharing).
Maintained by [@samqi](https://github.com/samqi). Contributions welcome.
