# Blocks and areas

How to let editors build a document from blocks. The full models, keys and errors are in [Blocks and areas](https://mostrajs.com/docs/cms/blocks.md).

## Concepts

- **An area** is a named, ordered list of blocks, such as a page's `sections` or a grid's `items`.
- **A block** is a row of a block type, such as a hero, with fields of its own. A block type can hold areas of its own, so blocks nest.
- **The area model** ties blocks to documents. A project has one, shared by every collection with areas and every block type.

A block always touches several files: the block's model, the area model, the module's service and the config. Change them together.

## The area model

Write it once, when the first collection gets areas. Copy the example from [Area model](https://mostrajs.com/docs/cms/blocks.md) and change its names. It needs:

- `...areaColumns()`, which adds `mostra_name` and `mostra_parent_id`
- a nullable `belongsTo` to each collection with areas, whose foreign key is that collection's owner column, such as `page_id`
- a check that exactly one owner column is set, such as `num_nonnulls(page_id) = 1`, naming every owner column
- a `hasMany` to each block type, every one of them in `.cascades({ delete: [...] })`
- a unique index on each owner column and `mostra_name`, with `mostra_parent_id IS NULL` in its `where`
- a unique index on `mostra_parent_id` and `mostra_name`, for the areas inside blocks

Keep `mostra_parent_id IS NULL` in the index on an owner column. The area rows of a block carry the document's id too, and would collide with the document's own areas without it.

## A collection with areas

- **The collection's model** gets `mostra_areas: model.hasMany(() => ContentArea, { mappedBy: "<relation>" })`, named exactly `mostra_areas`, and `.cascades({ delete: ["mostra_areas"] })`. `collectionColumns()` adds neither.
- **The area model** gets the collection's `belongsTo`, its owner column in the check, and the index on that owner column. For each further collection with areas, a singleton included, add all three again, as [Areas on a second collection](https://mostrajs.com/docs/cms/blocks.md) shows.
- **The config** lists the collection's areas under `areas`, each with a `label` and the `blocks` it takes, and places each area in a section through the section's `areas`.

```ts
// src/cms/config.ts, in the collection
admin: {
  sections: [
    { key: "page", label: "Page", fields: ["title", "slug"] },
    { key: "content", label: "Content", fields: [], areas: ["sections"] },
  ],
},
areas: {
  sections: { label: "Sections", blocks: ["hero", "featured_products"] },
},
```

A collection with areas is edited on a page, as a drawer has no blocks.

## A block type

- **The block's model** gets an id prefix, `...blockColumns()` for `mostra_rank`, and `mostra_area: model.belongsTo(() => ContentArea, { mappedBy: "<relation>" })`, named exactly `mostra_area`. Add an index on `mostra_area_id` and `mostra_rank`, for the reads that order an area.
- **The area model** gets a `hasMany` to the block's model, listed in its `.cascades()`. A block without it is the most common cause of a refused config.
- **The module's service** holds the block's model.
- **The config** lists the block under `blocks`, at the config's root, and adds its slug to the `blocks` of each area that takes it.

```ts
// src/cms/config.ts, at the config's root
blocks: [
  {
    slug: "hero",
    model: ContentBlockHero,
    labels: { singular: "Hero", plural: "Heroes" },
    fields: {
      title: { type: FieldType.TEXT, label: "Title", serverPublishValidation: z.string() },
      cta_label: { type: FieldType.TEXT, label: "Button label" },
      cta_href: { type: FieldType.URL, label: "Button link" },
    },
  },
],
```

- **The block's `slug`** becomes its `mostra_block_type`, which the storefront renders by.
- **A block's fields** take the same config as a collection's, as `fields.md` says. Its content columns are nullable, as an editor adds a block before filling it in.
- **A block holds no `relationship` field** and no relation other than `mostra_area`. A block links to documents, products or categories through a `combobox` that stores ids, as `fields.md` says.
- **`admin.sections`** of a block divide its card into labelled groups of fields. A small block needs none.

## Areas inside a block

A block type lists its own areas under `areas` in its config, with the same keys as a collection's areas. Use them for a list inside a section, such as the items of a grid or the slides of a carousel, where each item is a block.

- **The block's model** gets no relation for its areas. Its area rows point at it through `mostra_parent_id`. A relation back would make a cascade loop, and Medusa refuses every soft delete of such models.
- **The area model** needs the unique index on `mostra_parent_id` and `mostra_name`, added once.
- **Nesting depth** is 4 levels by default, the document's own areas being the first. `maxDepth` at the config's root changes it.

## Area keys

- **`label`** - the area's heading in the Admin
- **`blocks`** - the slugs of the block types it takes
- **`minRows`**, **`maxRows`** - the fewest and most blocks. A collection with drafts checks them when a document is published, so a draft may hold any number. A live collection and a singleton check them at every save of the section that holds the area, and count the stored blocks of an area the save does not send.

## Changing block types later

- **Removing a block type from an area** keeps its blocks in place. An editor can only remove them, and the Store API leaves them out.
- **Removing a field** from a block's config keeps its column. Publishing a draft saved before leaves the field out.
- **Renaming a block's `slug`** changes its `mostra_block_type` in every answer. Update the areas that list it and every storefront that renders by it.
