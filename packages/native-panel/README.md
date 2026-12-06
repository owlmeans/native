# @owlmeans/native-panel

A react-native-paper (Material Design 3) UI layer for React Native apps built on
[OwlMeans Common](https://github.com/owlmeans/common). `PanelApp` is the app shell. The package adds
form, text, button, list, tabs, status and camera-permission components, and re-exports the context,
routing and i18n helpers of the client packages, so one import covers most screens. It is the React
Native counterpart of `@owlmeans/web-panel` and builds on the shared `@owlmeans/client-panel`.

## Getting the package

The source is public in [owlmeans/native](https://github.com/owlmeans/native) (MIT). npm holds only
the older `0.1.2` build. Current builds and support are available on request from
support@owlmeans.com.

## Usage

### App shell

```tsx
import { PanelApp, config, makeContext, entrypoints } from '@owlmeans/native-panel'
import type { AppConfig } from '@owlmeans/native-panel'

const context = makeContext(config<AppConfig>('my-native-app'))
context.registerEntrypoints([...entrypoints /* , ...your screens and API bindings */])

export default function App() {
  return <PanelApp context={context} name="my-app" />
}
```

`PanelApp` nests, from the outside in: `I18nContext` configured from `context.cfg`,
`SafeAreaProvider`, Paper's `PaperProvider` (MD3 light theme, `roundness` 1.5), `PanelContext` with
the i18n resource `name`, and the `@owlmeans/client` `App` with the native memory router. Inside `App`
it renders `children` and `Modal`, the host that displays what `context.modal().request(...)` opens.
The router starts the context on first render, so do not call `init()` before rendering (see
[`@owlmeans/native-client`](../native-client) for configuration and environments).

Props:

- `context` (required): the `AppContext` returned by `makeContext`.
- `provide`: router provider; defaults to `provide` of `@owlmeans/native-client` (`createMemoryRouter`).
- `children`: rendered inside the context provider, before the routed screens.
- `name`: i18n resource that `Text`, `Button`, `Header`, `Tabs` and `Status` translate from; default
  `'app'` (`DEFAULT_NAME`).
- `colors`: a complete MD3 `colors` object.
- `fonts`: `PanelAppFont[]`. Each entry sets its `fontFamily` on every `<group><Size>` MD3 font of
  `groups` × `sizes` (all of `display`, `headline`, `title`, `label`, `body` × `small`, `medium`,
  `large` when omitted), then on each font named in `variants`. An entry without `groups`, `sizes` or
  `variants` also sets the default font.
- `icons`: a map from icon name to render function, used by Paper's icon setting. `dot` and `dot-fill`
  are always Octicons; a name without an entry renders from MaterialCommunityIcons.

### Form

```tsx
import { Form, TextInput } from '@owlmeans/native-panel'

const schema = {
  type: 'object',
  properties: { email: { type: 'string', minLength: 3 } },
  required: ['email'],
}

export const ProfileForm = ({ save }: { save: (data: { email: string }) => Promise<void> }) =>
  <Form name="profile" validation={schema} decorate onSubmit={save}>
    <TextInput name="email" label placeholder hint />
  </Form>
```

With `decorate`, the form renders a Paper card with the root error and, because `onSubmit` is set, a
`SubmitButton`. Without `decorate`, place `<SubmitButton onSubmit={save} />` inside the form yourself.
The field texts come from the form i18n (`profile.email.label`, `.placeholder`, `.hint`; the resource
is `cfg.service` unless `i18n` says otherwise).

### Camera permission

```tsx
import { useOsPermission, Permission, Button } from '@owlmeans/native-panel'

export const ScanButton = ({ onReady }: { onReady: () => void }) => {
  const [permissions, showCameraRequest] = useOsPermission(Permission.Camera)

  const press = async () => {
    if (await permissions.granted(Permission.Camera)) {
      onReady()
    } else {
      showCameraRequest()
    }
  }

  return <Button name="scan" onPress={() => void press()} />
}
```

`showCameraRequest()` opens a full-screen request in the modal host. Its texts are the English
strings the package registers for the `permission` library resource, and its proceed button calls
`permissions.request(Permission.Camera)`.

## Components

| Component | Description |
|---|---|
| `Header` | Paper `Appbar.Header` (center-aligned) titled with the translated title of the current screen (`useLayoutTitle(name)`); shows a close action when `close` is set. |
| `AnimatedLayout` | Wraps a screen in Reanimated enter/exit animations: slides in from the left by default; `enter` / `exit` take `PanelAnimation.Slide` or `PanelAnimation.Fade`. Skipped when the navigation state is `silent`. |
| `Tabs` | Paper `BottomNavigation` over entrypoint aliases (`modules`) that renders `children` as the scene. Titles use the panel i18n key `<alias>.title` (non-word characters become dots); the active tab follows the current screen; `settings[alias]` overrides Paper route fields. A tab switch navigates with `replace` and `silent` unless the tab sets `outer: true`. |
| `Text` | Paper `Text`. `name` is an i18n key translated through the panel context (used as is with `i18n.suppress`); without `name` it renders `children`. Also `variant` (default `bodyMedium`), `color` (theme color key), `cut` (one line with an ellipsis), `center`, `style`. |
| `TextValue` | A value with an optional caption (`name`) and copy action. `copy` as a function receives the value; `copy: true` calls `navigator.clipboard.writeText`, which React Native does not provide. `TextValueStyles` holds its styles. |
| `Button` | Paper `Button` labelled with the i18n key `<name>.label` (or `name` with `i18n.suppress`). `variant` is the Paper mode (default `contained`); `color` and `textColor` are theme color keys; also `icon`, `disabled`, `dark` (default `true`), `textVariant`, `style`. |
| `SlowButton` | `Button` with an async `onPress`; shows an activity indicator until it settles. `toggleRef` receives the loading toggle. |
| `Form` | Takes `FormProps` of `@owlmeans/client-panel`. Uses react-hook-form with `ajvResolver(validation)`; defaults come from the schema unless `defaults` is given; `formRef` receives `{ form, update, loader, error }`. With `decorate` it renders a Paper card with the root error and, when `onSubmit` is set, a `SubmitButton`. |
| `TextInput` | Paper text field bound to the form field `name` (`def` sets its default) that shows the field's validation error. `label`, `placeholder` and `hint` take `true` to read `<form name>.<name>.label`, `.placeholder` and `.hint` from the form i18n; string values are ignored. |
| `SubmitButton` | `SlowButton` that runs react-hook-form's `handleSubmit(onSubmit)`; its `name` (default `submit`) is translated through the form i18n. |
| `Status` | Paper `Snackbar` shown for 3 s when its message changes: `message` (translated) or the text of `error`, read as a `ResilientError`. The i18n prefix is `name`, otherwise `variant` (default `success` when `ok` is true, `error` when it is not). |
| `List` | Reanimated `FlatList` of `items`; `renderer` receives `{ data, onClick }`. |
| `Dots` | Row of `dot` / `dot-fill` icons: `qty` (default 3), `active` index, `gap` (default 5), `color`, `activeColor`. |
| `ProgessBar` | Animated bar, exported with this spelling: `value` of `maxValue` (default 100), `startValue`, `duration`, `color` (default `primary`), `backgroundColor` (default `onPrimary`). |
| `Modal` | Host for the `@owlmeans/client` modal service; `PanelApp` already renders it. |
| `PermissionRequestRenderer` | Full-screen layout of a permission request: content, a proceed button (`request`) and a cancel action (`cancel`), shown as a close icon outside iOS and as a button when `explicitCancel` is set. |

## Hooks and other exports

| Export | Description |
|---|---|
| `useOsPermission(permission, opts?)` | Returns `[context.permissions(), open]`. `open()` shows the request screen for `permission` in the modal host (only `Permission.Camera` has one), and `opts.props` passes layout props to it. |
| `useColors(map)` | Resolves a map of theme color keys to colors; unknown keys pass through. |
| `entrypoints` | The `@owlmeans/client-auth` `entrypoints` plus the runtime-config binding of `@owlmeans/native-client`. `modules` is a compatibility alias. |
| `DEFAULT_NAME` | `'app'`, the default `PanelApp` `name`. |
| `PanelAnimation` | Enum for `AnimatedLayout`: `Slide`, `Fade`. |

Importing the package registers the English texts of the camera permission request (library
resource `permission`).

Exported types: `PanelAppProps`, `PanelAppFont`, `PanelIconProvider`, `HeaderProps`, `LayoutProps`,
`TabsProps`, `TabParams`, `TextProps`, `TextValueProps`, `ButtonProps`, `SlowButtonProps`,
`SubmitProps`, `TextInputProps`, `StatusProps`, `ListProps`, `ListItemProps`, `ListClick`,
`DotsProps`, `ProgressBarProps`, `PermissionOptions`, `PermissionRequestProps`,
`PermissionRendererProps`, `PermissionsRequestRenderer`.

## Re-exports

| From | Names |
|---|---|
| `@owlmeans/native-client` | `makeContext`, `Debugger`, `Permission`, `ENV_DEFAULT`, `ENV_DEV`, `ENV_TEST`, `ENV_STAGE`, `ENV_PROD`; types `AppConfig`, `AppContext` |
| `@owlmeans/client` | `useContext`, `Context`, `handler`, `useNavigate`, `useValue`, `useToggle`, `useStoreModel`, `useStoreList`, `useEntrypoint` (also as `useModule`), `useSetupModalNavigator`; types `ModalBodyProps`, `ModalService` |
| `@owlmeans/client-panel` | every export |
| `@owlmeans/client-context` | `config` |
| `@owlmeans/client-config` | `addWebService` |
| `@owlmeans/config` | `service` |
| `@owlmeans/context` | `AppType`, `HOME`, `ROOT`, `BASE`, `GUEST` |
| `@owlmeans/route` | `route`, `frontend` |
| `@owlmeans/client-route` | `route` as `croute` |
| `@owlmeans/client-auth` | `DEFAULT_ALIAS` as `DAUTH_GUARD` |
| `@owlmeans/auth` | `DISPATCHER` |
| `@owlmeans/client-i18n` | `useI18nLib` (also as `useCommonI18n`), `useI18nApp` |
| `@owlmeans/i18n` | `addI18nLib` (also as `addCommonI18n`), `addI18nApp` |
| `@owlmeans/error` | `ResilientError` |
| `@owlmeans/resource` | type `ResourceRecord` |

### Legacy re-exports

`module`, `elevate`, `provideRequest`, `stab` and the type `Module` come from
`@owlmeans/client-module`; `guard`, `parent` and the type `AbstractRequest` come from
`@owlmeans/module`. Both packages are deprecated re-export shims, frozen at 0.1.11, over the 0.1.x
`@owlmeans/client-entrypoint` and `@owlmeans/entrypoint`. These names therefore come from a separate,
older copy than the 0.2.x entrypoint packages that `@owlmeans/client` uses. They remain for existing
apps; the current entrypoint API is in `@owlmeans/entrypoint` and `@owlmeans/client-entrypoint`.

## Peer dependencies

`react`, `react-native`, `react-native-paper`, `react-native-reanimated`,
`react-native-safe-area-context`, `react-hook-form`, `@hookform/resolvers` and `ajv`, plus the peers
of `@owlmeans/native-client` and its dependencies (`@owlmeans/router`, `react-native-permissions`,
`react-router-native`, `react-router` 6.30.0, `@react-native-async-storage/async-storage`).
`react-native-vector-icons` is a regular dependency: `PanelApp` uses its MaterialCommunityIcons and
Octicons sets, so set up those fonts in your app as that library documents.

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
