# `provideBrowserSolidLdo`

A function that [provides](https://vuejs.org/guide/components/provide-inject.html) the LDO dataset and authentication session to the composables.

You have to run it in an ancestor component of your Vue app.

```vue
<!-- App.vue or other ancestor component -->
<script setup lang="ts">
import { provideBrowserSolidLdo } from "@ldo/solid-vue";

provideBrowserSolidLdo({
  // optional configuration for client authentication
  clientDetails: { client_id: "https://example.com/clientid.jsonld" },
});
</script>
```

## Parameters

- `options?` - (optional) object with properties:
  - `clientDetails?` - (optional) [auth configuration](https://github.com/uvdsl/solid-oidc-client-browser/wiki/API-Reference#clientdetails) for the client application
  - `sessionOptions?` - (optional) [options](https://github.com/uvdsl/solid-oidc-client-browser/wiki/API-Reference#sessionoptions) for auth session behavior

## Returns

Object with the following properties:

- `dataset: ConnectedLdoDataset<SolidConnectedPlugin[]>`
- `solidAuth: SolidAuthSession`

Normally, you don't need these.

---

# `provideDataset`

Use this function _instead of_ `provideBrowserSolidLdo` to provide only the LDO dataset to the composables. This is useful when you don't need [`useSolidAuth`](./useSolidAuth.md) and want to skip initializing an authentication session.

```vue
<!-- App.vue or other ancestor component -->
<script setup lang="ts">
import { provideDataset } from "@ldo/solid-vue";
provideDataset();
</script>
```
