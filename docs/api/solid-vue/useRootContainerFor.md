# `useRootContainerFor`

Gets the root container of the given URI.

```vue
<script setup lang="ts">
import { useRootContainer } from "@ldo/solid-react";
import React, { FunctionComponent } from "react";

const rootContainer = useRootContainer("https://example.com/profile");
</script>

<template>
  <p>Root Container: {{ rootContainer?.uri }}</p>
</template>
```

## Parameters

- `uri: MaybeRefOrGetter<SolidContainerUri | SolidLeafUri | undefined>` - The URI of the resource
- `options?: MaybeRefOrGetter<UseResourceOptions<"solid">>` - Optional configuration, same as [`useResource` options](./useResource.md#parameters)

## Returns

A `Ref`-wrapped root container or undefined if it hasn't been fetched yet.
