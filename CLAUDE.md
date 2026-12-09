# project-LFRic

Personal wiki and workspace for LFRic RSE work in collaboration with the Met Office.

## What This Repo Is

A website (built by para.site) + submodule collection serving as a personal knowledge base around LFRic. The site is built to `src/output/` and can be served locally or published to Cloudflare Pages.

## Submodules (`submodules/`)

| Path | Remote | Purpose |
|------|--------|---------|
| `submodules/arXiv-1809.07267` | `git@github.com:ickc/arXiv-1809.07267.git` | LaTeX source of the Adams et al. 2019 LFRic paper |
| `submodules/lfric_core` | `git@github.com:MetOffice/lfric_core.git` | Core infrastructure library (Fortran); mesh, fields, PSyclone, XIOS |
| `submodules/lfric_apps` | `git@github.com:MetOffice/lfric_apps.git` | Science applications: Momentum® Atm model, GungHo dynamical core |
| `submodules/LFRic-Atmosphere-Training` | `git@github.com:MetOffice/LFRic-Atmosphere-Training.git` | Self-learning training materials (Sphinx + Jupyter notebooks) |
| `submodules/Isambard3-LFRic-Env-Science-Suites` | `git@github.com:UniExeterRSE/Isambard3-LFRic-Env-Science-Suites.git` | Spack environments (GNU/NVIDIA) + Rose/Cylc suites for Isambard3 HPC |
| `submodules/PSyclone` | `git@github.com:stfc/PSyclone.git` | The source-to-source compiler; pinned to the release LFRic builds against (currently `v3.3.1`) |

After cloning: `git submodule update --init --recursive`

## LFRic Architecture

- **LFRic Core** — shared infrastructure: mesh (cubed-sphere), field types, halo exchanges, I/O (XIOS), PSyclone integration
  - Key components: `coupling`, `driver`, `inventory`, `lfric-xios`, `science`, `infrastructure`
- **LFRic Apps** — science layer on top of Core: Momentum® Atmosphere model (NWP/climate), GungHo dynamical core
- **PSyclone** — domain-specific compiler that separates science (kernel) code from parallelisation; generates MPI+OpenMP/OpenACC/CUDA code
- **Rose/Cylc** — workflow manager for running model suites; suites live in `rose-stem/` directories
- **Spack** — HPC package manager used for building LFRic on Isambard3

## Building the Website

