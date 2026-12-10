# lfric.kolen.dev

A personal wiki and workspace for LFRic RSE work in collaboration with the Met
Office, published at <https://lfric.kolen.dev>.

The site is built from `src/` by [para](https://github.com/ickc/parasite-rs) (`src/parasite.toml`), with
[pixi](https://pixi.sh) providing the toolchain, and deployed to
[Cloudflare Pages](https://pages.cloudflare.com) by GitHub Actions.

```bash
git submodule update --init --recursive   # only needed to re-run the notebooks
pixi run para-install                     # once per machine: para into ~/.local/opt/para
pixi run build                            # build src/ into src/output/
pixi run linkcheck                        # build, then check every link
```

See [CLAUDE.md](CLAUDE.md) for the layout, the submodules, and how deployment
works.
