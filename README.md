# PraxBlog Template

基于 Vue 3、Vite、TypeScript 和 Tailwind CSS v4 的个人博客模板，采用 Material Design 3。可以把 Markdown 文章随网站一起发布，也可以接入后端，在后台写文章和管理评论。

- **阅读** · 文章搜索、标签筛选、代码高亮和文章目录。
- **外观** · 浅色、深色和跟随系统模式，可调整主题色和动效级别。
- **互动** · 接入本地 JSON 后端或 Supabase 后，可使用点赞、评论、留言板、评论审核和新评论通知。

## 快速开始

推荐使用 Node.js 22.13+ 和 pnpm 10.34.3。使用 mise 时可通过 [`.mise.toml`](.mise.toml) 安装项目工具链。

```bash
git clone https://github.com/praxpur/PraxBlog-Template.git
cd PraxBlog-Template
pnpm install
pnpm dev
```

打开 [http://localhost:8443](http://localhost:8443)。模板初始文章列表为空，添加第一篇 Markdown 后即可看到效果。需要同时试用留言板或后台时，按下面的本地后端方式启动。

## 写第一篇文章

创建 `content/posts/001-hello.md`。文件开头用两行 `---` 包住文章信息，每个字段单独一行。

```markdown
---
id: 1
title: 我的第一篇文章
excerpt: 记录搭建这个博客的过程。
tag: 随笔
date: 2026-12-12
icon: article
---

## 写在前面

从这里开始写正文。
```

- `id` 使用唯一的正整数。示例文章的访问路径是 `/post/1`，发布后建议保留原 ID。
- `date` 使用 `YYYY-MM-DD`。二、三级标题会自动生成文章目录。
- 可添加 `cover` 指定题图 URL，或用 `read` 指定阅读分钟数。省略 `read` 时会根据正文估算。

仓库里的文章随前端构建，进入静态页面、RSS 和 sitemap。也可以从 `/admin` 在线发文或保存草稿。在线文章从后端读取，发布后无需重新构建。

## 自定义站点

| 想改什么 | 修改位置 |
| --- | --- |
| 站名、简介、口号、作者和正式网址 | [`src/site.config.ts`](src/site.config.ts) |
| 默认主题色 | [`src/site.config.ts`](src/site.config.ts) 中的 `seedColor` |
| 个人资料与项目列表 | [`src/profile.ts`](src/profile.ts)，可直接填入数据或自行实现 `refreshFromGitHub()` |
| 友情链接 | [`src/links.ts`](src/links.ts) |
| 站内标志和浏览器图标 | [`src/Logo.vue`](src/Logo.vue) 和 [`public/favicon.svg`](public/favicon.svg) |

## 配置互动与后台

### 本地 JSON 后端

在启动开发服务器的终端里设置环境变量。后台登录时输入你设置的 `BLOG_AUTHOR_KEY`。

**PowerShell**

```powershell
$env:VITE_API = 'local'
$env:BLOG_AUTHOR_KEY = '替换为你自己的管理密钥'
pnpm dev
```

**Bash**

```bash
VITE_API=local BLOG_AUTHOR_KEY='替换为你自己的管理密钥' pnpm dev
```

打开 `/admin` 后，可以审核、回复和删除评论，管理在线文章，以及配置 Server 酱或 Telegram 通知。本地数据默认保存在 `data/db.json`，也可以用 `BLOG_DB` 指定路径。

### Supabase 后端

前端默认使用 Supabase，仓库预留了项目占位值。要让静态站点使用云端互动功能，需要完成以下配置。

1. 在自己的 Supabase 项目中，按 [KV 存储文件开头的表结构](supabase/functions/server/kv_store.tsx) 创建数据表。
2. 将 [`supabase/functions/server`](supabase/functions/server) 中的函数部署为 `make-server-ded2b340`，并给函数配置 `BLOG_AUTHOR_KEY`。
3. 在 [`utils/supabase/info.tsx`](utils/supabase/info.tsx) 中填写项目 ID 和公开的 anon key，然后重新构建前端。将 service role key 和管理密钥保存在服务端。

## 构建与发布

```bash
pnpm typecheck
pnpm build
pnpm preview
```

- **静态托管** · 发布 `dist/`。构建会输出独立的文章页面、`rss.xml` 和 `404.html`。如果使用后台在线发文，让托管平台用 `404.html` 处理未匹配路径，以便 Vue 接管这些文章链接。
- **Node.js 托管** · 构建前设置 `VITE_API=local`，启动前设置 `BLOG_AUTHOR_KEY`，然后在仓库根目录执行 `pnpm start`。该进程同时提供静态文件和本地 API，默认监听 3000 端口，可用 `PORT` 修改。
- **域名与搜索收录** · 将 `site.url` 设为正式站点地址后，构建会生成 `sitemap.xml`，RSS 和页面元信息也会使用正式地址。如果希望搜索引擎收录站点，将 [`.figma/make/site.json`](.figma/make/site.json) 中的 `robots.index` 改为 `true`。
