# 图片资源占位说明

头像等经过 Hugo Pipe 处理的图片放在 `assets/images/`（而不是 `static/`）。

- 头像：把图片命名为 `avatar.png` 放到本目录，
  然后设置 `params.author.avatar: "images/avatar.png"`
  （或 `params.home.profile.avatar_url: "images/avatar.png"`）。
- 文章图片：推荐放在 `content/posts/<文章名>/` 目录内，与 `index.md` 同级，
  正文中用 `![描述](image.png)` 引用。

未放置图片前相关配置项保持为空，主题不会输出图片链接，因此不会产生 404。
