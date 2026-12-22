# Blocks and areas

How to read and render the blocks of a document. The paths are in [Block paths](https://mostrajs.com/docs/cms/store-api.md), and the concepts in [Blocks and areas](https://mostrajs.com/docs/cms/blocks.md).

## What an area answers

An area comes under its name, as a list of its blocks in the order the editor gave them. Each block has `id`, `mostra_block_type`, its public fields, and its own areas, nested under their names:

```json
{
  "title": "Home",
  "sections": [
    { "id": "cnthero_01", "mostra_block_type": "hero", "title": "Coffee, roasted to order", "cta_label": "Shop", "cta_href": "/store" },
    { "id": "cntfprod_01", "mostra_block_type": "featured_products", "title": "From the tea garden", "category_id": "pcat_01" }
  ]
}
```

A block of a type its area no longer takes is left out. A block has no position field, as the order of the list is the order.

## Select blocks

- **`sections`** selects the whole area, with every block type and all their public fields and areas.
- **`sections.hero`** selects only the `hero` blocks of the area.
- **`sections.hero.title`** selects the `hero` blocks with `title` only. A block always keeps `id` and `mostra_block_type`.
- **`sections.grid.items.grid_item.title`** selects the `grid` blocks, each with the `grid_item` blocks of its `items` area, with `title` only.

A single document answers its areas by default. A list and a singleton need them in `fields`.

**The relations limit.** Each level of a path counts against Medusa's `http.storeRelationsLimit`, 3 by default: `sections.hero.title` has two levels. A deeper path answers `400`. Select the whole area instead, which stays within the limit, or ask the backend to raise `storeRelationsLimit` in the collection's `store` config.

## Render blocks

Render an area as a map from `mostra_block_type` to a component:

```tsx
const blockComponents = {
  hero: HeroBlock,
  featured_products: FeaturedProductsBlock,
}

export const Sections = ({ blocks }: { blocks: PageBlock[] }) =>
  blocks.map((block) => {
    const Block = blockComponents[block.mostra_block_type]
    // A block type the storefront does not know yet renders nothing
    return Block ? <Block key={block.id} block={block} /> : null
  })
```

- **Key each block by its `id`.**
- **Leave out an unknown block type.** It appears when the backend adds a block type before the storefront has its component.
- **One component per block type,** in a file of its own, typed by its fields.
- **A block's own areas** render with the same map, so blocks nest to any depth the backend allows.
- **A block's fields** follow `fields.md`: any of them can be `null`, links pass through `sanitizeUrl`, and a product or category id is fetched from Medusa.
