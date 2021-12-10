Many third-party scripts provide a global variable which user code calls in order to send data to the service. For example, Google Tag Manager uses a [Data Layer](https://developers.google.com/tag-manager/devguide) array, and by pushing data to the array, the data is then sent on to GTM. Because we're moving third-party scripts to a web worker, the main thread needs to know which variables to patch first, and when Partytown loads, it can then forward the event data on to the service.

## Common Services

Partytown already comes with configs for commonly used Services. Please see [Integrating Services](https://github.com/BuilderIO/partytown/wiki/Integrating-Services) before manually configuring the `forward` property.

## Forward Config

The `forward` property is an array of arrays, with each array representing a variable that should be patched on the global. Below is a vanilla example of setting up the forwarding for Google Tag Manager, Hubspot and Intercom. Notice `dataLayer` and `_hsq` arrays have a `1` at the end. This is used to signify that `dataLayer` is an array, where as `Intercom` should be set as a function.

```html
<script>
  partytown = {
    forward: [['dataLayer', 1], ['_hsq', 1], ['Intercom']]
  };
</script>
```

React Forward Property:

```jsx
<Partytown forward={(['dataLayer', 1], ['_hsq', 1], ['Intercom'])} />
```

> Note that the React integration components will already add the forward configs to the Partytown library.