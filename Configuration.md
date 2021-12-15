Partytown does not require a config for it to work, however a config can be set to change the defaults. At the lowest level, it's configured by setting the `window.partytown = {...}` object before the Partytown snippet script. However, higher-level integrations, such as the `<Partytown/>` component found in `@builder.io/partytown/react`, should provide utilities to make setting the config easier

| Config Property         | Description                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------- |
| `debug`                 | When `true`, Partytown scripts are not inlined and not minified. See the [Debugging](https://github.com/BuilderIO/partytown/wiki/Debugging) docs on how to enable more logging. |
| `forward`               | An array of strings representing function calls on the main thread to forward to the web worker. See [Forwarding Events and Triggers](https://github.com/BuilderIO/partytown/wiki/Forwarding-Events-and-Triggers) for more info. |
| `lib`                   | Path where the Partytown library can be found on the server. Default is `/~partytown/` |
| `logCalls`              | Log method calls (debug mode required)                                                 |
| `logGetters`            | Log getter calls (debug mode required)                                                 |
| `logSetters`            | Log setter calls (debug mode required)                                                 |
| `logImageRequests`      | Log Image() src requests (debug mode required)                                         |
| `logScriptExecution`    | Log script executions (debug mode required)                                            |
| `logSendBeaconRequests` | Log navigator.sendBeacon() requests (debug mode required)                              |
| `logStackTraces`        | Log stack traces (debug mode required)                                                 |

## Vanilla Config

What we mean by "vanilla config", is that the Partytown config can be set without any higher-level integration. Below is an example of setting the `debug` config. Notice that the config script tag is _before_ the Partytown snippet script. Additionally, the config or snippet scripts should _NOT_ contain the `type="text/partytown"` attribute (this small amount of JavaScript we need to run on the main thread to initialize everything).

```html
<html>
  <head>
    <title>Vanilla Config Example</title>
    <script>
      partytown = {
        debug: true
      };
    </script>
    <script>/* Inlined Partytown Snippet */</script>
  </head>
  <body>...</body>
</html>
```