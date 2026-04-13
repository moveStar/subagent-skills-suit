 subagent-skills-suite/
  ├── ARCHITECTURE.md              # 总体架构设计（编排/冲突/版本/Schema/验证）
  │
  ├── roles/                       # 6 个角色定义（可作为 subAgent 的 system prompt）
  │   ├── director.md              # 编排层 — 调度/仲裁/回退/一致性校验
  │   ├── emma.md                  # 产品规划 — PRD/故事/排期/风险
  │   ├── ella.md                  # 设计师 — UI规范/Token/页面状态
  │   ├── jack.md                  # 后端 — 契约/建模/实现/测试
  │   ├── lucy.md                  # 前端 — 组件/联调/状态/性能
  │   └── kyle.md                  # 测试 — 计划/用例/缺陷/发布建议
  │
  └── skills/                      # 13 个工具 Skill
      ├── smart-start-proj.md      # Phase 0 — 项目启动
      ├── api-design-review.md     # Phase 3 — API 契约审查
      ├── unit-test.md             # Phase 3 — 单元/契约/场景测试
      ├── mock-data.md             # Phase 3 — Mock 数据生成
      ├── frontend-code-review.md  # Phase 4 — 前端代码审查
      ├── superdesign.md           # Phase 2 — 深度设计增强
      ├── swagger-to-ts.md         # Phase 3 — OpenAPI → TS 类型
      ├── vuln-scanner.md          # Phase 4 — 安全扫描
      ├── form-validator.md        # Phase 3 — 表单校验规则
      ├── vue-init-tool.md         # Phase 3 — Vue3 脚手架
      ├── react-next-starter.md    # Phase 3 — Next.js 脚手架
      ├── dashboard-builder.md     # Phase 2/3 — Dashboard 生成
      └── tailwind-palette.md      # Phase 2 — 色彩体系生成

  角色与 Skill 的调用关系：

  ┌──────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────┐
  │   角色   │                                              可调用的 Skills                                              │
  ├──────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Director │ smart-start-proj, api-design-review                                                                       │
  ├──────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Emma     │ （无，纯文档产出）                                                                                        │
  ├──────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Ella     │ superdesign, tailwind-palette, dashboard-builder                                                          │
  ├──────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Jack     │ unit-test                                                                                                 │
  ├──────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Lucy     │ mock-data, swagger-to-ts, form-validator, vue-init-tool, react-next-starter, dashboard-builder, unit-test │
  ├──────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Kyle     │ frontend-code-review, vuln-scanner                                                                        │
  └──────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────┘
