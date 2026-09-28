# AGENTS.md — Bookmarks Manager

纯前端、本地优先的浏览器书签合并与智能清理 PWA（React 18 + TypeScript + Vite + Tailwind CSS），数据仅存于浏览器 IndexedDB，无后端、零上传。

## 常用命令

```bash
npm install          # 安装依赖
npm run dev          # 本地开发服务器（vite，端口 5173）
npm run validate     # 类型检查 + lint + 单元测试（CI 入口，提交前必跑）
npm run build        # 生产构建（tsc -b && vite build，输出 dist/）
npm run typecheck    # 仅类型检查（tsc -b）
npm run lint         # ESLint 检查 src/（--max-warnings=0）
npm run lint:fix     # ESLint 自动修复
npm run format       # Prettier 全仓检查
npm run format:fix   # Prettier 全仓格式化
npm run test         # vitest run 单元测试
npm run preview      # 预览生产构建（端口 4173）
```

## 代码结构

- `src/pages/` — 路由页面：UploadMerge（导入/合并）、Duplicates（去重）、Search、Dashboard、AI、Backup 及 LandingPage/
- `src/store/` — zustand 状态：useBookmarksStore（书签核心）、usePreferencesStore（主题/语言）、useAIStore
- `src/utils/` — 核心纯逻辑：bookmarkParser（Netscape HTML 解析）、bookmarkProcessing（合并/去重/统计）、url（URL 规范化）、classify（域名自动分类）、search（MiniSearch 全文检索）、db（Dexie/IndexedDB）、backup、exporters/（HTML/JSON/CSV/Markdown 导出）
- `src/workers/` — Web Worker：bookmarkWorker.ts 将大批量合并/去重移出主线程，bookmarkWorkerClient.ts 为通信封装
- `src/ai/` — LLM 集成：adapters/（openai/claude/custom 适配器，base.ts 为抽象基类）、configService、llmHelpers、constants
- `src/locales/` — 自研 i18n：zh-CN.ts / en-US.ts 词条 + index.ts 的 t() 函数（TranslationKey 由 zh-CN 推导）
- `src/ui/` — 通用组件：VirtualList、Chart（ECharts）、AISettings、SafeExternalLink、ErrorBoundary、ThemeSwitch 等
- `src/test/` — vitest setup（jsdom + fake-indexeddb）与 fast-check property 测试生成器（generators.ts）
- `public/` — PWA manifest、screenshots、fonts 等静态资源
- `scripts/` — 辅助脚本：fonts-subset（字体子集化）、screenshots（截图生成与校验）

## 关键约束

- 纯前端隐私架构：禁止引入后端调用或数据上传，所有数据仅存 IndexedDB（Dexie）；AI 功能由用户自配 API key 直连 LLM
- Node >= 20、npm >= 9（package.json engines，CI 使用 node 22）；TypeScript 5.5.4 严格模式（strict、noUnusedLocals、noUnusedParameters），target ES2022
- 路径别名仅保留 `@/` -> `src/*`（tsconfig.json 与 vite.config.ts 双处定义）
- Prettier 风格：无分号、单引号、无尾逗号、printWidth 100、LF（prettier.config.cjs）
- ESLint 以 `--max-warnings=0` 运行：禁 console（warn/error 除外）、eqeqeq、unused-vars（`_` 前缀豁免）；新增 UI 文案须同步补充 src/locales/zh-CN.ts 与 en-US.ts
- 测试文件与源码同目录（`*.test.ts(x)`），栈为 vitest + @testing-library/react + fast-check；vite.config.ts 配置 v8 覆盖率阈值（lines 35 / functions 50 / branches 40 / statements 35）
- 路由为 HashRouter：`/` 落地页，`/app/*` 工作区（upload/dashboard/search/duplicates/ai/backup），页面组件在 App.tsx 中 lazy 加载
- PWA 由 vite-plugin-pwa + workbox 生成；生产环境 base 为 `/bookmarks-manager/`，可用 `VITE_BASE_PATH` 环境变量覆盖
- CI（.github/workflows/pages.yml）：push 到 main 触发 validate -> build -> 部署 GitHub Pages

## 文档约定

- CHANGELOG.md：面向用户的变更在合入时写入 [Unreleased]（Keep a Changelog zh-CN 格式）
- 文档全中文
