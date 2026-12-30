# Fields

How to show each kind of field. A relationship field is in `relationships.md`, and a media field in `media.md`. The values each type answers are in [Get a document](https://mostrajs.com/docs/cms/store-api.md).

## Empty fields

Any field can be `null`, a required one too. A collection without drafts checks only the sections an editor saves, so a document goes live with other sections empty. Render each field as one that may be empty, and leave out an element whose field is empty, such as a button without a label or a link.

## What each type answers

| Field | Answers |
| --- | --- |
| `text`, `textarea`, `slug` | a string |
| `number`, `boolean` | a number, a boolean |
| `date` | ISO text, such as `2026-10-01T18:00:00.000Z` |
| `select`, `combobox` | the stored value, not its label |
| `text_list`, a `combobox` with `multiple` | an array of strings |
| `url` | the stored link |
| `richtext` | a document in the format of the field's editor |
| `media` | a media record, as `media.md` says |
| `relationship` | an id, or an array of ids, as `relationships.md` says |

- **Text** comes as the editor wrote it, `<` included. Let the framework escape it, as React does, and never write it as HTML.
- **A `select` or a `combobox`** answers its value, so map the value to the text the storefront shows.
- **A date** is formatted by the storefront, in the shopper's language and the editors' time zone, such as `new Date(post.published_on).toLocaleDateString("en", { timeZone: "Europe/Warsaw" })`. The Admin saves midnight in the editor's time zone, so a server in UTC can show the day before.

## Links

Pass every stored link through `sanitizeUrl` from `@mostrajs/cms/shared` before you write it into `href`. It returns `#` for a link the policy refuses, such as one saved before the policy narrowed, or one written outside the plugin:

```tsx
import { sanitizeUrl } from "@mostrajs/cms/shared"

{block.cta_label && block.cta_href && (
  <a href={sanitizeUrl(block.cta_href)}>{block.cta_label}</a>
)}
```

A relative link, such as `/store`, goes through the framework's link component.

## Products and categories

A field filled from the `mostra:products` or `mostra:product-categories` hook holds ids. Fetch the records from Medusa with the storefront's own calls, so prices and stock stay current:

```ts
const { products } = await sdk.store.product.list({
  category_id: block.category_id,
  region_id: regionId,
  fields: "*variants.calculated_price",
  limit: 4,
})
```

Return an empty list when the field is empty. The products of a category leave out its child categories, unless you pass their ids too. The Pages tutorial shows the whole block.

## Rich text

A `richtext` field answers an object in the format of its editor. Render it with the renderers of `@mostrajs/rich-text-lexical`, which check every link and escape every text:

- **React,** a Server Component included: `<RichText value={page.body} />` from `@mostrajs/rich-text-lexical/shared/renderers/react`. It works on React 18.3 and 19.
- **Any other framework:** `formatHtml(page.body)` from `@mostrajs/rich-text-lexical/shared` returns HTML that is safe to write as it is, such as with Astro's `set:html` or Vue's `v-html`. An empty value gives an empty text.

`components` on `RichText` replaces an element by its key, with the storefront's styles or its link component:

```tsx
import Link from "next/link"
import { RichText } from "@mostrajs/rich-text-lexical/shared/renderers/react"

<RichText
  value={post.body}
  components={{
    link: ({ attributes, children }) => (
      <Link {...attributes} href={attributes.href}>{children}</Link>
    ),
  }}
/>
```

The keys are `paragraph`, `heading`, `quote`, `list`, `listitem`, `link`, `linebreak`, `horizontalRule`, `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript` and `inlineCode`. A component gets `tag`, `attributes`, `children` and `node`. [Rendering rich text](https://mostrajs.com/docs/cms/rich-text/rendering.md) has the HTML options.

**An unknown node** comes from a backend on a newer version of the package than the storefront. The renderer writes its children and logs a warning. Update `@mostrajs/rich-text-lexical` in the storefront to render it.
