# Media

How to add files to content, and where the files are stored. The full keys and errors are in [Media](https://mostrajs.com/docs/cms/media.md) and [Media providers](https://mostrajs.com/docs/cms/media/providers.md).

## Concepts

- **A media field** holds one file or several. Its column holds the value the provider finds a file by, not the file.
- **The media provider**, one per config, uploads files, reads their records back, and searches them when it can. Every read of a document returns each record in place of the stored value.

## A media field

| Holds | Column | Config |
| --- | --- | --- |
| One file | `model.text().nullable()` | `{ type: FieldType.MEDIA, label, stores: MediaReference.ID }` |
| Several files | `model.array().nullable()` | `{ type: FieldType.MEDIA, label, stores: MediaReference.ID, multiple: true, max: 6 }` |

- **`stores`** is `MediaReference.ID` or `MediaReference.URL`, one the provider can read. Store ids when you can: an id survives a change of domain or CDN.
- **`multiple`** keeps the files in the order the editor puts them, and `max` limits how many.
- **`admin.mimeTypes`** narrows what the field's picker offers, such as `["application/pdf"]`. Without it, the picker takes JPG, PNG and WebP. The server's rule comes from the provider.
- **Required** is a schema: `z.string()` for one file, `z.array(z.string())` for several.

A block takes media fields the same way. A record holds no alt text, so add a text field for it when the storefront needs one.

## The provider

`media.provider` at the config's root names the provider's class and its options. A config with a media field and no provider is refused.

### `FileMediaProvider`

The plugin ships `FileMediaProvider`, which stores files through Medusa's File Module, so wherever the project's file provider puts them, such as a local folder or S3:

```ts
// src/cms/config.ts
import { defineConfig, FileMediaProvider } from "@mostrajs/cms"

export const cmsConfig = defineConfig({
  // ...module, collections
  media: {
    provider: {
      resolve: FileMediaProvider,
      options: {
        maxFileSize: 5 * 1024 * 1024,
        mimeTypes: ["image/*", "application/pdf"],
        publicUrl: "https://cdn.example.com",
      },
    },
  },
})
```

- **`maxFileSize`** in bytes, 10 MB by default.
- **`mimeTypes`**, exact or `type/*`, which the server enforces on every upload. Without it, any type passes.
- **`publicUrl`**, an address or a function of the encoded file key. Set it when the bucket or the CDN serves files publicly. Without it, S3 answers a signed URL that expires after an hour and changes on every read, and a storefront that caches images shows broken ones. Leave it out for a private bucket, where every built URL answers `403`.
- **It stores only ids,** so its fields take `stores: MediaReference.ID`.
- **It cannot be searched,** as the File Module finds a file by its key only. The Admin then offers upload, with no library to pick from. A library needs a provider of your own.

### A provider of your own

Write one when the files live where the File Module does not reach, such as a module with an asset table, another plugin's media or an external service, or when editors need a library to search. Extend `AbstractMediaProvider` from `@mostrajs/cms` and name the class in `media.provider.resolve`:

| Member | Required | What it does |
| --- | --- | --- |
| `static identifier` | yes | A name for logs and errors |
| `static stores` | yes | What a field may store: `[MediaReference.ID]`, `[MediaReference.URL]` or both |
| `static validateOptions(options)` | no | Throws when the options are wrong, when the plugin reads the config. Default: any options pass |
| `get maxFileSize()` | yes | The largest upload, in bytes |
| `get mimeTypes()` | no | The types an upload may have. Default: any |
| `retrieve(values, by)` | yes | Returns the records whose `id` or `url` is among `values`, leaving out the ones it does not find |
| `upload(file)` | yes | Stores `{ filename, mimeType, content }`, with `content` as a `Buffer`, and returns the record |
| `delete(media)` | yes | Removes what `upload` stored, when the upload's workflow fails |
| `list(query)` | no | Searches `{ q?, mime_type?, limit, offset }` and returns `{ media, count }`. With it, the Admin offers a library |
| `normalizeFilename(filename)` | no | Cleans a file's name before `upload`. Default: lowercase ASCII with hyphens |

- **`this.container`** holds the container of the workflow step, so resolve the modules you need from it. `this.options` holds the options.
- **A record** always has `id` and `url`, and `filename`, `mime_type`, `size` and `thumbnail_url` when you have them. The Store API returns the whole record, so return only what a storefront may see.
- **The plugin does not call the provider when it reads the config.** A provider that cannot reach its module fails on the first read or upload.

The [Media providers](https://mostrajs.com/docs/cms/media/providers.md) page has the types and a registration example.

## Changing the provider

A new provider does not move stored values. Values it cannot read come back as `null` or drop out of lists. Move the files and their values with a script first, through the workflows, as `workflows.md` says.
