# Workflows

How the project's own routes, subscribers, jobs and scripts read and write documents. Events and the `validate` hook are in `events-and-hooks.md`. The full inputs, results and errors are in [Workflows](https://mostrajs.com/docs/cms/workflows.md).

## Read and write through the workflows

`@mostrajs/cms/workflows` exports every workflow the plugin's own routes run. The Admin and the Store API run the same ones, so a document your code writes gets the same checks, version, event and cache clearing as one an editor writes.

Never write a document through the content module's service. Such a write skips the checks, can publish a document without a version or put a block in the wrong place, and leaves cached reads stale until the workflow ends.

| To | Workflow |
| --- | --- |
| Serve published documents from your own route, in the Store API's shape | `listPublishedCmsDocumentsWorkflow`, `getPublishedCmsDocumentWorkflow` |
| Read a document with its draft, as the Admin does | `getCmsDocumentWorkflow`, `listCmsDocumentsWorkflow` |
| Create, save, publish, unpublish or delete a document | `createCmsDocumentWorkflow`, `updateCmsDocumentWorkflow`, `publishCmsDocumentWorkflow`, `unpublishCmsDocumentWorkflow`, `deleteCmsDocumentWorkflow` |
| Check a document without writing it | `validateCmsDocumentWorkflow` |
| Find the documents that point at a document | `listCmsReferencesWorkflow` |
| Store a file through the media provider | `uploadCmsMediaWorkflow` |

Each workflow takes the collection's `slug` as `collection`, and runs with the request's container, `req.scope`, or the container of a subscriber, a job or a script.

## Write input

- **`document`** holds the fields by name, as the Admin sends them. A field you leave out of an update keeps its value.
- **`actor_id`** is who made the change. In an Admin route, pass `req.auth_context.actor_id`. In a script or an import, pass an id of your own choosing.
- **`base_version`** is the number of the version you edited. In a collection with drafts, a write whose `base_version` is not the latest version is refused, so your code never overwrites an editor's newer work. Read it from `latest_version.version` in the result of `getCmsDocumentWorkflow` or of the previous write. A collection without drafts takes `null`.

In a collection with drafts, `createCmsDocumentWorkflow` makes a draft. Run `publishCmsDocumentWorkflow` after it when the document goes live at once, as the example in [Writing from a route](https://mostrajs.com/docs/cms/workflows.md) shows.

## Errors

A workflow refuses by throwing a `MedusaError`, and undoes the writes it made. Let it reach Medusa's error handler, which answers with the status of its type: `NOT_FOUND`, `INVALID_DATA` with a line per problem, `NOT_ALLOWED`, or `DUPLICATE_ERROR` for a taken unique value.

## Your own Store API route

The published read workflows do not check `store: false`. That check belongs to the plugin's Store API routes, so your own route decides what it exposes.

## Cache

With Medusa's Caching Module, the two published reads go through the cache, and every write workflow clears what it changed, including the lists of related collections. Pass `cache: false` to a published read that must come from the database. Without the Caching Module, every read goes to the database.

## Import content

An import is a script run with `npx medusa exec`, which calls the write workflows for each document:

1. Upload each file with `uploadCmsMediaWorkflow`, and keep a map of the old file to the new record.
2. Create each document with `createCmsDocumentWorkflow`, with its fields and its areas, and keep a map of the old id to the new one.
3. Save the relations in a second pass with `updateCmsDocumentWorkflow`, through the map of ids, as a document can point at one created later.
4. Publish the documents that were live in the source with `publishCmsDocumentWorkflow`.

Rich text must be in the format of the field's editor. For `@mostrajs/rich-text-lexical`, that is a Lexical document with the features the field allows. [Rich text](https://mostrajs.com/docs/cms/rich-text.md) lists them. Run the import on a copy of the database first, and check a few documents in the Admin.
