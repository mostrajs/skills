# Fields

How to configure the fields of a collection or a block. A relationship field is in `relationships.md`, and a media field in `media.md`. The full keys and errors are in [Fields](https://mostrajs.com/docs/cms/fields.md) and the pages it links.

## Choose the type

A field's `type` must fit its column. The plugin refuses a field whose column has another type.

| `type` | Column | For |
| --- | --- | --- |
| `"text"`, `"textarea"` | `model.text()` | one line, or several |
| `"number"` | `model.number()`, `model.float()` or `model.bigNumber()` | a number |
| `"boolean"` | `model.boolean()` | a switch |
| `"date"` | `model.dateTime()` | a date, as ISO text in schemas and the APIs |
| `"select"` | `model.text()` or `model.enum([...])` | a few fixed options |
| `"combobox"` | `model.text()` or `model.enum([...])`, or `model.array()` with `multiple: true` | many options, searched as the editor types, from a list or a hook |
| `"text_list"` | `model.array()` | a list of texts, as chips |
| `"slug"` | `model.text()` | the last part of a URL, filled from another field |
| `"url"` | `model.text()` | a link, checked against a link policy |
| `"richtext"` | `model.text()`, not `.searchable()` | formatted text, stored as JSON |
| `"media"` | `model.text()`, or `model.array()` with `multiple: true` | files, as `media.md` says |
| `"relationship"` | the foreign key of a `belongsTo`, or the ids of a `manyToMany` | other documents, as `relationships.md` says |

## Required fields

A field's Zod schemas decide whether it must be filled. An empty field reaches a schema as `null`, so a schema that refuses `null` makes the field required.

- **`serverValidation`** runs at every save, drafts included. `z.string()` makes a text field required to save.
- **`serverPublishValidation`** runs when a document is published, and at every save of a live collection. It lets an editor save an unfinished draft. Prefer it for content in a collection with drafts.
- **A format rule** that must let a draft stay empty ends with `.nullish()`, such as `z.string().max(70).nullish()`.
- **A message of your own** goes in the schema: `z.string({ error: "Add a title" })`. The default is `Required`.

A save checks the required fields of the sections it changes, not of the whole document. `validationScope: "document"` on the collection makes every save check everything, for a storefront that cannot show an incomplete document. Publishing always checks the whole document.

## Rules over several fields

A rule that reads several fields, such as a button label that needs a link, is a `z.object()` of the model's fields in `serverValidation` or `serverPublishValidation` of the collection or the block, next to `fields`. It uses `refine` or `superRefine` with a `path` that names the field the error shows at. Let it take `null` for every field that can be empty. A rule never reads other records: such a check goes into a `validate` hook, as `events-and-hooks.md` says. [Model rules](https://mostrajs.com/docs/cms/validation.md) has an example.

## Default values

`defaultValue` is the value a field gets in a new document or a new block, whoever creates it. An edit never applies it, so changing it leaves stored documents as they are. `slug`, `media`, `relationship` and `richtext` take none, and neither does a unique field. A `.default()` in the model never reaches a field the config lists, so repeat it as `defaultValue`.

## Text, slugs and links

- **A slug** takes `from`, the `text` or `textarea` field it is built from. The Admin fills it as the editor types, the server fills an empty one, and a taken value becomes its first free form when a unique index covers the column. On an existing document it stays locked until the editor unlocks it.
- **A link** goes in a `url` field, checked against the config's link policy, which allows `http`, `https`, `mailto`, `tel` and relative links by default. [URL fields](https://mostrajs.com/docs/cms/text-and-links.md) shows how to narrow it.
- **Every text** is refused when it holds a control character. Nothing else is changed: the server trims nothing and removes no HTML.

## Select and combobox

- **A fixed list** is `options: [{ value, label }]`, on a `select` for a few options or a `combobox` for many.
- **Products and categories** come from the built-in hooks, `options: { hook: "mostra:products" }` and `options: { hook: "mostra:product-categories" }`, on a `combobox`. Add `multiple: true` and `max` on an array column for several. The field stores ids, and the storefront fetches the records from Medusa, so prices stay current.
- **Any other source** needs an options hook of the project's, registered in the Admin, as `admin.md` says.

## Rich text

A `richtext` field needs an editor, which is a package of its own. Install `@mostrajs/rich-text-lexical` and set it in the config, for every `richtext` field:

```ts
// src/cms/config.ts
import { defineConfig } from "@mostrajs/cms"
import { lexicalEditor } from "@mostrajs/rich-text-lexical"

export const cmsConfig = defineConfig({
  // ...
  editor: lexicalEditor(),
})
```

- **Add `"@mostrajs/rich-text-lexical"` to `plugins`** in `medusa-config.ts`, beside `@mostrajs/cms`. Without it, the Admin shows `Unavailable: no editor named "lexical" is registered` in place of the field.
- **A field's own `editor`** replaces the config's for that field.
- **Without an editor,** the config is refused with `<field> is a richtext field without an editor`.
- **Another editor has another format.** Never change the editor of a field that has documents without converting them.

The field holds a document in the editor's format, which the storefront renders with the renderers of the same package. The `features` of `lexicalEditor` set what the editor offers and what the server accepts:

- by default: bold, italic, underline, strikethrough, inline code, subscript, superscript, headings `h2` to `h4`, lists, quotes and links
- `lexicalEditor({ features })` as the config's `editor` changes them for every field, and as a field's `editor` for that field
- a list replaces the features it falls back to, the editor's tools included, and a function of `{ defaultFeatures, rootFeatures }` keeps them and changes a few

[Rich text](https://mostrajs.com/docs/cms/rich-text.md) lists the feature factories, such as `HeadingFeature({ enabledHeadingSizes })` and `LinkFeature({ linkPolicy })`. Import them from `@mostrajs/rich-text-lexical`.

## Hints for the editor

Keys under a field's `admin` help the editor and change nothing a save accepts: `description` on every field, `recommendedLength` and `placeholderFrom` on a text field, `clearable` on a select or a combobox. A hard limit belongs in a schema.

## The Store API

Every field is public by default.

- **`store: { hidden: true }`** keeps a field out of every answer, for content only the backend reads.
- **`store: { filterable: true }`** makes a field a parameter of the list route, such as `?featured=true`. It works on a public `boolean`, `date`, `relationship`, `select`, `combobox` or `text_list` field of a collection. Add it to each field the storefront lists documents by.
