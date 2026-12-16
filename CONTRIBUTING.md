# Contributing to Mariphony

Thank you for contributing to the **Mariphony** open-source marine bioacoustics and ocean sound research ecosystem.

## Ecosystem Architecture & Schema Rules

- **`mariphony-spec`** is the single source of truth for Ocean Sound EOV schemas, ISO 18405:2017 standardized acoustic quantities, Hybrid Millidecade Spectra (HMD), and the `BIO / GEO / ANT` multi-taxa ontology. Any schema or unit change must land in `mariphony-spec` first before downstream repositories adopt it.
- All physical equations and regulatory criteria must cite peer-reviewed literature or published standards (e.g., ISO 18405:2017, JCGM 100:2008 GUM, Jensen et al. 2011, Southall et al. 2019, NOAA/NMFS 2024 NMFS-OPR-71) in docstrings and `README.md`.
- Never commit `.venv/`, `node_modules/`, `dist/`, `firmware/build/`, large raw audio (`*.wav`), or temporary databases (`*.sqlite*`).

## Local Verification Checklist

Before opening a pull request, run the full verification suite for the repository you modified:

### Python Repositories (`spec`, `physics`, `vault`, `ai`, `twin`, `policy`, `hw/tools`)

```bash
uv sync --extra dev
uv run ruff format --check .
uv run ruff check .
uv run mypy src tests api   # or `uv run mypy src tests` where no api/ exists
uv run pytest -q
```

### C11 Embedded Firmware (`mariphony-hw/firmware`)

```bash
cmake -S firmware -B firmware/build -DCMAKE_BUILD_TYPE=Release
cmake --build firmware/build --parallel
ctest --test-dir firmware/build --output-on-failure
```

### Web Frontend (`mariphony-studio/web`, `mariphony-physics/web`)

```bash
npm ci
npx tsc --noEmit
npm run build
```

## Commit & Pull Request Guidelines

- Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat(physics): ...`, `fix(vault): ...`, `docs: ...`).
- Keep pull requests focused, include deterministic unit tests (mocking any network requests so CI remains 100% offline-reproducible), and confirm all GitHub Actions checks pass.
