`openDatabase()` opens a named IndexedDB database. Use `stores` to describe the object stores and indexes your app needs. If you omit `version`, SimpleStorage opens the current version or creates version 1 for a new database.

## Choose a primary key

| Store configuration | Where the key comes from |
| --- | --- |
| `{ keyPath: "id" }` | The row's `id` field. Include `id` in each insert. |
| `{ keyPath: "id", autoIncrement: true }` | The row's `id` field. Leave it out to generate an ID. |
| `{ keyPath: ["team", "name"] }` | A pair of values from the row. Use `find([team, name])` to look it up. |
| `{}` | A separate key. Pass it as the second argument to `insert()`. |

## Add a store and an index

When you add a store or index to an existing database, increase `version`. The example creates a contact in version 1, then opens version 2 with an email index and a new `preferences` store. Run the snippets in order in a TypeScript module on HTTPS or localhost. Each run gets its own database name.

```ts
import { openDatabase } from "@cuteminded/simplestorage";

const name = `simplestorage-wiki-upgrade-${crypto.randomUUID()}`;
const contacts = { keyPath: "id" };

const v1 = await openDatabase({ name, version: 1, stores: { contacts } });
await v1.table("contacts").insert({ id: 1, name: "Alex", email: "alex@example.com" });
v1.close();

const db = await openDatabase({
  name,
  version: 2,
  stores: {
    contacts: {
      ...contacts,
      indexes: [{ name: "email", keyPath: "email", options: { unique: true } }],
    },
    preferences: {},
  },
});

console.log(await db.table("contacts").select("name").find(1));
// { name: "Alex" }

const preferences = () => db.table<{ value: string }>("preferences");
await preferences().insert({ value: "dark" }, "theme");
console.log(await preferences().find("theme"));
// { value: "dark" }
```

The upgrade keeps existing records, stores, and indexes. Use a native IndexedDB migration to change an existing primary key, key generator, or index definition. If an upgrade fails, for example because an index requires unique values and two existing rows share a value, IndexedDB rolls back to the previous version.

## Look up a row through an index

Query builder filters scan the store. Use `find()` for a primary key. When you have an indexed field such as `email`, open the native object store and call the index directly. Start the request as soon as you get the store so the transaction is still active.

```ts
const store = await db.store("contacts");
const request = store.index("email").get("alex@example.com");
const contact = await new Promise<unknown>((resolve, reject) => {
  request.onsuccess = () => resolve(request.result);
  request.onerror = () => reject(request.error);
});

console.log(contact);
// { id: 1, name: "Alex", email: "alex@example.com" }

db.close();
```

## When an upgrade is blocked

SimpleStorage closes its connections when another tab requests an upgrade. If `openDatabase()` rejects with `BlockedError`, close the other tab or connection that still has the database open, then try again.
