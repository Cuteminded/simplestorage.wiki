The examples use the SimpleStorage 1.0 API. Start with the [quick start](https://github.com/Cuteminded/simplestorage/wiki/Quick-start) for a database you can query.

## Open and close a database

| Method | Behavior |
| --- | --- |
| `openDatabase({ name, version?, stores? })` | Opens a database and returns a client. The database name is required. |
| `db.table<T>(name)` | Creates a fresh query for a named object store. Supply `T` to describe the row fields in TypeScript. |
| `db.store(name, mode?)` | Returns the native `IDBObjectStore`. The default mode is `readonly`. |
| `db.close()` | Closes the database connection. |

## Build a query

| Method | Behavior |
| --- | --- |
| `where(field, value)`, `where(field, operator, value)` | Adds an equality or comparison filter. `orWhere()` accepts the same arguments. |
| `where(callback)`, `orWhere(callback)` | Groups the filters you add inside a synchronous callback. |
| `whereIn(field, values)`, `orWhereIn(field, values)` | Matches any value in an array. |
| `whereNull(field)`, `whereNotNull(field)` | Matches a null or missing value, or requires a value. `orWhereNull()` and `orWhereNotNull()` combine the filter with `OR`. |
| `orderBy(field, direction?)` | Sorts by field. Defaults to `asc`. Each additional call breaks ties from the earlier calls. Remaining ties keep primary-key order. |
| `offset(n)`, `limit(n)` | Skips or caps matching rows. Use non-negative integers. |
| `select(...fields)` | Returns a new query with only those fields. `select("*")` selects the whole row. |
| `clone()` | Copies the query so you can change its filters, sort order, or pagination independently. |

Comparisons support `=`, `==`, `!=`, `<>`, `>`, `>=`, `<`, `<=`, and `like`. Equality uses strict matching and compares dates by timestamp. Range comparisons require values of the same comparable type. Filters and projections use top-level field names.

Filter, sort, and pagination methods change the current query. Keep the query that `select()` returns when using it outside a chain. Sorting holds all matching rows in memory before applying pagination. In ascending order, `null`, `undefined`, and missing values come first.

## Read rows

| Method | Return value |
| --- | --- |
| `get()` | An array of matching rows. |
| `first()` | The first matching row in query order, or `null`. |
| `find(key)` | The row at a primary key, or `null`. It applies filters and field selection. A positive offset or a limit of zero excludes the row. |
| `count()` | The number of matches after applying offset and limit. |
| `exists()` | Whether at least one match remains after applying offset and limit. |

See [querying data](https://github.com/Cuteminded/simplestorage/wiki/Querying-data) for examples of each query pattern.

## Write rows

| Method | Return value |
| --- | --- |
| `insert(row, key?)` | The primary key of the inserted row. |
| `insert(rows, keys?)` | The primary keys in the same order as the input rows. If you pass separate keys, supply one per row. |
| `update(values)` | The number of rows updated after filters, offset, and limit. |
| `delete()` | The number of rows deleted after filters, offset, and limit. |
| `truncate()` | Resolves once the whole store is empty. |

See [writing data](https://github.com/Cuteminded/simplestorage/wiki/Writing-data) for examples of each write and what happens when a batch fails.
