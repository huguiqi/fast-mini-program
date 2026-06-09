# 脚手架模板文件

以下所有文件内容用于 fast-mini-program 脚手架搭建。`{{PROJECT_NAME}}` 和 `{{PROJECT_DESC}}` 为占位符，搭建时替换为实际值。

---

## package.json

```json
{
  "name": "{{PROJECT_NAME}}",
  "version": "1.0.0",
  "description": "{{PROJECT_DESC}}",
  "scripts": {
    "dev:custom": "uni -p",
    "dev:h5": "uni",
    "dev:h5:ssr": "uni --ssr",
    "dev:mp-alipay": "uni -p mp-alipay",
    "dev:mp-baidu": "uni -p mp-baidu",
    "dev:mp-jd": "uni -p mp-jd",
    "dev:mp-kuaishou": "uni -p mp-kuaishou",
    "dev:mp-lark": "uni -p mp-lark",
    "dev:mp-qq": "uni -p mp-qq",
    "dev:mp-toutiao": "uni -p mp-toutiao",
    "dev:mp-harmony": "uni -p mp-harmony",
    "dev:mp-weixin": "uni -p mp-weixin",
    "dev:mp-xhs": "uni -p mp-xhs",
    "dev:quickapp-webview": "uni -p quickapp-webview",
    "dev:quickapp-webview-huawei": "uni -p quickapp-webview-huawei",
    "dev:quickapp-webview-union": "uni -p quickapp-webview-union",
    "build:custom": "uni build -p",
    "build:h5": "uni build",
    "build:h5:ssr": "uni build --ssr",
    "build:mp-alipay": "uni build -p mp-alipay",
    "build:mp-baidu": "uni build -p mp-baidu",
    "build:mp-jd": "uni build -p mp-jd",
    "build:mp-kuaishou": "uni build -p mp-kuaishou",
    "build:mp-lark": "uni build -p mp-lark",
    "build:mp-qq": "uni build -p mp-qq",
    "build:mp-toutiao": "uni build -p mp-toutiao",
    "build:mp-harmony": "uni build -p mp-harmony",
    "build:mp-weixin": "uni build -p mp-weixin",
    "build:mp-xhs": "uni build -p mp-xhs",
    "build:quickapp-webview": "uni build -p quickapp-webview",
    "build:quickapp-webview-huawei": "uni build -p quickapp-webview-huawei",
    "build:quickapp-webview-union": "uni build -p quickapp-webview-union",
    "type-check": "vue-tsc --noEmit"
  },
  "dependencies": {
    "@dcloudio/uni-app": "3.0.0-4080420251103001",
    "@dcloudio/uni-app-harmony": "3.0.0-4080420251103001",
    "@dcloudio/uni-app-plus": "3.0.0-4080420251103001",
    "@dcloudio/uni-components": "3.0.0-4080420251103001",
    "@dcloudio/uni-h5": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-alipay": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-baidu": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-harmony": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-jd": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-kuaishou": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-lark": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-qq": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-toutiao": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-weixin": "3.0.0-4080420251103001",
    "@dcloudio/uni-mp-xhs": "3.0.0-4080420251103001",
    "@dcloudio/uni-quickapp-webview": "3.0.0-4080420251103001",
    "uview-plus": "^3.8.49",
    "vue": "^3.4.21",
    "vue-i18n": "^9.1.9"
  },
  "devDependencies": {
    "@dcloudio/types": "^3.4.8",
    "@dcloudio/uni-automator": "3.0.0-4080420251103001",
    "@dcloudio/uni-cli-shared": "3.0.0-4080420251103001",
    "@dcloudio/uni-stacktracey": "3.0.0-4080420251103001",
    "@dcloudio/vite-plugin-uni": "3.0.0-4080420251103001",
    "@unocss/postcss": "^66.7.0",
    "@unocss/preset-icons": "^66.7.0",
    "@unocss/transformer-directives": "^66.7.0",
    "@vue/runtime-core": "^3.4.21",
    "@vue/tsconfig": "^0.1.3",
    "sass": "^1.100.0",
    "typescript": "^4.9.4",
    "unocss": "^66.7.0",
    "vite": "5.2.8",
    "vue-tsc": "^1.0.24"
  }
}
```

---

## vite.config.ts

```ts
import { defineConfig } from 'vite'
import uni from '@dcloudio/vite-plugin-uni'

export default defineConfig({
  plugins: [uni()],
})
```

---

## tsconfig.json

```json
{
  "extends": "@vue/tsconfig/tsconfig.json",
  "compilerOptions": {
    "sourceMap": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "lib": ["esnext", "dom"],
    "types": ["@dcloudio/types"]
  },
  "include": ["src/**/*.ts", "src/**/*.d.ts", "src/**/*.tsx", "src/**/*.vue"]
}
```

---

## uno.config.ts

