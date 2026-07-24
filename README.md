# MECH — interpretability studio and research workbench

[![CI](https://github.com/jamie-legg/mech/actions/workflows/ci.yml/badge.svg)](https://github.com/jamie-legg/mech/actions/workflows/ci.yml)

Open-source infrastructure for notebook-native mechanistic-interpretability
research. MECH combines an interactive model workbench, an auditable control
plane, pull-based GPU workers, and the Jacobian-lens/J-space module.

Production research control plane for [mech.syn.gl](https://mech.syn.gl), plus the existing
Jacobian-lens/J-space interpretability module.

The workbench turns theories into explicit mechanisms, predictions, falsifiers, controls, and
certificate targets; schedules structured jobs onto a pull-based GPU worker; and preserves logs and
content-addressed artifacts. Authentication uses the existing `auth.syn.gl` authorization-code SSO.

## Surfaces

- `/` — SSO-protected theory, experiment, worker, and run workbench;
- `/jspace/` — the original Qwen3-1.7B Jacobian-lens demo, mounted as a protected module;
- `/worker/v1/*` — bearer-authenticated worker protocol;
- `/downloads/mech-worker.tar.gz` — reproducible 3090 worker bundle;
- `/downloads/mechctl.py` — zero-dependency research-agent client;
- `/health` — public control-plane liveness.

## Development

The J-space service retains its existing CPU-only environment:

```bash
uv sync
./scripts/run.sh
```

Run the control-plane contract tests without model dependencies:

```bash
python3 -m unittest discover -s tests -v
python3 scripts/check_release.py
```

Run the notebook Studio:

```bash
cd studio
npm ci
npm run dev
```

The Studio defaults to a light, readable notebook interface and keeps agent
turns running independently of the browser connection. Cursor, Claude Code,
and Codex adapters use their own supported subscription login stores; see
[docs/AGENT_SESSIONS.md](docs/AGENT_SESSIONS.md).

Run the full API lifecycle against an environment containing FastAPI:

```bash
MECH_ENV=development PYTHONPATH=. .venv/bin/python scripts/smoke_workbench.py
```

## Production

`scripts/deploy-production.sh` is idempotent on `uk` from `/data/mech`. It creates the dedicated
`mech-workbench` system user/data directory, preserves existing secrets on later runs, registers the
OAuth client, builds the worker bundle, installs hardened systemd/nginx definitions, and verifies both
services before moving traffic. It does not restart the 4.4 GB J-space process when only control-plane
files change; use the existing J-space deployment path when its backend or model configuration changes.

The 3090 installer separately creates a locked-down `mech-worker` system identity; research jobs do
not run as the machine owner's normal account.

RTX 3090 setup: [docs/GPU_3090_SETUP.md](docs/GPU_3090_SETUP.md).
Agent connection: [docs/AGENT_ACCESS.md](docs/AGENT_ACCESS.md).
Production runbook: [docs/OPERATIONS.md](docs/OPERATIONS.md).
Regeneration experiment: [docs/REGENERATION_RC1.md](docs/REGENERATION_RC1.md).

Environment and data boundaries: [docs/ENVIRONMENT.md](docs/ENVIRONMENT.md).
Persistent agent sessions: [docs/AGENT_SESSIONS.md](docs/AGENT_SESSIONS.md).
Security policy: [SECURITY.md](SECURITY.md).

## License

MECH is licensed under the [Apache License 2.0](LICENSE). The vendored `jlens`
reference implementation retains its upstream Apache-2.0 license and
attribution; see [NOTICE](NOTICE) and `vendor/JLENS_LICENSE`.
