# @owlmeans/native-router

Router service for React Native apps built on [OwlMeans Common](https://github.com/owlmeans/common).
It creates the `@owlmeans/router` service with `makeRouterService()` and points its React facade at
`react-router-native` 6.30.0, so the platform-agnostic router of `@owlmeans/client` renders and
navigates on mobile.

`makeContext` from [`@owlmeans/native-client`](../native-client) already calls `appendNativeRouter`;
use this package directly only when you compose a client context yourself.

## Getting the package

The source is public in [owlmeans/native](https://github.com/owlmeans/native) (MIT). npm holds only
the older `0.1.2` build. Current builds and support are available on request from
support@owlmeans.com.

## API

| Export | Description |
|---|---|
| `appendNativeRouter(ctx)` | Creates the service and registers it on a `@owlmeans/client` context under the default alias `router-service`, so `context.router()` returns it. The function itself returns nothing. |
| `makeWebRouterService()` | Creates the service. Despite the name, it is the React Native implementation; `appendNativeRouter` calls it. |

## What the service implements

| Facade member | Implementation |
|---|---|
| `service.provider()` | `RouterProvider` from `react-router-native` |
| `service.outlet()` | `Outlet` |
| `service.useParams()` | `useParams()` |
| `service.useLocation()` | `useLocation()` |
| `service.useNavigate()` | `useNavigate()` |
| `service.useSearchParams()`, `service.compile()` | Not overridden: they keep the plugin-host behaviour of `@owlmeans/router` and throw `router: no plugin matches the current environment` unless a router plugin is registered (this package registers none). |

The router object comes from a provider function instead of `compile()`. The `provide` function
from `@owlmeans/native-client` builds it with `createMemoryRouter` from the route list, and
`PanelApp` from `@owlmeans/native-panel` passes that function to the `@owlmeans/client` `App` by
default.

## Usage

```ts
import { makeClientContext } from '@owlmeans/client'
import { config } from '@owlmeans/client-context'
import { appendNativeRouter } from '@owlmeans/native-router'

const context = makeClientContext(config('my-native-app'))
appendNativeRouter(context)
```

```tsx
import { App } from '@owlmeans/client'
import { provide } from '@owlmeans/native-client'

export const Root = () => <App context={context} provide={provide} />
```

## Dependencies

- Peer: `react`, `react-router` 6.30.0 (exact version).
- Regular: `@owlmeans/router`, `react-router-native` 6.30.0.
- The type signatures also reference `@owlmeans/client` and `@owlmeans/client-context`.

## License

MIT. See the repository [LICENSE](../../LICENSE).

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
