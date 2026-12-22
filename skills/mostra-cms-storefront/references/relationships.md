# Relationships

How a storefront uses the relations between documents of the config. The full rules are in [Relationships](https://mostrajs.com/docs/cms/relationships.md) and [Related documents](https://mostrajs.com/docs/cms/store-api.md).

## The stored ids

A relationship field answers the id of the related document, or a sorted array of ids. An id stays even when the related document is not published, so treat an id the storefront cannot read as missing.

## Three ways to use a relation

| To | Use | Needs in the backend |
| --- | --- | --- |
| Show related data on a page, such as a post's tags | Related documents in the same answer | Each path allowed with `allowFields` |
| List the documents with a given id, such as the posts of a tag | A filter on the field's ids | `store: { filterable: true }` on the field |
| List by the related documents' fields, such as the posts of featured authors | A filter on the related documents | Nothing, but the related collection's field must be filterable |

When a path comes back empty or a filter answers `400`, check the backend first, with `mostra-cms-backend`.

## Related documents in the same answer

Name the relation in `fields`, such as `title,tags.name`, or `*tags` for the related collection's default fields:

```ts
const { documents } = await sdk.client.fetch<{
  documents: { id: string; title: string; tags: { id: string; name: string }[] }[]
}>("/store/cms/post", { query: { fields: "title,slug,tags.name" } })
```

- **A `belongsTo`** answers one document, or `null` when it is not published. **A `hasMany` and a `manyToMany`** answer a list of the published ones.
- **The other side works too,** such as `posts.title` on a tag, as the relation needs no field.
- **One level only.** `tags.posts.title` is dropped, and so is a path to a hidden field, an area, or a collection with `store: false`.
- **A related document** answers `id`, `mostra_status`, `mostra_published_at` and `updated_at` with the fields you name. Its media and rich text come as on a single document.

The backend allows each path in a middleware on `/store/cms/*`. A path it does not allow is dropped without an error.

## A filter on the field's ids

```ts
// the posts with this tag
query: { tag_ids: "cnttag_01" }
// the posts with either tag
query: { tag_ids: ["cnttag_01", "cnttag_02"] }
// the posts with both tags
query: { $and: [{ tag_ids: "cnttag_01" }, { tag_ids: "cnttag_02" }] }
```

`collections.md`, "Filters", has the rules every filter follows.

## A filter on the related documents

Each relation to a collection of the Store API takes an object under its name, and lists the documents with at least one published related document that matches it:

```ts
// the posts of a featured author
query: { author: { featured: true } }
// the tags that have a published post
query: { posts: { id: { $exists: true } } }
```

- **`id`** takes `{ $exists: true }` only.
- **A filterable field of the related collection** takes what it takes at the top level.
- **`$and`** and **`$or`** inside the object take objects of the same keys.
- **Only published related documents count.**
