# Trigger Command

_Part of the atlas-ops wiki._

[Home](Home) | [Getting Started](Getting-Started) | [Index](Index-Command) | [Search](Search-Command) | [Trigger](Trigger-Command) | [Development](Development)


Synchronize local App Services trigger definitions to the target project's
`Triggers` app. Database triggers are cluster-scoped; scheduled triggers are
included. With `--export`, write definitions to JSON files instead.

The command uses the App Services Admin client (`AtlasAppAdminClient`) and Atlas
Admin credentials. It does not connect to MongoDB or create a temporary database
user.

```bash
# Sync local definitions to the target Triggers app
uv run atlas-ops trigger ./triggers \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0

# Export triggers to a directory
uv run atlas-ops trigger ./exported-triggers \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0 --export
```

Arguments:

- `DIRECTORY`: input directory with `*.json` trigger files in the default mode;
  output directory with `--export` (must already exist)

Options:

- `-g, --project-id`: project ID; falls back to `ATLAS_PROJECT_ID`, then prompts
- `-c, --cluster`: cluster ID or name; falls back to `ATLAS_CLUSTER_NAME`, then prompts
- `-e, --export`: export triggers instead of syncing definitions

## Trigger sync

The target app must be named `Triggers`. Remote triggers are matched by
`trigger.name`, so the local trigger name is the stable key across environments.

- **Create**: create the function first using a unique generated name
  (`Atlas_Triggers_<trigger>`, with a numeric suffix when needed), then create the
  trigger with `function_id` set to the new function
- **Update**: fetch the current remote trigger and use it as the template, overlay
  the local `name`, `type`, `disabled`, and `config`, then update the target
  function associated with that trigger. Target-only values such as
  `config.service_id`, `config.clusterName`, `function_id`, and `function_name` are
  preserved
- **Delete**: remote triggers missing from the local files are deleted after
  confirmation. The API leaves the associated function behind, so the function is
  also deleted when no remaining trigger references it; shared functions are kept
- **Identical**: skipped

Database triggers need a target data source for the selected cluster when they are
created; existing triggers keep their target `service_id`. Scheduled triggers do not
need a data source.

Before applying changes, a preview is shown and must be confirmed (default: no):

```text
Trigger change preview (3 trigger(s)):

| Trigger      | Type      | Action |
| ------------ | --------- | ------ |
| new-trigger  | DATABASE  | create |
| changed      | SCHEDULED | update |
| removed      | DATABASE  | delete |
| unchanged    | DATABASE  | identical |
```

Before the prompt, a warning is printed:

```text
Heads up! triggers in <organization> → <project> → <cluster> will be changed!
```

The warning is yellow with the organization, project, and cluster names in green.
In terminal output, `create` is green, `update` is yellow, and `delete` is red;
`identical` and the table headers stay unstyled. After confirmation, the final
summary uses the same rows:

```text
Trigger sync complete: 1 created, 1 updated, 1 skipped, 1 deleted; 1 orphan function(s) deleted.
```

## Trigger file format

One file per trigger, named only after the trigger: `<trigger>.json`. Database
triggers include `database` and `collection`; scheduled triggers do not.

Database trigger (`on-insert.json`):

```json
{
  "database": "exampleDB",
  "collection": "example",
  "trigger": {
    "name": "on-insert",
    "type": "DATABASE",
    "disabled": false,
    "config": {
      "database": "exampleDB",
      "collection": "example",
      "operation_types": ["INSERT"]
    }
  },
  "function": {
    "private": true,
    "source": "exports = function(changeEvent) { ... };"
  }
}
```

Scheduled trigger (`nightly.json`):

```json
{
  "trigger": {
    "name": "nightly",
    "type": "SCHEDULED",
    "config": {
      "schedule": "0 0 * * *"
    }
  },
  "function": {
    "private": true,
    "source": "exports = function() { ... };"
  }
}
```

The local files intentionally omit environment-specific values: `appId`,
`appName`, trigger `function_id` / `function_name`, `event_processors`,
`config.service_id`, `config.clusterName`, and function `name` / `run_as_user_id`.
Server-managed `_id` and `last_modified` values are also omitted. Trigger names
must be unique because the name is also the filename and sync key.

## Trigger export mode

`--export` writes one file per trigger using the format above and removes local
`*.json` files not produced by the export. It:

- Scans standard apps and the special `atlas` product app
- Keeps `DATABASE` triggers linked to the target cluster and all `SCHEDULED`
  triggers
- Fetches each trigger's associated function
- Rejects duplicate trigger names and sanitizes unsafe filename characters
- Prints a per-scope summary:

  ```text
  Trigger export summary (4 file(s) from /path/to/exported-triggers):

  | Scope             | Triggers |
  | ----------------- | -------: |
  | exampleDB.example |        2 |
  | exampleDB.other   |        1 |
  | scheduled         |        1 |
  | **Total**         |    **4** |
  ```

The Atlas API key needs App Services admin access for the project, for example
Project Owner.
