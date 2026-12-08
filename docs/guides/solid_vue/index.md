# LDO for Solid + Vue Guide

Solid separates the application from the storage, allowing users to put their data wherever they choose. Core to achieving this is application interoperability, the ability to use multiple apps on the same dataset. In order to make applications interoperable, Solid is standardized around RDF (Resource Description Framework), a standard for representing data. While RDF is extremely flexible, it is sometimes cumbersome to work with. That's where LDO (Linked Data Objects) comes in.

In this tutorial, we'll build a web application for Solid using Vue and LDO. LDO's Vue library for Solid, "@ldo/solid-vue" is designed to make it easy to manipulate data on a Solid Pod.

We'll be making a simple micro-blogging website that allows you to write notes and upload photos.

This tutorial assumes that you are already familiar with Vue and the overall concepts associated with Solid.

[Complete Code on GitHub](https://github.com/o-development/ldo/tree/main/examples/ldo-solid-vue-app){ .md-button }

## 1. Getting Started

First, we'll initialize the project. LDO is designed to work with TypeScript, so we want to initialize a TypeScript Vue project.

```bash
npm create vue@latest ldo-solid-vue-app -- --typescript --eslint --prettier --bare
cd ldo-solid-vue-app
npm install
```

Or you can run the `npm create vue@latest` without feature flags, then choose additional features interactively (e.g. tests, router, ...).

## 2. Setting up a basic app infrastructure

Before we can use LDO and connect to a Solid Pod, let's get the boilerplate Vue infrastructure out of the way. We'll set up a single page that renders your blog timeline and lets you make new posts, and we'll do this with 5 components:

**App.vue**: Base of the application.

```vue
<script setup lang="ts">
import Header from "./Header.vue";
import Blog from "./Blog.vue";
</script>

<template>
  <div class="app">
    <Header />
    <Blog />
  </div>
</template>
```

**Header.vue**: A header component that will help the user log in.

```vue
<script setup lang="ts"></script>

<template>
  <header>
    <p>Header</p>
    <hr />
  </header>
</template>
```

**Blog.vue**: The main place for the blog timeline. We'll use this component to list all posts you've made.

```vue
<script setup lang="ts">
import MakePost from "./MakePost.vue";
import Post from "./Post.vue";
</script>

<template>
  <MakePost />
  <hr />
  <Post />
</template>
```

**MakePost.vue**: A form to submit new posts. We've already wired it up with form elements to create a text body and upload an image for the post. We just need to fill out the `handleSubmit` function.

```vue
<script setup lang="ts">
import { ref } from "vue";

const message = ref("");
const selectedFile = ref<File>();

const handleFileChange = (event: Event) => {
  const input = event.target as HTMLInputElement;
  selectedFile.value = input.files?.[0] ?? undefined;
};

const handleSubmit = async () => {
  // TODO upload functionality
};
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <input type="text" placeholder="Make a Post" v-model="message" />
    <input type="file" accept="image/*" @change="handleFileChange" />
    <input type="submit" value="Post" />
  </form>
</template>
```

**Post.vue**: A component to render a single post.

```vue
<template>
  <div><p>Post</p></div>
</template>
```

When everything's done, run `npm run dev` and your application should look like this:

![What the site should look like after step 2 is complete.](./images/Step2.png)

## 3. Installing LDO for Solid and Vue

With the main infrastructure set up, let's install LDO's library for Solid and Vue.

```bash
npm install @ldo/solid-vue
```

This library will give us useful composables for building a Solid application.

But first, we must call a provider function in an ancestor component. Since we're building a browser app, let's use [`provideBrowserSolidLdo`](../../api/solid-vue/provideBrowserSolidLdo.md).

**App.vue**

```vue hl_lines="4 6"
<script setup lang="ts">
import Header from "./Header.vue";
import Blog from "./Blog.vue";
import { provideBrowserSolidLdo } from "@ldo/solid-vue";

provideBrowserSolidLdo();
</script>

<!-- template -->
```

## 4. Implementing Login/Logout in the header

Setting up login for a Solid application is easy when you're using LDO's Solid Vue library. With the `useSolidAuth()` composable, you can get information and methods to set up login.

In the component below, we use the `session` object for information about the current session including `session.isActive`, a boolean indicating if the user is currently logged in, and `session.webId` to get the current user's webId. These will automatically update and rerender the component if anything changes about the current session.

Next we use the `login(idp: string, redirect_uri: string)` method to initiate a login. Because a Solid Pod could be anywhere on the web, we first ask the user to enter their Solid identity provider, then we provide that to the login function.

Finally, the `logout()` function lets you easily trigger a log out.

**Header.vue**

```vue hl_lines="2 4 6-15 20-27"
<script setup lang="ts">
import { useSolidAuth } from "@ldo/solid-vue";

const { login, logout, session, ranInitialAuthCheck } = useSolidAuth();

const handleLogin = async () => {
  // Get the Solid identity provider the user should sign in to
  const idp = prompt(
    "Enter your Solid Identity Provider",
    "https://solidcommunity.net",
  );
  if (!idp) return;
  const redirectUri = globalThis.location.origin + globalThis.location.pathname;
  await login(idp, redirectUri);
};
</script>

<template>
  <header>
    <p v-if="!ranInitialAuthCheck">Loading&hellip;</p>
    <p v-else-if="session.isActive">
      You are signed in with the webId {{ session.webId }}.
      <button @click="logout">Sign Out</button>
    </p>
    <p v-else>
      You are not signed in. <button @click="handleLogin">Sign In</button>
    </p>
    <hr />
  </header>
</template>
```

Because `useSolidAuth` is a composable, you can use it anywhere in the application,
even components that don't contain buttons for "login" and "logout". For
example, we could use the `session` object in `Blog.vue` to display a message if
the user is not signed in.

**Blog.vue**

```vue hl_lines="4 6 10-11 15"
<script setup lang="ts">
import MakePost from "./MakePost.vue";
import Post from "./Post.vue";
import { useSolidAuth } from "@ldo/solid-vue";

const { session } = useSolidAuth();
</script>

<template>
  <p v-if="!session.isActive">No blog available. Sign in first.</p>
  <template v-else>
    <MakePost />
    <hr />
    <Post />
  </template>
</template>
```

Once you've implemented these changes, the application should look like this when signed out:

![Your site when signed out after completing step 4.](./images/Step4Logout.png)

And this when signed in:

![Your site when signed in after completing step 4.](./images/Step4Login.png)

## 5. Setting up a shape

In step 6, we're going to use information from a user's Solid WebId profile. But, before we can do that, we want to set up a shape for the Solid Profile.

LDO uses ShEx "Shapes" as schemas to describe how data look in an application. We can get started by using the `init` command line tool to get the project ready to use shapes.

```bash
npx @ldo/cli init
```

This command installs required libraries and creates two folders: the `_shapes` folder and the `_ldo` folder.

If you look in the `_shapes` folder, you'll find a default file called `foafProfile.shex`. This is a ShEx shape that defines a very simplified profile object.

If you look in the `_ldo` folder, you'll find files generated from the shape. For example, `foafProfile.typings.ts` contains the Typescript typings associated with the shape, `foafProfile.context.ts` contains a JSON-LD context for the shape, and `foafProfile.shapeTypes.ts` contains a shape type, a special object that groups all the information for a shape together. We'll be using ShapeTypes later in this tutorial.

For our project, we want to use a Solid Profile, so let's delete the `foafProfile` ShEx shape and make a new file for our Solid profile.

```bash
rm ./src/_shapes/foafProfile.shex
touch ./src/_shapes/solidProfile.shex
```

Now, let's create a shape for the Solid Profile. The code for a Solid profile is listed below, but you can learn more about creating ShEx shapes of your own on the [ShEx website](https://shex.io)

**\_shapes/solidProfile.shex**

```shex
PREFIX srs: <https://shaperepo.com/schemas/solidProfile#>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX schem: <http://schema.org/>
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX acl: <http://www.w3.org/ns/auth/acl#>
PREFIX cert:  <http://www.w3.org/ns/auth/cert#>
PREFIX ldp: <http://www.w3.org/ns/ldp#>
PREFIX sp: <http://www.w3.org/ns/pim/space#>
PREFIX solid: <http://www.w3.org/ns/solid/terms#>

srs:SolidProfileShape EXTRA a {
  a [ schem:Person ]
    // rdfs:comment  "Defines the node as a Person (from Schema.org)" ;
  a [ foaf:Person ]
    // rdfs:comment  "Defines the node as a Person (from foaf)" ;
  vcard:fn xsd:string ?
    // rdfs:comment  "The formatted name of a person. Example: John Smith" ;
  foaf:name xsd:string ?
    // rdfs:comment  "An alternate way to define a person's name." ;
  vcard:hasAddress @srs:AddressShape *
    // rdfs:comment  "The person's street address." ;
  vcard:hasEmail @srs:EmailShape *
    // rdfs:comment  "The person's email." ;
  vcard:hasPhoto IRI ?
    // rdfs:comment  "A link to the person's photo" ;
  foaf:img xsd:string ?
    // rdfs:comment  "Photo link but in string form" ;
  vcard:hasTelephone @srs:PhoneNumberShape *
    // rdfs:comment  "Person's telephone number" ;
  vcard:phone xsd:string ?
    // rdfs:comment  "An alternative way to define a person's telephone number using a string" ;
  vcard:organization-name xsd:string ?
    // rdfs:comment  "The name of the organization with which the person is affiliated" ;
  vcard:role xsd:string ?
    // rdfs:comment  "The name of the person's role in their organization" ;
  acl:trustedApp @srs:TrustedAppShape *
    // rdfs:comment  "A list of app origins that are trusted by this user" ;
  cert:key @srs:RSAPublicKeyShape *
    // rdfs:comment  "A list of RSA public keys that are associated with private keys the user holds." ;
  ldp:inbox IRI
    // rdfs:comment  "The user's LDP inbox to which apps can post notifications" ;
  sp:preferencesFile IRI ?
    // rdfs:comment  "The user's preferences" ;
  sp:storage IRI *
    // rdfs:comment  "The location of a Solid storage server related to this WebId" ;
  solid:account IRI ?
    // rdfs:comment  "The user's account" ;
  solid:privateTypeIndex IRI *
    // rdfs:comment  "A registry of all types used on the user's Pod (for private access only)" ;
  solid:publicTypeIndex IRI *
    // rdfs:comment  "A registry of all types used on the user's Pod (for public access)" ;
  foaf:knows IRI *
    // rdfs:comment  "A list of WebIds for all the people this user knows." ;
}

srs:AddressShape {
  vcard:country-name xsd:string ?
    // rdfs:comment  "The name of the user's country of residence" ;
  vcard:locality xsd:string ?
    // rdfs:comment  "The name of the user's locality (City, Town etc.) of residence" ;
  vcard:postal-code xsd:string ?
    // rdfs:comment  "The user's postal code" ;
  vcard:region xsd:string ?
    // rdfs:comment  "The name of the user's region (State, Province etc.) of residence" ;
  vcard:street-address xsd:string ?
    // rdfs:comment  "The user's street address" ;
}

srs:EmailShape EXTRA a {
  a [
    vcard:Dom
    vcard:Home
    vcard:ISDN
    vcard:Internet
    vcard:Intl
    vcard:Label
    vcard:Parcel
    vcard:Postal
    vcard:Pref
    vcard:Work
    vcard:X400
  ] ?
    // rdfs:comment  "The type of email." ;
  vcard:value IRI
    // rdfs:comment  "The value of an email as a mailto link (Example <mailto:jane@example.com>)" ;
}

srs:PhoneNumberShape EXTRA a {
  a [
    vcard:Dom
    vcard:Home
    vcard:ISDN
    vcard:Internet
    vcard:Intl
    vcard:Label
    vcard:Parcel
    vcard:Postal
    vcard:Pref
    vcard:Work
    vcard:X400
  ] ?
    // rdfs:comment  "The type of Phone Number" ;
  vcard:value IRI
    // rdfs:comment  "The value of a phone number as a tel link (Example <tel:555-555-5555>)" ;
}

srs:TrustedAppShape {
  acl:mode [acl:Append acl:Control acl:Read acl:Write] +
    // rdfs:comment  "The level of access provided to this origin" ;
  acl:origin IRI
    // rdfs:comment "The app origin the user trusts"
}

srs:RSAPublicKeyShape {
  cert:modulus xsd:string
    // rdfs:comment  "RSA Modulus" ;
  cert:exponent xsd:integer
    // rdfs:comment  "RSA Exponent" ;
}
```

Finally, we can run the command below to build the Solid Profile shape.

```bash
npm run build:ldo
```

You'll notice that the `_ldo` folder contains information about a _Solid_ profile.

## 6. Fetching and using information

Let's go back to the header we built. Yeah it's cool, but if your profile includes a name, wouldn't it be better if it said, "You are signed in as Jackson Morgan" rather than "You are signed in with the webId https://solidweb.me/jackson3/profile/card#me"?

Well, we can fix that by retrieving the user's profile document and using the data from it.

We can use the `useResource` and `useSubject` composables to do this.

**Header.vue**

```vue hl_lines="2-4 8-15 26"
<script setup lang="ts">
import { useResource, useSolidAuth, useSubject } from "@ldo/solid-vue";
import { SolidProfileShapeType } from "./_ldo/solidProfile.shapeTypes.ts";
import { computed } from "vue";

const { login, logout, session, ranInitialAuthCheck } = useSolidAuth();

const webIdResource = useResource(() => session.value.webId);
const profile = useSubject(SolidProfileShapeType, () => session.value.webId);

const signedInName = computed(() =>
  webIdResource.value?.isLoading()
    ? "LOADING"
    : profile.value?.fn || session.value.webId,
);

const handleLogin = async () => {
  /* ... */
};
</script>

<template>
  <header>
    <p v-if="!ranInitialAuthCheck">Loading&hellip;</p>
    <p v-else-if="session.isActive">
      You are signed in as {{ signedInName }}.
      <button @click="logout">Sign Out</button>
    </p>
    <!-- ... -->
  </header>
</template>
```

The `useResource(uri: MaybeRefOrGetter<string | undefined>)` composable will load a provided URI into your application. You can use methods like `.isLoading()` to get the current status of the resource. When anything updates with the resource, a rerender will be triggered on your component.

RDF data are automatically loaded into a central dataset inside your application. To access that dataset, we can use `useSubject(shapeType: ShapeType, uri: string)`. `useSubject` takes in a ShapeType and an URI. It returns a JSON representation of that URI given the ShapeType. In the above example, we've provided the autogenerated `SolidProfileShapeType` as well as the webId. This essentially says to LDO, "The URI I've provided is a Solid Profile. Please give me JSON representing this as a Solid Profile."

Once we have the subject, all we have to do is treat it like JSON. To get the "formatted name" for a profile, just read `profile.fn`.

## 7. Getting the main container

Let's move on to building the blog section of our site. One of the biggest questions when building Solid applications is "Where should I save new data?" The simplest approach is to create a new container (folder) to save new data to. This may not be sufficient to make our data discoverable and truly interoperable, but it's good enough for our purpose.

To create a new container, we want to know what the root container of the application is. At the time of login, the only URL we know is the WebId, so we want to find the root container for that WebId. It's not always the root domain. For example, on some pod servers a WebId follows this format `https://example.pod/myusername/profile/card#me` and the root container is `https://example.pod/myusername/`. So, how do we know which container is the real root container? Well, we can use the [`useRootContainerFor`](../../api/solid-vue/useRootContainerFor.md) composable.

Let's add the functionality to **Blog.vue**:

```vue hl_lines="3-5 9-28"
<script setup lang="ts">
/* ... */
import { useResource, useRootContainerFor, useSolidAuth } from "@ldo/solid-vue";
import { watch, computed } from "vue";
import type { SolidLeafUri } from "@ldo/connected-solid";

const { session } = useSolidAuth();

// find root container
const rootContainer = useRootContainerFor(
  () => session.value.webId as SolidLeafUri | undefined,
);

// get our main application container
const mainContainerUri = computed(
  () => rootContainer.value?.child("my-solid-app/").uri,
);
// get the reactive container and read it
const mainContainer = useResource(mainContainerUri);

// make sure our main application container exists
watch(
  mainContainerUri,
  async () => {
    await mainContainer.value?.createIfAbsent();
  },
  { immediate: true },
);
</script>

<!-- ... -->
```

Let's walk through what's happening here. First, we use the `useRootContainerFor` method to find a root container from the webId.

LDO Solid container has the `child` method, which returns a representation of the given child, and which we use to derive the main application container's URI. We then wrap the URI with `useResource` composable to get a _reactive_ `mainContainer` representation, and to read the data.

We use the `createIfAbsent()` method within `watch` to make sure the main application container exists.

We'll use the `mainContainer` in the next step.

## 8. Rendering Container Children

Before we continue, let's talk a bit about the folder structure for this application. We just got our "main container", the container we'll save everything to. Inside that container, we'll put our individual blog posts. These will be containers themselves with potentially two files: a post data file (index.ttl) and some image file. Overall, our folder layout will look like this:

```
rootContainer/
├─ my-solid-app/
│  ├─ post1/
│  │  ├─ index.ttl
│  │  ├─ some_image.png
│  ├─ post2/
│  │  ├─ index.ttl
│  │  ├─ another_image.jpg
```

We've already created the `my-solid-app/` container, so let's add a bit of functionality to create the post folders.

First, let's modify **Blog.vue** to display the `mainContainer`'s children.

**Blog.vue**

```vue hl_lines="6 8-10"
<!-- ... -->

<template>
  <p v-if="!session.isActive">No blog available. Sign in first.</p>
  <template v-else>
    <MakePost :main-container="mainContainer" />
    <hr />
    <template v-for="child in mainContainer?.children()" :key="child.uri">
      <Post v-if="child.type === 'SolidContainer'" :post-container="child" />
    </template>
  </template>
</template>
```

In the template, we can use the `children()` method on the main container to get all the child elements of our container. As discussed earlier, the only children of this container should be containers themselves, so we'll filter out all non-containers. And finally, we render the post for each child.

Now that we can iterate through all the Posts made in the Solid Pod, let's improve the component for the Posts. For now, we'll just display the URI for the Post, but we'll make it more complex in the future. Notice that we've defined a new prop on the Post component so that we can pass in the `postContainer`.

**Post.vue**

```vue hl_lines="2 4 9"
<script setup lang="ts">
import type { SolidContainer } from "@ldo/connected-solid";

const { postContainer } = defineProps<{ postContainer: SolidContainer }>();
</script>

<template>
  <div>
    <p>Container URI is {{ postContainer.uri }}</p>
  </div>
</template>
```

Finally, let's add some simple functionality to **MakePost.vue** that creates the containers for Posts. We'll add functionality to fill that Post with content in future steps.

**MakePost.vue**

```vue hl_lines="2 5 16-29"
<script setup lang="ts">
import type { SolidContainer } from "@ldo/connected-solid";
import { ref } from "vue";

const { mainContainer } = defineProps<{ mainContainer?: SolidContainer }>();

const message = ref("");
const selectedFile = ref<File>();

const handleFileChange = (event: Event) => {
  const input = event.target as HTMLInputElement;
  selectedFile.value = input.files?.[0] ?? undefined;
};

const handleSubmit = async () => {
  // Don't create a post if main container isn't present
  if (!mainContainer) return;

  // Create the container for the post
  const postContainerResult = await mainContainer.createChildAndOverwrite(
    `${globalThis.crypto.randomUUID()}/`,
  );
  // Check if there was an error
  if (postContainerResult.isError) {
    alert(postContainerResult.message);
    return;
  }

  const postContainer = postContainerResult.resource;
};
</script>

<!-- ... -->
```

Note that we've added a prop to include a main container. We use this in the `handleSubmit` function to call the `createChildAndOverwrite` method. We can generate a name for the sub-folder any way we want, but in this example, we used UUID to generate a random name for the folder.

Finally, we check to see if the result is an error, and if it isn't we extract our new Post container from the result.

Once this step is done, you should be able to press the "Post" button to create posts (or at least the container for the post. We'll make the rest of the post in future steps). It should look like this.

![Your site after completing step 8.](./images/Step8.png)

## 9. Uploading unstructured data

Pods aren't just for storing containers, of course. They can also store raw data like images and videos. Let's add the ability to upload an image to our application.

**MakePost.vue**

```vue hl_lines="2-6 26-40"
<script setup lang="ts">
import type {
  SolidContainer,
  SolidLeaf,
  SolidLeafUri,
} from "@ldo/connected-solid";

/* ... */

const handleSubmit = async () => {
  // Don't create a post if main container isn't present
  if (!mainContainer) return;

  // Create the container for the post
  const postContainerResult = await mainContainer.createChildAndOverwrite(
    `${globalThis.crypto.randomUUID()}/`,
  );
  // Check if there was an error
  if (postContainerResult.isError) {
    alert(postContainerResult.message);
    return;
  }

  const postContainer = postContainerResult.resource;

  // Upload Image
  let uploadedImage: SolidLeaf | undefined;
  if (selectedFile.value) {
    const result = await postContainer.uploadChildAndOverwrite(
      selectedFile.value.name as SolidLeafUri,
      selectedFile.value,
      selectedFile.value.type,
    );
    if (result.isError) {
      alert(result.message);
      await postContainer.delete();
      return;
    }
    uploadedImage = result.resource;
  }
};
</script>
```

We added the above section to the `handleSubmit` function in **MakePost.vue**. In this part of code, we use the `selectedFile` ref from Step 2 as well as the Post container's `uploadChildAndOverwrite` method to upload the file. This method takes in three parameters:

- The name of the file.
- The file itself (or any Blob)
- The file's mime-type

Finally, we check if there's an error, and if there isn't, we assign the result to a variable, `uploadedImage`. We'll use this in step 10.

After implementing this step, your application should now be able to upload photos to your Pod.

## 10. Adding structured data

Unstructured data are good, but the real lifeblood of Solid comes from its structured data. In this step, we'll create a Post document that contains the Post's text body, a link to the image, and its time of posting.

Before we can do that, like we did with the profile, we want to have a ShEx shape for a social media posting. Create a new file called **./src/\_shapes/post.shex** and paste the following ShEx shape.

**\_shapes/post.shex**

```shex
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX ex: <https://example.com/>
BASE <http://schema.org/>

ex:PostSh {
  a [<SocialMediaPosting> <CreativeWork> <Thing>] ;
  <articleBody> xsd:string?
      // rdfs:label '''articleBody'''
      // rdfs:comment '''The actual body of the article. ''' ;
  <uploadDate> xsd:date
      // rdfs:label '''uploadDate'''
      // rdfs:comment '''Date when this media object was uploaded to this site.''' ;
  <image> IRI ?
      // rdfs:label '''image'''
      // rdfs:comment '''A media object that encodes this CreativeWork. This property is a synonym for encoding.''' ;
  <publisher> IRI
      // rdfs:label '''publisher'''
      // rdfs:comment '''The publisher of the creative work.''' ;
}
// rdfs:label '''SocialMediaPost'''
// rdfs:comment '''A post to a social media platform, including blog posts, tweets, Facebook posts, etc.'''
```

Now we can build the shapes again by running:

```bash
npm run build:ldo
```

With the new shape in order, let's add some code to **MakePost.vue** to create the structured data we need.

```vue hl_lines="3-5 9 14-33"
<script setup lang="ts">
/* ... */
import { PostShShapeType } from "./_ldo/post.shapeTypes";
import { useLdo } from "@ldo/solid-vue";
import { set } from "@ldo/ldo";

/* ... */

const { createData, commitData } = useLdo();

const handleSubmit = async () => {
  /* ... */

  // Create Post
  const indexResource = postContainer.child("index.ttl");
  // Create new data of type "Post" where the subject is the index
  // resource's uri, and write any changes to the indexResource.
  const post = createData(PostShShapeType, indexResource.uri, indexResource);
  // Set the article body
  post.articleBody = message.value;
  if (uploadedImage) {
    // Link the image URI to the Post
    post.image = { "@id": uploadedImage.uri };
  }
  // Say that the type is a "SocialMediaPosting"
  post.type = set({ "@id": "SocialMediaPosting" });
  // Add an upload date
  post.uploadDate = new Date().toISOString();
  // The commitData function handles sending the data to the Pod.
  const result = await commitData(post);
  if (result.isError) {
    alert(result.message);
  }
};
</script>
```

Structured data are a little different than unstructured data. Data can potentially exist in multiple resources. That isn't the case here, but we're still going to treat index.ttl, the resource, separately from the data we put in the resource.

When we want to create data we can use the `createData` function (which we can get by calling the `useLdo` composable). `createData` takes three arguments:

- The ShapeType of the data. In this case, we're asserting that this data is a "Post".
- The uri for the data's "subject". In this case, it's the same as the index.ttl resource.
- A list of resources that these data will be written to. All triples that are created when you modify the data will be saved to this list of resources.

From there, we can just modify the data as if it were normal JSON. Note that in some cases we set a field to `{ "@id": uri }`. This means that the field should point to the given URI. Also note the `set(...data)`. It is an extended `Set` for properties that can have multiple values.

Finally the `commitData()` method takes the modified data and syncs it with the Solid Pods.

When all is saved, the data on the Pod should look something like this:

```turtle
<https://solidweb.me/jackson3/my-solid-app/7780dac6-7ed2-4ab1-ab31-e63257bc4b3f/index.ttl> <http://schema.org/articleBody> "Hello this is a post";
    <http://schema.org/image> <https://solidweb.me/jackson3/my-solid-app/7780dac6-7ed2-4ab1-ab31-e63257bc4b3f/coolImage.png>;
    a <http://schema.org/SocialMediaPosting>;
    <http://schema.org/uploadDate> "2023-09-26T19:01:17.263Z"^^<http://www.w3.org/2001/XMLSchema#date>.
```

## 11. Displaying the Post

Finally, let's bring it all together and modify **Post.vue** to display the uploaded data.

**Post.vue**

```vue hl_lines="2-5 9-25 29-34"
<script setup lang="ts">
import type { SolidContainer, SolidLeafUri } from "@ldo/connected-solid";
import { useResource, useSubject } from "@ldo/solid-vue";
import { PostShShapeType } from "./_ldo/post.shapeTypes";
import { computed, ref, watch } from "vue";

const { postContainer } = defineProps<{ postContainer: SolidContainer }>();

const postUri = computed(() => postContainer.child("index.ttl").uri);
const postResource = useResource(postUri);
const post = useSubject(PostShShapeType, postUri);
const imageResource = useResource(
  () => post.value.image?.["@id"] as SolidLeafUri | undefined,
);
// Convert the blob into a URL to be used in the img tag
const blobUrl = ref<string | undefined>();
watch(
  imageResource,
  (resource, _oldResource, onCleanup) => {
    if (resource?.isBinary()) {
      const url = URL.createObjectURL(resource.getBlob()!);
      blobUrl.value = url;

      onCleanup(() => {
        URL.revokeObjectURL(url);
      });
    } else {
      blobUrl.value = undefined;
    }
  },
  { immediate: true },
);

const deletePost = async () => {
  await postContainer.delete();
};
</script>

<template>
  <p v-if="postResource.status.isError">{{ postResource.status.message }}</p>
  <div v-else>
    <p>{{ post.articleBody }}</p>
    <img v-if="blobUrl" :src="blobUrl" :alt="post.articleBody" height="300" />
    <button @click="deletePost">Delete Post</button>
  </div>
</template>
```

Here, we've employed a few concepts that we're already familiar with as well as a few new tricks. Of course, we're using `useResource` and `useSubject` to get data about the Post. Then we can render that information by treating it just like JSON. For example `post.articleBody`.

Notice that we can get the URL for the image with `post.image["@id"]`, but we're not using that directly in the img tag (e.g. `<img src={post.image["@id"]} />`). Why? Many resources on a Solid Pod (these included) are not open to the public. If we put the image URL directly in the img tag, the request to get that image would be unauthorized. Instead, we perform an authenticated fetch on the image the same way we do with anything else: using `useResource`. Once we have the resource, we can convert the resource to a blob url with `URL.createObjectURL(imageResource.getBlob())`.

We've also added a delete button. Deleting containers and resources is just as simple as running `resource.delete()`.

## 12. Editing Posts with `useChangeSubject`

Now let's add the ability to edit existing posts. We'll use the `useChangeSubject` composable to implement the edit functionality in a new EditPost component.

Let's create **EditPost.vue** component and use LDO composables:

**EditPost.vue**

```vue
<script setup lang="ts">
import { ref, computed } from "vue";
import type { SolidContainer } from "@ldo/connected-solid";
import { useResource, useChangeSubject, useSubject } from "@ldo/solid-vue";
import { PostShShapeType } from "./_ldo/post.shapeTypes";

const { postContainer } = defineProps<{ postContainer: SolidContainer }>();

const isEditing = ref(false);

// Keep postUri reactive in case the postContainer prop changes
const postUri = computed(() => postContainer.child("index.ttl").uri);
const resource = useResource(postUri);

// Get the current post data for display
const currentPost = useSubject(PostShShapeType, postUri);

// Get the editable post data using useChangeSubject
const {
  ldo: editablePost,
  setData: setPost,
  resetData: resetPost,
  commitData: commitPost,
} = useChangeSubject(PostShShapeType, postUri);

const handleInput = (event: Event) => {
  const target = event.target as HTMLTextAreaElement;
  if (!resource.value) return;

  setPost(resource.value, (post) => {
    post.articleBody = target.value;
  });
};

const handleSubmit = async () => {
  if (!editablePost.value) return;

  const result = await commitPost();
  if (result.isError) {
    console.error("Failed to update post:", result.message);
  } else {
    console.log("Post updated successfully!");
    isEditing.value = false;
  }
};

const handleEdit = () => {
  isEditing.value = true;
};

const handleCancel = () => {
  isEditing.value = false;
  resetPost();
};
</script>

<template>
  <p v-if="resource?.isLoading()">Loading&hellip;</p>

  <form v-else-if="isEditing" @submit.prevent="handleSubmit">
    <h3>Edit Post</h3>
    <textarea
      :value="editablePost?.articleBody || ''"
      @input="handleInput"
      placeholder="Edit your post content..."
      required
    />
    <div>
      <button type="submit">Save Changes</button>
      <button type="button" @click="handleCancel">Cancel</button>
    </div>
  </form>

  <div v-else>
    <p>{{ currentPost?.articleBody }}</p>
    <button type="button" @click="handleEdit">Edit Post</button>
  </div>
</template>
```

Now let's update **Post.vue** to include the edit functionality:

**Post.vue**

```vue hl_lines="2 13"
<script setup lang="ts">
import EditPost from "./EditPost.vue";
/* ... */

const { postContainer } = defineProps<{ postContainer: SolidContainer }>();

/* ... */
</script>

<template>
  <p v-if="postResource.status.isError">{{ postResource.status.message }}</p>
  <div v-else>
    <EditPost :post-container="postContainer" />
    <img v-if="blobUrl" :src="blobUrl" :alt="post.articleBody" height="300" />
    <button @click="deletePost">Delete Post</button>
  </div>
</template>
```

The key differences between `useChangeSubject` and the previous methods we've used:

1. **Transaction-based**: `useChangeSubject` creates a transaction dataset that allows you to make multiple changes before committing them all at once.

2. **Resource parameter**: The `setData` function requires a resource object as its first parameter, which you can get from `useResource`.

3. **Callback pattern**: Changes are made through a callback function that receives the editable object.

4. **Error handling**: The `commitData` function returns a result object that you can check for errors.

This approach is perfect for forms where you want to collect multiple changes before saving them to the Pod.

## Conclusion

And with that, you have a fully functional Solid application. LDO's Solid + Vue integration keeps track of state and makes sure everything is run efficiently so you can focus on developing your application.
