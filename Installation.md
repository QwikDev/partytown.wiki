Partytown is fairly different from most web development libraries in mainly how it works and what’s required for its setup and configuration. At the lowest level, Partytown can work with just vanilla HTML, meaning it doesn’t need to be a part of a build process, doesn’t need a bundler, doesn’t require a specific framework, doesn’t require an NPM install, etc. Because it can integrate with any HTML page, it also makes it much easier to then create simple wrapper components or plugins for almost any ecosystem, such as Shopify, Wordpress, Nextjs, and much more. 

What's different from most web development libraries is it does _not_ get bundled with your existing site's JavaScript. Partytown purposely wants to stay separate from your code so that it can run within a web worker, and allow your code to run on the main thread. If the two were bundled we've already lost the battle.

## NPM

The [@builder.io/partytown](https://www.npmjs.com/package/@builder.io/partytown) NPM package provides the static `lib` files that need to be served from your site. 

```
npm install @builder.io/partytown
```
