> 由 GitHub Copilot 通过 GPT-4o 模型生成

该项目是一个基于 Vue.js 的浏览器扩展，旨在优化 Bilibili 的用户界面和用户体验。以下是项目架构：

## 项目结构

  项目的文件夹和文件结构如下：

  - `src`: 主代码目录
  - `background/:` 后台脚本，处理 API 请求和消息监听。
  - `components/:` Vue 组件库，包含通用组件（如 `Progress.vue`、`TopBar` 等）。
  - `contentScripts/:` 内容脚本，负责在目标页面上注入功能和样式。
  - `views/:` 页面级组件（如 `App.vue`、`History.vue`、`Anime.vue`）。
  - `logic/:` 逻辑层，包含全局设置和通用功能（如 `common-setup.ts`）。
  - `models/:` 数据模型定义（如 `history.ts`、`moment.ts`）。
  - `styles/:` 样式文件，包含全局样式和页面适配样式。
  - `utils/:` 工具函数（如 `api.ts`、`main.ts`）。
  - `scripts:` 构建和开发相关脚本（如 `prepare.ts`、`client.ts`）。
  - `docs:` 文档目录，包含贡献指南和开发说明。
  - `assets:` 静态资源（如图片、图标等）。

## 核心功能模块

### 后台脚本 (`background/`)
- **功能**: 处理 API 请求、消息监听和浏览器扩展的后台逻辑。
- **文件**:
  - `api/`: 定义了多个 API 模块（如 `user.ts`、`history.ts`、`anime.ts`）。
  - `utils.ts`: 提供通用工具函数（如 `doRequest`、`apiListenerFactory`）。

### 内容脚本 (`contentScripts/`)
- **功能**: 在目标页面上注入功能和样式。
- **文件**:
  - `index.ts`: 内容脚本的入口，负责初始化应用和注入样式。
  - `views/`: 页面级组件（如 `History.vue`、`Anime.vue`）。
  - `App.vue`: 主应用组件，动态加载不同页面组件。

### 组件库 (`components/`)
- **功能**: 提供可复用的 Vue 组件。
- **文件**:
  - `Progress.vue`: 进度条组件。
  - `TopBar/`: 包含顶部导航栏相关组件。
  - `Settings/`: 包含设置页面相关组件（如 `ChangeWallpaper.vue`、`ChangeLanguage.vue`）。

### 样式 (`styles/`)
- **功能**: 定义全局样式和页面适配样式。
- **文件**:
  - `main.scss`: 全局样式。
  - `adaptedStyles/`: 针对不同页面的样式适配（如 `homePage.scss`、`historyPage.scss`）。

### 数据模型 (`models/`)
- **功能**: 定义数据接口和枚举类型。
- **文件**:
  - `history.ts`: 历史记录相关的数据模型。
  - `moment.ts`: 动态相关的数据模型。
  - `video/`: 视频相关的数据模型（如 `appForYou.ts`）。

### 工具函数 (`utils/`)
- **功能**: 提供通用工具函数。
- **文件**:
  - `api.ts`: API 客户端封装。
  - `main.ts`: 包含 DOM 操作、版本比较等工具函数。
