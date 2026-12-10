# `useMatchObject`

A Vue composable that lets you get a list of Linked Data Objects for objects matching the provided parameters.

```vue
<script setup lang="ts">
import { useMatchObject, useResource } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const resource = useResource("https://example.com/data");

// Gets all objects in the database that Kevin Bacon knows
const profiles = useMatchObject(
  ProfileShapeType,
  "https://example.com/Kevin_Bacon",
  "http://xmlns.com/foaf/0.1/knows",
  null,
);
</script>

<template>
  <p v-if="resource?.isLoading()">Loading...</p>
  <p v-else v-for="profile in profiles" :key="profile['@id']">
    Name: {{ profile.name }}
  </p>
</template>
```

## Parameters

- `shapeType: MaybeRefOrGetter<ShapeType>` - The ShapeType dictating the shape of the Linked Data Object
- `subject?: MaybeRefOrGetter<string | SubjectNode | null>` - The subject to match
- `predicate?: MaybeRefOrGetter<string | PredicateNode | null>` - The predicate to match
- `graph?: MaybeRefOrGetter<string | GraphNode | null>` - The graph to match
- `options?:  MaybeRefOrGetter<UseMatchObjectOptions>` - Optional configuration:
  - `dataset` - alternative dataset

## Returns

A reactive list of linked data objects corresponding to the given matched items.
