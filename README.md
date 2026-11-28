# 科研手记

基于 Astro 的中文科研博客。每篇笔记使用一个 Markdown 文件，首页与论文列表自动读取正式文章。支持中文正文、KaTeX 数学公式、本地图片与表格。

## 本地运行

```sh
npm install
npm run check
npm run build
npm run preview
```

预览地址以终端输出为准，默认是 `http://127.0.0.1:4321/`。开发时使用 `npm run dev` 可实时查看修改。

## 内容入口

- 首页位于 `/`。
- 论文笔记列表位于 `/research/`。
- 排版示例位于 `/research/typesetting-example/`。
- 正式文章位于 `src/content/research/`，本地草稿位于被 Git 忽略的 `drafts/`。
- 写作模板位于 `templates/research-note.md`。

说“整理成博客”时先生成本地草稿，说“发布这篇”时才转为正式文章。具体协作与发布约定见 [AGENTS.md](./AGENTS.md)。