```ts
import {
  defineConfig,
  presetIcons,
  presetWind3,
  transformerDirectives,
} from 'unocss'

export default defineConfig({
  presets: [
    presetWind3(),
    presetIcons({
      scale: 1.2,
      warn: true,
      extraProperties: {
        'display': 'inline-block',
        'vertical-align': 'middle',
      },
    }),
  ],
  transformers: [
    transformerDirectives(),
  ],
  shortcuts: {
    'flex-center': 'flex items-center justify-center',
    'flex-between': 'flex items-center justify-between',
    'flex-col-center': 'flex flex-col items-center justify-center',
    'text-ellipsis': 'overflow-hidden text-ellipsis whitespace-nowrap',
  },
  theme: {
    colors: {
      primary: '#3B82F6',
      'primary-light': '#60A5FA',
      accent: '#10B981',
    },
  },
})
```

---

## postcss.config.js

```js
import UnoCSS from '@unocss/postcss'

export default {
  plugins: [
    UnoCSS(),
  ],
}
```

---

## src/main.ts

```ts
import { createSSRApp } from 'vue'
import uviewPlus from 'uview-plus'
import App from './App.vue'

export function createApp() {
  const app = createSSRApp(App)
  app.use(uviewPlus)
  return {
    app,
  }
}
```

---

## src/App.vue

```vue
<script setup lang="ts">
import { onLaunch } from '@dcloudio/uni-app'

onLaunch(() => {
  console.log('App Launch')
})
</script>

<style lang="scss">
@import './styles/common.scss';
</style>
```

---

## src/pages.json

```json
{
  "easycom": {
    "autoscan": true,
    "custom": {
      "^up-(.*)": "uview-plus/components/u-$1/u-$1.vue",
      "^u-(.*)": "uview-plus/components/u-$1/u-$1.vue"
    }
  },
  "pages": [
    {
      "path": "pages/index/index",
      "style": {
        "navigationBarTitleText": "首页"
      }
    }
  ],
  "globalStyle": {
    "navigationBarTextStyle": "white",
    "navigationBarTitleText": "{{PROJECT_DESC}}",
    "navigationBarBackgroundColor": "#0a1929",
    "backgroundColor": "#0a1929",
    "backgroundTextStyle": "light"
  }
}
```

---

## src/styles/variables.scss

```scss
// 主题色
$primary: #3B82F6;
$primary-light: #60A5FA;
$accent: #10B981;

// 背景色
$bg-primary: #0a1929;
$bg-secondary: #0d2137;

// 卡片
$card-bg: rgba(13, 33, 55, 0.85);
$card-border: rgba(59, 130, 246, 0.3);

// 文字颜色
$text-primary: #FFFFFF;
$text-secondary: #94A3B8;
$text-muted: #64748B;

// 状态颜色
$color-success: #10B981;
$color-error: #EF4444;
$color-warning: #F59E0B;
$color-info: #3B82F6;
$color-purple: #8B5CF6;

// 字体大小
$font-xs: 24rpx;
$font-sm: 26rpx;
$font-base: 28rpx;
$font-lg: 32rpx;
$font-xl: 36rpx;
$font-2xl: 40rpx;

// 间距
$spacing-xs: 8rpx;
$spacing-sm: 16rpx;
$spacing-md: 24rpx;
$spacing-lg: 32rpx;

// 圆角
$radius-sm: 8rpx;
$radius-md: 12rpx;
$radius-lg: 16rpx;
```

---

## src/styles/common.scss

```scss
@import './variables.scss';

page {
  background-color: $bg-primary;
  color: $text-primary;
  font-family: 'PingFang SC', 'Droid Sans', sans-serif;
  font-size: $font-base;
  line-height: 1.5;
}

.card {
  background: $card-bg;
  border: 1px solid $card-border;
  border-radius: $radius-lg;
  padding: $spacing-md;
  margin-bottom: $spacing-md;
}

.status-tag {
  display: inline-block;
  padding: 4rpx 16rpx;
  border-radius: 6rpx;
  font-size: $font-xs;
}

.status-success { background: rgba(16, 185, 129, 0.15); color: $color-success; }
.status-error { background: rgba(239, 68, 68, 0.15); color: $color-error; }
.status-warning { background: rgba(245, 158, 11, 0.15); color: $color-warning; }
.status-info { background: rgba(59, 130, 246, 0.15); color: $color-info; }
.status-purple { background: rgba(139, 92, 246, 0.15); color: $color-purple; }

.safe-bottom {
  padding-bottom: env(safe-area-inset-bottom);
}
```

---

## src/utils/request.ts

