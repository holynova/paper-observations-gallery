# 纸上观察

以手绘线稿、直立中文与纸色留白构成的编辑手记图集。

[简体中文](README.zh-CN.md) · English

[Live gallery](https://paper-observations-gallery.xiaosang.cc/) · [Source repository](https://github.com/holynova/paper-observations-gallery)

![纸上观察 live gallery preview](./assets/readme-preview.png)

## Open on your phone

Scan the QR code to visit the live gallery.

![QR code for 纸上观察](./assets/qr.png)

## What's inside

This collection contains 10 artworks. Ten illustrated editorial notes with hand-drawn line art, upright Chinese typography, and paper-toned space. The responsive gallery includes filters, batched loading, a keyboard and touch friendly lightbox, and on-demand downloads. Original images are stored in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After changing the collection, update `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated build inputs and outputs; do not edit them by hand.

## License

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. The artwork is not licensed for reuse. Please obtain permission from the rights holder before copying or redistributing it.
