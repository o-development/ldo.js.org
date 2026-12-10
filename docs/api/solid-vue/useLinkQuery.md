# `useLinkQuery`

A Vue composable that lets you define a query and will explore links in documents until all documents encompassed by that query are fetched.

```vue
<script setup lang="ts">
import { useLinkQuery } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const profile = useLinkQuery(
  ProfileShapeType,
  "https://example.com/profile/card",
  "https://example.com/profile/card#me",
  {
    name: true,
    knows: { name: true },
  },
);
</script>

<template>
  <p v-if="!profile">Loading...</p>

  <div v-else>
    <p>Profile Name: {{ profile.name }}</p>
    <ul>
      <li v-for="nestedProfile of profile.knows" :key="nestedProfile['@id']">
        {{ nestedProfile.name }}
      </li>
    </ul>
  </div>
</template>
```

## Parameters

- `shapeType: MaybeRefOrGetter<ShapeType>` - The ShapeType dictating the shape of the Linked Data Object. This will also inform what a link query can be.
- `startingResource: MaybeRefOrGetter<string>` - The URI of the resource at which to begin link exploration.
- `startingSubject: MaybeRefOrGetter<string>` - The URI of the subject (in RDF) at which to begin link exploration.
- `linkQuery: MaybeRefOrGetter<LinkQuery<Type>>` - A query defining the tree of data you'd like to fetch.

## Returns

A reactive partial version of the requested data constrained by the given query.
