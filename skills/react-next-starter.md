---
name: react-next-starter
description: 脚手架生产级 Next.js 14 + TypeScript + Tailwind CSS 项目，含 App Router、认证、API 路由等工程结构。
version: 1.0.0
integration_point: Phase 3 (Lucy 前端项目初始化，tech_stack.frontend 为 React 时)
consumed_by: [Lucy]
standalone: true
---

# React / Next.js 项目初始化工具

## 技术栈
- Next.js 14（App Router）
- TypeScript
- Tailwind CSS
- ShadcnUI / Ant Design
- Zustand（状态管理）
- Axios / fetch 封装
- ESLint + Prettier

## 生成目标

根据用户需求（落地页 / 管理后台 / 全栈应用），生成标准目录结构：

```
src/
├── app/              # Next.js App Router 页面
│   ├── (auth)/       # 认证相关路由组
│   ├── (dashboard)/  # 后台路由组
│   ├── api/          # API Routes
│   └── layout.tsx    # 根布局
├── components/
│   ├── ui/           # ShadcnUI 基础组件
│   └── business/     # 业务组件
├── hooks/            # 自定义 Hooks
├── lib/              # 工具库（request.ts, utils.ts）
├── stores/           # Zustand stores
└── types/            # TypeScript 接口定义
```

## 必含配置

1. **请求封装** (`src/lib/request.ts`)
   - 统一 `baseURL`、`headers`、错误处理
   - 支持 Token 自动刷新

2. **统一响应类型** (`src/types/api.ts`)
```ts
export interface ApiResponse<T = unknown> {
  code: number
  data: T
  msg: string
  timestamp: number
}
```

3. **环境变量**
   - `.env.local`：`NEXT_PUBLIC_API_BASE_URL=http://localhost:8080`

4. **中间件** (`middleware.ts`)
   - 路由鉴权：未登录自动跳转 `/login`

## 执行方式
用户提供：项目名称、功能类型、是否需要后端 API Routes，即可生成完整初始化代码。
