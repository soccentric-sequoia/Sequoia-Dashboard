# Sequoia-Dashboard

## Overview
Sequoia-Dashboard is the operator web console for Sequoia test runs, built with Next.js and React in `webui/`. It runs as a Node application or Docker container, on port 3010 by default.

## How it fits
![How Sequoia-Dashboard fits in](docs/diagrams/system.drawio.svg)

It calls the Sequoia-Server REST API and reads its run and log event streams. The server address comes from `NEXT_PUBLIC_PLATFORM_SERVER` (default `http://localhost:8080`).

## Getting started
See [Getting started](docs/getting-started.md).
Background and earlier notes: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
