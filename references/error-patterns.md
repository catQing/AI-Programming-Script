# 错误处理与边界情况模式

在 `/model`（设计阶段）定义错误处理策略，在 `/implement`（实现阶段）按模式执行。错误处理策略是架构决策的一部分，不应该每个开发者（或每次 LLM 会话）随意发挥。

---

## 错误处理策略抉择

### 策略对比

| 策略 | 代表语言 | 优势 | 劣势 |
|------|---------|------|------|
| 异常 (Exceptions) | Java, Python, C# | 错误不能"忘记"处理 | 控制流不显式，性能开销 |
| Result 类型 | Rust, Go, TypeScript(effect) | 错误在类型签名中显式 | 需要传播，样板代码 |
| 错误码返回 | Go, C | 极简、性能好 | 容易"忘记检查"，错误信息少 |
| Callback/Event | Node.js(old) | 异步友好 | callback hell，已基本被 async/await 取代 |

**默认推荐：**
- Go → `(value, error)` 返回
- Rust → `Result<T, E>`
- TypeScript → 视项目规模：简单项目用异常，复杂项目用 Result 类型
- Python → 异常（Pythonic），但对关键函数用显式检查

---

## 常见场景的错误处理模板

### 1. 资源不存在

```
❌ 返回 null + 让调用方检查
✅ 返回明确的 NotFound 错误
```

```typescript
// ✅ 好的做法
async function getUser(id: string): Promise<User> {
  const user = await db.users.findById(id);
  if (!user) {
    throw new NotFoundError(`User ${id} not found`);
  }
  return user;
}
```

### 2. 外部调用失败

```
❌ 直接抛出原始错误（暴露实现细节）
✅ 包装为领域错误，记录原始错误作为 cause
```

```typescript
// ✅ 好的做法
try {
  const result = await paymentGateway.charge(amount);
  return result;
} catch (error) {
  throw new PaymentFailedError(
    `Payment failed: ${error.message}`,
    { cause: error }
  );
}
```

### 3. 输入验证失败

```
❌ 找到第一个错误就返回
✅ 收集所有验证错误，一次性返回
```

```typescript
// ✅ 好的做法
function validateEmail(email: string): ValidationError[] {
  const errors: ValidationError[] = [];
  if (!email) errors.push(new ValidationError("email", "required"));
  else if (!email.includes("@")) errors.push(new ValidationError("email", "invalid_format"));
  return errors;
}
```

### 4. 并发冲突

```
❌ 忽略冲突，后写覆盖先写
✅ 乐观锁 / 版本号检查
```

```sql
-- ✅ 好的做法：乐观锁
UPDATE orders
SET status = 'paid', version = version + 1
WHERE id = $1 AND version = $2;
-- 如果 affected_rows = 0，说明已被其他请求修改
```

---

## 错误边界定义

在 `/model` 阶段确定：

```markdown
## 错误处理层级

### Controller 层
- 职责：将领域错误转换为 HTTP 状态码
- 不产生新错误
- 不吞掉未预期的错误

### Service 层
- 职责：业务逻辑 + 抛领域错误
- 不处理 HTTP 概念（状态码、headers）
- 所有失败情况都有对应的领域错误类型

### Repository 层
- 职责：包装数据库错误为领域错误
- 不暴露底层驱动的错误类型
```

### 错误类型层次

```typescript
// 基础错误类型
class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500,
    public cause?: Error
  ) {
    super(message);
    this.name = this.constructor.name;
  }
}

// 领域错误
class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, "NOT_FOUND", 404);
  }
}

class ValidationError extends AppError {
  constructor(field: string, reason: string) {
    super(`${field}: ${reason}`, "VALIDATION_ERROR", 400);
  }
}

class UnauthorizedError extends AppError {
  constructor() {
    super("Authentication required", "UNAUTHORIZED", 401);
  }
}

class ConflictError extends AppError {
  constructor(message: string) {
    super(message, "CONFLICT", 409);
  }
}
```

---

## 边界情况清单

在实现每个任务时，自动检查以下边界：

| 边界 | 检查方式 | 常见遗漏 |
|------|---------|---------|
| 空值 | 任何可能为 null/undefined 的变量 | 数据库查询结果、可选参数、JSON 解析结果 |
| 空集合 | for 循环/列表操作前 | "空结果"是合法状态，不是错误 |
| 零值 | 除法、比较前 | 0 是合法值，不是 null |
| 字符串边界 | 截断、编码、注入 | 用户名的最大长度、SQL 注入、XSS |
| 数值边界 | 溢出、精度 | 金额用整数（分）而非浮点 |
| 时间 | 时区、夏令时、闰秒 | 存储 UTC，显示时转换为本地时区 |
| 重入/幂等 | 重复调用同一个操作 | 支付、创建、发送邮件 |
| 顺序 | 操作执行顺序是否重要 | 先删关联记录再删主记录 |

---

## 错误信息原则

1. **对开发者：** 足够具体，能定位问题（"User 123 not found in orders for date 2024-01-01"）
2. **对用户：** 不泄露实现细节（"订单查询失败，请稍后重试"而非"数据库连接超时"）
3. **对日志：** 结构化（JSON 格式，包含 traceId、userId、timestamp）
4. **错误链：** 保留 cause 链，不丢失原始错误的堆栈
