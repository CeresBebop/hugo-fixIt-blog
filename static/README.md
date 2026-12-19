# 静态资源占位说明

`static/` 下的文件会原样发布到站点根目录。为避免占位阶段的控制台 404，
当前关闭了 favicon/图标链接（`params.app.no_favicon: true`）与头像/封面引用。

准备好图片后按下面步骤启用：

1. 把 `favicon.ico`、`favicon-32x32.png`、`favicon-16x16.png`、
   `apple-touch-icon.png`、`safari-pinned-tab.svg` 放到本目录；
   把 `params.app.no_favicon` 改为 `false`，并按需要设置 `params.app.svg_favicon`。
2. 默认封面图放到 `static/images/cover.png`，
   然后设置 `params.seo.cover: "/images/cover.png"`。
3. PWA 图标放到本目录后，`params.app.icons` 可补充对应条目并把 `pwa` 改为 `true`。

本文件自身会在构建后出现在站点根目录，可按需删除。
