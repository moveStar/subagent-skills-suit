---
name: vuln-scanner
description: 针对 Web 应用源代码或接口进行 OWASP Top 10 安全自检，输出风险评级和修复建议。仅限授权安全测试和代码审计。
version: 1.0.0
integration_point: Phase 4 (Kyle 验证阶段，安全维度检查)
consumed_by: [Kyle]
standalone: true
---

# Web 应用安全漏洞扫描助手

> **使用声明**：本工具仅限于授权的安全测试、CTF 竞赛、代码审计和防御性安全研究。严禁用于未经授权的系统。

## 输入参数
- **检查目标**：{{target}}（代码片段 / API 接口定义 / 项目结构描述）
- **检查范围**：{{scope}}（全量 OWASP Top 10 / 指定漏洞类型）
- **技术栈**：{{stack}}（如：Spring Boot / Express / Django）

## 检查项清单（OWASP Top 10 2021）

### A01 - 访问控制失效 (Broken Access Control)
- [ ] 越权访问：查询接口是否校验资源归属（`WHERE id=? AND user_id=?`）
- [ ] 未鉴权端点：是否存在缺失 `@PreAuthorize` / 中间件的接口
- [ ] IDOR：对象 ID 是否可被枚举替换

### A02 - 加密失败 (Cryptographic Failures)
- [ ] 明文传输：敏感数据是否强制 HTTPS
- [ ] 弱哈希：密码是否使用 `MD5`/`SHA1`（应用 `BCrypt`）
- [ ] 硬编码密钥：代码中是否存在 `password=`/`secret=` 明文

### A03 - 注入 (Injection)
- [ ] SQL 注入：是否使用参数化查询 / ORM，禁止字符串拼接
- [ ] XSS：用户输入是否经过 HTML 转义后输出
- [ ] 命令注入：是否有 `exec()` / `Runtime.getRuntime().exec()` 接收用户输入

### A04 - 不安全设计 (Insecure Design)
- [ ] 业务逻辑：支付金额是否由前端传入未校验
- [ ] 限速机制：登录/短信接口是否有频率限制

### A05 - 安全配置错误 (Security Misconfiguration)
- [ ] 默认凭证：是否修改了框架/数据库默认密码
- [ ] 错误信息：生产环境是否暴露堆栈信息
- [ ] CORS：是否配置了 `Access-Control-Allow-Origin: *`

### A07 - 认证失败 (Identification and Authentication Failures)
- [ ] Token 强度：JWT Secret 是否足够复杂（≥ 256bit）
- [ ] 会话固定：登录后是否重新生成 Session ID
- [ ] 暴力破解：登录失败是否有锁定机制

### A09 - 安全日志不足 (Security Logging Failures)
- [ ] 关键操作（登录、权限变更、数据删除）是否有审计日志
- [ ] 日志是否包含足够上下文（用户ID、IP、时间戳）

## 输出报告格式

```
## 安全扫描报告

### 风险汇总
| 风险等级 | 数量 |
|----------|------|
| 高危 (High)   | X |
| 中危 (Medium) | X |
| 低危 (Low)    | X |

### 详细发现

#### [高危] SQL 注入风险
- **位置**：UserMapper.java:45
- **问题**：字符串拼接构造 SQL
- **证据**：`"SELECT * FROM user WHERE name='" + name + "'"`
- **修复**：使用 MyBatis `#{}` 参数绑定

#### [中危] 越权访问
- **位置**：OrderController.java:89
- **问题**：getOrder 接口未校验订单归属
- **修复**：添加 `WHERE id=? AND user_id=#{currentUserId}` 过滤
```

## 执行方式
提供代码片段或接口描述，指定检查范围，即可获得风险评级和具体修复建议。
