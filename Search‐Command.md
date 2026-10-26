# Search Command

_Part of the atlas-ops wiki._

[Home](Home) | [Getting Started](Getting-Started) | [Index](Index-Command) | [Search](Search-Command) | [Trigger](Trigger-Command) | [Development](Development)


Synchronize local Atlas Search index definitions to one Atlas cluster. With
`--export`, write the cluster's search indexes to JSON files instead.

The default mode compares each local definition with the remote cluster:

- missing index → create
- changed `definition` or `type` → update
- identical → skip
- remote index anywhere in the cluster but absent locally → planned deletion

The command uses the Atlas Admin API cluster-wide Search index endpoint, so it does
not connect to MongoDB or create a temporary database user.

```bash
# Sync local definitions to the cluster
uv run atlas-ops search ./search-indexes \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0

# Export remote indexes to a directory
uv run atlas-ops search ./exported-search \
  --project-id 64f1a2b3c4d5e6f7a8b9c0d1 --cluster cluster0 --export
```

Arguments:

- `DIRECTORY`: input directory containing `*.json` definitions in the default mode;
  output directory with `--export` (must already exist)

Options:

- `-g, --project-id`: project ID; falls back to `ATLAS_PROJECT_ID`, then prompts
- `-c, --cluster`: cluster ID or name; falls back to `ATLAS_CLUSTER_NAME`, then prompts
- `-e, --export`: export remote indexes instead of syncing definitions

Local definition format (one file per collection):

```json
{
  "database": "sample_mflix",
  "collection": "movies",
  "indexes": [
    {
      "name": "default",
      "type": "search",
      "definition": {
        "mappings": { "dynamic": true }
      }
    }
  ]
}
```

- `name` is matched within `database.collection`
- `type` is `search` or `vectorSearch`
- `definition` contains the user definition (`mappings`, `analyzers`, `synonyms`,
  `storedSource`, `numPartitions`, etc.)
- Unknown fields and duplicate names/namespaces are rejected

Sync behavior:

- Fetches all remote indexes for the cluster and compares them by
  `(database, collection, name)`
- Detects remote indexes that are not present in any local definition, including
  whole collections without a local file, and includes them as planned deletions
- Prints a change preview table and asks `Proceed with these changes?` (default: no);
  declining aborts before any create, update, or delete
- After approval, creates or updates declared indexes through the Atlas SDK and
  deletes planned extras; no separate deletion confirmation is asked
- Leaves remote indexes in collections without local definition files untouched
- The preview and the final result use the same table under `Search change preview`
  and `Search sync summary` headings, respectively:

  ```text
  Search change preview (1 collection(s) from /path/to/search-indexes):

  | Collection        | Created | Updated | Skipped | Deleted |
  | ----------------- | ------: | ------: | ------: | ------: |
  | exampleDB.example |       1 |       1 |       1 |       1 |
  | **Total**         |   **1** |   **1** |   **1** |   **1** |

  Heads up! search indexes in <organization> → <project> → <cluster> will be changed!
  Proceed with these changes? [y/N]:
  ```

- The warning is yellow with the organization, project, and cluster names in green
- The final summary is:

  ```text
  Search sync summary (1 collection(s) from /path/to/search-indexes):

  | Collection        | Created | Updated | Skipped | Deleted |
  | ----------------- | ------: | ------: | ------: | ------: |
  | exampleDB.example |       1 |       1 |       1 |       1 |
  | **Total**         |   **1** |   **1** |   **1** |   **1** |

  Search sync complete: 1 created, 1 updated, 1 skipped, 1 deleted.
  ```

Non-zero Created numbers are green, Updated numbers are yellow, and Deleted numbers
are red in terminal output; zero values, headers, and other cells stay unstyled.
Rows with Created, Updated, or Deleted counts are listed first, with the largest
change counts first.

## Search export mode

`--export` writes one file per collection with the local definition shape:

- Calls `GET /groups/{groupId}/clusters/{clusterName}/search/indexes`
- Keeps only `name`, `type`, and `definition` (taken from `latestDefinition`)
- Omits server-managed fields such as `indexID`, `status`, `queryable`,
  `statusDetail`, and `latestDefinitionVersion`
- Supports both `search` and `vectorSearch` definitions
- Writes `<database>.<collection>.json`; collections without Search indexes produce
  no file, and local `*.json` files not produced by the export are removed
- Exported files can be edited and synced back with the default mode
- The run ends with an export summary table:

  ```text
  Search export summary (1 collection(s) from /path/to/exported-search):

  | Collection          | Exported |
  | ------------------- | -------: |
  | sample_mflix.movies |        1 |
  | **Total**           |    **1** |
  ```

The Atlas API key needs permission to read and update Search indexes, for example
Project Search Index Editor. No `--db-username` / `--db-password` options are needed;
the command never opens a MongoDB connection.
