# @owlmeans/native-db

AsyncStorage-backed client database for React Native apps built on
[OwlMeans Common](https://github.com/owlmeans/common). It implements `ClientDbService` from
`@owlmeans/client-resource`: `initialize(alias)` returns a key-value store (`ClientDb`), and client
resources registered with `appendClientResource` keep their records in it.

`makeContext` from [`@owlmeans/native-client`](../native-client) registers this service under the
default alias, so the auth token resource and every client resource you append persist in
AsyncStorage.

## Getting the package

The source is public in [owlmeans/native](https://github.com/owlmeans/native) (MIT). npm holds only
the older `0.1.2` build. Current builds and support are available on request from
support@owlmeans.com.

## API

| Export | Description |
|---|---|
| `makeNativeDbService(alias = DEFAULT_ALIAS)` | Creates the service. |
| `appendNativeDbService(context, alias = DEFAULT_ALIAS)` | Creates the service, registers it on a client context and returns the context. |
| `DEFAULT_ALIAS` | `'client-db'`, equal to `DEFAULT_DB_ALIAS` from `@owlmeans/client-resource`. A client resource uses the service registered under this alias unless `cfg.dbs` names another. |
| `NativeDbService` | Type: `ClientDbService` (`initialize`, `erase`). |

### Service methods

| Method | Behaviour |
|---|---|
| `service.initialize(alias = 'client-db')` | Returns the store for `alias`; later calls with the same alias return the same instance. Keys are written to AsyncStorage as `<alias>:<id>`. |
| `service.erase()` | Calls `AsyncStorage.clear()`, which removes every AsyncStorage key in the app, not only the keys of this service. The "Reset app" item in the `@owlmeans/client` debug menu calls it. |

### Store methods (`ClientDb`)

| Method | Behaviour |
|---|---|
| `db.get<T>(id)` | Reads the value and parses it as JSON; returns the raw string when it is not JSON and `null` for a missing key. |
| `db.set<T>(id, value)` | Writes `JSON.stringify(value)`. |
| `db.has(id)` | Returns `true` when the key exists. |
| `db.del(id)` | Removes the key; returns whether it existed. |

## Usage

```ts
import { makeClientContext, config } from '@owlmeans/client-context'
import { appendNativeDbService, DEFAULT_ALIAS } from '@owlmeans/native-db'
import type { NativeDbService } from '@owlmeans/native-db'

const context = makeClientContext(config('mobile-app'))
appendNativeDbService(context)
await context.configure().init()

const settings = await context.service<NativeDbService>(DEFAULT_ALIAS).initialize('settings')
await settings.set('theme', { mode: 'dark' })
const theme = await settings.get<{ mode: string }>('theme')
await settings.del('theme')
```

In an app built with `@owlmeans/native-client`, skip `appendNativeDbService` and read the service
from the context that `makeContext` returned.

## Notes

- AsyncStorage is not encrypted. The auth token resource that `@owlmeans/native-client` registers is
  stored through this service.
- A store cannot list its keys. To enumerate them, keep an index record; client resources keep
  their own list of record ids this way.

## Dependencies

- Peer: `@react-native-async-storage/async-storage`.
- Regular: `@owlmeans/context`, `@owlmeans/client-context`, `@owlmeans/client-resource`.

## Related packages

- [`@owlmeans/client-resource`](https://github.com/owlmeans/common/tree/main/packages/client-resource) provides the `ClientDbService` / `ClientDb` contract and client resources.
- [`@owlmeans/web-db`](https://github.com/owlmeans/common/tree/main/packages/web-db) implements the same contract for the browser.
- [`@owlmeans/native-client`](../native-client) registers this service in the native context.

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
