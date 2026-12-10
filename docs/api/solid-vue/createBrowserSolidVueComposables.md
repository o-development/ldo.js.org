# `createBrowserSolidVueComposables`

A composable factory function. It generates LDO Vue composables with [`SolidConnectedPlugin`](../connected-solid/interfaces/SolidConnectedPlugin.md) and additional [`ConnectedPlugin`](../connected/interfaces/ConnectedPlugin.md)s.

If you don't need other plugins than Solid, use default exported [provider](./index.md#providers) and [composables](./index.md#composables) instead of this factory.

If you don't need Solid, use `@ldo/vue` library with other plugins of your choice instead of this one.

## Example

```typescript
// generate providers and composables
// ./ldo.ts
import { createBrowserSolidVueComposables } from "@ldo/solid-vue";
import { nextGraphConnectedPlugin } from "@ldo/connected-nextgraph";

export const {
  provideBrowserSolidLdo,
  useLdo,
  useSubject,
  useResource,
  useSolidAuth,
  // etc.
} = createBrowserSolidVueComposables([nextGraphConnectedPlugin]);
```

```vue
<!-- use generated providers and composables -->
<!-- App.vue -->
<script setup lang="ts">
import { provideBrowserSolidLdo } from "./ldo"; // instead of import from "@ldo/solid-vue"
provideBrowserSolidLdo();
</script>

<!-- ChildComponent.vue -->
<script setup lang="ts">
import { useSolidAuth, useSubject /*...*/ } from "./ldo"; // instead of import from "@ldo/solid-vue"
</script>
```

## Properties

- `additionalPlugins?: ConnectedPlugin[]` - plugins for [`ConnectedLdoDataset`](../connected/classes/ConnectedLdoDataset.md) in addition to Solid

## Returns

The `@ldo/solid-vue` [providers](./index.md#providers) and [composables](./index.md#composables).
