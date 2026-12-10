# `useChangeSubject`

A Vue composable that starts a transaction with the global dataset, then provides you with tools for modifying and committing that transaction given a specific subject.

Use this composable for forms.

```vue
<script setup lang="ts">
import { useChangeSubject, useResource } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const resource = useResource("https://example.com/card");
const { ldo, setData, commitData } = useChangeSubject(
  ProfileShapeType,
  "https://example.com/card#me",
);

const handleSubmit = async () => {
  const result = await commitData();
  if (result.isError) {
    console.error("Failed to update profile:", result.message);
  } else {
    console.log("Profile updated successfully!");
  }
};

const handleInput = (e: Event) => {
  const target = e.target as HTMLInputElement;
  if (!resource.value) return;

  setData(resource.value, (cProfile) => {
    cProfile.fn = target.value;
  });
};
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <input type="text" :value="ldo?.fn || ''" @input="handleInput" />
    <input type="submit" />
  </form>
</template>
```

## Parameters

- `shapeType: MaybeRefOrGetter<ShapeType>` - The shape type of the subject
- `subject: MaybeRefOrGetter<string | SubjectNode | undefined>` - The URI of the subject
- `options?: MaybeRefOrGetter<UseSubjectOptions>` - Optional configuration:
  - `dataset?: IConnectedLdoDataset` - Alternative dataset to change

## Returns

Returns an object containing properties:

1. **`ldo`** - A reactive linked data object for the specified subject, derived from a transaction dataset

2. **`setData`** - A function for modifying the subject. It takes two parameters:
   - `resource`: A resource object (typically from `useResource`) that contains the subject to modify
   - `changer`: A callback function that receives the subject and allows you to modify it

   ```typescript
   setData(resource, (subject) => {
     subject.property = "new value";
   });
   ```

3. **`resetData`** - A function that resets uncommitted changes.

4. **`commitData`** - An async function that commits all changes from the transaction dataset to the global dataset and remote dataset (if connected). Returns a Promise that resolves when the commit is successful or rejects if there's an error.

5. **`transactionDataset`** - A reactive transaction dataset derived from the parent dataset. This dataset can be modified without triggering update events in the global dataset.
