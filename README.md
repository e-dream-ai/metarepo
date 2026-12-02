# Metarepo

Coordinating top-level repository for **Infinidream**

Infinidream is built as a set of [specialized repositories](https://github.com/orgs/e-dream-ai/repositories) rather than a monorepo. This metarepo is the place where those repositories come together.

## What lives here

- [`docs/`](docs/) — design documents, plans, security scans
- [`CLA.md`](CLA.md), [`CONTRIBUTING.md`](CONTRIBUTING.md) — project-wide policies
- [`AGENTS.md`](AGENTS.md) — guidance for AI coding assistants working across the project
- Sibling checkouts of the component repositories (see below), cloned alongside this one for convenience

This repo deliberately does **not** contain application code. Each service lives in its own repository and is developed, built, and deployed independently.

Issues are tracked with a [GitHub Project](https://github.com/orgs/e-dream-ai/projects/1).
