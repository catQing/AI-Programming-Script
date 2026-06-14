# 模块依赖分析与优化

在 /design 和 /plan-tasks 阶段，分析和记录模块间的依赖关系。良好的依赖结构是上下文恢复的支柱——依赖越清晰，后续 `/implement` 时需要加载的相关文件越少。

---

## 依赖健康度检查

### ✅ 健康的依赖

```
A → B → C
  ↘ D
```

- 单向无环（DAG）
- 高层依赖低层（如 handler → service → repository）
- 依赖的是接口/抽象，不是具体实现
- 每个模块的入度和出度可控（一般 ≤ 5）

### ❌ 不健康的依赖

```
A ⇄ B     (循环依赖)
A → B → C → D → E → F   (依赖链太长)
A → B, C, D, E, F, G    (God module 依赖一切)
```

---

## 依赖方向规则

### 分层架构的依赖铁律

```
┌────────────────────────────┐
│  handlers / controllers    │  ← 知道 services
│  (越具体，越容易变)          │
├────────────────────────────┤
│  services / usecases       │  ← 知道 repositories + models
├────────────────────────────┤
│  repositories / dal        │  ← 知道 models + DB
├────────────────────────────┤
│  models / domain           │  ← 不依赖任何项目代码（只依赖语言标准库）
└────────────────────────────┘
```

**铁律 1：** 箭头只能从上到下（或从左到右），不能反向。
**铁律 2：** models/domain 层是叶子节点——零项目依赖。
**铁律 3：** 如果两个模块互相需要，它们应该是同一个模块。

### 模块化单体的模块间规则

```
module A ──→ module B (通过 B 的 public API)
module A ──×→ module B 的内部实现
```

每个模块有一个明确的 public API 边界（如 `index.ts` 或 `__init__.py` 的 `__all__`）。

---

## 依赖分析在上下文管理中的应用

### 计算实现一个任务需要加载多少上下文

```
任务: 修改 orders/service.ts 的价格计算逻辑

需要加载:
├── specs/data-model.md               ← Order 实体的定义
├── specs/api-design.md                ← 价格相关的 API 契约
├── src/models/order.ts                ← Order 类型定义（如 data-model 不够细）
├── src/services/orders/service.ts     ← 要修改的文件
├── src/services/orders/__tests__/     ← 相关测试
└── (不需要) src/handlers/auth/        ← 与价格计算无关
```

**原则：** 实现任务时只加载依赖链上相关的东西，不相关的模块不看。

### 依赖图即加载图

好的依赖结构让 `/implement` 阶段只需要加载 2-4 个文件就能开始工作。坏的依赖结构（God module、循环依赖）意味着不得不加载整个项目。

---

## 依赖记录模板

在 `specs/architecture.md` 中，用以下格式记录关键依赖：

```markdown
## 模块依赖

| 模块 | 依赖 | 接口 | 被依赖 |
|------|------|------|--------|
| auth | models.User, db | login(), validateToken() | handlers, middleware |
| billing | models.User, models.Order, auth | createInvoice(), processPayment() | handlers |
| models | (无) | User, Order, Invoice 类型定义 | 所有模块 |
```

---

## 依赖优化策略

| 问题 | 检测方式 | 解法 |
|------|---------|------|
| 循环依赖 | 画依赖图找环 A↔B | 提取共同依赖 C，或接口反转 |
| 依赖链过长 | A→B→C→D→E | 检查中间模块是否真的需要独立存在 |
| God module | 入度 > 8 | 拆分职责 |
| 散弹式修改 | 改一个概念要改 5+ 个模块 | 概念可能放错了模块 |
| 不稳定的依赖 | models 依赖了 framework | 反转——models 应该零依赖 |

---

## 依赖图作为上下文地图

当 LLM 上下文被清空，新会话应该能从依赖图快速判断：

1. **这个文件动了会波及什么？** → 看"被依赖"列
2. **改这个功能需要读什么？** → 看"依赖"列
3. **当前任务在哪个模块？** → 找到模块，加载它的邻居

一个好的依赖图让上下文恢复从"重读 20 个文件"变成"读 1 个图 + 3 个目标文件"。
