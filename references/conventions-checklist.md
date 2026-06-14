# 代码规范检查清单

在 `/validate` 阶段，对代码进行规范层面的自动化检查。本清单覆盖通用规范，具体语言/框架规范在项目 `references/conventions.md` 中补充。

---

## 文件组织

- [ ] 源文件放在 `src/` 下，测试文件与源文件对应
- [ ] 单个文件 ≤ 300 行（超过则考虑拆分）
- [ ] 文件命名：kebab-case（JS/TS/Python）、snake_case（Python 另说）、PascalCase（C#）
- [ ] 目录命名：kebab-case，表示业务领域而非技术层
- [ ] 无死文件（未被 import、未被引用）

---

## 命名

### 通用规则

- [ ] 表意：`userRepository` 不是 `ur`，`handleLogin` 不是 `hl`
- [ ] 一致性：同一概念只用一种命名（`getUser` 或 `fetchUser`，选一个）
- [ ] 无歧义：`data`、`info`、`result`、`tmp` 不用（除非确实是临时变量）
- [ ] 布尔值用 `is`/`has`/`can` 前缀：`isActive`、`hasPermission`、`canEdit`
- [ ] 集合用复数：`users` 不是 `userList`

### 各语言惯例

| 语言 | 变量 | 函数 | 类/接口 | 常量 |
|------|------|------|---------|------|
| TypeScript/JavaScript | camelCase | camelCase | PascalCase | UPPER_SNAKE |
| Python | snake_case | snake_case | PascalCase | UPPER_SNAKE |
| Go | camelCase / CamelCase | CamelCase | CamelCase | CamelCase |
| Rust | snake_case | snake_case | PascalCase | UPPER_SNAKE |
| Java/C# | camelCase | camelCase | PascalCase | UPPER_SNAKE |

---

## 函数

- [ ] 单一职责：一个函数只做一件事
- [ ] 参数数量 ≤ 4（超过则用对象/struct 包装）
- [ ] 无副作用标识：纯函数和无纯函数在命名上可区分
- [ ] 布尔参数考虑用枚举替代：`setVisible(true)` → `show()` / `hide()`

---

## 导入

- [ ] 分组顺序：标准库 → 第三方 → 内部模块（每组间空行）
- [ ] 无未使用的导入
- [ ] 避免 import *（除非确实需要）
- [ ] 避免循环导入

```
// 好的分组示例
import fs from "node:fs";
import path from "node:path";

import express from "express";
import zod from "zod";

import { UserService } from "../services/user";
import { authMiddleware } from "../middleware/auth";
```

---

## 注释

- [ ] 注释解释"为什么"，不解释"是什么"
- [ ] 公共函数有文档注释（JSDoc / docstring）
- [ ] 无注释掉的代码（用 Git 历史追溯，不留在代码里）
- [ ] TODO 注释有负责人和日期：`// TODO(@alice 2025-06): 处理分页`

---

## 错误处理

- [ ] 不吞掉错误（`catch {}` 至少记录日志）
- [ ] 错误信息包含上下文（哪个资源、什么操作、什么输入）
- [ ] 错误类型在项目中一致性使用（异常 vs Result vs error 返回）

---

## 测试

- [ ] 测试文件与源文件放在一起或对应的 `__tests__` 目录
- [ ] 测试命名：`describe('UserService')` + `it('creates a user with valid email')`
- [ ] 一个测试测一件事
- [ ] 无跳过/标记为 skip 的测试（除非有明确理由并注释）

---

## 安全

- [ ] 无硬编码密钥/密码/Token
- [ ] SQL 查询使用参数化（不拼接字符串）
- [ ] 用户输入在展示前转义（XSS 防护）
- [ ] 敏感操作有认证/授权检查

---

## 性能

- [ ] 无 N+1 查询
- [ ] 大循环内无数据库/网络调用
- [ ] 合适的地方使用缓存
- [ ] 避免在构造函数/初始化时做 I/O

---

## 规范执行

### 自动检查工具

| 语言 | Lint | Formatter | 类型检查 |
|------|------|-----------|---------|
| TypeScript/JS | ESLint | Prettier | tsc --noEmit |
| Python | ruff / pylint | ruff / black | mypy / pyright |
| Go | golangci-lint | gofmt | 内置 |
| Rust | clippy | rustfmt | 内置 |
| Java | checkstyle | spotless | 内置 |

### 设置建议

在项目初始化时（`/init` 阶段），配置 lint + format 工具作为保存时自动执行。这是减少 `/validate` 发现问题的最高杠杆动作。
