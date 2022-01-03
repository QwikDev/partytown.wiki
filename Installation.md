Partytown is fairly different from most web development libraries in mainly what’s required for its setup and configuration. At the lowest level, Partytown can work with just vanilla HTML, meaning it doesn’t need to be a part of a build process, doesn’t need a bundler, doesn’t require a specific framework, etc. Because it can integrate with any HTML page, it also makes it much easier to then create simple wrapper components or plugins for almost any ecosystem, such as Shopify, Wordpress, Nextjs, and much more. 

What's different from most web development libraries is that Partytown does _not_ get bundled with your existing site's JavaScript. Instead it purposely wants to stay separate from your code so that it can run within a web worker, and allow your code to run on the main thread. If the two were bundled we've already lost the battle.

Below are the install steps:

1. Install NPM package
1. Add Partytown type attribute to Third-Party Scripts
1. Add Partytown snippet to the `<head>`
1. Copy Partytown Library files

## Install NPM package

```
npm install @builder.io/partytown
```

## Add Partytown type attribute to Third-Party Scripts

Add the `type="text/partytown"` attribute to each individual third-party script to run from a web worker.

```diff
- <script>...</script>
+ <script type="text/partytown">...</script>
```

## Add Partytown snippet to the `<head>`

How the Partytown snippet script is added to the `<head>` is different for every website. While the script could be an external request, we recommend to inline the script instead since it's so small, and it's better for performance. If you're using React, we recommend the `<Partytown/>` [React component](#React).

You can find the `partytown.js` script within `@builder.io/partytown/lib`. See the [distribution](https://github.com/BuilderIO/partytown/wiki/Distribution) docs for more info on the `@builder.io/partytown` package files.

### React

The React integration can be found in the `@builder.io/partytown/react` submodule. The following is an example of including the `<Partytown/>` component in a Nextjs page. Notice the `<Partytown/>` component is in the `<Head>`, and the example analytics script has the `type="text/partytown"` attribute.

```jsx
import Head from "next/head";
import { Partytown } from "@builder.io/partytown/react";

const Home = () => {
  return (
    <>
      <Head>
        <title>My App</title>
        <Partytown />
        <script src="https://example.com/analytics.js" type="text/partytown"></script>
      </Head>
      <main>...</main>
    </>
  );
};

export default Home;
```



## NPM

The [@builder.io/partytown](https://www.npmjs.com/package/@builder.io/partytown) NPM package provides the static `lib` files that need to be served from your site. 

```
npm install @builder.io/partytown
```
