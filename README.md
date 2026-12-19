# Ceres's Notes

基于 **Hugo extended** + **FixIt 主题**（git submodule）的现代中文技术博客。

## 技术栈

| 项目 | 版本 / 说明 |
| --- | --- |
| Hugo | extended v0.172.4（最低 v0.166.0） |
| FixIt | v1.0.0-rc.5，`themes/FixIt` submodule |
| Dart Sass | v2.1.0（embedded 协议包 `sass-embedded`；Hugo v0.172 通过 embedded 协议调用） |
| 部署 | Cloudflare Pages（GitHub Actions + wrangler） |

## 本地开发

```bash
# 首次克隆后拉取主题 submodule
git submodule update --init --recursive

# 预览（包含草稿）
hugo server -D

# 生产构建验证
hugo --gc --minify
```

需要 Hugo extended 与 Dart Sass。`sass --version` 应能输出版本号。

Hugo v0.172 通过 **Dart Sass embedded 协议** 调用 Sass，因此请安装 `sass-embedded`
（其命令名仍为 `sass`），而不是普通 `sass` CLI：

```bash
npm install -g sass-embedded
```

本机若已安装普通 `sass` CLI 导致命令冲突，可用本地前缀安装并把它放到 PATH 首位：

```bash
npm install --prefix .tools/sass sass-embedded
export PATH="$PWD/.tools/sass/node_modules/.bin:$PATH"
```

## 目录结构

```text
config/_default/     # 全部站点配置（hugo / params / menus / markup / outputs）
content/             # 页面与文章（Page Bundle：content/posts/<名>/index.md）
archetypes/          # 新建文章模板
assets/scss/         # custom.scss：FixIt v1.0 官方样式覆盖入口
layouts/_partials/   # custom/robots-noindex.html：FixIt 原生 head 扩展位
layouts/robots.txt   # 非正文索引页的 robots 规则
static/              # favicon / 公开图片（见 static/README.md）
themes/FixIt/        # git submodule，禁止直接修改
.github/workflows/   # Cloudflare Pages 部署流水线
```

## 待填写占位项

1. `config/_default/hugo.yaml`：`baseURL`、`title`、`copyright`
2. `config/_default/params.yaml`：作者链接、Giscus 三项 ID、Cloudflare Analytics token
3. `static/README.md` / `assets/images/README.md`：favicon、头像、默认封面图
4. `.github/workflows/deploy.yml`：`CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` Secrets

> 语言说明：Hugo v0.158.0 起 `languageCode` 已弃用，本站使用现行等价字段
> `locale: zh-CN` + `label: 简体中文`，同时保留 `defaultContentLanguage: zh-cn`。
>
> 搜索说明：FixIt 原生 `search` 输出格式生成 `search.json`，即 `outputs.home` 中的
> JSON 索引，无需第三方 API Key。
