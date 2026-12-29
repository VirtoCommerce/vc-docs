# Security and Upgrade

This page explains how to prepare the database access for the **SQL Queries** module, how to update older queries, and what the exported files contain.

## Prepare connection string

A query can use only a connection string whose name starts with `SqlQueries.`. Queries with other connection strings cannot be saved or run.

To prepare a connection string:

1. In the database, create a separate account for the module and give it read permissions only:

    | Database | Permissions |
    | --- | --- |
    | SQL Server | `SELECT` and, if needed, `VIEW DEFINITION`. Do not add the account to the `db_datawriter`, `db_ddladmin`, or `db_owner` roles. |
    | PostgreSQL | `USAGE` on the schema and `SELECT` on the required tables and views. |
    | MySQL | `SELECT` on the required schema. |

1. Add the connection string to the configuration:

    ```json title="appsettings.json"
    "ConnectionStrings": {
      "SqlQueries.Reports": "<connection string with the read-only account>"
    }
    ```

1. Restart the Platform.

The connection string appears in the **Connection string name** list of the query.

!!! warning
    The module does not check the permissions of the database account. Make sure that every `SqlQueries.` connection string uses a read-only account.

## Give access to users

Users who create queries and users who only run them need different permissions:

* To run queries, a user needs **sql-queries:access** and **sql-queries:read**.
* To manage queries, a user also needs **sql-queries:create**, **sql-queries:update**, and **sql-queries:delete**. Give these permissions to trusted administrators only.

## Update older queries

Queries created before SQL Queries module 3.1010.0 can use a connection string with another name, for example `VirtoCommerce`. Update them after you update the module:

1. [Prepare a connection string](#prepare-connection-string) to the same database.
1. Open each query and select the new name in **Connection string name**.
1. Click **Save** and run the query to check the result.

SQL Queries module 3.1013.0 requires Platform 3.1113.0 or higher. If you manage queries through the REST API, note that `PUT /api/sql-queries` updates existing queries only and returns the 404 status for an unknown ID. To create a query, use `POST`.

## Restore queries from backup

When you [restore](../backup-and-restore/restore.md) a backup, the module checks the connection string of each query:

* A query whose connection string name does not start with `SqlQueries.` is skipped.
* A query whose `SqlQueries.` connection string is not configured on this Platform is restored. Add the connection string or select another one before you run the query.

In both cases, the restore result shows errors for the module. An error names the skipped query or the connection string that is not configured. The rest of the backup is restored.

![Restore result with errors](media/restore-with-errors.png){: style="display: block; margin: 0 auto;" }

To restore skipped queries, update them on the source Platform as described above and create a new backup.

## Exported CSV files

With SQL Queries module 3.1012.0 and higher, CSV files have the following format:

* The encoding is UTF-8 with a byte order mark, so Excel shows non-Latin characters correctly.
* Lines end with CRLF, and all column headers and values are in quotes.
* A column header or a non-numeric value that starts with `=`, `+`, `-`, `@`, a tab, or a carriage return has a leading apostrophe (`'`). Numeric columns are not changed.

If another system reads these files, make sure that it handles the format.

If a query fails, users see the message **SQL query execution failed. See the platform log for details.** An administrator can find the database error in the Platform log.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../running-queries">← Running SQL queries</a>
    <a href="../../subscription/overview">Subscription module overview →</a>
</div>
