---
name: mostra-cms-backend
description: "Model content with @mostrajs/cms in a Medusa backend: data models, the CMS config, and code that reads or writes documents. Use for any content a Medusa project keeps in Mostra, whatever its kind, and when the plugin refuses its config. Not for storefronts, which is mostra-cms-storefront."
---

# Mostra CMS backend

Mostra is a CMS that runs inside a Medusa v2 project. The project keeps its content in data models of its own module, and one typed config tells the plugin how editors edit each model and what the Store API serves. This skill is how to add and change that content in a project's backend. The docs at `https://mostrajs.com/docs/cms` hold every key and error message, and the references below say when to read which page.

## When to use

- A project adds Mostra, or adds a collection, a block type, an area, a field or a relation to its content.
- The plugin refuses the config.
- Backend code reads or writes documents, reacts to a change, or refuses a write.
- A tutorial of `https://mostrajs.com/tutorials` is followed in a project.

## What lives where

| Topic | Reference |
| --- | --- |
| Installing, the content module, the rules every model follows, the config's place, the fields the Store API allows, migrations, a refused config | `references/setup.md` |
| Collections, singletons included: the model, the config, drafts and versions, the collection's Store API | `references/collections.md` |
| Blocks and areas: the area model, block types, areas in a collection and in a block | `references/blocks.md` |
| Fields: types, required fields, rules over several fields, defaults, slugs, links, options, rich text, the Store API | `references/fields.md` |
| Relationships: the models, the field, the Admin, the Store API | `references/relationships.md` |
| Media: the field, `FileMediaProvider`, a provider of your own | `references/media.md` |
| The Admin: the form, tables, where a document is edited (page or drawer), pages, widgets, options hooks, field components, texts | `references/admin.md` |
| Your own code that reads or writes documents: the workflows, their input and errors, the cache, imports | `references/workflows.md` |
| Reacting to a write and refusing one: events, subscribers, the `validate` hook | `references/events-and-hooks.md` |

Load `setup.md` for any change, then only the references of the content the task touches. Each docs page has a Markdown version at the same address with `.md`, such as `https://mostrajs.com/docs/cms/models.md`. Fetch the page when you need its exact keys or messages.

## Choose the shape

| The content | Shape | Reference |
| --- | --- | --- |
| Many documents of one kind, such as posts or authors | A collection | `collections.md` |
| One document, such as settings or a footer | A collection with `singleton: true` | `collections.md` |
| A page an editor builds from sections | A collection with areas, and a block type per kind of section | `blocks.md` |
| A list inside a section, such as the slides of a carousel | An area of the block, whose items are blocks | `blocks.md` |
| A link to another document of the config | A relationship field | `relationships.md` |
| A link to Medusa's products or categories | A `combobox` with a built-in hook, which stores ids | `fields.md` |
| Files | A media field | `media.md` |
| Content for each Medusa product or category | A collection linked to it by a read-only module link | the Product pages tutorial |

Keep content in columns, one per field, never in a `json` column.

## Ask first

Read the project before you ask, and ask only what the request and the code do not answer. Ask at most three questions, in one turn, each with options and one marked as recommended. Use the agent's question tool when it has one, and plain text otherwise. When the user asks you to go ahead without questions, take the recommended options and list them in your report.

1. **The kind of content:** pages built from blocks (a collection with areas), a list of documents such as a blog (a collection), or one document such as settings or a footer (a collection with `singleton: true`).
2. **Publishing:** changes go live at once, or drafts with a history of versions (`drafts: true`). Recommend drafts for pages and posts. A singleton has no drafts.
3. **The fields and blocks:** what an editor fills in, and which block types a page takes, when the request does not say.

Do not ask about the module when the project already has a content module. Add to it.

## Steps

1. **Read the project.** Open `medusa-config.ts`, the content module (its `models/` folder and its `index.ts`), the CMS config (often `src/cms/config.ts`), and the area model when the project uses blocks. Note the installed version of `@mostrajs/cms` in `package.json`. Keep the names, prefixes and patterns the project already uses.
2. **Ask** as [Ask first](#ask-first) says.
3. **Look for a tutorial** in the [Tutorials](#tutorials) table that covers the request. When one does, fetch its `.md` and follow it, with the project's module, model names and prefixes in place of the tutorial's.
4. **Choose the shape** from [Choose the shape](#choose-the-shape), and load its references.
5. **Write the models and the config** as those references say, with the rules of `references/setup.md`.
6. **Generate and run the migration** as `references/setup.md`, "Migrations", says. If the project's instructions leave migrations to the user, give them the commands instead.
7. **Check the config** as `references/setup.md`, "When the config is refused", says.
8. **Report** what the [Output format](#output-format) lists.

## Tutorials

Each tutorial builds one feature end to end, from the model to the storefront. Fetch the `.md` address.

| Tutorial | Builds | Address |
| --- | --- | --- |
| Pages | Pages built from blocks: a hero, and the products of a category | `https://mostrajs.com/tutorials/pages.md` |
| Product pages | A page for each Medusa product, linked to it | `https://mostrajs.com/tutorials/product-pages.md` |
| Settings | A singleton that picks the homepage and holds the default SEO | `https://mostrajs.com/tutorials/settings.md` |

`https://mostrajs.com/llms.txt` lists the tutorials added since this skill was written.

## Output format

The changed files of the project, uncommitted, and a short report:

- the models, config entries and other files you added or changed
- the commands the user still runs, such as `npx medusa db:generate <module>` and `npx medusa db:migrate`
- where the content shows in the Admin, under **Mostra**, and the Store API route that serves it, `/store/cms/<slug>`
- the options you chose without asking
