# Admin

How the config lays out the **Mostra** pages of the Admin, and how the project adds its own Admin code. The full keys and errors are in [Forms](https://mostrajs.com/docs/cms/forms.md), [Pages and tables](https://mostrajs.com/docs/cms/admin.md), [Field components](https://mostrajs.com/docs/cms/field-components.md), [Options hooks](https://mostrajs.com/docs/cms/options/hooks.md) and [Translations](https://mostrajs.com/docs/cms/translations.md).

## The form

`admin.sections` lays out a collection's form. Every field and every area sits in exactly one section.

- **A section** has a `key`, an optional `label`, its `fields` in order, and the `areas` drawn after them. `position: "side"` puts it in the side column, such as for SEO.
- **Nodes** lay several fields out inside a section and store nothing. A node's `type` says how: `"row"` puts fields side by side, `"group"` and `"collapsible"` put them in a box, `"tabs"` shows one tab at a time, and `"component"` draws the project's own component.
- **`validationScope: true`** on a tab, a group or a collapsible lets a save leave that part empty, as an optional part of the section.
- **A save checks the sections it changes,** so required fields of other sections may stay empty until publishing, as `fields.md` says.

A block's card takes `admin.sections` too, each with a `label` and its `fields`, and no `key` or `areas`.

## Tables

- **`admin.table`** sets a list's exact columns, with `defaultSort`, `pageSize` and `filters`. A column is `{ field }`, or `{ system }` for `id`, `mostra_status`, `mostra_published_version`, `created_at` or `updated_at`. A filter takes a `select` or a `boolean` field. A `richtext` field and a key of ids cannot be a column.
- **Without `admin.table`,** the table shows the `useAsTitle` field, the status in a collection with drafts, and `updated_at`.

## Where a document is edited

`admin.edit` sets where a collection's documents are edited. The default is `"page"` for a list and `"drawer"` for a singleton.

### A list

- **`"page"`**, the default, opens a row on the document's page, with the form, the areas, and the status and history of a collection with drafts.
- **`"drawer"`** edits a row over the table, for small lists such as tags. A drawer has no status, no history and no blocks, so the collection cannot have drafts or areas. An editor deletes a row from the table.

### A singleton

A singleton has no table. Its route's page shows a card per section, and **Edit** opens the section. A section's own `edit` overrides `admin.edit`:

| Section | With `admin.edit: "drawer"`, the default | With `admin.edit: "page"` |
| --- | --- | --- |
| Without `edit` | Its drawer, or a page of its own when it has areas | The singleton's page, shared with the other sections without `edit` |
| `edit: "drawer"` | Its drawer | Its drawer |
| `edit: "page"` | A page of its own | A page of its own |

- **A drawer or a page of its own** saves that section alone.
- **The singleton's page** shows its sections together, with one **Save**. Use it for content edited as a whole, such as a legal page.
- **A section with areas** opens on a page, and `edit: "drawer"` on it stops the config, as a drawer has no blocks.
- **A section's `key`** is part of its address, so keep it once links use it.

## Pages and menu

- **Without `admin.routes`,** every collection is a top-level page under **Mostra**, under its own slug, in config order.
- **`admin.routes`** at the config's root is a tree of pages. Each route has a snake_case `slug`, its `collections`, and its `children`. A route of several collections needs a `label`. Every collection stands on exactly one route.
- **A function of `{ defaultRoutes }`** rearranges the default tree instead of writing it whole.
- **`admin.actions`** of a collection sets the buttons of its table. A function of `{ defaultActions }` keeps **Create** and adds a link, such as to an import page.

## Widgets

The **Mostra** pages have widget zones of their own: `cms.route.details` and `cms.route.details.side` on a route's page, `cms.document.details` and `cms.document.details.side` on a document's page. A widget is written as any Medusa Admin widget. Every route's page shares the route zones, and every document's page the document zones, so a widget checks the collection's slug in its `data` and returns `null` elsewhere. `@mostrajs/cms/admin-extensions` exports `RouteWidgetData` and `DocumentWidgetData`.

## Options hooks and field components

Both are Admin code of the project, registered from one file that `src/admin/cell-renderers.tsx` imports, so they exist before a form opens:

```ts
// src/admin/cms/cms-extensions.ts
import { defineFieldComponent, defineOptionsHook } from "@mostrajs/cms/admin-extensions"
import { usePageOptions } from "./use-page-options"

defineOptionsHook("pages", usePageOptions)

defineFieldComponent("cta-link", {
  load: () => import("./cta-link.js").then((module) => ({ default: module.CtaLink })),
})
```

```tsx
// src/admin/cell-renderers.tsx
import "./cms/cms-extensions"
```

- **An options hook** gives a `combobox` or a relationship field its options, as `options: { hook: "<name>" }`. It takes the stored value and returns the options with the state of the fetch. `useComboboxData` from `@medusajs/dashboard/hooks` returns that shape, with search and pages. A relationship's hook lists the target collection's documents, from the plugin's Admin route `GET /admin/cms/collections/<collection>/documents` or a route of the project's.
- **A field component** draws one field or several, through a `{ type: "component", component: "<name>", fields: [...] }` node. Its props hold each field under its key: `values`, `fieldConfigs` with the label and the rules, `errors` and `inputProps`. [Field components](https://mostrajs.com/docs/cms/field-components.md) lists them. It writes one value per field, of the field's type, and the server checks them as any other value. Pass `disabled` to every input, as the plugin locks the form while a save runs.
- **Names that start with `mostra:`** belong to the plugin, and neither function registers one.
- **Styles.** Use the components of `@medusajs/ui` and the dashboard, which match the Admin.

## Texts

- **A plain string** shows the same in every language of the Admin.
- **`translationKey(key)`** from `@mostrajs/cms` shows a translation in the editor's language. `admin.translationNs` at the config's root names the project's namespace, written in `src/admin/i18n/index.ts`.
- **The plugin's own texts** come in English and Polish. The same file overrides them or adds a language, under the namespaces `medusa-plugin-cms` and `manager-form-fields`.

Use translation keys when the project's Admin runs in more than one language.
