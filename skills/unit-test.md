---
name: unit-test
description: 单元测试生成 — 基于代码和 openapi.yaml 契约生成后端/前端单元测试和接口测试，作为 Phase 3 实现阶段的质量保障。
version: 1.0.0
integration_point: Phase 3 (Jack/Lucy 实现阶段)
consumed_by: [Jack, Lucy]
---

# 单元测试生成

## 定位

本 Skill 在 Phase 3 实现阶段被 Jack（后端）和 Lucy（前端）调用，基于实际代码和 API 契约自动生成测试代码。

## 触发时机

```
Jack/Lucy 完成功能代码编写
         │
         ▼
  ┌──────────────┐
  │  unit-test   │  ◄── 本 Skill
  └──────┬───────┘
         │
         ▼
  测试代码 + 执行结果
         │
         ├─ 全部通过 → 标记该模块 done
         └─ 有失败 → 修复代码后重新生成/执行
```

## 输入

- **目标代码**：需要测试的函数、类或模块
- **API 契约**：`openapi.yaml`（用于接口测试的预期校验）
- **测试框架**：自动匹配技术栈
  - Java → JUnit 5 + Mockito
  - Python → pytest + unittest.mock
  - TypeScript → Vitest + MSW
- **Mock 策略**：是否 Mock 外部依赖（数据库、HTTP、消息队列）

## 测试分层

### Layer 1: 单元测试（Unit）

测试单个函数/方法的输入输出，Mock 所有外部依赖。

**覆盖要求：**
- 正常路径（Happy Path）
- 边界条件（空值、零值、最大/最小值、特殊字符）
- 异常路径（资源不存在、权限不足、重复操作、格式错误）

**后端示例（Java + JUnit 5）：**

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock private OrderRepository orderRepo;
    @Mock private UserRepository userRepo;
    @InjectMocks private OrderService orderService;

    @Test
    void createOrder_success() {
        when(userRepo.findById(1L)).thenReturn(Optional.of(mockUser()));
        when(orderRepo.save(any())).thenReturn(mockOrder());

        OrderVO result = orderService.createOrder(buildDTO());

        assertNotNull(result.getId());
        assertEquals(OrderStatus.PENDING, result.getStatus());
        verify(orderRepo).save(any());
    }

    @Test
    void createOrder_userNotFound_throwsException() {
        when(userRepo.findById(anyLong())).thenReturn(Optional.empty());

        assertThrows(BusinessException.class,
            () -> orderService.createOrder(buildDTO()));
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {"   ", "\t"})
    void createOrder_invalidProductName_throwsValidation(String name) {
        OrderCreateDTO dto = buildDTO();
        dto.setProductName(name);

        assertThrows(ValidationException.class,
            () -> orderService.createOrder(dto));
    }
}
```

**前端示例（TypeScript + Vitest）：**

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { useOrderStore } from '@/stores/order'
import { createPinia, setActivePinia } from 'pinia'

describe('useOrderStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    vi.clearAllMocks()
  })

  it('should fetch order list and update state', async () => {
    const store = useOrderStore()
    vi.spyOn(api, 'getOrderList').mockResolvedValue({
      code: 200,
      data: { records: [mockOrder()], total: 1, current: 1, size: 10 },
      msg: 'success'
    })

    await store.fetchOrders({ page: 1, size: 10 })

    expect(store.orders).toHaveLength(1)
    expect(store.total).toBe(1)
  })

  it('should handle API error gracefully', async () => {
    const store = useOrderStore()
    vi.spyOn(api, 'getOrderList').mockRejectedValue(new Error('Network Error'))

    await store.fetchOrders({ page: 1, size: 10 })

    expect(store.orders).toHaveLength(0)
    expect(store.error).toBe('Network Error')
  })
})
```

### Layer 2: 接口契约测试（Contract）

验证实际 API 响应是否符合 `openapi.yaml` 定义。

```python
# Python + pytest 示例
import pytest
import jsonschema

class TestUserAPI:
    """验证 /api/users 接口是否符合 openapi.yaml 契约"""

    def test_list_users_response_matches_schema(self, client, openapi_spec):
        response = client.get("/api/users?page=1&size=10")
        assert response.status_code == 200

        schema = openapi_spec["paths"]["/api/users"]["get"] \
            ["responses"]["200"]["content"]["application/json"]["schema"]
        jsonschema.validate(response.json(), schema)

    def test_create_user_validates_required_fields(self, client):
        response = client.post("/api/users", json={})
        assert response.status_code == 422

        body = response.json()
        assert body["code"] != 200
        assert "message" in body

    def test_error_response_matches_schema(self, client, openapi_spec):
        response = client.get("/api/users/999999")
        assert response.status_code == 404

        error_schema = openapi_spec["components"]["schemas"]["ErrorResponse"]
        jsonschema.validate(response.json(), error_schema)
```

### Layer 3: 业务场景测试（Scenario）

覆盖用户故事验收条件中的完整业务流程。

```typescript
// Vitest + MSW 示例
describe('US-003: 用户可以创建并支付订单', () => {
  it('AC-003-1: 选择商品后创建订单，状态为待支付', async () => {
    const order = await createOrder({ productId: 1, quantity: 2 })
    expect(order.status).toBe('PENDING')
    expect(order.totalAmount).toBe(199.8)
  })

  it('AC-003-2: 支付成功后订单状态变为已支付', async () => {
    const order = await createOrder({ productId: 1, quantity: 1 })
    const paid = await payOrder(order.id, { method: 'wechat' })
    expect(paid.status).toBe('PAID')
  })

  it('AC-003-3: 超过30分钟未支付自动取消', async () => {
    const order = await createOrder({ productId: 1, quantity: 1 })
    vi.advanceTimersByTime(30 * 60 * 1000)
    const expired = await getOrder(order.id)
    expect(expired.status).toBe('CANCELLED')
  })
})
```

## 输出格式

生成测试代码后，同时输出测试报告摘要：

```json
{
  "module": "OrderService",
  "framework": "JUnit 5",
  "test_count": 12,
  "coverage": {
    "happy_path": 4,
    "boundary": 3,
    "exception": 3,
    "contract": 2
  },
  "story_mapping": {
    "US-003": ["createOrder_success", "payOrder_success", "orderAutoCancel"],
    "US-004": ["cancelOrder_byUser", "cancelOrder_afterShipped_rejected"]
  }
}
```

## 质量检查

生成前自检：
- [ ] 每个公开方法至少有 1 个正常路径 + 1 个异常路径测试
- [ ] 参数化测试覆盖边界值（null、空字符串、极值）
- [ ] Mock 仅 Mock 外部依赖，不 Mock 被测对象本身的方法
- [ ] 测试方法名清晰表达意图（`method_scenario_expected`）
- [ ] 契约测试引用的 schema 与当前 openapi.yaml 版本一致
- [ ] 核心 Service 层覆盖率目标 > 80%
