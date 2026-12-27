# Getting started with Sequoia-Dashboard

## Prerequisites
Node.js and npm for local development, or Docker. A running Sequoia-Server for live data.

## Build
```bash
make build      # Docker image
```

## Run
```bash
make install
make dev        # development server, port 3010
```

Or `make docker-run` for the container.

## Test
```bash
make test
make lint
```

`make docker-test` runs the tests in a container.

## Troubleshooting
- `contract-tests/Makefile` has lost its line breaks and `make` cannot parse it.
- The `.claude` and `tools/validate` shell scripts fail a syntax check.
- The old README links `docs/req.md`, `docs/WEB_FINDINGS.md`, `docs/AUDIT.md` and a `dashboard-architecture` skill file, which are not in the repository.
