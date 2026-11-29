This example creates a `users` store, adds four sample users, and reads two fields from each admin record.

## Install version 1.0

Use a browser or web worker that supports IndexedDB and `structuredClone`. If you run the example in Node.js, set up an IndexedDB implementation before calling `openDatabase()`.

Install SimpleStorage in your app. The examples in this wiki use version 1.0.

```sh
npm install @cuteminded/simplestorage
```

## Create a store and read rows

Paste this into a TypeScript module in your app and run it. The example inserts the sample rows when the store is empty. It uses a demo database named `simplestorage-wiki-users` so you can keep the records for the query examples.

```ts
import { openDatabase } from "@cuteminded/simplestorage";

interface User {
  id: number;
  name: string;
  email: string;
  role: "admin" | "member";
  active: boolean;
  lastLogin?: Date | null;
}

const db = await openDatabase({
  name: "simplestorage-wiki-users",
  version: 1,
  stores: {
    users: {
      keyPath: "id",
      indexes: [{ name: "email", keyPath: "email", options: { unique: true } }],
    },
  },
});

const users = () => db.table<User>("users");

if (!(await users().exists())) {
  await users().insert([
    { id: 1, name: "Alex", email: "alex@example.com", role: "member", active: true, lastLogin: null },
    { id: 2, name: "Jamie", email: "jamie@example.com", role: "admin", active: false },
    {
      id: 3,
      name: "Mina",
      email: "mina@example.com",
      role: "admin",
      active: true,
      lastLogin: new Date("2026-01-15T09:00:00Z"),
    },
    { id: 4, name: "Sam", email: "sam@example.com", role: "member", active: true },
  ]);
}

const admins = await users()
  .where("role", "admin")
  .orderBy("name")
  .select("id", "name")
  .get();

console.log(admins);
// [{ id: 2, name: "Jamie" }, { id: 3, name: "Mina" }]

db.close();
```

An IndexedDB object store holds the records for one table. `keyPath: "id"` uses each row's `id` as its primary key. The unique email index prevents two rows from sharing an email address.

Each call to `users()` starts a fresh query. Pass your row type to `db.table<User>()` and TypeScript will infer which fields come back when you call `select()`.

Use these same records in the [querying examples](https://github.com/Cuteminded/simplestorage/wiki/Querying-data).
