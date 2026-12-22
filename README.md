# sanity-context

A [Sanity Studio](https://www.sanity.io) plugin that adds a persistent context switcher to the navbar — letting editors switch between dimensions like brand, locale, market, or environment without changing the URL or dataset.

The selected context is stored in `localStorage` and made available to any part of your Studio (document lists, previews, custom tools) via a simple subscription API.

![Demo of the context switcher in the Studio navbar](https://raw.githubusercontent.com/twltwl/sanity-context/main/demo.gif)

## Features

- Adds a toggle button to the Studio navbar
- Supports any number of named context dimensions (brand, locale, market, etc.)
- Each dimension has a list of options and can be independently enabled/toggled
- Optional per-dimension `description`, shown as a tooltip when an editor hovers the title
- Dimensions with more than 8 options get a searchable field that narrows the list as you type
- Selection persists across sessions via `localStorage`
- Resolver function API: derive available options from the current user's roles and workspace at runtime
- Subscribe to context changes from anywhere in your Studio

## Installation

```sh
npm install sanity-context
```

Requires Sanity Studio 6.27 or later (or v7) and React 19.2.2 or later. Studios on v3/v4
should stay on `0.2.x` — see [Migrating from 0.2.x](#migrating-from-02x).

## Basic usage

Static options — all editors see the same choices:

```ts
// sanity.config.ts
import {defineConfig} from 'sanity'
import {contextPlugin} from 'sanity-context'

export default defineConfig({
  // ...
  plugins: [
    contextPlugin({
      contexts: [
        {
          id: 'brand',
          title: 'Brand',
          options: [
            {value: 'acme', title: 'Acme'},
            {value: 'globex', title: 'Globex'},
          ],
          defaultValue: 'acme',
        },
        {
          id: 'locale',
          title: 'Locale',
          options: [
            {value: 'en-US', title: 'English (US)'},
            {value: 'de-DE', title: 'German'},
            {value: 'fr-FR', title: 'French'},
          ],
          defaultValue: 'en-US',
        },
      ],
    }),
  ],
})
```

## Role-based options

Pass a resolver function instead of a static array to derive options from the current user and workspace. The resolver is called once after the user authenticates.

```ts
import {contextPlugin} from 'sanity-context'
import type {ContextsResolver} from 'sanity-context'

const BRAND_ROLES: Record<string, string[]> = {
  acme: ['administrator', 'editor-acme'],
  globex: ['administrator', 'editor-globex'],
}

const resolver: ContextsResolver = ({currentUser}) => {
  const userRoles = currentUser?.roles.map((r) => r.name) ?? []

  const allowedBrands = Object.entries(BRAND_ROLES)
    .filter(([, roles]) => roles.some((r) => userRoles.includes(r)))
    .map(([brand]) => brand)

  return [
    {
      id: 'brand',
      title: 'Brand',
      options: allowedBrands.map((b) => ({value: b, title: b})),
      defaultValue: allowedBrands[0] ?? 'acme',
    },
  ]
}

export default defineConfig({
  plugins: [contextPlugin({contexts: resolver})],
})
```

The resolver receives `{ currentUser, workspace }`:

| Property | Type | Description |
|---|---|---|
| `currentUser` | `CurrentUser \| null` | The authenticated Sanity user, including `roles` |
| `workspace` | `Workspace` | The active Studio workspace, including `name`, `dataset`, `projectId` |

## Reading context in your Studio

Use `getContext()` and `subscribeToContext()` to read the current context from document views, custom components, or structure builders.

### In a React component

```tsx
import {useSyncExternalStore} from 'react'
import {getContext, subscribeToContext} from 'sanity-context'

function useStudioContext() {
  return useSyncExternalStore(subscribeToContext, getContext, getContext)
}

export function MyPreview() {
  const ctx = useStudioContext()

  if (!ctx.brand?.enabled) return <DefaultPreview />

  return <BrandPreview brand={ctx.brand.value} locale={ctx.locale?.value} />
}
```

### In a structure builder

```ts
import {getContext} from 'sanity-context'

export function createStructure(S) {
  const ctx = getContext()
  const brand = ctx.brand?.enabled ? ctx.brand.value : null

  return S.list()
    .title('Content')
    .items(
      brand
        ? [S.documentTypeListItem('article').filter(`brand == "${brand}"`)]
        : S.documentTypeListItems()
    )
}
```

> Note: structure builders run once on load. For reactive filtering, read context inside document list components instead.

## `ContextState` shape

`getContext()` returns a `Record<string, ContextEntry>` keyed by context `id`:

```ts
interface ContextEntry {
  enabled: boolean  // whether the user has switched this context on
  value: string     // the selected option value
}
```

A context must be **enabled** to be considered active. This lets editors see the full unfiltered Studio when the toggle is off.

```ts
const ctx = getContext()

const brand = ctx.brand?.enabled ? ctx.brand.value : null
// null → show all content
// 'acme' → filter to Acme brand
```

## Options

| Option | Type | Required | Description |
|---|---|---|---|
| `contexts` | `ContextDefinition[] \| ContextsResolver` | Yes | Static list or resolver function |
| `storageKey` | `string` | No | `localStorage` key (default: `"sanity-context"`) |

Each `ContextDefinition`:

| Field | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier, used as the key in `ContextState` |
| `title` | `string` | Label shown in the navbar UI |
| `description` | `string` | Optional. Tooltip explaining what the dimension is for |
| `options` | `ContextOption[]` | Available choices (`{value, title}`) |
| `defaultValue` | `string` | Selected value when no stored preference exists |

### Describing a dimension

`description` is optional and explains what a dimension is for. A dimension that has one gets a
small info icon next to its title in the popover, and hovering the title shows the text as a
tooltip — useful when "Market" or "Environment" doesn't tell an editor much on its own.

```ts
contextPlugin({
  contexts: [
    {
      id: 'market',
      title: 'Market',
      description: 'Scopes content to a regional market — countries sharing pricing and campaigns.',
      options: [
        {value: 'nordics', title: 'Nordics'},
        {value: 'dach', title: 'DACH'},
      ],
      defaultValue: 'nordics',
    },
  ],
})
```

## Migrating from 0.2.x

`1.0.0` targets Sanity Studio v6. The plugin's own API is unchanged — `contextPlugin`,
`getContext` and `subscribeToContext` all behave exactly as before, and stored `localStorage` state
is read as-is, so editors keep their selections. What changed is the environment it runs in:

- **Studio v6 and React 19 are required.** The upgrade is driven by `@sanity/ui` v4 and
  `@sanity/icons` v5, which Studio v6 ships. There is no build that works on both, so Studios on
  v3/v4 should stay on `0.2.x`.
- **The package is ESM-only.** No CommonJS build is published; `require('sanity-context')` now
  loads the ESM build through Node's `require(esm)` support, which needs Node 20.19+ or 22.12+.
- **`@sanity/ui` and `@sanity/icons` are regular dependencies**, not peers. You no longer need
  them installed alongside the plugin, and version conflicts with your Studio's copies are handled
  by npm rather than by a peer range.
- **TypeScript sources are no longer published.** If you resolved the `source` export condition or
  imported from `sanity-context/src/...`, import from the package root instead.

## Local development

```sh
npm install
npm run dev
```

`npm run dev` starts a preview harness on [http://localhost:5199](http://localhost:5199) — the
context popover in a stand-in navbar, with three dimensions (3, 8 and 30 options) so both the plain
menu and the searchable field are visible. Brand and Market carry a `description`, so the title
tooltip is visible there; Locale deliberately has none. It reads `src/` directly, so changes
hot-reload. Handy URLs: `?open=1` opens the popover on load, `?open=1&q=ger` also types into the locale search, and
`?open=1&scenario-clear=<stage>` replays the locale field through `select` → `clear` → `search` →
`blur`, stopping at the stage you name.

The harness mounts `ContextPopover` directly, so it does not exercise the resolver path in
`ContextNavbar`. To test that, or anything else against a real Studio, use `npm run link-watch`.

## Releasing

Publish with **pnpm**, not npm:

```sh
pnpm publish
```

`@sanity/pkg-utils` needs a `source` export condition pointing at `src/index.ts` to know what to
build, and that condition must not reach consumers — `src` isn't shipped, so it would resolve to
nothing. `publishConfig.exports` strips it at publish time, which pnpm and yarn honour but npm does
not (npm treats `publishConfig` as npm config keys only and warns `Unknown publishConfig config
"exports"`). Publishing with `npm publish` would ship a dangling `source` condition.

Everything else — installing, building, linting — is plain npm.

## License

MIT
