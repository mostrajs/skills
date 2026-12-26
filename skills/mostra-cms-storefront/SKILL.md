---
name: mostra-cms-storefront
description: "Read and render @mostrajs/cms content in a storefront: the Store API under /store/cms, blocks, rich text, media, and links. Use whenever a storefront reads or shows content from Mostra, whatever its kind. Not for data models or the CMS config, which is mostra-cms-backend."
---

# Mostra CMS storefront

Mostra serves published content to a storefront through its Store API, under `/store/cms`, and its editor's package ships renderers for rich text that run without Medusa. This skill is how to read that content and show it in any JavaScript storefront, such as Next.js, Astro or a React app. The docs at `https://mostrajs.com/docs/cms` hold every route and option, and the references below say when to read which page.

## When to use

- A storefront page shows a Mostra document, its blocks or a list of documents.
- A storefront renders a rich text, media or url field of Mostra.
- A tutorial of `https://mostrajs.com/tutorials` reaches its storefront steps.

## What lives where

| Topic | Reference |
| --- | --- |
| The packages, the SDK client, data functions, what the Store API serves, errors, caching | `references/setup.md` |
| Collections, singletons included: the routes, `fields`, pagination, order, filters | `references/collections.md` |
| Blocks and areas: block paths, the relations limit, rendering blocks | `references/blocks.md` |
| Fields: empty values, what each type answers, links, products and categories, rich text | `references/fields.md` |
| Relationships: related documents in the answer, filters on ids and on related documents | `references/relationships.md` |
| Media: records, images, alt text, URLs that expire | `references/media.md` |

Load `setup.md` for any change, then only the references of the content the page shows. Each docs page has a Markdown version at the same address with `.md`, such as `https://mostrajs.com/docs/cms/store-api.md`. Fetch the page when you need its exact parameters.

## Ask first

Read the storefront before you ask, and ask only what the request and the code do not answer. Ask at most three questions, in one turn, each with options and one marked as recommended. Use the agent's question tool when it has one, and plain text otherwise. When the user asks you to go ahead without questions, take the recommended options and list them in your report.

1. **The collection and the address:** which collection the page shows, and at which address of the storefront, such as `/blog/[slug]`.
2. **The blocks:** which block types to render now. Recommend leaving out an unknown block type.
3. **The rich text renderer:** React or HTML, only when the storefront's framework does not decide it.

## Steps

1. **Read the storefront.** Find its framework and its Medusa JS SDK client, often `src/lib/sdk.ts` or `src/lib/config.ts`, and how it fetches and caches data today. Reuse that client and those patterns.
2. **Learn what the collection serves.** When the backend is in the same repository or workspace, read its CMS config: the collection's `slug`, its fields, its areas, its block types, and the fields with `store: { hidden: true }` or `store: { filterable: true }`. Otherwise read one answer of the route, or ask the user.
3. **Ask** as [Ask first](#ask-first) says.
4. **Look for a tutorial** in the [Tutorials](#tutorials) table that covers the request. When one does, fetch its `.md` and follow its storefront steps.
5. **Write the data functions** as `references/setup.md` says, with the routes and paths of the references the page needs.
6. **Write the components** as those references say.
7. **Install the packages in the storefront** when it renders rich text or links, as `references/setup.md`, "The packages", says.
8. **Report** what the [Output format](#output-format) lists.

## Tutorials

| Tutorial | Storefront steps | Address |
| --- | --- | --- |
| Pages | Read a page by its slug, render its blocks, fetch the products of a category | `https://mostrajs.com/tutorials/pages.md` |
| Product pages | Read the page of a product with the product | `https://mostrajs.com/tutorials/product-pages.md` |
| Settings | Read a singleton, then the page it names | `https://mostrajs.com/tutorials/settings.md` |

`https://mostrajs.com/llms.txt` lists the tutorials added since this skill was written.

## Output format

The changed files of the storefront, uncommitted, and a short report:

- the data functions and components you added or changed
- the packages to install, such as `@mostrajs/cms` and `@mostrajs/rich-text-lexical`
- the address to open, and what to publish in the Admin to see it
- the options you chose without asking
