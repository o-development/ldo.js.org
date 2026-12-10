# `useChangeDataset`

A Vue composable that starts a transaction with the global dataset, then provides you with tools for modifying and committing that transaction.

Use this composable for forms and bulk operations.

```vue
<script setup lang="ts">
import { useChangeDataset } from "@ldo/solid-vue";
import { namedNode, literal } from "@ldo/rdf-utils";

const { transactionDataset, setData, commitData } = useChangeDataset();

const handleAddData = () => {
  setData((dataset) => {
    dataset.deleteMatches(
      namedNode("https://example.com/profile#me"),
      namedNode("http://xmlns.com/foaf/0.1/name"),
    );
    dataset.add(
      quad(
        namedNode("https://example.com/profile#me"),
        namedNode("http://xmlns.com/foaf/0.1/name"),
        literal("John Doe"),
        namedNode("https://example.com/profile"), // this quad will be added to remote specified by the quad's graph
      ),
    );
    dataset.add(
      quad(
        namedNode("https://example.com/profile#me"),
        namedNode("http://xmlns.com/foaf/0.1/mbox"),
        literal("john@example.com"),
        // graph is missing, so this graph won't be committed to remote
      ),
    );
  });
};

const handlePreviewChanges = () => {
  console.log(
    "Current transaction dataset changes:",
    transactionDataset.value.getChanges().added?.toString(),
    transactionDataset.value.getChanges().removed?.toString(),
  );
};

const handleCommitChanges = async () => {
  const result = await commitData();
  if (result.isError) {
    console.error("Failed to commit changes:", result.errors);
  } else {
    console.log("Changes committed successfully!");
  }
};
</script>

<template>
  <button @click="handleAddData">Add Data</button>
  <button @click="handlePreviewChanges">Preview Changes</button>
  <button @click="handleCommitChanges">Commit Changes</button>
</template>
```

## Parameters

- `specificDataset?: MaybeRefOrGetter<IConnectedLdoDataset<Plugins> | undefined>` - Dataset to write to, other than the primary provided dataset.

## Returns

Returns an object containing three properties:

1. **`transactionDataset`** - A reactive transaction dataset derived from the parent dataset. This dataset can be modified without triggering update events in the global dataset.

2. **`setData`** - A function for modifying the transaction dataset. It takes a callback function that receives the transaction dataset as a parameter. All changes made within the callback are batched together and will be committed when `commitData` is called.

   ```typescript
   setData((dataset) => {
     // Modify the dataset here
     dataset.add(subject, predicate, object);
     dataset.delete(subject, predicate, object);
   });
   ```

3. **`resetData`** - A function that resets uncommitted changes.

4. **`commitData`** - An async function that commits all changes from the transaction dataset to the global dataset and remote dataset (when graph is provided). Returns a Promise that resolves when the commit is successful or rejects if there's an error.
