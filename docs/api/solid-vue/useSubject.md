# `useSubject`

A Vue composable that lets you get a Linked Data Object for a specific subject.

```vue
<script setup lang="ts">
import { useSubject, useResource } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const resource = useResource("https://example.com/profile");
const profile = useSubject(ProfileShapeType, "https://example.com/profile#me");
</script>

<template>
  <p v-if="resource?.isLoading()">Loading...</p>
  <p v-else>Name: {{ profile.name }}</p>
</template>
```

## Parameters

- `shapeType: MaybeRefOrGetter<ShapeType>` - The ShapeType dictating the shape of the Linked Data Object
- `subject: MaybeRefOrGetter<string | SubjectNode | undefined>` - The subject URI
- `options?: MaybeRefOrGetter<UseSubjectOptions>` - Optional configuration:
  - `dataset` - alternative dataset

## Returns

A reactive linked data object corresponding to the given subject.
