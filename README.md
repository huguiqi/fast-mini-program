# fast-mini-program

Claude Code Skill — 一键搭建微信小程序脚手架项目。

## 技术栈

- **uni-app** — 跨平台框架
- **Vue 3** — 组合式 API
- **Vite 5** — 构建工具
- **TypeScript** — 类型安全
- **UnoCSS** — 原子化 CSS（PostCSS 模式）
- **uview-plus** — Vue 3 组件库（60+ 组件，easycom 自动导入）

## 生成内容

开箱即用的生产级脚手架，包含：

- 基于 `dcloudio/uni-preset-vue#vite-ts` 初始化项目
- 所有依赖安装并配置完毕
- HTTP 请求工具（自动携带 token、401 登录过期处理）
- 用户状态管理（token + userInfo 本地持久化）
- TypeScript 类型定义（PageParams、PageResult、ApiResponse 等）
- SCSS 设计变量（颜色、字体、间距、圆角）
- 全局样式（卡片、状态标签、安全区适配）
- 日期和格式化工具函数
- 一个空壳首页作为起点
- 构建验证（`npm run build:mp-weixin`）

## 安装

```bash
# 方式一：手动克隆
git clone https://github.com/huguiqi/fast-mini-program.git
cp -r fast-mini-program/skills/fast-mini-program ~/.claude/skills/

# 方式二：作为 marketplace 插件
claude plugin marketplace add huguiqi/fast-mini-program
```

## 使用

在任意目录下输入：

```
/fast-mini-program
```

会询问两项信息：
1. **项目名称**（英文）— 用作目录名和 package.json 的 name，如 `my-shop`
2. **项目描述**（中文）— 用作 package.json 的 description 和 CLAUDE.md，如 `电商微信小程序`

然后自动执行：
1. `npx degit` 初始化项目
2. 安装所有依赖
3. 写入配置文件和模板代码
4. `npm run build:mp-weixin` 构建验证
5. 生成 `CLAUDE.md` 项目文档

## 生成的项目结构

```
<项目名>/
├── src/
│   ├── api/index.ts          # API 接口层（封装 uni.request）
│   ├── store/user.ts         # 用户状态管理（token + userInfo）
│   ├── types/index.ts        # TypeScript 类型定义
│   ├── utils/
│   │   ├── request.ts        # HTTP 请求（自动带 token、401 处理）
│   │   ├── date.ts           # 日期工具
│   │   └── format.ts         # 格式化工具
│   ├── styles/
│   │   ├── variables.scss    # 设计变量
│   │   └── common.scss       # 全局样式
│   ├── pages/index/index.vue # 空壳首页
│   ├── App.vue               # 根组件
│   ├── main.ts               # 入口（注册 uview-plus）
│   └── pages.json            # 路由 + easycom 配置
├── uno.config.ts
├── postcss.config.js
├── vite.config.ts
├── tsconfig.json
└── CLAUDE.md
```

## 关键设计决策

- **UnoCSS 使用 PostCSS 模式**（非 Vite 插件模式），因为 `unocss/vite` 是 ESM-only，与 uni-app 的 Vite 5.2.8 存在兼容问题
- **uview-plus 通过 easycom 自动导入**，在 `pages.json` 中配置规则，无需手动 import
- **不含业务逻辑**，仅包含通用脚手架代码（login API 作为示例）
- **只生成一个页面**，`pages/index/index.vue` 作为开发起点

## 内置参考文档

Skill 内置了微信小程序开发参考：

- **设计规范** — 颜色、字体、导航、按钮、间距、加载模式
- **开发框架** — 项目结构、WXML/WXSS、生命周期、数据绑定、API

## 许可证

MIT
