<div align="center">

<img src="./TaroPie.jpg" alt="TaroPie" />

**Yichend** · 前端 / 全栈开发：主要用 TypeScript、React 与 Vue 构建跨端与桌面应用。随缘开新坑，猫师傅负责捉虫。

[Yichend の Blog](https://blog.yichend.top/) · 技术笔记与折腾记录 看心情更新

</div>

## Focus

- **桌面端应用**：Electron 三进程架构 + React，落地截屏、前台窗口识别、置顶小组件等原生能力，数据落在本地 SQLite
- **跨端应用**：基于 Expo / React Native 与 Taro，一套代码覆盖 Android、H5 与小程序，处理路由、状态、本地存储与原生能力
- **AI 数据工具**：上传 Excel / CSV / JSON，交给 DeepSeek / Ollama 分析，输出图表与 Markdown 报告，支持流式返回
- **前端工程化**：Turborepo 管理多包仓库，统一 ESLint / Prettier / Husky / CI，组件库独立发版到 npm
- **全栈接口**：NestJS / Express + Sequelize / MySQL / PostgreSQL，JWT 鉴权与文件上传

## Now Building

### Brewday 半刻 — 一杯咖啡的时间，萃取一份日报

本地优先、离线可用的 Windows 工作记录与日报助手：工作时段内定时截屏，交给用户自己配置的视觉模型识别成结构化工作活动，排成可编辑的时间轴，再生成日报与周报初稿。

- **三进程严格隔离**：渲染进程不接触 Node / Electron API，preload 只暴露白名单桥面，主进程承载 SQLite、截屏与 AI；46 个 IPC 频道按功能域收口，三端共享同一套 TypeScript 契约
- **Local-first & Privacy-first**：业务数据只存在本机 SQLite；截图走「采集 → 临时文件 → 分析 → 立即删除」，默认不落盘
- **AI 输出可校验**：OpenAI / Claude / Gemini / 自定义兼容端点四种 Provider 统一抽象，模型输出一律过 zod schema，校验失败回灌重试，不做正则解析
- **纯函数承载规则**：截图门控、活动聚合、排班判定、薪资计算全部抽成无副作用纯函数，Vitest 用例可在数秒内跑完，无需启动 Electron
- **可交付的工程链路**：Drizzle 版本化迁移、electron-builder 打包、Cloudflare R2 + 国内镜像双源更新，备份导入带完整性校验与回滚副本

产品还包括番茄钟、每日打卡、待办与周计划、时薪统计和三个桌面小组件。

**Windows 客户端已发布** · [产品官网与下载](https://brewday.yichend.top)

## Featured Projects

| 项目 | 说明 | 技术 |
| --- | --- | --- |
| [AIWorkspace](https://github.com/Yichende/AIWorkspace) | AI 数据分析工作台：Turborepo 单仓管理 Taro 多端前端与 NestJS 服务端，上传表格后由 DeepSeek / Ollama 分析并生成图表和 Markdown 报告，由于个人不能认证含有AI功能的小程序，已坠机 | Taro · React · NestJS · PostgreSQL |
| [BudgetMate](https://github.com/Yichende/BudgetMate) | 跨平台记账 App：收支记录与分类账单，SQLite 本地缓存配合联网同步，Expo Router 文件路由，已打包 Android APK | React Native · Expo · TypeScript |
| [YiComponent](https://github.com/Yichende/YiComponent) | 像素风 React UI 组件库，已发布至 npm（[@yichend/yi-pixel-component](https://www.npmjs.com/package/@yichend/yi-pixel-component)，MIT） | React · TypeScript · Vite · Storybook |

## Side Experiments

- **[cocos_rpg_demo](https://github.com/Yichende/cocos_rpg_demo)** — 用 CocosCreator 3.8.x 制作的半半成品 RPG demo
- **[user-analyse](https://github.com/Yichende/user-analyse)** — Ant Design Pro 数据分析前端，配套 [Express + MySQL 后端](https://github.com/Yichende/user-analyse-backend)

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,js,vue,vite,nodejs,nestjs,express,electron,sqlite,mysql,postgres&perline=12" alt="Tech stack" />
</p>

**Front-end**：React 19 · Vue 3 · TypeScript · Taro · Expo · Electron　**Back-end**：NestJS · Express · MySQL · PostgreSQL · SQLite　**Tooling**：pnpm · Turborepo · Vite · Drizzle · Vitest

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yichende/Yichende/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Yichende/Yichende/output/github-snake.svg" alt="Contribution snake" />
</picture>