```ts
import { useUserStore } from '@/store/user'

const BASE_URL = 'https://api.example.com'

interface RequestOptions {
  url: string
  method?: 'GET' | 'POST' | 'PUT' | 'DELETE'
  data?: any
  header?: Record<string, string>
  showLoading?: boolean
}

export function request<T = any>(options: RequestOptions): Promise<T> {
  const { url, method = 'GET', data, header = {}, showLoading = true } = options

  if (showLoading) {
    uni.showLoading({ title: '加载中...' })
  }

  const userStore = useUserStore()
  if (userStore.token.value) {
    header['Authorization'] = `Bearer ${userStore.token.value}`
  }

  return new Promise((resolve, reject) => {
    uni.request({
      url: `${BASE_URL}${url}`,
      method,
      data,
      header,
      success: (res) => {
        if (res.statusCode === 200) {
          const result = res.data as any
          if (result.code === 0) {
            resolve(result.data)
          } else {
            uni.showToast({ title: result.message || '请求失败', icon: 'none' })
            reject(result)
          }
        } else if (res.statusCode === 401) {
          userStore.logout()
          uni.reLaunch({ url: '/pages/login/login' })
          reject(new Error('登录已过期'))
        } else {
          uni.showToast({ title: '网络异常', icon: 'none' })
          reject(new Error('网络异常'))
        }
      },
      fail: (err) => {
        uni.showToast({ title: '网络连接失败', icon: 'none' })
        reject(err)
      },
      complete: () => {
        if (showLoading) {
          uni.hideLoading()
        }
      },
    })
  })
}
```

---

## src/utils/date.ts

```ts
export function formatDate(date: Date, fmt = 'YYYY-MM-DD'): string {
  const map: Record<string, string> = {
    YYYY: date.getFullYear().toString(),
    MM: (date.getMonth() + 1).toString().padStart(2, '0'),
    DD: date.getDate().toString().padStart(2, '0'),
    HH: date.getHours().toString().padStart(2, '0'),
    mm: date.getMinutes().toString().padStart(2, '0'),
    ss: date.getSeconds().toString().padStart(2, '0'),
  }
  return Object.entries(map).reduce((s, [k, v]) => s.replace(k, v), fmt)
}

export function getToday(): string {
  return formatDate(new Date())
}

export function getYesterday(): string {
  const d = new Date()
  d.setDate(d.getDate() - 1)
  return formatDate(d)
}

export function addDays(dateStr: string, days: number): string {
  const d = new Date(dateStr)
  d.setDate(d.getDate() + days)
  return formatDate(d)
}

export function isFuture(dateStr: string): boolean {
  return new Date(dateStr) > new Date(getToday())
}
```

---

## src/utils/format.ts

```ts
export function formatNumber(num: number, decimals = 0): string {
  return num.toLocaleString('zh-CN', {
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals,
  })
}

export function formatRatio(ratio: number): string {
  const sign = ratio >= 0 ? '+' : ''
  return `${sign}${ratio.toFixed(2)}%`
}

export function truncateText(text: string, maxLen: number): string {
  return text.length > maxLen ? text.slice(0, maxLen) + '...' : text
}
```

---

## src/store/user.ts

```ts
import { reactive, computed } from 'vue'

const TOKEN_KEY = 'token'
const USER_KEY = 'userInfo'

const state = reactive({
  token: uni.getStorageSync(TOKEN_KEY) || '',
  userInfo: JSON.parse(uni.getStorageSync(USER_KEY) || 'null'),
})

export function useUserStore() {
  const isLoggedIn = computed(() => !!state.token)

  function setLoginInfo(token: string, userInfo: any) {
    state.token = token
    state.userInfo = userInfo
    uni.setStorageSync(TOKEN_KEY, token)
    uni.setStorageSync(USER_KEY, JSON.stringify(userInfo))
  }

  function logout() {
    state.token = ''
    state.userInfo = null
    uni.removeStorageSync(TOKEN_KEY)
    uni.removeStorageSync(USER_KEY)
    uni.clearStorageSync()
  }

  return {
    token: computed(() => state.token),
    userInfo: computed(() => state.userInfo),
    isLoggedIn,
    setLoginInfo,
    logout,
  }
}
```

---

## src/types/index.ts

```ts
/** 通用分页参数 */
export interface PageParams {
  page: number
  pageSize: number
}

/** 通用分页响应 */
export interface PageResult<T> {
  list: T[]
  total: number
  page: number
  pageSize: number
}

/** 通用 API 响应 */
export interface ApiResponse<T = any> {
  code: number
  message: string
  data: T
}

/** 登录请求 */
export interface LoginParams {
  username: string
  password: string
}

/** 登录响应 */
export interface LoginResult {
  token: string
  userInfo: UserInfo
}

/** 用户信息 */
export interface UserInfo {
  id: number
  username: string
  realName: string
}
```

---

## src/api/index.ts

```ts
import { request } from '@/utils/request'
import type { LoginParams, LoginResult } from '@/types'

export function login(data: LoginParams) {
  return request<LoginResult>({ url: '/auth/login', method: 'POST', data })
}
```

---

## src/pages/index/index.vue

```vue
<template>
  <view class="page">
    <text>{{PROJECT_DESC}}</text>
  </view>
</template>

<script setup lang="ts">
</script>

<style lang="scss" scoped>
.page {
  min-height: 100vh;
  background: #0a1929;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
```
