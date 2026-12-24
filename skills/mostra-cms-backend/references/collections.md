# Collections

How to add a collection: a list of documents, or one document as a singleton. The full keys and errors are in [Collections](https://mostrajs.com/docs/cms/collections.md) and [Drafts and versions](https://mostrajs.com/docs/cms/drafts.md). A collection whose documents hold blocks also follows `blocks.md`.

## The model

A collection's model spreads `collectionColumns()`, which adds the four columns the plugin writes: `mostra_status`, `mostra_published_at`, `mostra_created_by` and `mostra_updated_by`. They are not fields, so the config never lists them.

```ts
// src/modules/content/models/content-post.ts
import { model } from "@medusajs/framework/utils"
import { collectionColumns } from "@mostrajs/cms"

export const ContentPost = model
  .define("content_post", {
    id: model.id({ prefix: "cntpost" }).primaryKey(),
    title: model.text().searchable().nullable(),
    slug: model.text().nullable(),
    ...collectionColumns(),
  })
  .indexes([
    {
      name: "IDX_content_post_slug_unique",
      on: ["slug"],
      unique: true,
      where: "deleted_at IS NULL",
    },
  ])
```

Add the model to the module's service, as `setup.md` says.

- **`.searchable()`** on a text column turns on search in the collection's table in the Admin.
- **A unique value,** such as a slug, needs a unique index over that one column, limited to live rows with `where: "deleted_at IS NULL"`. The plugin then refuses a taken value at the field, and the Admin offers the first free form, such as `-2`. An index over several columns is guarded by the database only.

## The config

A collection is one entry of `collections`:

```ts
{
  slug: "post",
  model: ContentPost,
  drafts: true,
  labels: { singular: "Post", plural: "Posts" },
  admin: {
    useAsTitle: "title",
    sections: [{ key: "post", fields: ["title", "slug"] }],
  },
  fields: {
    title: { type: FieldType.TEXT, label: "Title", serverValidation: z.string() },
    slug: { type: FieldType.SLUG, label: "Slug", from: "title" },
  },
}
```

- **`slug`** is snake_case and names the routes: `/store/cms/<slug>`. Changing it later changes every storefront request.
- **`labels`** gives `{ singular, plural }` for the Admin.
- **`fields`** lists the columns an editor edits, as `fields.md` says.
- **`admin.sections`** places every field and area in exactly one section, and `admin.useAsTitle` names the field that titles a document. `admin.md` covers the layout.

## Live or with drafts

A collection is live by default: creating a document publishes it, every save goes live at once, and no version is recorded. Every save then also runs `serverPublishValidation`.

`drafts: true` adds drafts, **Publish**, and a history of versions. Choose it for content an editor prepares before it goes live, such as pages and posts:

- a new document is a draft, and the Store API never serves a draft
- saving a published document keeps its published content live, and the changes wait in a draft version until **Publish**
- publishing checks the whole document: the fields required to publish, the areas, the unique values and the relationships
- a document keeps 50 versions. `versions.maxPerDocument` at the config's root sets another limit

A singleton and a collection edited in a drawer cannot have drafts.

## Singletons

A singleton is a collection with `singleton: true`. It holds one document, such as settings or a footer, and that document cannot be deleted.

- **No drafts.** Every save goes live at once, so `drafts: true` stops the config.
- **Sections.** Each section needs a `label`, and its `key` takes lowercase letters, digits, `_` and `-` only, as it is part of an address.
- **Section editing.** A section opens in a drawer by default, or on a page. `admin.md`, "Where a document is edited", explains the choices.
- **One section at a time.** A save checks the required fields of the section it saves, so editors fill in the sections in any order. `validationScope: ValidationScopeMode.DOCUMENT` works only when every required field is edited in one place, and a rule over fields of several sections must take `null` for each of them.
- **Required columns.** In a singleton of several sections, a column that cannot be empty stops the config, as it would block the first save of every other section. Make the column nullable and keep the field's `serverValidation`. A field with a `defaultValue` needs no change.
- **The first save creates the document.** Until then, the storefront reads no document.
- **Blocks.** A singleton holds areas as any collection does, with the same relations in the area model, as `blocks.md` says. An editor can add blocks before the first save, which creates the document with them.
- **No table and no actions,** so `admin.table` and `admin.actions` stop the config.

The storefront reads a singleton through the list route with `limit=1`.

## The Store API

Every collection is in the Store API unless `store: false` keeps it out, for content only the backend reads. An object in `store` shapes its answers:

- **`list.defaults`** and **`retrieve.defaults`** - the fields an answer has when the request names none
- **`list.defaultLimit`** - the page size of a list, from 1 to 100, 20 by default
- **`storeRelationsLimit`** - raises Medusa's limit of path levels for this collection, for a storefront that selects deep block paths

What each field serves is the field's `store` config, as `fields.md` says.
