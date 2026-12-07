# Database and migrations

Change only tables, columns, indexes, and migrations in the scope. If a fix needs a table outside the scope, do not change it. Write the idea in the list for the user.

Keep data meaning the same. Each query in the scope must return the same business values. Remove every table, column, index, and migration that has no current need.

## Cut tables

Do not add a new table unless you prove that no existing table or column can hold the data.

- **Use an existing table.** Put new data into an existing table that holds the same idea.
- **Join narrow tables.** Replace narrow tables of the same shape with one table and a `type` column.
- **Replace 1:1 and flag tables.** Move a 1:1 table, yes/no table, or one-column child table into columns on the parent table.
- **Replace child tables with a list column.** Use a list column (such as `JSONB` or an array) when code always reads and writes rows with the parent. Keep the child table only when rows need foreign keys, unique rules, searches or joins alone, or edits to two rows at the same time.
- **Replace fixed lookup tables.** Use a `TEXT` column with a `CHECK` rule, or an `ENUM`, in place of a fixed lookup table (such as statuses or roles). Keep the table only when users edit rows or rows hold extra data.

## Cut columns and indexes

- **Remove calculated and copied values.** Remove totals, counts, running sums, and copies of columns from other tables. Keep a total or its lines, not both. Keep a stored value only when it records the value at one time, and the source of that value can change later. Also keep it when a current query filters or sorts on it.
- **Remove dead columns.** Remove columns that always hold one value, exist only for future use (such as `metadata` or `extra`), or have no reader. Keep a write-only column when an audit rule, report, or external system reads it. If you are not sure, ask the user.
- **Remove extra state columns.** Remove a true/false column (such as `is_deleted`) when a timestamp or value column (such as `deleted_at`) already shows the state.
- **Use `NULL` for no value.** Remove special values (such as `0` or `""`) and any second column that explains them.
- **Remove bad `DEFAULT` values.** Remove any `DEFAULT` that hides a missing business value. Keep a `DEFAULT` only when a business rule gives the value. Remove it only on a column not in production, or when all running code sends the value.
- **Remove extra indexes.** Remove every non-unique index that no current query uses. Also remove one that a wider index covers (for example, `(a)` when `(a, b)` exists). Keep an index that a foreign key needs.

## Migrations

- **Check production first.** Confirm that a migration is not in production before you change or join it. If you cannot confirm, do not change it. Ask the user.
- **Join migrations not in production.** If no migration in the PR or stack is in production, join all schema migrations into one generated file. If stack PRs deploy one at a time, keep one migration set for each deploy.
- **Remove undone steps.** Remove any table, column, or index that a later migration in the same PR or stack removes or r eplaces.
- **Generate schema migrations.** Make each schema migration with the migration generator of the repository. Do not write schema migrations by hand. Put each data backfill in its own custom migration.
- **Keep deploys safe for old code.** Make each migration work with old code during deploy. Add new parts first. Remove old parts in a later deploy. Do not rename a column or table directly. Do not put a read-only view in place of a table.
