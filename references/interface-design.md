# API / 接口设计原则

在 `/model` 阶段，为项目设计 API 契约（REST、gRPC、GraphQL 或内部模块接口）。接口是模块之间的"合同"——它定义了模块间能说什么、不能说什么。

---

## 接口设计的核心原则

### 1. 接口先行

先定义接口，再实现。接口是调用方视角的设计——"调用方希望怎么用？"而不是"实现方方便怎么写？"

```
✅ 设计顺序: Contract → Tests → Implementation
❌ 设计顺序: Implementation → 发现需要接口 → 临时加
```

### 2. 最小暴露

Public interface 只暴露调用方真正需要的。内部细节、辅助函数、中间类型都不要暴露。

```typescript
// ❌ 暴露太多
export class UserService {
  public db: Database;              // 实现细节
  public validateEmail(e: string);  // 内部辅助
  public createUser(dto: any);      // any 太弱
}

// ✅ 最小暴露
export class UserService {
  createUser(dto: CreateUserDTO): Promise<User>;
  findById(id: string): Promise<User | null>;
}
```

### 3. 返回型先于异常型

接口的返回类型应该描述所有可能的结果，而不是把错误藏在异常里（适用于 Go/Rust/函数式风格）。

```typescript
// ✅ 调用方被迫处理所有情况
type CreateUserResult =
  | { ok: true; user: User }
  | { ok: false; error: ValidationError | DuplicateError };

// ❌ 调用方可能忘记 catch
async function createUser(dto): Promise<User>
```

### 4. 不可逆——接口变更比新增更昂贵

一旦发布并被调用，修改接口的成本远高于新增。设计时多花 5 分钟，减少未来 5 小时的破坏性修改。

---

## REST API 设计速查

### URL 设计

```
✅ GET    /users              # 列表
✅ GET    /users/:id          # 单个
✅ POST   /users              # 创建
✅ PUT    /users/:id          # 完整更新
✅ PATCH  /users/:id          # 部分更新
✅ DELETE /users/:id          # 删除
✅ GET    /users/:id/orders   # 子资源

❌ GET    /getUsers           # 动词
❌ POST   /users/create       # 动词+集合混用
❌ GET    /users?id=123       # 用查询参数传 ID
```

### 响应格式

```json
// 成功
{
  "data": { "id": "1", "name": "Alice" },
  "meta": { "requestId": "abc-123" }
}

// 列表
{
  "data": [{ "id": "1" }, { "id": "2" }],
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 150,
    "requestId": "abc-123"
  }
}

// 错误
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      { "field": "email", "reason": "invalid_format" }
    ],
    "requestId": "abc-123"
  }
}
```

### 状态码使用

| 场景 | 状态码 |
|------|--------|
| 创建成功 | 201 Created（返回 Location header） |
| 查询成功 | 200 OK |
| 更新成功 | 200 OK |
| 删除成功 | 204 No Content |
| 参数错误 | 400 Bad Request |
| 未认证 | 401 Unauthorized |
| 已认证但无权限 | 403 Forbidden |
| 资源不存在 | 404 Not Found |
| 冲突 | 409 Conflict |
| 服务器错误 | 500 Internal Server Error |

---

## 内部模块接口设计

### Go 风格

```go
// Repository interface (定义在 service 层)
type UserRepository interface {
    FindByID(ctx context.Context, id string) (*User, error)
    Create(ctx context.Context, user *User) error
}

// Service 依赖 interface，不依赖具体实现
type UserService struct {
    repo UserRepository
}
```

### TypeScript 风格

```typescript
// 接口定义（放在 shared 或 domain 层）
interface IUserRepository {
  findById(id: string): Promise<User | null>;
  create(user: CreateUserDTO): Promise<User>;
}

// Service 通过构造函数接收接口
class UserService {
  constructor(private userRepo: IUserRepository) {}
}
```

### Python 风格（Protocol）

```python
from typing import Protocol

class UserRepository(Protocol):
    async def find_by_id(self, id: str) -> User | None: ...
    async def create(self, user: User) -> User: ...

class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo
```

---

## 接口版本管理

### 何时需要新版本

- 删除或重命名字段
- 改变字段类型
- 改变接口语义（同一个调用现在做不同的事）

### 何时不需要

- 新增可选字段（向后兼容）
- 新增端点
- 响应中新增字段（调用方可以选择忽略）

### 版本策略

```markdown
// URL 版本（最简单）
/api/v1/users
/api/v2/users

// Header 版本
Accept: application/vnd.api+json;version=1

// 不版本，保兼容（推荐）
// 只增不改，旧字段加 @deprecated
```

**默认推荐：** 开始时不做版本管理（v1 直接写在 URL）。等到真正需要 v2 时再做。

---

## 接口文档格式

在 `specs/api-design.md` 中，每个接口记录：

```markdown
### POST /api/users/register

**用途：** 用户注册

**请求：**
```json
{
  "email": "string (required, valid email)",
  "password": "string (required, min 8 chars)",
  "name": "string (optional)"
}
```

**成功响应 (201):**
```json
{
  "data": {
    "id": "uuid",
    "email": "string",
    "name": "string",
    "createdAt": "ISO8601"
  },
  "meta": {}
}
```

**错误：**
- 400: 邮箱格式无效或密码太短
- 409: 邮箱已被注册
```
