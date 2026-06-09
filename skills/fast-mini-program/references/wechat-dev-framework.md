# 微信小程序开发框架

### 项目结构
```
project-root/
├── app.js              # 小程序全局逻辑
├── app.json            # 全局配置
├── app.wxss            # 全局样式
├── project.config.json # 项目配置
├── sitemap.json        # 站点地图
└── pages/
    └── index/
        ├── index.js    # 页面逻辑
        ├── index.json  # 页面配置
        ├── index.wxml  # 页面结构（类 HTML）
        └── index.wxss  # 页面样式（类 CSS）
```

### app.json 关键配置
- `pages`：页面路径数组
- `window`：全局窗口配置（navigationBarTitleText、navigationBarBackgroundColor 等）
- `tabBar`：底部 Tab 配置（list 数组，最少 2 最多 5）
- `style`：使用 `"v2"` 新版本组件样式

### WXML 模板语法
- 数据绑定：`{{message}}`
- 列表渲染：`wx:for="{{items}}" wx:key="id"`
- 条件渲染：`wx:if` / `wx:elif` / `wx:else`
- 事件绑定：`bindtap`、`bindinput` 等
- 模板导入：`<import src="..."/>`、`<template name="...">`

### WXSS 样式
- rpx 单位：响应式像素，1rpx = 0.5px（iPhone6）
- 页面.wxss 会覆盖 app.wxss 同名样式
- 支持大部分 CSS 特性

### 页面生命周期
- `onLoad(options)`：页面加载（一次），options 含页面参数
- `onShow()`：页面显示（每次切前台）
- `onReady()`：初次渲染完成（一次）
- `onHide()`：页面隐藏
- `onUnload()`：页面卸载
- `onPullDownRefresh()`：下拉刷新
- `onReachBottom()`：触底加载
- `onShareAppMessage()`：分享
- `onPageScroll(e)`：页面滚动

### 数据更新
- 必须用 `this.setData({})` 更新数据
- 支持嵌套数据更新：`'list[0].name': '新名字'`

### Component 构造器（推荐）
- `lifetimes`：created / attached / ready / detached
- `pageLifetimes`：show / hide
- `this.triggerEvent()` 触发自定义事件
- 支持 npm 包、TypeScript

### 关键 API
- `wx.request()`：网络请求
- `wx.navigateTo()`：保留当前页跳转
- `wx.redirectTo()`：关闭当前页跳转
- `wx.switchTab()`：跳转 TabBar 页
- `wx.navigateBack()`：返回上一页
- `wx.getStorageSync()` / `wx.setStorageSync()`：本地存储
- `wx.showToast()` / `wx.showModal()`：提示框

### uni-app 与原生小程序的对应关系
- `wx.*` → `uni.*`（API 调用）
- `wxml` → `.vue` template（使用 Vue 语法）
- `wxss` → `.vue` style（支持 SCSS）
- `this.setData()` → Vue 3 响应式 API（ref/reactive + template 自动更新）
- `app.json` → `src/pages.json`
- `app.wxss` → `src/App.vue` style
