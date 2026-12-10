# `useMatchSubject`

A Vue composable that lets you get a list of Linked Data Objects for subjects matching the provided parameters.

```vue
<script setup lang="ts">
import { useMatchSubject, useResource } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const resource = useResource("https://example.com/data");

// Gets all subjects in the database that have a type "Person"
const profiles = useMatchSubject(
  ProfileShapeType,
  "http://www.w3.org/1999/02/22-rdf-syntax-ns#type",
  "http://xmlns.com/foaf/0.1/Person",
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
- `predicate?: MaybeRefOrGetter<string | PredicateNode | null>` - The predicate to match
- `object?: MaybeRefOrGetter<string | ObjectNode | null>` - The object to match
- `graph?: MaybeRefOrGetter<string | GraphNode | null>` - The graph to match
- `options?: MaybeRefOrGetter<UseMatchSubjectOptions>` - Optional configuration:
  - `dataset` - alternative dataset

## Returns

A reactive list of linked data objects corresponding to the given matched items.
