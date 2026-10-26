# Index Command

_Part of the atlas-ops wiki._

[Home](Home) | [Getting Started](Getting-Started) | [Index](Index-Command) | [Search](Search-Command) | [Trigger](Trigger-Command) | [Development](Development)


Read every JSON file in a directory (one file per collection), locate the cluster by
ID or name within the specified project, and select one of its connection strings.

The default mode creates missing indexes for the collections in the definitions
and treats the local files as the source of truth: indexes in any non-system
collection that are not declared in the local files are also planned for deletion.
It prints a change preview table and asks once whether to proceed; confirmed
deletions run after index creation, with no separate deletion prompt. With
`--export/-e`, `DIRECTORY` becomes an output directory: definitions are not read, no
index is created, and every non-system collection's indexes are exported. Local
`*.json` files that the export did not produce are removed so the directory mirrors
the cluster.

```bash
# Project ID + cluster name
uv run atlas-ops index ./examples/indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0

# The same options in short form
uv run atlas-ops index ./examples/indexes \
  -g 64f1a2b3c4d5e6f7a8b9c0d1 -c cluster0

# A cluster ID (24 hexadecimal characters) also works
uv run atlas-ops index ./examples/indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster b1c2d3e4f5a6b7c8d9e0f1a2

# Read project and cluster from .env / environment variables
uv run atlas-ops index ./examples/indexes

# Use an existing database user and skip temporary-user create/wait/delete
uv run atlas-ops index ./examples/indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0 \
  --db-username appUser --db-password '...'

# Select a connection type without the interactive prompt
uv run atlas-ops index ./examples/indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0 \
  --connection-type standard_srv

# Export every collection's index definitions to a directory (no create/delete)
uv run atlas-ops index ./exported-indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0 --export
```

Arguments:

- `DIRECTORY`: input directory containing `*.json` definitions in the default mode;
  output directory with `--export` mode (must already exist, not recursive)

Options:

- `-g, --project-id`: project ID (24 hexadecimal characters); falls back to
  `ATLAS_PROJECT_ID`, then prompts
- `-c, --cluster`: cluster ID or name; falls back to `ATLAS_CLUSTER_NAME`, then prompts
- `-e, --export`: export mode; does not create or delete any index
- `-t, --connection-type`: select a connection string type without prompting; falls
  back to `ATLAS_CONN_TYPE`. Examples: `standard`, `standard_srv`, `private`,
  `private_srv`, `private_endpoint`
- `-u, --db-username` / `-p, --db-password`: existing database user; can also use
  `ATLAS_DB_USERNAME` / `ATLAS_DB_PASSWORD`. Both must be provided together. When
  supplied, no temporary user is created or deleted
- Passwords on the command line end up in shell history; prefer `.env` or environment
  variables

Cluster names are matched exactly first, then case-insensitively, and only within the
specified project.

Connection string fields can be strings, lists, or dictionaries. Strings are used
directly, lists are expanded item by item, and dictionaries are expanded value by
value (nested structures are expanded recursively). Only values starting with
`mongodb://` or `mongodb+srv://` are accepted. Every unique resulting connection
string is offered as a separate option.

JSON format:

```json
{
  "database": "exampleDB",
  "collection": "example",
  "indexes": [
    {
      "keys": { "field": 1 },
      "options": { "name": "field_index" },
      "commitQuorum": 1
    }
  ]
}
```

Rules:

- `database`, `collection`, and `indexes` are required; `indexes` must not be empty
- `keys` is required for every index; `options` and `commitQuorum` are optional
- Numeric `keys` directions support `1` / `-1` and the decimal forms `1.0` / `-1.0`;
  other numbers are rejected
- `keys` values can also be string index types such as `text` and `hashed`
- Unknown fields are rejected to catch typos early
- Validation errors from multiple files are reported together

Execution flow:

1. Read and validate every JSON file in the directory (skipped with `--export`)
2. Load the nearest `.env`, then read Atlas API credentials (shell variables win)
3. Resolve the project: `--project-id` → `ATLAS_PROJECT_ID` → interactive prompt
   (validated as 24 hexadecimal characters)
4. Resolve the cluster: `--cluster` → `ATLAS_CLUSTER_NAME` → interactive prompt; look
   it up by ID or name in the project, and prompt when multiple clusters share a name
5. Fetch cluster details and list all connection strings (strings, lists, and
   dictionaries are expanded into separate options; for example `standard`,
   `standard_srv`, `private`, `private_srv`, `private_endpoint`). If
   `--connection-type` or `ATLAS_CONN_TYPE` is set, use the first matching type and
   skip the prompt; otherwise prompt when there is more than one
6. Database user: if `--db-username` / `--db-password` or the corresponding
   environment variables are provided, use that user; otherwise create a temporary
   user (`readWriteAnyDatabase`, scoped to the current cluster, with
   `deleteAfterDate` set to six hours from now)
