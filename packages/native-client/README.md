# @owlmeans/native-client

React Native bootstrap for apps built on [OwlMeans Common](https://github.com/owlmeans/common).
`makeContext(cfg)` builds the app's single client context with the auth service, AsyncStorage
persistence, the native router and an OS permission service. It points the context at a backend
host chosen per environment. The package also exports the memory-router provider, a debug menu and
an orientation hook. [`@owlmeans/native-panel`](../native-panel) re-exports the context factory and
adds the UI.

## Getting the package

The source is public in [owlmeans/native](https://github.com/owlmeans/native) (MIT). Only the older
`0.1.2` build is on npm. Current builds and support are available on request from
support@owlmeans.com.

## Usage

### Config and context

```ts
// context.ts
import { makeContext, entrypoints, ENV_DEV, ENV_DEFAULT } from '@owlmeans/native-client'
import type { AppConfig } from '@owlmeans/native-client'
import { config } from '@owlmeans/client-context'

const cfg = config<AppConfig>('my-native-app', {
  environments: {
    [ENV_DEV]: { host: '10.0.2.2', port: 3000 },
    [ENV_DEFAULT]: { host: 'api.example.com' },
  },
})

export const context = makeContext(cfg)
context.registerEntrypoints([...entrypoints /* , ...your screens and API bindings */])
```

`entrypoints` is the runtime-config binding. The middleware registered by `makeContext` looks it up
during `init()`, so register it even when no environment is configured. For sign-in calls, also
register the bindings of `@owlmeans/client-auth`; the `entrypoints` of `@owlmeans/native-panel`
contain both.

### Render

```tsx
import { App } from '@owlmeans/client'
import { provide } from '@owlmeans/native-client'
import { context } from './context'

export default function Root() {
  return <App context={context} provide={provide} />
}
```

The `@owlmeans/client` router runs `context.configure().init()` on first render. It builds its
routes only while the context is not yet ready, so render the context without starting it first.
To use a context without rendering it, start it with `await context.configure().init()`.

### Permissions

```ts
import { Permission } from '@owlmeans/native-client'
import type { AppContext } from '@owlmeans/native-client'

export const ensureCamera = async (context: AppContext): Promise<boolean> => {
  const permissions = context.permissions()
  if (await permissions.granted(Permission.Camera)) {
    return true
  }

  return await permissions.requestable(Permission.Camera)
    ? permissions.request(Permission.Camera)
    : false
}
```

## API

### Context

| Export | Description |
|---|---|
| `makeContext(cfg)` | Builds the native `AppContext` (see below). |
| `useContext()` | Typed `useContext` of `@owlmeans/client` for `AppContext`. |
| `entrypoints` | `[bind(advertise)]` from `@owlmeans/api-config-client`: the runtime-config binding. `modules` is a compatibility alias. |
| `provide` | `RouterProvider` that turns the route list into a `react-router-native` memory router (`createMemoryRouter`). |
| `AppConfig` | Type: `ClientConfig` plus `environments`, `defaultEnv` and `debug.webView`. |
| `AppContext` | Type: the `@owlmeans/client` `ClientContext` plus `auth()`, `permissions()` and `makeContext`. |

`makeContext(cfg)` starts from `makeClientContext` of `@owlmeans/client` (state resource, modal and
debug services, config resources, `context.router()`) and adds:

- the environment host selection described below and `apiConfigMiddleware` of `@owlmeans/api-config-client`;
- the `@owlmeans/client-auth` service (`context.auth()`) and its `AUTH_RESOURCE` client resource;
- the AsyncStorage db service of [`@owlmeans/native-db`](../native-db) under its default alias;
- the router service of [`@owlmeans/native-router`](../native-router);
- the OS permission service, reachable as `context.permissions()` once the context is initialized.

### Environments

`AppConfig.environments` maps an environment name to a partial `CommonServiceRoute`; only `host` and
`port` are read. `makeContext` uses `environments[cfg.defaultEnv]`. Without `defaultEnv`, it uses
`dev` when `__DEV__` is true and `default` otherwise. If that environment has no entry, it falls back
to `environments.default`. The chosen `host` and `port` become `cfg.primaryHost` and
`cfg.primaryPort`. During `init()`, `apiConfigMiddleware` fetches the server's runtime config
(`/assets/config.json`) from that host and merges it into `context.cfg`. Without a `primaryHost`, it
skips the fetch. `debug.webView` is declared in the type, but nothing in this package reads it.

| Export | Value |
|---|---|
| `ENV_DEFAULT` | `'default'` |
| `ENV_DEV` | `'dev'` |
| `ENV_TEST` | `'test'` |
| `ENV_STAGE` | `'stg'` |
| `ENV_PROD` | `'prod'` |

### Permissions

| Method | Result |
|---|---|
| `permissions.granted(permission)` | `true` when react-native-permissions reports `granted` or `limited`. |
| `permissions.requestable(permission)` | `true` for `denied`, `granted` or `limited`, but not for `blocked` or `unavailable`. |
| `permissions.request(permission)` | Shows the system prompt; `true` when the result is `granted` or `limited`. |
| `permissions.supported(permission)` | As implemented, `true` when the status is `unavailable` (the iOS and Android checks are inverted). |
| `permissions.settings()` | Opens the app's page in the system settings. |

| Export | Description |
|---|---|
| `Permission` | Enum with one member, `Permission.Camera`. iOS and Android map it to the platform camera permission; on other platforms a stub answers `false` to every check. |
| `PermissionService` | Type of `context.permissions()`. |
| `PermissionsAppend` | Type: the `permissions()` accessor. |
| `PERMSSIONS_ALIAS` | `'__os_permissions'`, the service alias (spelled as in the source). |

The app must still configure react-native-permissions for the camera (iOS usage description, Android
manifest entry), as that library documents.

### Debug menu and helpers

| Export | Description |
|---|---|
| `Debugger` | Renders nothing. Once the context is initialized, it adds its `items` (`DebugMenuItem[]` of `@owlmeans/client`) to the client debug service and sets a native list as the debug menu. |
| `DebuggerButton` | A "Debugger" button that opens the debug menu once the debug service is ready. |
| `DebuggerProps` | Type: `{ items: DebugMenuItem[] }`. |
| `useOrientation()` | Returns `DeviceOrientation.Horizontal` or `DeviceOrientation.Vertical` and updates when the window dimensions change. |
| `DeviceOrientation` | Enum: `Horizontal`, `Vertical`. |

## Peer dependencies

`@owlmeans/router` ^0.2.2, `react`, `react-native`, `react-native-permissions` and
`react-router-native`, plus the peers of its dependencies `@owlmeans/native-db`
(`@react-native-async-storage/async-storage`) and `@owlmeans/native-router` (`react-router` 6.30.0).

## License

MIT — see [LICENSE](LICENSE).

<!-- owlmeans:agent-guidance:start -->
## Agent guidance

This package ships embedded agent skills under `agent-meta/`. After installing your
`@owlmeans/*` packages, run the OwlMeans agent-skills installer to place them into
your project's skill store (`.agents/skills/`):

```sh
npx @owlmeans/agent-skills@^0.2.8-rc.0
```

The embedded files are version-matched to this package release. Do not edit them
directly — they are regenerated on each publish. To contribute guidance edits,
open a PR against the source monorepo.
<!-- owlmeans:agent-guidance:end -->
