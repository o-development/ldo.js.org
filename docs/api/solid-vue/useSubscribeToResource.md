# `useSubscribeToResource`

A Vue composable that lets you subscribe to a list of Resource URLs via WebSockets.

When a resource is updated on a Pod, the updates will automatically be reflected in LDO.

```vue
<script setup lang="ts">
import { useSubscribeToResource, useSubject } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

// Subscribes to updates on the Pod for the given resources. If the Pod is
// updated, any component touching changed data will rerender.
useSubscribeToResource(
  "https://example.com/Person1",
  "https://example.com/Person2",
);

const profile1 = useSubject(ProfileShapeType, "https://example.com/Person1#me");
const profile2 = useSubject(ProfileShapeType, "https://example.com/Person2#me");
</script>

<template>
  <p>Profile1: {{ profile1?.name }}</p>
  <p>Profile2: {{ profile2?.name }}</p>
</template>
```

## Parameters

- `uris: MaybeRefOrGetter<string[]>` - A list of resource URIs to subscribe to.

## Returns

Void.
