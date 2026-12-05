# Junhong Chen — Academic website

本仓库使用 GitHub Pages、Jekyll、Markdown 和 MathJax。英文主页位于 `/`，中文主页位于 `/zh/`。

## 第一次发布

1. 下载并解压网站 ZIP。进入解压后的文件夹，确认能看到 `_config.yml`、`index.html`、`_layouts`、`zh` 等。
2. 打开 GitHub 仓库 `JunhongChen/JunhongChen.github.io`，选择 **Add file → Upload files**。把上述文件和文件夹一并拖入上传区域，不要只上传 ZIP 或把整个外层目录作为一个子目录上传。点击 **Commit changes**。如果已有旧版 index.html，可以覆盖它；已有 README 也可覆盖。
3. 进入 **Settings → Pages → Build and deployment**，Source 选择 **Deploy from a branch**，Branch 选择 `main` 和 `/ (root)`，点击 Save。仓库必须公开，且账户邮箱已验证。
4. 在 Actions 标签页检查 Pages 构建是否成功，然后打开 https://junhongchen.github.io/ 与 https://junhongchen.github.io/zh/。

不要添加 `.nojekyll`，否则 GitHub 不会渲染 Jekyll 模板。无需安装 Ruby、Git 或 Jekyll。

## 写博客

`_drafts` 中有一对双语示例稿。它们不会被正常 GitHub Pages 构建发布；但公开仓库中的原始文件仍可被他人浏览。因此真正不公开的草稿请留在本地，不要上传。

发布文章时，新建 `_posts` 下的文件，例如 `_posts/2026-12-05-reversal-zh.md`。日期使用实际发布日期，不要使用未来日期。可以在 GitHub 的 Add file → Create new file 中直接输入带目录的完整文件名。

```markdown
---
layout: post
title: 迈向集合论式反推数学
lang: zh
section: blog/
theme: strength
translation_key: set-theoretic-reverse-mathematics
permalink: /zh/blog/set-theoretic-reverse-mathematics/
status: 研究设想
summary: 简短摘要（可省略）
---

这里是正文。行内公式 $A$，独立公式：

$$
B\vdash A\leftrightarrow\tau.
$$
```

英文对应文件 `_posts/2026-12-05-reversal-en.md`：使用 `lang: en`、英文标题、英文状态与正文、`permalink: /blog/set-theoretic-reverse-mathematics/`。两个文件的 `translation_key` 必须一致，每组文章独有，permalink 必须不同。语言切换会自动查找已发布的另一版本。只有中文版时，英文入口指向英文博客目录，并明确说明暂无译文。

`theme` 只使用 `expressibility`、`strength`、`universes` 三者之一；每个语言的首页、博客目录和研究主题页面会自动列出相应文章。文章使用 Markdown；数学公式使用 `$...$` 或 `$$...$$`，MathJax 由 CDN 加载。避免在正文中写 Liquid 模板符号（如双花括号），如需展示请使用 raw 标签或转义。

## 增加论文、笔记或简历

上传公开 PDF 至 `files/`，例如 `files/cv.pdf`。编辑 `_data/resources.yml`，首次添加时删除原有的 `[]`，再加入：

```yaml
- kind: cv
  title_en: Curriculum Vitae (PDF)
  title_zh: 个人简历（PDF）
  url: /files/cv.pdf
```

论文或笔记将 kind 改为 `papers` 或 `notes`，并可添加 `theme: strength` 等分类、`status_en: Preprint` / `status_zh: 预印本`，以及双语 description。也可使用外部公开 https 链接。多个条目各自以 `- kind:` 开始，不要添加第二个 `[]`。

## 其他更新

主页文字位于 `index.html`、`zh/index.html`。三个研究方向的介绍位于 `research/` 和 `zh/research/`。统一样式在 `assets/style.css`，网站配置在 `_config.yml`。网页菜单及研究主题数据分别在 `_data/navigation.yml`、`_data/themes.yml`。

第一版不预填邮箱、CV、论文链接或未核实的发表状态。公开仓库不是私人档案；上传前核查文档是否含有私人信息。英文译文应经本人审核后发布。
