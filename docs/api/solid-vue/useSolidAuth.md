# `useSolidAuth`

A Vue composable that returns helpers for authentication.

Don't forget to provide the auth session in an ancestor component with the [`provideBrowserSolidLdo`](./provideBrowserSolidLdo.md) function.

The `useSolidAuth` composable returns the following helpers:

---

## `login`

Logs the user in. Note that this will redirect the window, so any code after this function is called will not be called.

```vue
<script setup lang="ts">
import { useSolidAuth } from "@ldo/solid-vue";

const { login, session } = useSolidAuth();

const handleLogin = async () => {
  // identity provider
  const idp = prompt("What is your Solid Identity Provider?");
  // redirect uri
  const redirectUri = globalThis.location.origin + globalThis.location.pathname;
  if (idp) await login(idp, redirectUri);
};
</script>

<template>
  <button @click="handleLogin" v-if="!session.isActive">Sign in</button>
</template>
```

### Parameters

| Name           | Type     | Description                                                  |
| :------------- | :------- | :----------------------------------------------------------- |
| `idp`          | `string` | URL of the user's Identity Provider                          |
| `redirect_uri` | `string` | URL where the user should be redirected after authentication |

You can specify client details and session options when calling [`provideBrowserSolidLdo({ clientDetails, sessionOptions })`](./provideBrowserSolidLdo.md) in an ancestor component.

See also the [`login` API reference in `@uvdsl/solid-oidc-client-browser`](https://github.com/uvdsl/solid-oidc-client-browser/wiki/API-Reference#loginidp-string-redirect_uri-string-promisevoid).

---

## `logout`

Logs the current user out of the application.

```vue
<script setup lang="ts">
import { useSolidAuth } from "@ldo/solid-vue";

const { logout, session } = useSolidAuth();
</script>

<template>
  <button @click="logout" v-if="session.isActive">Sign out</button>
</template>
```

See also the [`logout` API reference in `@uvdsl/solid-oidc-client-browser`](https://github.com/uvdsl/solid-oidc-client-browser/wiki/API-Reference#logout-promisevoid).

---

## `signUp`

This is currently an alias for [`login`](#login). In the future it will redirect users to a sign-up flow on servers that support it. Otherwise it will redirect users to a log-in flow.

---

## `fetch`

An authenticated fetch function to make HTTP requests. Most functions on Solid servers can be handled with the LDO API, but if you want to make a raw query to a Solid server, use the `fetch` function.

```vue
<script setup lang="ts">
import { useSolidAuth } from "@ldo/solid-vue";
const { fetch } = useSolidAuth();

const handleFetchExample = async () => {
  const response = await fetch("https://example.com/");
};
</script>

<template>
  <button @click="handleFetchExample">Do Fetch</button>
</template>
```

See also the [`authFetch` API reference in `@uvdsl/solid-oidc-client-browser`](https://github.com/uvdsl/solid-oidc-client-browser/wiki/API-Reference#authfetchinput-string--url--request-init-requestinit-dpoppayload-any-promiseresponse).

---

## `session`

Reactive info on the current session. This `Ref<Session>` object will be updated with recent information on the logged in user.

```vue
<script setup lang="ts">
import { useSolidAuth } from "@ldo/solid-vue";
const { session } = useSolidAuth();
</script>

<template>
  <p v-if="!session.isActive">You are not logged in.</p>
  <p v-else>Logged in as {{ session.webId }}</p>
</template>
```

See also the [session properties API reference in `@uvdsl/solid-oidc-client-browser`](https://github.com/uvdsl/solid-oidc-client-browser/wiki/API-Reference#properties) and other `Session` documentation there.

### Properties

| Name       | Type                    | Description                           |
| :--------- | :---------------------- | :------------------------------------ |
| `isActive` | `boolean`               | True if the current user is logged in |
| `webId`    | `string` \| `undefined` | The WebId of the current user         |

---

## `ranInitialAuthCheck`

A reactive `Ref<boolean>` value to check if the auth check at load has been run or not.

```vue
<script setup lang="ts">
import { useSolidAuth } from "@ldo/solid-vue";
const { session, ranInitialAuthCheck } = useSolidAuth();
</script>

<template>
  <p v-if="!ranInitialAuthCheck">Loading</p>
  <p v-else-if="!session.isActive">You are not logged in.</p>
  <p v-else>Logged in as {{ session.webId }}</p>
</template>
```
