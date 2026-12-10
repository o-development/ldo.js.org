# `useLdo`

A Vue composable that returns the following helpers:

---

## `dataset`

The [provided dataset](./provideBrowserSolidLdo.md) for the application.

```vue
<script setup lang="ts">
import { useLdo } from "@ldo/solid-vue";

const { dataset } = useLdo();
console.log(dataset.toString());
</script>
```

---

## `getResource`

A function that lets you retrieve a resource. This functionally serves the same purpose as `useResource`, but in a non-composable form. See also [`dataset.getResource`](../connected/classes/ConnectedLdoDataset/#getresource).

```vue
<script setup lang="ts">
import { useLdo } from "@ldo/solid-vue";

const { getResource } = useLdo();
const resource = getResource("https://example.com/");
</script>
```

### Parameters

| Name         | Type     | Description                                |
| :----------- | :------- | :----------------------------------------- |
| `uri`        | `string` | the URI of the resource                    |
| `pluginName` |          | (optional) choose a specific plugin to use |

### Returns

A [SolidLeaf](../connected-solid/classes/SolidLeaf.md) or [SolidContainer](../connected-solid/classes/SolidContainer.md) depending on the URI

---

## `getSubject`

A function that returns a Linked Data Object for a specific subject. This functionally serves the same purpose as `useSubject`, but in a non-composable form. Shorthand for `dataset.usingType(shapeType).fromSubject(subject)`.

```vue
<script setup lang="ts">
import { useLdo } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const { getSubject } = useLdo();
const profile = getSubject(ProfileShapeType, "https://example.com/profile#me");
console.log(profile?.name);
</script>
```

### Parameters

| Name        | Type                               | Description                                                 |
| :---------- | :--------------------------------- | :---------------------------------------------------------- |
| `shapeType` | [`ShapeType`](../ldo/ShapeType.md) | The ShapeType dictating the shape of the Linked Data Object |
| `subject`   | `string` \| `SubjectNode`          | the subject URI                                             |

### Returns

A linked data object corresponding to the given subject

---

## `createData`

Creates modifiable data that can be edited and committed.

```vue
<script setup lang="ts">
import { useLdo, useResource } from "@ldo/solid-vue";
import { PostShapeType } from "./_ldo/Post.shapeType";

const { createData, commitData } = useLdo();
const resource = useResource("https://example.com/post1.ttl");

const createPost = async () => {
  const cPost = createData(
    PostShapeType,
    "https://example.com/post1",
    resource,
  );
  cPost.message = "This is a post";
  await commitData(cPost);
};
</script>

<template>
  <button @click="createPost">Create Post</button>
</template>
```

### Parameters

| Name           | Type                      | Description                                                 |
| :------------- | :------------------------ | :---------------------------------------------------------- |
| `shapeType`    | `ShapeType<Type>`         | The ShapeType dictating the shape of the Linked Data Object |
| `subject`      | `string` \| `SubjectNode` | the subject URI                                             |
| `...resources` | `Resource[]`              | Resources that any update should be applied to              |

### Returns

A Linked Data Object associated with the provided subject

---

## `changeData`

Takes a Linked Data Object and turns it into a modifiable Linked Data Object that can be edited and committed.

```vue
<script setup lang="ts">
import { useLdo, useResource, useSubject } from "@ldo/solid-vue";
import { ProfileShapeType } from "./_ldo/Profile.shapeType";

const { changeData, commitData } = useLdo();

const resource = useResource("https://example.com/profile");
const profile = useSubject("https://example.com/profile#me");

const modifyProfile = async () => {
  if (!resource || !profile) return;
  const cProfile = changeData(profile, resource);
  cProfile.name = "Mr. Cool Dude";
  await commitData(cProfile);
};
</script>

<template>
  <button @click="modifyProfile">Modify Profile</button>
</template>
```

### Parameters

| Name           | Type         | Description                                          |
| :------------- | :----------- | :--------------------------------------------------- |
| `input`        | `Type`       | The Linked Data Object that should now be modifiable |
| `...resources` | `Resource[]` | Any resources that all updates should be applied to  |

### Returns

A Linked Data Object associated with the provided subject

---

## `commitData`

Commits changes made on Linked Data Objects to the Pod.

```vue
<script setup lang="ts">
import { useLdo, useResource } from "@ldo/solid-vue";
import { PostShapeType } from "./_ldo/Post.shapeType";

const { createData, commitData } = useLdo();
const resource = useResource("https://example.com/post1.ttl");

const createPost = async () => {
  const cPost = createData(
    PostShapeType,
    "https://example.com/post1",
    resource,
  );
  cPost.message = "This is a post";
  await commitData(cPost);
};
</script>

<template>
  <button @click="createPost">Create Post</button>
</template>
```

### Parameters

| Name    | Type      | Description                  |
| :------ | :-------- | :--------------------------- |
| `input` | `LdoBase` | A changed Linked Data Object |

### Returns

An update result
