# Media

How to show the files of a media field. The records are in [Media records](https://mostrajs.com/docs/cms/media.md).

## What a media field answers

A media field answers its record in place of the stored value, in the document, in its blocks and in its related documents:

| Field | Answers |
| --- | --- |
| One file | a record, or `null` when the provider no longer finds the file |
| Several files | an array of records, in the editor's order, without the files the provider no longer finds |
| An empty field | `null` |

A record has `id` and `url`, and `filename`, `mime_type`, `size` and `thumbnail_url` when the provider knows them. A provider of the project's may add keys of its own.

```ts
type Media = {
  id: string
  url: string
  filename?: string
  mime_type?: string
  size?: number
  thumbnail_url?: string
}
```

## Render a file

- **An image** renders from `url`, with `thumbnail_url` for a small one when it is there.
- **Alt text** is no part of a record. Take it from a text field of the document or the block, and ask the backend to add one when there is none.
- **A file of another type,** such as a PDF, renders as a link with `filename`.
- **A missing file** reads as `null`, so leave the element out.

## URLs that expire

With S3 and no `publicUrl` in the backend's `FileMediaProvider`, a record's URL is signed. It expires after an hour by default and changes on every read. Do not keep it in a cache that outlives it, and do not copy it into a page that is built once. When the bucket or the CDN is public, ask the backend to set `publicUrl`, as `mostra-cms-backend` says. The URL then never changes.

When the framework optimises images, such as `next/image`, allow the host of the URLs in its config.
