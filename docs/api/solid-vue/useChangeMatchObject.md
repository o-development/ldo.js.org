# `useChangeMatchObject`

A Vue composable that lets you get a list of Linked Data Objects for objects matching the provided parameters, and provides tools for modifying and committing changes to those objects within a transaction.

Use this composable for forms that need to modify multiple matching objects.

```vue
<script setup lang="ts">
import { useChangeMatchObject, useResource } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const resource = useResource("https://example.com/connections");

// Gets all objects in the database that know Kevin Bacon
const { ldo, setData, commitData } = useChangeMatchObject(
  // You can also pass refs here for reactivity
  ProfileShapeType,
  "https://example.com/Kevin_Bacon",
  "http://xmlns.com/foaf/0.1/knows",
);

const handleUpdateAllNames = () => {
  if (!resource.value) return;
  setData(resource.value, (profileSet) => {
    profileSet.forEach((profile) => {
      if (profile) {
        profile.fn = "Updated Name";
      }
    });
  });
};

const handleAddEmailToAll = () => {
  if (!resource.value) return;
  setData(resource.value, (profileSet) => {
    profileSet.forEach((profile) => {
      if (profile) {
        profile.mbox = "updated@example.com";
      }
    });
  });
};

const handleCommitChanges = async () => {
  const result = await commitData();
  if (result.isError) {
    console.error("Failed to commit changes:", result.message);
  } else {
    console.log("All profile changes committed successfully!");
  }
};
</script>

<template>
  <div>
    <div v-for="(profile, index) in ldo" :key="profile['@id'] ?? index">
      <p>Name: {{ profile?.fn }}</p>
      <p>Email: {{ profile?.mbox }}</p>
    </div>
  </div>
  <button @click="handleUpdateAllNames">Update All Names</button>
  <button @click="handleAddEmailToAll">Add Email to All</button>
  <button @click="handleCommitChanges">Commit All Changes</button>
</template>
```

## Parameters

- `shapeType: MaybeRefOrGetter<ShapeType>` - The ShapeType dictating the shape of the Linked Data Object
- `subject?: MaybeRefOrGetter<string | SubjectNode | undefined>` - The subject to match
- `predicate?: MaybeRefOrGetter<string | PredicateNode | undefined>` - The predicate to match
- `graph?: MaybeRefOrGetter<string | GraphNode | undefined>` - The graph to match
- `options?: MaybeRefOrGetter<UseMatchObjectOptions>` - Optional configuration for the matching behavior:
  - `dataset?: IConnectedLdoDataset` - Alternative dataset to change

## Returns

Returns an object containing these properties:

1. **`ldo`** - A reactive list of linked data objects corresponding to the given matched items, derived from a transaction dataset.

2. **`setData`** - A function for modifying the matched objects. It takes two parameters:
   - `resource`: A resource object (typically from `useResource`) that contains the objects to modify
   - `changer`: A callback function that receives the set of objects and allows you to modify them

   ```typescript
   setData(resource.value, (objectSet) => {
     // Modify the objects here
     objectSet.forEach((object) => {
       if (object) {
         object.property = "new value";
       }
     });
   });
   ```

3. **`resetData`** - A function that resets uncommitted changes.

4. **`commitData`** - An async function that commits all changes from the transaction dataset to the global dataset and remote dataset (if connected). Returns a Promise that resolves when the commit is successful or rejects if there's an error.

5. **`transactionDataset`** - A reactive transaction dataset derived from the parent dataset. This dataset can be modified without triggering update events in the global dataset.
