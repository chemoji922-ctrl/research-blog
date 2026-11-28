# 科研博客协作说明

## 项目与常用命令

项目目录为 `/Users/chemoji/Projects/research-blog`，使用 Astro 静态构建。对应公开仓库为 `chemoji922-ctrl/research-blog`。

在项目根目录执行以下命令。

- `npm install` 安装锁文件中声明的依赖。
- `npm run dev` 启动开发服务，适合边写边预览。
- `npm run check` 检查 Astro 与 TypeScript。
- `npm run build` 生成正式静态网站到 `dist/`。
- `npm run preview` 在本机预览已有构建，默认使用 `http://127.0.0.1:4321/`，以命令实际输出为准。

## 文章与模板的位置

- 正式文章位于 `src/content/research/`，每篇文章维护为独立的 Markdown 文件，文件名使用稳定的英文短横线 slug。
- 本地草稿位于 `drafts/`，草稿配图和辅助资料也保存在这个目录内。
- 笔记模板位于 `templates/research-note.md`，包含研究问题、方法、实验、我的理解、原文链接五部分。
- 正式配图位于 `src/assets/research/<slug>/`，由 Markdown 使用相对路径引用。根层文章可以使用 `../../assets/research/<slug>/figure.png`。
- `src/content.config.ts` 定义文章字段。`src/lib/research.ts` 是首页、列表和文章路由共用的正式文章查询入口。
- 首页显示最近五篇正式笔记。`/research/` 按主题组织全部正式笔记，标题指向 `/research/<slug>/`。新增 Markdown 并重新构建后，列表和路由自动更新。

## 用户口令与发布约定

用户说“整理成博客”时，先从模板生成 `drafts/<slug>.md`，保持 `draft: true`，供本地审阅。草稿中的图片和来源材料同样保存在 `drafts/`。只有用户明确要求修改哪篇草稿时，才覆盖其内容。

用户说“发布这篇”时，才允许将用户指定的草稿整理到 `src/content/research/<slug>.md`，核对标题、摘要、日期、主题和来源，将 `draft` 明确设为 `false`，并把获准公开的图片移入正式配图目录。运行内容检查和静态构建，确认文章、首页和论文列表正确关联。届时如已配置并获得用户授权的线上发布流程，再按该流程发布。

Git 提交、向 GitHub 推送及线上部署，均按照用户的明确要求执行。

## 草稿保护

`/drafts/` 已被根目录 `.gitignore` 忽略，Astro 内容加载器也只读取 `src/content/research/`。正式查询和静态路由只接受显式的 `draft: false`，字段省略时按草稿处理。

- 新草稿默认创建在 `drafts/`，避免把草稿或私人材料写入 `public/`、正式文章目录与正式资源目录。
- 保持 `.gitignore` 中对 `drafts/`、`.local/`、`.env`、`dist/` 和构建缓存的忽略规则。
- Git 准备提交时核对暂存区，只包含用户授权公开的文章与资源，避免使用 `git add -f` 加入草稿。
- `.gitignore` 适用于未跟踪文件。若以后发现草稿已进入 Git 索引，先检查现状并按用户授权处理，保留本地原件。

## 写作与检查

正文使用中文 Markdown。行内公式使用 `$...$`，独立公式使用 `$$...$$`，由 remark-math 与 KaTeX 在构建时渲染。表格使用标准 Markdown 表格。本地正式图片使用相对路径引用并填写有意义的替代文本。

区分原文证据、作者结论与自己的理解。核对论文标题、链接、版本、公式符号、图表编号和数字。信息缺失时明确标注待核对，避免虚构实验、引用和结论。

`typesetting-example.md` 为明确标注的排版示例，示例数值为虚构数据。新增正式笔记前，填写模板占位内容，设置真实日期，核对来源，完成 `npm run check` 和 `npm run build`，并实际访问首页、论文列表和文章全文。检查数学公式、图片、表格，以及桌面和手机宽度下的排版。

修改现有项目时先检查相关文件，保留已有内容，避免覆盖无关文件或将凭据写入源代码。
