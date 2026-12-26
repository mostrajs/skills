# Setup

How a storefront reads Mostra, and the rules every read follows. The other references cover one kind of content each and rely on these rules. The full text is in [Store API](https://mostrajs.com/docs/cms/store-api.md).

## The packages

The storefront calls the Store API with Medusa's JS SDK, so it needs no Mostra package to read content. It installs `@mostrajs/cms` to render links, and `@mostrajs/rich-text-lexical` beside it to render rich text. It imports only these entries:

| Entry | Holds |
| --- | --- |
| `@mostrajs/rich-text-lexical/shared/renderers/react` | `RichText`, the React renderer |
| `@mostrajs/rich-text-lexical/shared` | `formatHtml`, the HTML renderer, and the rich text helpers |
| `@mostrajs/cms/shared` | `sanitizeUrl`, `normalizeSlug`, `escapeHtml` and the other helpers |

- **Never import a package root,** `@mostrajs/cms` or `@mostrajs/rich-text-lexical`, in a storefront. It is the backend's.
- **The renderers need `@mostrajs/cms`,** which holds the link checks. Every other peer is optional, so the storefront gets no Medusa package.
- **Lexical is in `node_modules`, not in the bundle.** The entries above import none of it.
- **The entries need TypeScript 5.0 or later,** with `moduleResolution` set to `bundler`, `node16` or `nodenext`.
- **Keep the storefront's versions close to the backend's,** so the renderers know every rich text node the backend stores.

## The client

Reuse the storefront's Medusa JS SDK client, created once with the backend URL and the publishable API key:

```ts
// src/lib/sdk.ts
import Medusa from "@medusajs/js-sdk"

export const sdk = new Medusa({
  baseUrl: process.env.NEXT_PUBLIC_MEDUSA_BACKEND_URL ?? "http://localhost:9000",
  publishableKey: process.env.NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY,
})
```

Call the routes with `sdk.client.fetch`, which adds the key and encodes arrays and objects of `query` into the brackets the routes read. Every route under `/store` needs the key. The key does not scope documents by sales channel.

## Data functions

Write one typed function per read, in the storefront's data folder, and call it from the pages:

```ts
import { FetchError } from "@medusajs/js-sdk"
import { sdk } from "./sdk"

/** Reads a published page by its slug, or `null` when there is none. */
export const getPage = async (slug: string): Promise<Page | null> => {
  try {
    const { document } = await sdk.client.fetch<{ document: Page }>(
      `/store/cms/page/slug/${encodeURIComponent(slug)}`,
      { query: { fields: "title,slug,sections" } }
    )
    return document
  } catch (error) {
    // The Store API answers 404 for a page that is not published
    if (error instanceof FetchError && error.status === 404) {
      return null
    }
    throw error
  }
}
```

- **Return `null` for a `404`,** and let the page show the storefront's page for an unknown address.
- **Select only what the page shows** with `fields`, as `collections.md` says.
- **Type the document from the CMS config:** each public field under its name, every field as nullable, each area as a union of its block types by `mostra_block_type`. The plugin generates no types for the project's content.

## What the Store API serves

- **Published documents only.** A draft, an unpublished and a deleted document never appear. While a newer draft waits, the routes serve the published content.
- **Public fields only.** A field with `store: { hidden: true }` never comes, and a collection with `store: false` answers `404`.
- **Any field can be `null`,** a required one too, as `fields.md` says.

## Errors

- **`404`** - a document that is not published, deleted or unknown, or a collection that is unknown or has `store: false`
- **`400`** - a missing publishable API key, a block path past the relations limit, a filter on a field that is not filterable, or a value in the wrong format
- **`500`** - the backend's CMS config breaks a rule. The backend's log names it

## Caching

The Store API answers the new content as soon as an editor publishes it. When the storefront's framework caches requests, give them a time limit, such as 60 seconds, or refresh them on a signal from the backend, such as a subscriber of `cms.document.updated` that calls the storefront. Without either, a published change may never reach shoppers.
