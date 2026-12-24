# Relationships

How a document points at other documents of the config, from the models to the Store API. The full rules and errors are in [Relationships](https://mostrajs.com/docs/cms/relationships.md). Medusa's products and categories are no relationship: a `combobox` with a built-in hook stores their ids, as `fields.md` says.

## One document

A document points at one document through a nullable `belongsTo` on its model. DML also needs the other side, a `hasMany` on the target, with `mappedBy` on both:

```ts
// on ContentPage
category: model
  .belongsTo(() => ContentCategory, { mappedBy: "pages" })
  .nullable(),

// on ContentCategory
pages: model.hasMany(() => ContentPage, { mappedBy: "category" }),
```

The config lists the foreign key, `category_id`, as a field:

```ts
// in the page collection's fields
category_id: {
  type: FieldType.RELATIONSHIP,
  relationTo: "category",
  label: "Category",
},
```

- **`relationTo`** names the collection whose model is the target of the relation.
- **Keep the `hasMany` out of the target's `.cascades()`.** A cascade would delete the pages with their category.
- **Two relations to one target, or a relation to the model itself,** each need their own name in `mappedBy`.

## Several documents

A field of several documents, such as a post's tags, sits on a `manyToMany` on both models, with `mappedBy` on both. The migration creates the pivot table.

```ts
// on ContentPost
tags: model.manyToMany(() => ContentTag, { mappedBy: "posts" }),

// on ContentTag
posts: model.manyToMany(() => ContentPost, { mappedBy: "tags" }),
```

The field key is the singular of the relation with `_ids`: `tags` gives `tag_ids`.

- **A save replaces the whole list,** and `[]` or `null` removes every document.
- **The list keeps no order.** The APIs return the ids sorted.
- **It is no column,** so a table, `useAsTitle` and a table's `defaultSort` cannot name it.
- **A draft keeps its own list,** which goes live when the draft is published.

## Where a relationship field goes

A relationship field sits on a collection. A block holds none, and its model has no relation other than `mostra_area`.

## In the Admin

- **Without a hook,** the field is a text input for the id, or chips of ids for several. Editors need a hook in practice.
- **With `options: { hook: "<name>" }`,** the field shows a combobox of the project's hook, which lists the target collection's documents, as `admin.md` says. The built-in hooks list Medusa's data, so a relationship cannot name one.
- **A table column** shows the target's `useAsTitle` field.

## Checks and deleted targets

Every create, save, publish and restore refuses an id that names no live document of the target collection. A draft counts as live, so an editor can pick an unpublished target. To allow only published targets, list only those in the hook and refuse a draft in a `validate` hook.

The plugin lets an editor delete or unpublish a document others point at, and leaves their ids in place. The next write that still holds the id is refused at the field. To keep a document in use, refuse its delete and unpublish in a `validate` hook, and find what points at it with `listCmsReferencesWorkflow`, as `events-and-hooks.md` says.

## In the Store API

The Store API returns the stored id, or the list of ids, under the field's key. A storefront uses a relation in three ways, and two of them need the backend:

- **Related documents in the same answer,** such as `fields=+tags.name`. The project allows each path with Medusa's `allowFields`, in a middleware on `/store/cms/*`. A path it does not allow is dropped without an error. The module's service must extend `MostraService`.

  ```ts
  // src/api/middlewares.ts
  import { allowFields, defineMiddlewares } from "@medusajs/framework/http"

  export default defineMiddlewares({
    routes: [
      {
        // a matcher with a wildcard runs before the plugin's routes validate the query
        matcher: "/store/cms/*",
        middlewares: [allowFields("tags", "tags.name")],
      },
    ],
  })
  ```

- **A filter on the field's ids,** such as `?tag_ids=cnttag_1`, needs `store: { filterable: true }` on the field.
- **A filter on the related documents,** such as `?author[featured]=true`, needs no config.

Only published related documents count, in an answer and in a filter. Related documents and filters on them need no relationship field, so the other side of a relation works too, such as `posts` on a tag. Add the paths and filters the storefront asks for, and no more.