The source lives in `src/`, built by [para.site](https://github.com/ickc/parasite) (`src/parasite.toml`) into `src/output/`, only what changed. Uses [pixi](https://pixi.sh) for environment management:

```bash
pixi run preview                # rebuild on save into src/output/, serving nothing
pixi run serve                  # the same, served at http://localhost:5500/ with live reload
pixi run build                  # build src/ into src/output/
pixi run linkcheck              # build, then check every link with lychee
pixi run linkcheck-except-429   # same, tolerating rate-limit responses; this is what CI runs
pixi run clean                  # remove src/output/ and src/.para/
```

### Shared configuration

The site was built with Quarto until December 2026, and para.site's quarto theme
builds the same pages. `src/shared.scss`, `src/_mobile-toc.html`,
`src/_paragraphic.html` and `src/graph.md` came from
[ickc/quarto-template](https://github.com/ickc/quarto-template) and are this site's
own now. Its settings (title, navbar, `url`, …) are in `src/parasite.toml`, its own
styles in `src/custom.scss`; the two `.scss` files are the source of the compiled
Bootstrap themes in `src/_para/site_libs/`.

### Deployment

The site is served by [Cloudflare Pages](https://pages.cloudflare.com) at
<https://lfric.kolen.dev>, from the Pages project `lfric-kolen-dev`. It is not a
GitHub Pages site, so nothing here needs a `.nojekyll` marker or a committed
`docs/` — the rendered output stays untracked and is uploaded straight to
Cloudflare.

`.github/workflows/ci.yml` does the whole thing:

1. **build** — `pixi run build`, then `pixi run linkcheck-except-429`, then
   uploads `src/output/` as an artifact.
2. **deploy** — downloads that artifact and hands it to
   `wrangler pages deploy src/output --project-name=lfric-kolen-dev --branch=<ref>`.

The build runs once and the deploy is gated on it, so a broken link stops the
publish. `--branch` is what decides production from preview: `main` lands as the
deployment `lfric.kolen.dev` serves, every other branch lands as a preview at
`https://<branch>.lfric-kolen-dev.pages.dev`. It has to be passed explicitly,
because the deploy job only downloads the built artifact and so has no `.git` for
wrangler to infer the branch from. Pull requests from forks run the build only.

CI does **not** check out `submodules/`. Four of the six are private Met Office
or partner repositories that a CI token cannot reach, and the render does not
need them: the site's folder is `src/`, and the two notebooks under it are
committed with their outputs. Keep it that way — a page that reads from
`submodules/` at render time would break the build on a fresh clone.

The credentials — `CLOUDFLARE_API_TOKEN` (scoped to *Cloudflare Pages: Edit*)
and `CLOUDFLARE_ACCOUNT_ID` — live in the repository's `production` and
`preview` **environments**, not in its repository secrets. That is why the
deploy job names an environment: a job that does not cannot read them, and
`secrets.CLOUDFLARE_API_TOKEN` silently expands to the empty string rather than
failing outright.

The link check runs against the freshly built `src/output/` on disk, never against the
deployed site, which is why `lychee.toml` drops `sitemap.xml` and `robots.txt`
from the crawl: they contain only absolute self-references, so fetching them
would report on whatever is already live rather than on the output about to be
published. For the same reason the linkcheck tasks pass `--root-dir`: `404.md`
links from the site root rather than relatively, and without a root directory
lychee cannot resolve a `/`-prefixed link against a local file. It has to be an
absolute path, so it lives in the pixi task rather than in `lychee.toml`.

### `src/404.md` — the not-found page

It is built to `src/output/404.html`, and Cloudflare Pages serves it, with a 404 status,
for any URL matching no file. Its presence in the output root is the whole
configuration: Pages infers a project's not-found behaviour from the files it is
given, and a site with no `404.html` answers with `index.html` instead, so an
unknown URL lands on the home page. Being outside the navbar, it appears in no
menu, and the site keeps it out of `sitemap.xml` and the search index.

The one thing to know when editing it: because it is served at URLs of any depth,
the site writes its links and assets from the site root (`/glossary.html`) rather
than relatively, which it can only do because `url` is set in `src/parasite.toml`.
Links in the source are still written the normal way, to the source file — the
build handles the rest.

### `src/fortran/` — a nested pixi project

The Fortran tutorial page is its own pixi workspace inside the site's tree, because it needs a compiler and a notebook stack that the site build must not depend on.

- `_pair/index.md` is the source to edit; `index.ipynb` is generated from it by jupytext and is **committed with its outputs**, because the site renders a notebook from its stored outputs and never executes it (as Quarto did not). So `pixi run build` at the repo root still needs nothing but para.site.
- `pixi run execute` (inside `src/fortran/`) syncs the pair in, re-runs the notebook, strips execution timestamps via `python -m fortran_tour.nbclean`, and syncs back. Run it after editing `_pair/index.md`.
- The environment holds no Jupyter frontend. The notebook is opened from a JupyterLab installed elsewhere via [`pixi-kernel`](https://github.com/renan-r-santos/pixi-kernel), hence the recorded kernelspec `pixi-kernel-python3`; `pixi run execute` overrides it with `python3`, which is what `ipykernel` registers inside the environment.
- Fortran cells use a `%%fortran` magic (`src/fortran_tour/magic.py`) that drives gfortran — a small build system, not a REPL. LFortran's Jupyter kernel was evaluated and rejected; see §0 of the page.
- `demo/` is a scratch build area with automatic module-dependency scanning (`fortdep.py`), plus a CLI example and a miniature PSyKAl stack.

### `src/psyclone/` — a second nested pixi project

The PSyclone tutorial page, same arrangement as `src/fortran/` (edit `_pair/index.md`, `pixi run execute`, `.ipynb` committed with outputs) but no cell magic: PSyclone is a Python package, so the notebook drives it in-process.

- `psyclone = "3.3.*"` is a deliberate pin, not a floor. The page runs LFRic's *real* optimisation scripts unmodified, and PSyclone's Python API moves between minor releases — 3.3 shifted `OMPParallelTrans` and renamed every `Dynamo0p3*Trans` to `LFRic*Trans`. Bump only when `lfric_apps` does, then re-run and re-read the diffs.
- `src/psyclone_tour/` is presentation only: `show` emits Fortran as fenced markdown so the site highlights it, `tree` forces `Node.view(colour=False)`, `diff` shows what a transformation changed, `run` shells out for the CLI-only parts. See `DESIGN.md`.
- The page processes real source from `submodules/{lfric_core,lfric_apps}`, so it depends on submodule state; `psyclone_tour.paths.check()` in the first cell fails loudly if they are absent.
- `demo/` is a self-contained PSyKAl triplet (kernel, `.x90` algorithm, optimisation script). `GH_INC` on `W1` on purpose — a continuous function space is what makes colouring, the halo-depth loop bound and the `cmap` indirection appear. Nothing in it compiles; the artifact is the generated source.
- PSyKAl-mode invocations must pass `--config submodules/lfric_core/etc/psyclone.cfg`. It is not decoration: `COMPUTE_ANNEXED_DOFS` in it changes the generated loop bounds.

## Key Institutional Context

- **Met Office** owns `lfric_core` and `lfric_apps`; contributions require signing the [Momentum CLA](https://github.com/MetOffice/Momentum/blob/main/CLA.md)
- **MetOffice GitHub org** enforces SAML SSO — SSH keys must be authorized for the org before cloning/fetching
- **Isambard3** is a UK Tier-2 HPC facility; LFRic builds there use Spack with GNU (gfortran) or NVIDIA (nvfortran) toolchains
- **XIOS** is used for parallel I/O; pinned to IPSL GitLab mirror revision 2252 (old SVN endpoint retired)
- Rose/Cylc suites use `rose stem` for CI and `cylc vip` for submission; requires SSH agent for the scheduler host

## Explainer Notes (house tone)

`src/paper-explained.md` is the model for personalized explainer documents; the full style spec lives in the `explain` skill (`.claude/skills/explain/SKILL.md`). Short version: ground-up rebuild in logical order (not source order); math formalism first; bridges into the reader's fields (CMB data analysis, statistics, JAX); footnotes (not blockquotes) for asides and etymology; mark interpretive claims *(gloss)* vs. source claims; summary table at the end; British spelling. Style ancestors: earlier notes of the same kind kept outside this repo (`tokenization_notes.md`, `adamw_notes.md`).

## External Links

- LFRic Core docs: https://metoffice.github.io/lfric_core/
- LFRic Apps docs: https://metoffice.github.io/lfric_apps/
- Training: https://metoffice.github.io/LFRic-Atmosphere-Training
- Simulation Systems discussions: https://github.com/MetOffice/simulation-systems/discussions/categories/lfric
- Working Practices: https://metoffice.github.io/simulation-systems/index.html
