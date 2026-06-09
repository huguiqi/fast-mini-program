---
name: fast-mini-program
description: Use when the user wants to create a WeChat mini program project, scaffold a uni-app project, initialize a mini program with Vue 3 + TypeScript + UnoCSS + uview-plus, or says "创建小程序", "搭建小程序", "小程序脚手架", "uni-app 项目", "小程序项目初始化", "fast-mini-program". TRIGGER on ANY request to create/scaffold/initialize a WeChat mini program or uni-app project.
---

# fast-mini-program

快速创建微信小程序脚手架项目。技术栈：uni-app + Vue 3 + Vite 5 + TypeScript + UnoCSS + uview-plus。

## 流程

### 第一步：收集项目信息

用 AskUserQuestion 同时询问以下两项：

1. **项目名称**（英文，用作目录名和 package.json name，如 `my-shop`）
2. **项目描述**（中文，用作 package.json description，如 `电商微信小程序`）

### 第二步：读取模板文件

读取 `references/scaffold-files.md` 获取所有模板文件内容。

### 第三步：搭建脚手架

在当前工作目录下执行以下步骤：

#### 3.1 初始化项目

```bash
npx degit dcloudio/uni-preset-vue#vite-ts <项目名称>
```

#### 3.2 安装依赖

```bash
cd <项目名称> && npm install && npm install uview-plus && npm install -D unocss @unocss/postcss @unocss/preset-icons @unocss/transformer-directives sass
```

#### 3.3 写入配置文件

按照 `references/scaffold-files.md` 中的模板内容，创建/替换以下文件。注意：
- `package.json`：将 `{{PROJECT_NAME}}` 替换为实际项目名，`{{PROJECT_DESC}}` 替换为实际描述
- 其余文件直接写入模板内容

**根目录配置文件：**
- `vite.config.ts`
- `tsconfig.json`
- `uno.config.ts`
- `postcss.config.js`

**src 目录文件：**
- `src/main.ts`
- `src/App.vue`
- `src/pages.json`
- `src/styles/variables.scss`
- `src/styles/common.scss`
- `src/utils/request.ts`
- `src/store/user.ts`
- `src/types/index.ts`
- `src/pages/index/index.vue`

#### 3.4 构建验证

```bash
cd <项目名称> && npm run build:mp-weixin
```

确认输出 `DONE  Build complete.` 即为成功。

### 第四步：生成 CLAUDE.md

在项目根目录生成 `CLAUDE.md`，内容模板：

```markdown
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

**{{PROJECT_DESC}}**

## 技术栈

- **uni-app** + **Vue 3** + **Vite 5** + **TypeScript**
- **UnoCSS**（PostCSS 模式集成，非 Vite 插件模式）
- **uView-plus**（Vue 3 组件库，easycom 自动导入，组件前缀 `up-` / `u-`）

## 常用命令

```bash
npm run dev:mp-weixin    # 微信小程序开发模式
npm run build:mp-weixin  # 微信小程序生产构建
npm run dev:h5           # H5 开发模式
npm run type-check       # TypeScript 类型检查
```

构建产物位于 `dist/build/mp-weixin/`，用微信开发者工具导入运行。

## 项目结构

\```
src/
├── api/index.ts          # API 接口层（封装 uni.request）
├── store/user.ts         # 用户状态管理（token + userInfo）
├── types/index.ts        # TypeScript 类型定义
├── utils/
│   ├── request.ts        # HTTP 请求封装（自动带 token、401 处理）
│   ├── date.ts           # 日期工具函数
│   └── format.ts         # 格式化工具函数
├── styles/
│   ├── variables.scss    # SCSS 变量（颜色/字体/间距/圆角）
│   └── common.scss       # 全局通用样式
├── pages/
│   └── index/index.vue   # 首页（空壳）
├── App.vue               # 根组件
├── main.ts               # 入口（注册 uView-plus）
└── pages.json            # 路由 + easycom 配置
\```

## 关键注意事项

- UnoCSS 使用 PostCSS 模式（`postcss.config.js`），因为 `unocss/vite` 是 ESM-only，与 uni-app 的 Vite 存在兼容问题
- uView-plus 通过 `pages.json` 中的 easycom 规则自动导入，无需手动 import
- 使用 `rpx` 响应式单位（1rpx = 0.5px @iPhone6）
- 数据更新使用 Vue 3 的响应式 API（ref/reactive），非小程序原生 setData
```

## 重要约束

1. **只搭建脚手架，不实现任何业务页面**。pages.json 只含一个 index 首页空壳
2. **UnoCSS 必须用 PostCSS 模式**，不能用 Vite 插件模式（ESM 兼容问题）
3. **不要在脚手架中引入具体业务逻辑**，types/api/store 使用通用模板
4. 搭建完成后必须执行构建验证

## 参考资料

如需了解微信小程序设计规范，读取 `references/wechat-design-guidelines.md`。
如需了解微信小程序开发框架，读取 `references/wechat-dev-framework.md`。
