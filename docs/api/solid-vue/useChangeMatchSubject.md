# `useChangeMatchSubject`

A Vue composable that lets you get a list of Linked Data Objects for subjects matching the provided parameters, and provides tools for modifying and committing changes to those objects within a transaction.

Use this composable for forms that need to modify multiple matching subjects.

```vue
<script setup lang="ts">
import { useChangeMatchSubject, useResource } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const resource = useResource("https://example.com/profiles");

// Gets all subjects in the database that have a type "Person"
const { ldo, setData, commitData } = useChangeMatchSubject(
  ProfileShapeType,
  "http://www.w3.org/1999/02/22-rdf-syntax-ns#type",
  "http://xmlns.com/foaf/0.1/Person",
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
    <div>
      <div v-for="(profile, index) in ldo" :key="profile['@id'] ?? index">
        <p>Name: {{ profile?.fn }}</p>
        <p>Email: {{ profile?.mbox }}</p>
      </div>
    </div>
    <button @click="handleUpdateAllNames">Update All Names</button>
    <button @click="handleAddEmailToAll">Add Email to All</button>
    <button @click="handleCommitChanges">Commit All Changes</button>
  </div>
</template>
```

## Parameters

- `shapeType: MaybeRefOrGetter<ShapeType>` - The ShapeType dictating the shape of the Linked Data Object
- `predicate?: MaybeRefOrGetter<string | PredicateNode | undefined>` - The predicate to match
- `object?: MaybeRefOrGetter<string | ObjectNode | undefined>` - The object to match
- `graph?: MaybeRefOrGetter<string | GraphNode | undefined>` - The graph to match
- `options?: MaybeRefOrGetter<UseMatchSubjectOptions>` - Optional configuration for the matching behavior:
  - `dataset?: IConnectedLdoDataset` - Alternative dataset to change

## Returns

Returns an object containing these properties:

1. **`ldo`** - A reactive list of linked data objects corresponding to the given matched items, derived from a transaction dataset.

2. **`setData`** - A function for modifying the matched subjects. It takes two parameters:
   - `resource`: A resource object (typically from `useResource`) that contains the subjects to modify
   - `changer`: A callback function that receives the set of subjects and allows you to modify them

   ```typescript
   setData(resource.value, (subjectSet) => {
     // Modify the subjects here
     subjectSet.forEach((subject) => {
       if (subject) {
         subject.property = "new value";
       }
     });
   });
   ```

3. **`resetData`** - A function that resets uncommitted changes.

4. **`commitData`** - An async function that commits all changes from the transaction dataset to the global dataset and remote dataset (if connected). Returns a Promise that resolves when the commit is successful or rejects if there's an error.

5. **`transactionDataset`** - A reactive transaction dataset derived from the parent dataset. This dataset can be modified without triggering update events in the global dataset.
