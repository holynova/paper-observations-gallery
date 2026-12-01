# 纸上观察

以手绘线稿、直立中文与纸色留白构成的编辑手记图集。

[English](README.md) · 中文

[在线浏览](https://paper-observations-gallery.xiaosang.cc/) · [GitHub 源码仓库](https://github.com/holynova/paper-observations-gallery)

![纸上观察线上图库预览](./assets/readme-preview.png)

## 手机扫码浏览

![纸上观察在线图库二维码](./assets/qr.png)

## 内容

共 10 张作品。页面支持响应式图库、筛选、分批加载、键盘和触控友好的灯箱浏览，以及按需下载。原图保存在 `incoming/`；执行构建后由 Sharp 生成 AVIF、WebP、JPEG 缩略图与详情图。

## 本地预览

```bash
pnpm install
pnpm run build
pnpm run preview
```

更新作品后调整 `content/images.yml`，再运行 `pnpm run ingest` 和 `pnpm run validate`。`public/media/` 与 `src/data/` 是自动生成目录，不要手工编辑。

## 许可

图库程序源自 [Image Gallery Template](https://github.com/holynova/image-gallery-template)，其 MIT 许可仅适用于复用的程序代码。图片作品不附带开源复用许可；引用或再发布请先取得权利人许可。
