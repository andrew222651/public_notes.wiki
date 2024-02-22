Data permissions
* Postgres row-level security
  * Set identity in transaction config
    * https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-SET
    * https://github.com/graphile/crystal/issues/542#issuecomment-820271404
  * Impersonate db user https://stackoverflow.com/a/2998680/371334
* Rewrite query: replace tables with subqueries enforcing permissions in where clause
  * see Zhang, X. "Designing a SQL Query Rewriter to Enforce Database Row Level
Security." (2016)
  * row level security is probably preferable
* use fixed query template with where clause included

Syntax
* Graphql
* SQL (subset)
* rest(ish)
  * Json
  * query string
    * https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md#filter

Processing
* graphql + row level security
  * pg_graphql
  * postgraphile
* Rest + row level security
  * Postgrest
* Rest + query template
  * custom tools
    * how is API schema generated?
* SQL + row level security
  * the user should have SELECT-only permission on whitelisted tables
  * Use https://github.com/wseaton/sqloxide to validate query
    * whitelist functions
    * query must be single SELECT statement
    * no explicit row locking (prevent deadlocks)
    * anti-DoS (see below)
  * wrap with json_agg

Anti-DoS
* a max running time for queries can be set with https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-STATEMENT-TIMEOUT
* but what if queries can max out CPU/RAM even if not for long? can we detect
  them ahead of time?
  * recursive CTEs could become tight loops
  * same for functions (but they should be whitelisted anyway)
  * ?
* SQL Server has per-user [resource limits](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor?view=sql-server-ver16)
