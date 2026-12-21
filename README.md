# 飞飞鱼 🐟

> 小鱼的个人博客 —— 记录生活、技术与所思所想。

基于 [Astro](https://astro.build) + [Fuwari](https://github.com/saicaca/fuwari) 主题搭建，清新卡片风格，支持明暗模式、搜索、归档、RSS。

**在线地址**：https://yurunlelove.github.io/

---

## 一、快速开始

### 环境要求

| 工具 | 版本 | 说明 |
|------|------|------|
| Node.js | ≥ 20 | 建议 22 LTS，[下载](https://nodejs.org/) |
| pnpm | ≥ 9 | 本项目用 pnpm 管理依赖，[安装](https://pnpm.io/installation) |

```bash
# 安装 pnpm（如果还没有）
npm install -g pnpm
```

### 本地运行

```bash
# 1. 安装依赖
pnpm install

# 2. 启动本地开发服务器
pnpm dev
```

打开浏览器访问 **http://localhost:4321/** 即可看到博客。

### 常用命令

| 命令 | 作用 |
|------|------|
| `pnpm install` | 安装依赖 |
| `pnpm dev` | 本地开发（热更新） |
| `pnpm build` | 构建生产版本到 `dist/` |
| `pnpm preview` | 本地预览构建结果 |
| `pnpm new-post <文件名>` | 快速新建一篇文章 |
| `pnpm check` | 检查代码错误 |

---

## 二、写文章

在 `src/content/posts/` 下新建 `.md` 文件，或直接运行：

```bash
pnpm new-post 我的第一篇文章
```

文章格式：

```markdown
---
title: 文章标题
published: 2026-12-19
description: "文章摘要，会显示在列表和分享卡片上"
image: "./封面图.png"        # 可选，图片放在同目录，用 ./ 引用
tags: ["标签1", "标签2"]
category: 分类名
draft: false                 # true 表示草稿，不会发布
lang: zh_CN                  # 可选，仅当文章语言与站点不同时设置
---

正文从这里开始，支持 Markdown 及其扩展语法（提示框、代码块、数学公式等）。
```

写完后 `pnpm dev` 会自动刷新，`git push` 后线上会自动更新。

---

## 三、个性化配置

| 文件 | 用途 |
|------|------|
| `src/config.ts` | 站点标题、副标题、简介、主题色、头像、导航栏、社交链接 |
| `src/content/spec/about.md` | 「关于」页面内容 |
| `astro.config.mjs` | 站点地址 `site` 与路径 `base` |

当前配置：标题「飞飞鱼」、昵称「小鱼」、主题色樱花粉（hue 345）、语言简体中文。

---

## 四、部署

本项目已配置 **GitHub Actions** 自动部署，推送到 `main` 分支即自动构建并发布到 GitHub Pages。

### 工作机制

1. `git push` 到 `main` 分支
2. `.github/workflows/deploy.yml` 自动触发
3. 构建 `dist/` 并部署到 GitHub Pages
4. 几分钟后访问 https://yurunlelove.github.io/

### 仓库设置（仅需一次）

进入仓库 → **Settings** → **Pages** → **Build and deployment** → **Source** 选择 **GitHub Actions**。

### 如果你改了仓库名

`astro.config.mjs` 里的两个字段必须与新仓库名一致，否则页面资源会 404：

```js
site: "https://<用户名>.github.io",
base: "/",  # 用户主页站点仓库名 = 用户名.github.io
```

> 本项目即用户主页站点：仓库名 `yurunlelove.github.io`、`base` 为 `/`，地址为 `https://yurunlelove.github.io/`。若改成普通项目仓库（如 `blog`），则 `base` 要改为 `/blog`、地址变为 `https://yurunlelove.github.io/blog/`。

---

## 五、换电脑后还能用吗？

**能。** 博客所有内容都在 Git 仓库里，换电脑只需三步：

```bash
# 1. 安装 Node.js 和 pnpm（见「环境要求」）

# 2. 克隆仓库
git clone https://github.com/yurunlelove/yurunlelove.github.io.git
cd yurunlelove.github.io

# 3. 安装依赖并启动
pnpm install
pnpm dev
```

- `node_modules/`、`dist/`、`.astro/` 都是**自动生成**的，不需要提交，也不需要从旧电脑拷贝——`pnpm install` 会重新生成。
- `.gitignore` 已经把这些临时文件排除，仓库里只保留源码和配置。
- 文章、配置都在仓库里，`clone` 下来就是完整的博客。

> 唯一需要重新配置的是你的 **Git 凭据**（换电脑后第一次 push 需要重新登录 GitHub），博客本身无需任何额外设置。

---

## 六、常见问题

**Q：本地 `pnpm dev` 打不开？**
A：本项目 base 为 `/`，本地访问 `http://localhost:4321/` 即可。

**Q：推送后线上没更新？**
A：去仓库 **Actions** 标签页看构建是否成功；失败可点开看日志。

**Q：想换头像？**
A：把图片放进 `src/assets/images/`，修改 `src/config.ts` 里的 `avatar` 字段指向它。

**Q：想换主题色？**
A：修改 `src/config.ts` 里的 `themeColor.hue`（0-360，如 345 粉色、250 蓝色、150 绿色）。

---

## 许可

博客内容 © 小鱼。模板基于 [Fuwari](https://github.com/saicaca/fuwari)（MIT License），感谢原作者 saicaca。