7. Only a temporary user needs to wait for activation: poll authenticated
   `listDatabases` with the new credentials, retrying every two seconds on
   authentication failures (error codes 13/18) for up to 120 seconds
8. Connect to MongoDB with the database user and check whether each definition's
   `database` / `collection` exists; list missing databases or collections and ask
   whether to continue (default: no)
9. Match existing indexes by their ordered `keys` pattern (never by name):
   - `options` match exactly → log one INFO and skip
   - `options` differ → log a WARNING (with the existing name and both option sets)
     and skip
10. Find existing indexes in all non-system collections that are not present in
    the local definitions (again by `keys`; `_id_` is always excluded). Collections
    without a local JSON file are treated as fully undeclared, so their indexes are
    included as planned deletions
11. Print a preview table of planned Created / Skipped / Deleted counts and ask
    `Proceed with these changes?` (default: no); declining aborts before any change
12. Run `createIndexes` for indexes that need creating, grouped by
    `(database, collection, commitQuorum)` with one command per group; the index name
    comes from `options.name`, or is generated using MongoDB rules (for example
    `a_1_b_-1`); `commitQuorum` is set at the command level
13. Run `dropIndexes` for each extra index after index creation finishes; no separate
    deletion confirmation is asked
14. Temporary user only: delete it through the Atlas API on normal exit, error, or
    abort (send DELETE without waiting for MongoDB-side activation; deletion failures
    only log a WARNING)
15. Print the cluster, project, connection string, and a per-collection Markdown
    table of Created / Skipped / Deleted; Skipped includes identical indexes and
    indexes skipped because their options conflict

Before changes are applied, the preview looks like this:

Index change preview (2 collection(s) from /path/to/definitions):

| Collection    | Created | Skipped | Deleted |
| ------------- | ------: | ------: | ------: |
| exampleDB.one |       1 |       1 |       0 |
| exampleDB.two |       0 |       1 |       1 |
| **Total**     |   **1** |   **2** |   **1** |

Heads up! indexes in <organization> → <project> → <cluster> will be changed!
Proceed with these changes? [y/N]:

The warning is yellow with the organization, project, and cluster names in green.
The default mode ends with output like this:

Index summary (2 collection(s) from /path/to/definitions):

| Collection    | Created | Skipped | Deleted |
| ------------- | ------: | ------: | ------: |
| exampleDB.one |       1 |       1 |       0 |
| exampleDB.two |       0 |       1 |       1 |
| **Total**     |   **1** |   **2** |   **1** |

Skipped = identical or options-conflict indexes.

In terminal output, non-zero Created numbers are green and non-zero Deleted numbers
are red; zero values and headers stay unstyled. Rows with Created or Deleted counts
are listed first, with the largest change counts first.

With `--export`, steps 1 (read definitions) and 8–14 (preview and apply/delete
indexes) are skipped. After connecting to MongoDB, the tool enters export mode,
cleans up the temporary user, and prints the export summary.

## Export mode

`--export/-e` treats `DIRECTORY` as an output directory and writes index definitions
collection by collection:

- No `createIndexes` / `dropIndexes` is executed
- The project/cluster, connection-string, and temporary-user create/wait flow still
  runs (the temporary user is skipped when existing database credentials are
  supplied); any temporary user is deleted on exit as usual
- All non-system databases are scanned; `admin`, `local`, and `config` are skipped
- `system.*` collections and views are skipped
- Every collection with at least one non-`_id_` index produces one
  `<database>.<collection>.json` file
- Unsafe filename characters such as `/`, `\`, and `:` are replaced with `_`
- Collections with only the `_id_` index produce no file
- `options` keeps every field returned by `listIndexes` except the server-managed
  `v`, `key`, and `ns`; this includes `name`, `unique`, and metadata such as
  `textIndexVersion`
- Exported files use the same JSON shape as input definitions. Regular indexes
  generally can be reused directly; special index types such as text indexes are
  returned by `listIndexes` in MongoDB's internal form (for example `_fts` / `_ftsx`
  keys) and may need manual adjustment before reuse
- The run ends with a per-collection Markdown table showing the number of exported
  indexes and the total:

Export summary (2 collection(s) from /path/to/exported-indexes):

| Collection       | Exported |
| ---------------- | -------: |
| exampleDB.orders |        1 |
| exampleDB.users  |        2 |
| **Total**        |    **3** |

The default mode ends after creating/deleting indexes; export mode ends after writing
files and printing the summary. Creating a temporary database user requires an Atlas
API key with sufficient permissions (for example Project Owner or Project Database
Access Admin).

When comparing options, `v` and `key` are removed from the existing index's options.
If a definition does not specify `name`, the existing index's generated name is
ignored during comparison as well.

If you confirm continuation, MongoDB creates missing databases and collections
implicitly during index creation; aborting exits with code 1 (default mode only).

Temporary-user credentials exist only for the duration of the run and are never
printed in the summary. The six-hour `deleteAfterDate` remains as a fallback in case
the process is killed. When existing database credentials are supplied, no temporary
user is created or deleted.
