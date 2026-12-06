# OwlMeans Native

OwlMeans Native is the React Native layer of the [OwlMeans Common](https://github.com/owlmeans/common)
framework. It reuses Common's platform-agnostic client packages (`@owlmeans/client`,
`@owlmeans/client-auth`, `@owlmeans/client-panel` and others). On top of them it adds what a mobile
app needs: a `react-router-native` router, AsyncStorage persistence, OS permissions and a
react-native-paper UI layer.

## Packages

| Package | Description |
|---|---|
| [`@owlmeans/native-router`](packages/native-router) | Router service for the `@owlmeans/router` contract, backed by `react-router-native` 6.30.0. |
| [`@owlmeans/native-db`](packages/native-db) | AsyncStorage-backed client database (`ClientDbService` from `@owlmeans/client-resource`). |
| [`@owlmeans/native-client`](packages/native-client) | `makeContext(cfg)`: the app's client context with auth, AsyncStorage db, native router, OS permission service and per-environment backend host; also a memory-router provider and a debug menu. |
| [`@owlmeans/native-panel`](packages/native-panel) | react-native-paper (Material Design 3) UI: the `PanelApp` shell, form, text, button, tabs, status, list and camera-permission screen; re-exports the client helpers an app uses. |

Inside this repository, `native-router` and `native-db` feed `native-client`, which `native-panel`
builds on. All four are MIT-licensed and are at 0.2.0 in source. Their versions are not tied to those
of the `owlmeans/common` packages (they depend on `@owlmeans/*` `^0.2.2`; `native-panel` also still uses the legacy `@owlmeans/module` and `@owlmeans/client-module` `^0.1.11` shims).

## Architecture

These packages implement the **Native** layer of the OwlMeans "Quadra" pattern:

```
Core (common) → Client (common) → Native (this repo)
                                → Web    (common)
```

- Core packages (`@owlmeans/context`, `@owlmeans/config`, `@owlmeans/route`, `@owlmeans/auth`, …)
  are environment-agnostic and live in [owlmeans/common](https://github.com/owlmeans/common).
- Client packages (`@owlmeans/client`, `@owlmeans/client-context`, `@owlmeans/client-auth`,
  `@owlmeans/client-panel`, …) are platform-agnostic React, also in owlmeans/common.
- Native packages (this repository) supply the React Native pieces, as `@owlmeans/web-client` and
  `@owlmeans/web-panel` do for the browser.

## Getting the packages

The source is public in this repository under the MIT license. npm holds only older builds: version
`0.1.2` of each package, which predates the current source and does not include `agent-meta/`. The
current 0.2.x builds are not published to npm. Builds and support are available on request from
support@owlmeans.com.

## Bootstrap

```tsx
import { config, makeContext, entrypoints, PanelApp, ENV_DEV, ENV_DEFAULT } from '@owlmeans/native-panel'
import type { AppConfig } from '@owlmeans/native-panel'
import { appEntrypoints } from './entrypoints' // your app's screens and API bindings

const cfg = config<AppConfig>('my-native-app', {
  environments: {
    [ENV_DEV]: { host: '10.0.2.2', port: 3000 },
    [ENV_DEFAULT]: { host: 'api.example.com' },
  },
})

const context = makeContext(cfg)
context.registerEntrypoints([...entrypoints, ...appEntrypoints])

export default function App() {
  return <PanelApp context={context} />
}
```

- `config(service, cfg?)` comes from `@owlmeans/client-context`; `native-panel` re-exports it together
  with `makeContext` and the `ENV_*` constants of `native-client`, and `AppType` of `@owlmeans/context`.
- `makeContext` picks `environments[cfg.defaultEnv ?? (__DEV__ ? 'dev' : 'default')]`, falling back to
  `environments.default`, and copies its `host`/`port` to `cfg.primaryHost` / `cfg.primaryPort`. When a
  host is set, the runtime-config middleware of `@owlmeans/api-config-client` fetches
  `/assets/config.json` from it during `init()` and merges the response into `context.cfg`.
- `entrypoints` (from `native-panel`) holds the `@owlmeans/client-auth` entrypoints and the
  runtime-config binding. The middleware looks the binding up during `init()`, so register the list
  before the context starts.
- `PanelApp` mounts the `@owlmeans/client` router with the native memory router. On first render, the
  router runs `context.configure().init()` and builds the routes. It does this only while the context
  is not yet ready, so do not start the context yourself before rendering `PanelApp`. Code that uses a
  context without rendering `PanelApp` (a script, a test) starts it with
  `await context.configure().init()`.

## Peer dependencies

| Package | Peer dependencies |
|---|---|
| `@owlmeans/native-router` | `react`, `react-router` 6.30.0 (exact) |
| `@owlmeans/native-db` | `@react-native-async-storage/async-storage` |
| `@owlmeans/native-client` | `@owlmeans/router` ^0.2.2, `react`, `react-native`, `react-native-permissions`, `react-router-native` |
| `@owlmeans/native-panel` | `react`, `react-native`, `react-native-paper`, `react-native-reanimated`, `react-native-safe-area-context`, `react-hook-form`, `@hookform/resolvers`, `ajv` |

Version ranges are `*` unless shown. `native-client` depends on `native-db` and `native-router`, and
`native-panel` depends on `native-client`, so an app that uses `native-panel` installs the peer
dependencies of all four packages. `react-native-vector-icons` is a regular dependency of
`native-panel`.

## Agent guidance

Each package carries generated agent skills in `agent-meta/`: a `manifest.json` and
`skills/<name>/SKILL.md`. After installing OwlMeans packages, run the agent-skills installer once:

```sh
npx @owlmeans/agent-skills@^0.2.8-rc.0
```

It scans `node_modules/@owlmeans/*/agent-meta/`, shows what guidance is available and, with your
confirmation, copies it to `.agents/skills/<name>/SKILL.md`. GitHub Copilot, Codex and other agents
read skills from that Agent Skills location. A project that has a `.claude/` directory also gets
per-skill symlinks under `.claude/skills/`. Re-run the installer after updating `@owlmeans/*` packages.

The embedded files are generated and read-only. Their canonical sources are the skills in
`.agents/skills/` of this repository. To suggest a change, open a PR against
[owlmeans/native](https://github.com/owlmeans/native).

## Development

The workspace builds against a checkout of [owlmeans/common](https://github.com/owlmeans/common).
The root `package.json` lists Common's packages as workspaces under `libraries/common/`, a git-ignored
symlink to a sibling directory named `common`.

```sh
git clone https://github.com/owlmeans/common.git
git clone https://github.com/owlmeans/native.git
(cd common && bun install && bun run build)   # native compiles against Common's build/ output
cd native
ln -s ../../common libraries/common
bun install
bun run build    # tsc -b in every packages/* package → build/
bun run watch    # tsc -b -w in every package
bun run dev      # nodemon + tsc per package
```

The root scripts cover `packages/*` only. The repository has no test script.

## Related repos

| Repo | Description |
|---|---|
| [owlmeans/common](https://github.com/owlmeans/common) | Core, Client, Web and Server packages that this layer builds on |

## License

MIT — see [LICENSE](LICENSE).
