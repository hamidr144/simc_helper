# Repository workflow

SimC Helper is a Python/FastAPI master and SimulationCraft worker cluster with a
vanilla JavaScript web UI.

## Project guide

- `README.md`: overview, setup and usage.
- `src/web/`: FastAPI master and static browser UI.
- `src/worker.py`, `src/cli/`, `src/core/`: worker execution, simulation commands
  and shared application logic.
- `utils/` and `examples/`: operational tools and safe configuration templates.
- `tests/`: Python regression tests and browser-independent JavaScript fixtures.
- `docs/`: detailed configuration, deployment and application documentation.

The application version comes from `pyproject.toml`; runtime resolution is in
`src/core/version.py`. Start with focused tests for the changed area; the full
Python suite runs with `python3 -m pytest -q`.

## Branches

| Branch | Deploys to | Version scheme |
|--------|-----------|----------------|
| `dev`  | Dev/test system (http://127.0.0.1:8001) | `vMAJOR.MINOR.PATCH-dev.N` (e.g. `v1.2.0-dev.3`) |
| `prod` | Production system (http://127.0.0.1:8000) | `vMAJOR.MINOR.PATCH` (e.g. `v1.1.0`) |
| `feature/<slug>` | — (short-lived, cut from `dev`) | — |

- `dev` is the integration branch; all ordinary work branches from it and merges back via PR.
- `prod` holds stable releases only. Never test on prod, and never ship to prod without explicit approval.
- Version format is [Semantic Versioning](https://semver.org):
  - **MAJOR** — breaking change (API/config/data incompatible)
  - **MINOR** — milestone feature merged to prod
  - **PATCH** — hotfix on prod, or fix before the next milestone
  - **`-dev.N`** — prerelease; N advances with each deploy to the dev system. When dev merges to prod, the suffix drops (`1.2.0-dev.7` → `v1.2.0`).
- The current release version lives in `pyproject.toml` (`version = ...`). Every PR that changes code carries the version bump as its last commit. Docs-only PRs are version-exempt.

## Day-to-day: change → dev

1. `git switch dev && git pull`
2. `git switch -c feature/<slug>` — one task, one branch. Never commit directly to `dev` or `prod`.
3. Implement, add/adjust tests.
4. Test on the **dev system** (see below). Never test on prod.
5. Push the branch and open a PR against `dev`. CI runs checks on every PR — no checks ≠ passing checks.
6. Address review feedback with follow-up commits on the same branch.
7. Bump `pyproject.toml` to the next `X.Y.Z-dev.N` as the last commit before requesting final review.
8. Merge the PR once approved and CI is green, then tag the merge commit `vX.Y.Z-dev.N` and deploy to the dev system.

## Milestone: dev → prod

A milestone is ready when the main feature is **completed, tested on the dev system, and documented (README/docs updated)**.

Before opening the milestone PR, prepare the `CHANGELOG.md` entry for the new version — regenerate from `git log --oneline prod..dev` and consolidate to user-visible changes under `### Features` / `### Improvements` / `### Bug fixes` (security fixes go under Bug fixes). The changelog update ships in the milestone PR together with the version bump.

Milestone flow:

1. Cut `milestone/<version>` from `dev`; open a PR targeting `prod`.
2. Merge once approved and CI has run.
3. Tag the merge commit `vX.Y.Z` on `prod`.
4. Deploy the prod system and verify `/health`.

Every merged milestone bumps the prod version (MINOR for features, MAJOR for breaking, PATCH for prod hotfixes). After a shipped milestone, rotate `dev` to the shipped prod merge commit so the dev line continues from the released state.

## The two systems

| | Prod system | Dev system |
|---|---|---|
| Compose project | `simc_helper` (existing data volumes — **never `down -v`**) | `simc-dev` (disposable data) |
| URL | http://127.0.0.1:8000 | http://127.0.0.1:8001 |
| Image tags | `simc-helper:latest` / `:latest-amd64` | `simc-helper:dev` / `:dev-amd64` (`IMAGE_TAG=dev` in `.env`) |

Always pass `-p` explicitly on deploy commands so an unqualified `docker compose` command never targets the prod volumes by accident.

### Deploy dev system

```bash
git pull
docker build -t simc-helper:dev . && docker build --platform linux/amd64 -t simc-helper:dev-amd64 .
docker compose -p simc-dev up -d --force-recreate simc-master simc-worker
curl -s http://127.0.0.1:8001/health
```

### Deploy prod system

```bash
git pull
docker build -t simc-helper:latest . && docker build --platform linux/amd64 -t simc-helper:latest-amd64 .
docker compose -p simc_helper up -d --force-recreate simc-master simc-worker
curl -s http://127.0.0.1:8000/health
```

Rollback: `git checkout <last-good-tag>`, rebuild, redeploy. `git checkout <tag>` detaches HEAD, so re-attach to the branch before the next deploy. Data lives in named volumes and survives either way.

## Quick rules

- Branch from `dev`; ordinary PRs target `dev`, milestone PRs target `prod`.
- CI runs on every PR; no checks ≠ passing checks.
- Prod is never used for testing, and no prod ship without explicit approval. Dev system data is disposable; prod data is not.
- Every prod deploy is from a tagged commit, with a version bump in its PR branch.
- Never put passwords, tokens, or secrets in source code, logs, or other deliverables.
