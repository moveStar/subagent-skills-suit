---
name: vue-init-tool
description: 脚手架生产级 Vue3 + Vite + TypeScript 项目，含路由、Pinia、Axios 封装、环境变量等标准工程结构。
version: 1.0.0
integration_point: Phase 3 (Lucy 前端项目初始化，tech_stack.frontend 为 Vue3 时)
consumed_by: [Lucy]
standalone: true
---

# Vue3 项目初始化工具

## 技术栈
- Vue 3 + Vite + TypeScript
- Vue Router 4（History 模式）
- Pinia（状态管理）
- Axios（封装拦截器）
- Element Plus / uView（按需引入）
- ESLint + Prettier

## 生成目标

根据用户描述的项目类型（PC管理后台 / 移动端 H5 / Uniapp），生成以下标准目录结构：

```
src/
├── api/          # 按模块拆分的接口文件
├── assets/       # 静态资源
├── components/   # 公共组件
├── composables/  # useXXX Hooks
├── layouts/      # 布局组件
├── router/       # 路由配置
├── stores/       # Pinia stores
├── types/        # TypeScript 接口定义
├── utils/        # 工具函数（request.ts, format.ts 等）
└── views/        # 页面组件
```

## 必含配置

1. **Axios 封装** (`src/utils/request.ts`)
   - 请求拦截：自动注入 `Authorization: Bearer <token>`
   - 响应拦截：统一处理 `code !== 200` 的错误提示
   - 超时设置：默认 `10000ms`

2. **路由守卫** (`src/router/index.ts`)
   - `beforeEach`：未登录跳转 `/login`
   - 动态路由：支持从后端拉取菜单权限

3. **环境变量**
   - `.env.development`：`VITE_API_BASE_URL=http://localhost:8080`
   - `.env.production`：`VITE_API_BASE_URL=https://api.yourdomain.com`

4. **TypeScript 基础类型** (`src/types/common.ts`)
```ts
export interface ApiResult<T = unknown> {
  code: number
  data: T
  msg: string
  timestamp: number
}

export interface PageResult<T> {
  records: T[]
  total: number
  size: number
  current: number
}
```

## 执行方式
用户提供：项目名称、终端类型、UI 框架选择，即可生成完整初始化代码。
