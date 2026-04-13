---
name: form-validator
description: 为 Vue3/React 表单生成完整校验规则集，支持必填、正则、长度、异步校验，输出 Element Plus / Ant Design 的 rules 配置。
version: 1.0.0
integration_point: Phase 3 (Lucy 前端实现，表单类页面)
consumed_by: [Lucy]
standalone: true
---

# 表单校验规则生成器

## 输入参数
- **表单字段列表**：{{fields}}（字段名、类型、是否必填、约束条件）
- **UI 框架**：Element Plus / Ant Design / uView
- **语言**：中文提示 / 英文提示

## 生成内容

### 1. Vue3 + Element Plus 校验规则
```ts
import type { FormRules } from 'element-plus'

export const loginRules: FormRules = {
  phone: [
    { required: true, message: '请输入手机号', trigger: 'blur' },
    { pattern: /^1[3-9]\d{9}$/, message: '手机号格式不正确', trigger: 'blur' },
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 8, max: 20, message: '密码长度为 8-20 位', trigger: 'blur' },
    { pattern: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/, message: '须包含大小写字母和数字', trigger: 'blur' },
  ],
  email: [
    { required: false },
    { type: 'email', message: '邮箱格式不正确', trigger: 'blur' },
  ],
}
```

### 2. 异步远程校验（用户名唯一性）
```ts
const validateUsername = async (_rule: unknown, value: string) => {
  if (!value) throw new Error('请输入用户名')
  const { data } = await checkUsernameExists(value)
  if (data.exists) throw new Error('该用户名已被占用')
}

export const registerRules: FormRules = {
  username: [{ validator: validateUsername, trigger: 'blur' }],
}
```

### 3. 通用校验工具函数
```ts
// src/utils/validators.ts
export const isPhone  = (v: string) => /^1[3-9]\d{9}$/.test(v)
export const isEmail  = (v: string) => /^[\w.-]+@[\w.-]+\.\w+$/.test(v)
export const isIdCard = (v: string) => /(^\d{15}$)|(^\d{18}$)|(^\d{17}(\d|X|x)$)/.test(v)
export const isUrl    = (v: string) => /^https?:\/\/.+/.test(v)
```

## 支持的校验类型
| 类型 | 说明 |
|------|------|
| required | 必填项 |
| pattern | 正则（手机、邮箱、身份证、URL）|
| min/max | 字符串长度 / 数值范围 |
| type | email / url / number / integer |
| validator | 自定义异步校验函数 |

## 执行方式
描述表单字段及其约束，即可获得可直接粘贴的校验规则代码。
