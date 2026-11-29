Run the [quick start](https://github.com/Cuteminded/simplestorage/wiki/Quick-start) to create the sample database. In a new TypeScript module, open it with the code below. Use that connection for any of the examples on this page.

```ts
import { openDatabase } from "@cuteminded/simplestorage";

const db = await openDatabase({ name: "simplestorage-wiki-users" });
const users = () => db.table("users");
```

## Group `AND` and `OR` conditions

This query finds active users who are admins or named Alex. Jamie is an admin but is inactive, so the result contains Alex and Mina.

```ts
const activeMatches = await users()
  .where("active", true)
  .where((group) => group.where("role", "admin").orWhere("name", "Alex"))
  .select("name")
  .get();

console.log(activeMatches);
// [{ name: "Alex" }, { name: "Mina" }]
```

Use a synchronous callback to group conditions. Without grouping, `AND` takes precedence over `OR`.

## Match a list, a missing value, or a pattern

```ts
const namedUsers = await users()
  .whereIn("name", ["Alex", "Sam"])
  .select("name")
  .get();
console.log(namedUsers);
// [{ name: "Alex" }, { name: "Sam" }]

const usersWithoutLogin = await users()
  .whereNull("lastLogin")
  .select("name")
  .get();
console.log(usersWithoutLogin);
// [{ name: "Alex" }, { name: "Jamie" }, { name: "Sam" }]

const namesStartingWithA = await users()
  .where("name", "like", "a%")
  .select("name")
  .get();
console.log(namesStartingWithA);
// [{ name: "Alex" }]
```

`whereNull()` matches `null`, `undefined`, and missing fields. Use `whereNotNull()` to require a value. `like` ignores case. `%` matches any number of characters, and `_` matches one. In a TypeScript string, use `"\\%"` or `"\\_"` to match a literal wildcard character.

## Sort and paginate

Count the active users before applying the page size. Use `clone()` to add sorting and pagination to a copy of the query. With two rows per page, page two starts at offset `2`.

```ts
const activeUsers = users().where("active", true);
const total = await activeUsers.count();

const pageTwo = await activeUsers.clone()
  .orderBy("name")
  .orderBy("id")
  .offset(2)
  .limit(2)
  .select("id", "name")
  .get();

console.log(total, pageTwo);
// 3 [{ id: 4, name: "Sam" }]
```

The second `orderBy()` breaks ties by ID. `count()` respects any offset and limit on the query it runs.

## Read one row or check for a match

Use `find()` when you know the primary key. Use `first()` to get the first match in query order, or `exists()` if you only need a yes or no.

```ts
const mina = await users().select("name", "email").find(3);
const firstAdmin = await users()
  .where("role", "admin")
  .orderBy("name")
  .select("name")
  .first();
const hasInactiveUsers = await users().where("active", false).exists();

console.log(mina);
// { name: "Mina", email: "mina@example.com" }
console.log(firstAdmin);
// { name: "Jamie" }
console.log(hasInactiveUsers);
// true
```

`find()` and `first()` return `null` when no row matches. Call `db.close()` when you finish with the connection.
