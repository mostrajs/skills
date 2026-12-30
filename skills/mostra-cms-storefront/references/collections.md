# Collections

How to read the documents of a collection: one, a list, or a singleton. Every parameter is in [Store API](https://mostrajs.com/docs/cms/store-api.md).

## Routes

Each collection in the Store API has three read-only routes, addressed by its `slug`:

| To read | Route | Answer |
| --- | --- | --- |
| A page of documents, newest published first | `GET /store/cms/<collection>` | `{ documents, count, limit, offset }` |
| One document by its id | `GET /store/cms/<collection>/<id>` | `{ document }` |
| One document by its slug | `GET /store/cms/<collection>/slug/<slug>` | `{ document }` |

Read a page of the storefront by its slug, as the address of the page holds it. Encode the slug with `encodeURIComponent`.

## Singletons

A singleton is a collection with one document, such as settings or a footer. Read it through the list route with `limit=1`:

```ts
/** Reads the site settings, or `null` before an editor first saves them. */
export const getSiteSettings = async (): Promise<SiteSettings | null> => {
  const { documents } = await sdk.client.fetch<{ documents: SiteSettings[] }>(
    "/store/cms/site_settings",
    { query: { limit: 1, fields: "seo_title,seo_description,questions" } }
  )
  return documents[0] ?? null
}
```

- **`documents[0]` is absent** until an editor first saves the singleton, so handle `null`.
- **A list leaves areas out by default,** so name a singleton's areas in `fields`, such as `questions` above.

## Select fields

`fields` takes Medusa's syntax: a comma-separated list, where `+` adds to the defaults, `-` removes, and a bare name replaces the defaults.

- **The defaults.** A list answers the document's columns and public fields, without areas. A single document adds its areas. The collection's `store` config in the backend can set other defaults.
- **`id` always comes,** and a hidden or unknown name is skipped without an error.
- **The backend allows** every public field and every block path of the config, with no middleware. A related document, the project's own data and a path on Medusa's own routes need a middleware in the backend, as `mostra-cms-backend` says. When a path comes back empty, check that first.
- **Areas and blocks** take paths, as `blocks.md` says. A page of a list that selects an area holds at most 50 documents.
- **Related documents** take paths too, as `relationships.md` says.
- **Authorship** comes only when `fields` names `mostra_created_by` and `mostra_updated_by`, each the id of an Admin user or an API key.

## Pagination and order

- **`limit`** and **`offset`** page a list, and the answer's `count` gives the total. A page holds 20 documents by default, or the collection's `store.list.defaultLimit`, and at most 100.
- **`order`** takes a public column, with `-` for descending order, such as `order=title`. The default is `-mostra_published_at`, newest published first.

## Filters

The list route filters by the fields the backend marks `store: { filterable: true }`. A filter on any other field answers `400`, so ask for `filterable` in the backend first, with `mostra-cms-backend`.

| Field | Pass | Lists the documents that |
| --- | --- | --- |
| `boolean` | `true` or `false` | have that value |
| `select`, `combobox`, `relationship` | one value, or an array | have one of the values |
| `text_list`, a `combobox` with `multiple` | one value, or an array | hold one of the values in their list |
| `date` | a date, an array, or an object of operators | have the date, or one in the range |

```ts
// the featured posts published in October, with editors in Warsaw
const { documents } = await sdk.client.fetch<{ documents: Post[] }>("/store/cms/post", {
  query: {
    featured: true,
    published_on: {
      $gte: "2026-10-01T00:00:00+02:00",
      $lt: "2026-11-01T00:00:00+01:00",
    },
  },
})
```

- **Every parameter applies,** so several filters narrow the list together.
- **An array matches any value.** A comma does not split a value: `?labels=salt,pepper` looks for the label `salt,pepper`.
- **A date** takes `$eq`, `$ne`, `$in`, `$nin`, `$gt`, `$gte`, `$lt` and `$lte`. The Admin saves it as midnight in the time zone of the editor's browser, so to list one day or one month, give a range with the offset of the editors' time zone. The offset changes with the clocks, so compute it with a time zone library when the range is dynamic. Ask the user for the time zone when the project does not say it.
- **`$or`** and **`$and`** take an array of objects of the same parameters, one level deep. `$and` with two values of a `manyToMany` lists the documents that hold both.
- **No filter shows a draft.** `mostra_status` and `deleted_at` are not parameters.

Filters on related documents are in `relationships.md`.
