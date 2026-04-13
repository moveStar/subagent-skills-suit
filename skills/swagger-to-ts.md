---
name: swagger-to-ts
description: 将 OpenAPI/Swagger 文档转换为 TypeScript 接口定义和 Axios 请求函数，实现前后端接口类型同步。
version: 1.0.0
integration_point: Phase 3 (Jack 产出 openapi.yaml → Lucy 生成 TS 类型)
consumed_by: [Lucy, Jack]
standalone: true
---

# Swagger 转 TypeScript 工具

## 输入参数
- **Swagger JSON/YAML**：{{swagger_content}}（粘贴内容或提供 URL）
- **输出目录**：`src/api/` + `src/types/`
- **请求库**：Axios（默认）/ Fetch

## 生成内容

### 1. TypeScript 接口定义 (`src/types/api.ts`)
```ts
// 根据 Swagger definitions/components 自动生成
export interface UserVO {
  id: number
  username: string
  phone: string
  email: string
  status: UserStatus
  createdAt: string
}

export interface UserCreateDTO {
  username: string
  password: string
  phone: string
  email?: string
}

export enum UserStatus {
  Inactive = 0,
  Active   = 1,
  Banned   = 2,
}
```

### 2. API 请求函数 (`src/api/user.ts`)
```ts
import request from '@/utils/request'
import type { UserVO, UserCreateDTO, PageResult, ApiResult } from '@/types/api'

/** 获取用户列表 */
export const getUserList = (params: {
  page: number
  size: number
  keyword?: string
}) => request.get<ApiResult<PageResult<UserVO>>>('/api/users', { params })

/** 创建用户 */
export const createUser = (data: UserCreateDTO) =>
  request.post<ApiResult<UserVO>>('/api/users', data)

/** 更新用户 */
export const updateUser = (id: number, data: Partial<UserCreateDTO>) =>
  request.put<ApiResult<UserVO>>(`/api/users/${id}`, data)

/** 删除用户（逻辑删除）*/
export const deleteUser = (id: number) =>
  request.delete<ApiResult<null>>(`/api/users/${id}`)
```

### 3. 转换规则
| Swagger 类型 | TypeScript 类型 |
|---|---|
| `integer` / `number` | `number` |
| `string` | `string` |
| `boolean` | `boolean` |
| `array` of T | `T[]` |
| `$ref` | 对应接口名 |
| `enum` | TypeScript `enum` 或联合类型 |

## 执行方式
粘贴 Swagger JSON 或描述接口结构，即可生成完整的 TS 类型文件和 API 请求模块。
