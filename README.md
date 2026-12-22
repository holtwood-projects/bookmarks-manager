> **⚠️ Archival notice / 归档声明**
>
> This project is no longer maintained and has been superseded by a private successor project that unifies bookmark merging, cleanup review, lifecycle management, and browser-extension integration. This repository remains public as a read-only reference. The online demo stays available in its final state but will receive no further updates.
>
> 本项目已不再维护，其能力已由一个私有后继项目统一承接（书签合并、清理审阅、生命周期管理与浏览器扩展集成）。本仓库作为只读参考保留；在线演示站保持最终状态可访问，但不会再有更新。

---

**English** | [中文](#chinese)

<a id="top"></a>

# Bookmarks Manager

A browser-based tool for merging and cleaning bookmarks. The bookmark workflow runs locally in the browser: no account, no backend, and no bookmark data is uploaded.

[Use online](https://holtwood-projects.github.io/bookmarks-manager/) · [Report an issue](https://github.com/holtwood-projects/bookmarks-manager/issues)

| Landing page | Statistics |
| --- | --- |
| ![Landing page](./public/screenshots/landing.png) | ![Statistics dashboard](./public/screenshots/dashboard.png) |
| Full-text search | Duplicate review |
| ![Full-text search](./public/screenshots/search.png) | ![Duplicate detection](./public/screenshots/duplicates.png) |

## What it does

- Imports standard Netscape bookmark HTML files, including files exported from several browsers.
- Removes exact duplicates after URL normalization. Similar titles are only shown for review; those lookalikes are not deleted automatically.
- Keeps every removal reversible, with options to switch the kept copy or restore a group.
- Searches titles, URLs, and folder paths locally, with highlighting and filters.
- Groups bookmarks by domain and category, and shows simple statistics.
- Exports HTML, JSON, Markdown, CSV, or a full local snapshot.
- Works offline as a PWA. Data is stored in IndexedDB in your own browser.

The optional AI settings page only stores a user-provided API configuration and tests connectivity; it does not send bookmark content.

## How to use it

1. Export bookmarks from your browser as HTML.
   - Chrome / Edge: bookmark manager → menu → **Export bookmarks**
   - Firefox: Bookmarks Library → **Import and Backup** → **Export Bookmarks to HTML**
   - Safari: **File** → **Export Bookmarks**
2. Open [Bookmarks Manager](https://holtwood-projects.github.io/bookmarks-manager/) and drag in one or more HTML files.
3. Review duplicates, search, or inspect the statistics.
4. Export the cleaned bookmarks as HTML, then import that file back into your browser.

If you only want a backup or want to move the data into another tool, export JSON, Markdown, or CSV instead.

## Local development

Requires Node.js 20 or newer.

```bash
git clone https://github.com/holtwood-projects/bookmarks-manager.git
cd bookmarks-manager
npm install
npm run dev
```

Useful checks:

```bash
npm run validate   # typecheck, lint, and unit tests
npm run build      # production build
```

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# Bookmarks Manager

一个在浏览器里整理书签的工具。书签整理流程在本地浏览器中完成：没有账号系统和后端服务，书签数据不会上传到别处。

[在线使用](https://holtwood-projects.github.io/bookmarks-manager/) · [报告问题](https://github.com/holtwood-projects/bookmarks-manager/issues)

| 起始页 | 统计 |
| --- | --- |
| ![起始页](./public/screenshots/landing.png) | ![统计面板](./public/screenshots/dashboard.png) |
| 全文搜索 | 重复书签检查 |
| ![全文搜索](./public/screenshots/search.png) | ![重复书签检查](./public/screenshots/duplicates.png) |

## 能做什么

- 导入标准 Netscape 书签 HTML，也可以合并多个浏览器导出的文件。
- 规范化 URL 后清理完全重复的书签；标题相近的书签只列出来给你确认，不会自动删除。
- 删除操作可以撤销，也可以切换保留哪一条、恢复整组书签。
- 在本地搜索标题、链接和文件夹路径，支持高亮和筛选。
- 按域名和分类整理书签，并提供简单的统计图表。
- 可导出 HTML、JSON、Markdown、CSV 或完整本地快照。
- 支持 PWA 离线使用，数据保存在浏览器自己的 IndexedDB 里。

可选的 AI 设置页只保存用户自己填写的 API 配置并测试连通性，不会发送书签内容。

## 怎么用

1. 先从浏览器导出书签 HTML。
   - Chrome / Edge：书签管理器 → 菜单 → **导出书签**
   - Firefox：书签库 → **导入和备份** → **导出书签到 HTML**
   - Safari：**文件** → **导出书签**
2. 打开 [Bookmarks Manager](https://holtwood-projects.github.io/bookmarks-manager/)，把一个或多个 HTML 文件拖进去。
3. 检查重复项、搜索书签，或查看统计结果。
4. 导出整理后的 HTML，再回到浏览器里导入。

如果只是备份，或准备导入别的知识库工具，也可以导出 JSON、Markdown 或 CSV。

## 本地开发

需要 Node.js 20 或更高版本。

```bash
git clone https://github.com/holtwood-projects/bookmarks-manager.git
cd bookmarks-manager
npm install
npm run dev
```

常用检查：

```bash
npm run validate   # 类型检查、代码检查和单元测试
npm run build      # 生产构建
```

## 许可证

[MIT](LICENSE)
