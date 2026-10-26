# Getting Started

_Part of the atlas-ops wiki._

[Home](Home) | [Getting Started](Getting-Started) | [Index](Index-Command) | [Search](Search-Command) | [Trigger](Trigger-Command) | [Development](Development)

## Requirements

- [uv](https://docs.astral.sh/uv/)
- Python 3.10 (pinned in `.python-version`; uv selects it automatically)

## Quick start

```bash
# Create .venv and install runtime + development dependencies
uv sync

# Run the CLI
uv run atlas-ops --help
```

## Configuration

Put Atlas API credentials in `.env` (an API key from the Atlas Organization Access
Manager):

```bash
cp .env.example .env
# Edit .env and set ATLAS_PUBLIC_KEY / ATLAS_PRIVATE_KEY
```

You can also preset `ATLAS_PROJECT_ID` and `ATLAS_CLUSTER_NAME` in `.env`; they are
used when the corresponding options are omitted.

To avoid creating a temporary database user, provide an existing user through
`ATLAS_DB_USERNAME` / `ATLAS_DB_PASSWORD` (or `--db-username` / `--db-password`).
Both values are required; providing only one is an error. Passwords passed on the
command line end up in shell history, so prefer `.env` or environment variables.

At startup the tool searches upward from the current working directory for the
nearest `.env` and loads it. Variables already exported in the shell take precedence
over file values, so a temporary override can look like this:

```bash
ATLAS_PUBLIC_KEY=... ATLAS_PRIVATE_KEY=... uv run atlas-ops index ./examples/indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0
```

`.env` is ignored by git, so credentials are not committed accidentally. You can
also skip `.env` entirely and export the variables directly.
