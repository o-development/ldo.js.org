# `useResource`

Returns a reactive resource and triggers a rerender if that resource is updated.

```vue
<script setup lang="ts">
import { useResource } from "@ldo/solid-vue";
import React, { FunctionComponent } from "react";

const resource = useResource("https://example.com/profile", options);
</script>

<template>
  <p v-if="resource?.isLoading()">Loading...</p>
  <p v-else>{{ resource?.uri }} loaded</p>
</template>
```

## Parameters

- `uri?: MaybeRefOrGetter<string | undefined>` - The URI of the resource
- `options?: MaybeRefOrGetter<UseResourceOptions>` - Optional configuration containing:
  - `suppressInitialRead?: boolean` - If true, this composable will not trigger a read event to fetch the document
  - `reloadOnMount?: boolean` - If true, this composable will trigger a read event whenever this component mounts
  - `subscribe?: boolean` - If true, this will subscribe to updates via WebSockets

## Returns

A reactive resource object that provides access to the resource's data and status.
