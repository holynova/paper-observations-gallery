# 纸上观察

以手绘线稿、直立中文与纸色留白构成的编辑手记图集。

[简体中文](README.zh-CN.md)

![Collection preview](./incoming/01-%E5%A3%B0%E9%9F%B3%E5%9C%B0%E5%9B%BE-%E5%B0%81%E9%9D%A2.png)

This repository contains 10 artworks. The site provides responsive image cards, collection filters, batched loading, a keyboard/touch lightbox, and on-demand downloads. Originals stay in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After updating images, edit `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated. This repository has no automatic hosting or portfolio registration.

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. Artwork is not licensed for reuse. Please get permission from the rights holder before redistribution.
