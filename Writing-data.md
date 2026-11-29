These examples use a separate `tasks` store. Run the setup once in a TypeScript module, then run the examples in order. Use a browser on HTTPS or localhost for `crypto.randomUUID()`, which gives each run its own demo database.

```ts
import { openDatabase } from "@cuteminded/simplestorage";

interface Task {
  id?: number;
  reference: string;
  title: string;
  done: boolean;
}

const db = await openDatabase({
  name: `simplestorage-wiki-tasks-${crypto.randomUUID()}`,
  version: 1,
  stores: {
    tasks: {
      keyPath: "id",
      autoIncrement: true,
      indexes: [{ name: "reference", keyPath: "reference", options: { unique: true } }],
    },
  },
});

const tasks = () => db.table<Task>("tasks");
```

## Insert one row or a batch

The store generates IDs. Insert one row to receive one key, or pass an array to receive the keys in input order.

```ts
const reviewId = await tasks().insert({
  reference: "REVIEW",
  title: "Review the draft",
  done: false,
});

const remainingIds = await tasks().insert([
  { reference: "CAPTURE", title: "Capture screenshots", done: false },
  { reference: "PUBLISH", title: "Publish the guide", done: false },
]);

console.log(reviewId, remainingIds);
// 1 [2, 3]
```

## Update and delete matching rows

`update()` changes the fields you pass and returns the number of rows it changed. Leave the primary key out of the patch. `delete()` returns the number of rows it removed.

```ts
const updated = await tasks().where("id", reviewId).update({ done: true });
const deleted = await tasks().where("done", true).delete();

console.log(updated, deleted);
// 1 1
```

Both methods affect every row when you leave out filters, limits, and offsets. Check the query with `get()` first if you need to see which rows it selects. An update replaces each top-level field you pass, including any nested object assigned to that field.

## Handle a failed batch

The setup makes `reference` unique. The second row below repeats `PUBLISH`, so IndexedDB rolls back the whole batch. The `NOTES` row is absent even though it comes first.

```ts
try {
  await tasks().insert([
    { reference: "NOTES", title: "Write release notes", done: false },
    { reference: "PUBLISH", title: "Publish again", done: false },
  ]);
} catch (error) {
  if (!(error instanceof DOMException) || error.name !== "ConstraintError") throw error;
  console.log(error.name);
  // ConstraintError
}

console.log(await tasks().where("reference", "NOTES").exists());
// false
```

Each write finishes after its own transaction commits. The failed batch leaves the rows inserted by earlier calls in place.

## Clear the demo store

`truncate()` clears the entire store. IndexedDB keeps the current auto-increment counter.

```ts
await tasks().truncate();
console.log(await tasks().count());
// 0

db.close();
```
