# Setup

How a project installs Mostra, and the rules every model and the config follow. The other references cover one kind of content each and rely on these rules. The full text is in [Getting started](https://mostrajs.com/docs/cms/getting-started.md) and [Models](https://mostrajs.com/docs/cms/models.md).

## Install

Install `@mostrajs/cms` with the project's package manager. The plugin adds no table for the content: the project keeps it in a module of its own.

A project with `richtext` fields also installs the package of an editor, such as `@mostrajs/rich-text-lexical`. `fields.md`, "Rich text", says how to set it.

## The content module

- **One module holds every model the config registers:** each collection, each block type and the area model, so that one service writes a whole document.
- **Its service extends `MostraService`** from `@mostrajs/cms`, in place of `MedusaService`. It takes the same models and generates the same methods. With `MedusaService`, every Store API read that names a relation in `fields` answers `500`.
- **Each service key is the PascalCase of the model's DML name.** `model.define("content_page", ...)` takes the key `ContentPage`. With another key, the service starts and the first read of the model fails.
- **Each model file sits directly in the module's `models/` folder.** A subfolder stops Medusa with `Entity '...' was not discovered`.

```ts
// src/modules/content/index.ts
import { Module } from "@medusajs/framework/utils"
import { MostraService } from "@mostrajs/cms"
import { ContentPage } from "./models/content-page"

class ContentModuleService extends MostraService({ ContentPage }) {}

export const CONTENT_MODULE = "content"

export default Module(CONTENT_MODULE, { service: ContentModuleService })
```

When the project already has a content module, add to it.

## Rules every model follows

- **An id with a prefix of its own,** such as `model.id({ prefix: "cntpage" })`, on every registered model. A missing prefix, or one two models share, stops the config.
- **No name starts with `mostra_`:** no table, column, relation or area of the project's. The prefix belongs to Mostra, and the plugin's own columns and relations are the only `mostra_` names in a model.
- **Every column the config lists as a field is nullable.** An editor saves a draft before it is complete, and adds a block before filling it in. The config decides what is required, as `fields.md` says.
- **A column that is not nullable** needs a `defaultValue` or a `serverValidation` that refuses `null` in the config when the config lists it, and a `.default()` in the model when it does not. A `.default()` never reaches a field the config lists.
- **A column the config does not list is not a field.** The Admin does not show it, the Store API leaves it out, and a save that sends it is refused. A `json` column, `metadata` included, and Medusa's `created_at`, `updated_at` and `deleted_at` are never fields.
- **`metadata`** holds how a document is shown, never what it says. The Store API returns it whole.
- **The project's code writes documents through the plugin's workflows,** never through the module's service, as `workflows.md` says.

## The config

The config is usually in `src/cms/config.ts`, built with `defineConfig` from `@mostrajs/cms`, which types every key. Its `module` key names the content module, by the constant the module's `index.ts` exports. `medusa-config.ts` registers both:

```ts
// medusa-config.ts
import { cmsConfig } from "./src/cms/config"

module.exports = defineConfig({
  // ...
  modules: [{ resolve: "./src/modules/content" }],
  plugins: [{ resolve: "@mostrajs/cms", options: { config: cmsConfig } }],
})
```

When `modules` or `plugins` already exist, add the entries to them.

A key that takes one of a fixed set of values, such as `type`, `edit`, `position`, `validationScope` or `stores`, takes it as text, and the config's types refuse any other:

```ts
cover: { type: "media", label: "Cover", stores: "id" }
```

Fields in a constant of their own need `satisfies Record<string, FieldConfig>`, with the type from `@mostrajs/cms`, as TypeScript otherwise reads `"media"` as any `string`.

## Fields the Store API allows

The plugin builds each collection's list of what `fields` may select from the config, so a new field is selectable with no middleware:

- the document's `id`, `mostra_status`, `mostra_published_at` and `updated_at`, and `metadata` when the model has it
- every public field, which is every field of `fields` without `store: { hidden: true }`
- `mostra_created_by` and `mostra_updated_by`, which come only when `fields` names them
- the path of every area, block type and public block field, to the config's `maxDepth`

A path outside the config needs the project's own middleware, which adds it to `req.allowed`. Medusa's `allowFields` adds to the plugin's list and never replaces it. A path the middleware does not allow is dropped without an error.

| Path | Middleware |
| --- | --- |
| A related document, such as `tags.name` | `allowFields("tags", "tags.name")` on `/store/cms/*`, as `relationships.md` says |
| The project's own data, such as a module link of a collection | its path added to `req.allowed` on `/store/cms/*`. The plugin reads it with the document and answers it under the path's name |
| A collection's model read from Medusa's own routes, such as the page of a product on `/store/products` | its path added to `req.allowed` on `/store/products*`, as the Product pages tutorial shows |

A matcher with a wildcard, such as `/store/cms/*`, runs before the routes check the query. `store.list.defaults` and `store.retrieve.defaults` of a collection change what an answer has when the request names no `fields`, and never what it may select.

## Migrations

The plugin generates no migration for the project's models. After every change to a model:

```bash
npx medusa db:generate <module>
npx medusa db:migrate
```

Read the migration before you run it:

- `db:generate` compares an index by its name. When you change the `where`, `on` or `unique` of an index and keep its name, the migration misses the change. Rename the index, or write the change in the migration.
- A column that becomes required, or gains a unique index, needs the stored rows to fit first.
- `Skipped. No changes detected in your models.` means Medusa did not find the models. Check that their files are in the module's `models/` folder.

The first `db:migrate` also creates the plugin's table of versions, `mostra_cms_version`. Run `db:migrate` after each upgrade of the plugin, and `db:generate` too when its release note asks for it.

## When the config is refused

The plugin checks the config the first time something calls the CMS, such as the Admin opening **Mostra**, and stops at the first rule it breaks:

- the server log shows `[cms] The CMS config is invalid: <where>: <problem>` once
- every CMS route answers `500` with the same message until Medusa restarts
- every workflow of the plugin throws the same error

Fix the problem, restart Medusa, and call the CMS again. The next problem shows, if there is one. Only a table whose name starts with `mostra_` stops Medusa at start. The page of each topic lists its errors.

`validateConfig` from `@mostrajs/cms` runs the same checks without Medusa. Keep a unit test of it in the project, so a broken config fails the test, not the first request after a deploy:

```ts
// src/cms/__tests__/config.unit.spec.ts
import { validateConfig } from "@mostrajs/cms"
import { cmsConfig } from "../config"

it("accepts the CMS config", () => {
  expect(() => validateConfig(cmsConfig)).not.toThrow()
})
```
