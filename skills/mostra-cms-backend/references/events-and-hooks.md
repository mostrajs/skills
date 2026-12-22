# Events and hooks

How the project's code reacts to a write, and how it refuses one. The full event data and hook input are in [Events and hooks](https://mostrajs.com/docs/cms/events-and-hooks.md).

## React to a change

Every write workflow emits one event after its last write, the Admin's writes included:

| Event | Data |
| --- | --- |
| `cms.document.created` | `{ collection, id, status }` |
| `cms.document.updated` | `{ collection, id, action, status }`, where `action` is the save, publish, unpublish, discard or restore |
| `cms.document.deleted` | `{ collection, id }` |

The package root exports the names as `DocumentEvents` and the data types as `DocumentCreatedEventData`, `DocumentUpdatedEventData` and `DocumentDeletedEventData`. A subscriber is the place to tell a storefront to refresh a page, or to send content to a search index. Filter on `data.collection` first, because every collection emits the same events.

## Refuse a write

A rule the config cannot hold, such as one that reads other records, goes into the `validate` hook of a write workflow. The handler throws a `MedusaError` to refuse the write:

```ts
// src/workflows/hooks/cms-documents.ts
import { deleteCmsDocumentWorkflow } from "@mostrajs/cms/workflows"

deleteCmsDocumentWorkflow.hooks.validate(
  async ({ collection, document }, { container }) => {
    // throw a MedusaError to refuse the delete
  }
)
```

- **The hooked workflows** are `createCmsDocumentWorkflow`, `updateCmsDocumentWorkflow`, a restore included with `input.change_type` set to `"restore"`, `publishCmsDocumentWorkflow`, `unpublishCmsDocumentWorkflow` and `deleteCmsDocumentWorkflow`. Discarding changes runs no handler.
- **A document in use.** To keep a document others point at, refuse its delete and unpublish, and find what points at it with `listCmsReferencesWorkflow`.
- **One handler per hook.** Medusa takes one handler per hook, so put every rule of one workflow in the same handler. A rule two workflows share is one function both handlers call.
- **Every collection.** One handler serves every collection, so it returns early for the collections it does not guard.
- **`NOT_ALLOWED`** is the type for a broken rule. The Admin shows its message in a toast, so write it in the editors' language.
- **One copy of the package.** Import the workflow from `@mostrajs/cms/workflows`. When `node_modules` holds a second copy of the package, that copy takes the handler without an error, and the plugin's routes never run it.

[Validate hook](https://mostrajs.com/docs/cms/events-and-hooks.md) has a full example.
