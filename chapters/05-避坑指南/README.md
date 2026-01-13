# 第五章：避坑指南 —— 新手与老手的生死线

> 知道如何用工具很重要，但知道如何避开陷阱更重要。

---

## 5.1 幻觉陷阱：如何识别 AI 编造的 API？

### 什么是"幻觉"（Hallucination）？

AI 可能会"编造"一些不存在的 API、方法或功能。这是因为 AI 基于训练数据生成代码，如果训练数据中没有最新的 API，或者上下文不足，AI 可能会"创造"一些看似合理但实际上不存在的东西。

### 常见幻觉场景

#### 场景 1：API 方法不存在

**AI 生成的代码：**
```typescript
const result = await prisma.user.findByEmail('user@example.com');
```

**问题：** Prisma 没有 `findByEmail` 方法，应该用 `findUnique({ where: { email } })`

**如何识别：**
- ✅ 查看官方文档确认方法是否存在
- ✅ 使用 TypeScript 类型检查（如果方法不存在，会有类型错误）
- ✅ 运行代码测试（最简单直接的方法）

#### 场景 2：参数格式错误

**AI 生成的代码：**
```typescript
await fetch('/api/users', {
  method: 'POST',
  body: userData,  // 错误：应该是 JSON.stringify(userData)
  headers: {
    'Content-Type': 'application/json'
  }
});
```

**问题：** `body` 需要是字符串，不是对象

**如何识别：**
- ✅ 查看 API 文档
- ✅ 运行代码看错误信息
- ✅ 对比类似的代码实现

#### 场景 3：库版本不匹配

**AI 生成的代码（使用了新版本的 API）：**
```typescript
// React 18+ 的 API
const data = use(fetchUserData());
```

**问题：** 如果你的项目使用 React 17，这个 API 不存在

**如何识别：**
- ✅ 检查 `package.json` 中的版本
- ✅ 查看库的更新日志
- ✅ 使用 TypeScript 类型检查

### 防御策略

#### 策略 1：始终验证 API 存在性

**我的实践：**
```
1. AI 生成代码后，先不运行
2. 快速查阅官方文档（5 分钟）
3. 确认 API 是否存在，参数是否正确
4. 再运行代码
```

**时间成本：** 5 分钟  
**收益：** 避免 30 分钟的调试时间

#### 策略 2：使用 TypeScript 严格模式

TypeScript 的类型检查可以帮你发现很多 API 错误：

```typescript
// TypeScript 会报错：Property 'findByEmail' does not exist
const user = await prisma.user.findByEmail('...');
```

**配置 `tsconfig.json`：**
```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true
  }
}
```

#### 策略 3：小步验证

不要等所有代码都写完了再测试，而是：
1. AI 生成一个函数 → 立即测试
2. AI 生成一个模块 → 立即测试
3. 集成多个模块 → 测试

这样可以尽早发现幻觉问题。

#### 策略 4：使用文档索引

在 Cursor 中配置文档索引（参考第二章），让 AI 能够访问最新的 API 文档，减少幻觉。

---

## 5.2 安全隐患：AI 写的代码的安全漏洞

### 常见安全漏洞

#### 漏洞 1：SQL 注入

**AI 可能生成的危险代码：**
```typescript
const query = `SELECT * FROM users WHERE email = '${email}'`;
const result = await db.query(query);
```

**问题：** 直接拼接用户输入，存在 SQL 注入风险

**正确做法：**
```typescript
// 使用参数化查询
const result = await db.query('SELECT * FROM users WHERE email = $1', [email]);

// 或使用 ORM（Prisma 自动处理）
const result = await prisma.user.findUnique({ where: { email } });
```

**审查清单：**
- ✅ 所有数据库查询都使用参数化查询或 ORM
- ✅ 不要使用字符串拼接构建 SQL
- ✅ 使用 TypeScript 类型检查，避免隐式 any

#### 漏洞 2：硬编码密钥

**AI 可能生成的代码：**
```typescript
const apiKey = 'sk-1234567890abcdef';
const jwtSecret = 'my-secret-key';
```

**问题：** 密钥硬编码在代码中，可能泄露

**正确做法：**
```typescript
// 使用环境变量
const apiKey = process.env.API_KEY;
if (!apiKey) {
  throw new Error('API_KEY is not set');
}

const jwtSecret = process.env.JWT_SECRET;
```

**审查清单：**
- ✅ 所有敏感信息（密钥、密码、Token）使用环境变量
- ✅ 在 `.cursorrules` 中明确禁止硬编码
- ✅ 使用 `dotenv` 或类似工具管理环境变量
- ✅ `.env` 文件加入 `.gitignore`

#### 漏洞 3：XSS 攻击

**AI 可能生成的代码（前端）：**
```typescript
<div dangerouslySetInnerHTML={{ __html: userInput }} />
```

**问题：** 直接渲染用户输入，存在 XSS 风险

**正确做法：**
```typescript
// 使用 React 默认的转义
<div>{userInput}</div>

// 或使用专门的库进行清理
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

#### 漏洞 4：权限验证缺失

**AI 可能生成的代码：**
```typescript
router.delete('/api/users/:id', async (req, res) => {
  await prisma.user.delete({ where: { id: req.params.id } });
  res.json({ success: true });
});
```

**问题：** 任何人都可以删除用户，没有权限验证

**正确做法：**
```typescript
router.delete('/api/users/:id', authenticate, authorize('admin'), async (req, res) => {
  // 验证权限
  if (req.user.role !== 'admin') {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  await prisma.user.delete({ where: { id: req.params.id } });
  res.json({ success: true });
});
```

### 安全审查清单

每次 AI 生成代码后，检查以下项目：

- [ ] **输入验证**：所有用户输入都经过验证和清理
- [ ] **参数化查询**：数据库查询使用参数化，不使用字符串拼接
- [ ] **环境变量**：敏感信息使用环境变量，不硬编码
- [ ] **权限验证**：所有需要权限的操作都有验证
- [ ] **HTTPS**：生产环境使用 HTTPS
- [ ] **CORS**：正确配置 CORS，不允许任意来源
- [ ] **Rate Limiting**：API 接口有速率限制
- [ ] **错误处理**：错误信息不泄露敏感信息（如数据库结构）

### 我的安全审查流程

1. **第一遍：快速扫描**
   - 搜索关键词：`process.env`、`SQL`、`eval`、`dangerouslySetInnerHTML`
   - 检查是否有明显的安全问题

2. **第二遍：逻辑审查**
   - 每个用户输入点：是否有验证？
   - 每个数据库操作：是否参数化？
   - 每个权限操作：是否有验证？

3. **第三遍：工具辅助**
   - 使用 ESLint 安全插件
   - 使用静态代码分析工具
   - 运行安全测试

**时间成本：** 5-10 分钟  
**收益：** 避免安全漏洞带来的巨大损失

---

## 5.3 屎山防御：如何防止 AI 生成难以维护的代码？

### 什么是"屎山"？

"屎山"（Code Smell）指的是虽然能运行，但难以理解、难以维护的代码。AI 如果缺乏约束，可能会生成：
- 超长的函数
- 混乱的代码结构
- 重复的代码
- 缺乏注释
- 命名不规范

### 常见问题

#### 问题 1：函数过长

**AI 可能生成的代码：**
```typescript
async function processOrder(orderData: any) {
  // 验证订单
  if (!orderData.items || orderData.items.length === 0) {
    throw new Error('订单项为空');
  }
  // ... 50 行验证逻辑 ...
  
  // 计算价格
  let total = 0;
  for (const item of orderData.items) {
    // ... 30 行计算逻辑 ...
  }
  
  // 检查库存
  // ... 40 行库存检查逻辑 ...
  
  // 创建订单
  // ... 30 行创建逻辑 ...
  
  // 发送通知
  // ... 20 行通知逻辑 ...
  
  return order;
}
```

**问题：** 一个函数 170 行，难以理解和维护

**解决方案：** 在 `.cursorrules` 中明确要求
```
- 单个函数不超过 50 行
- 复杂逻辑拆分为多个函数
- 每个函数只做一件事
```

**修复后的代码：**
```typescript
async function processOrder(orderData: OrderData) {
  validateOrder(orderData);
  const total = calculateTotal(orderData.items);
  await checkInventory(orderData.items);
  const order = await createOrder(orderData, total);
  await sendNotification(order);
  return order;
}
```

#### 问题 2：缺乏模块化

**AI 可能生成的代码：**
```typescript
// 所有代码在一个文件里：app.ts（500 行）
// 包含：路由、业务逻辑、数据库操作、工具函数...
```

**问题：** 一个文件包含所有功能，难以维护

**解决方案：**
```
- 按功能模块拆分文件
- 每个文件不超过 200 行
- 使用清晰的目录结构
```

**推荐结构：**
```
src/
├── routes/          # 路由定义
├── services/        # 业务逻辑
├── models/          # 数据模型
├── utils/           # 工具函数
└── types/           # 类型定义
```

#### 问题 3：命名不规范

**AI 可能生成的代码：**
```typescript
function doStuff(data: any) {
  const temp = process(data);
  const result = calc(temp);
  return result;
}
```

**问题：** 命名不清晰，不知道函数做什么

**解决方案：** 在 `.cursorrules` 中要求
```
- 函数名使用动词开头（validate、calculate、create）
- 变量名要有意义，避免 temp、data、result 等通用名称
- 布尔变量使用 is/has/should 前缀
```

#### 问题 4：缺乏类型定义

**AI 可能生成的代码：**
```typescript
function processUser(user: any, config: any): any {
  // ...
}
```

**问题：** 使用 `any`，失去 TypeScript 的类型安全

**解决方案：**
```
- 禁止使用 any 类型
- 所有函数参数和返回值都要有类型定义
- 使用接口定义复杂对象
```

### 防御策略

#### 策略 1：严格的 `.cursorrules`

在 `.cursorrules` 中明确代码规范：
```
# 代码质量要求
- 单个函数不超过 50 行
- 单个文件不超过 200 行
- 禁止使用 any 类型
- 必须添加 JSDoc 注释
- 使用有意义的命名
- 遵循 SOLID 原则
```

#### 策略 2：代码审查清单

每次 AI 生成代码后，检查：
- [ ] 函数长度是否合理（< 50 行）
- [ ] 代码是否模块化（功能分离）
- [ ] 命名是否清晰（一看就懂）
- [ ] 是否有类型定义（不使用 any）
- [ ] 是否有必要的注释
- [ ] 是否有重复代码（可以提取）

#### 策略 3：重构 Prompt

如果发现代码质量有问题，立即重构：
```
"当前代码有几个问题：
1. 函数过长（170 行），需要拆分为多个函数
2. 缺乏类型定义，使用了很多 any
3. 命名不清晰（doStuff、temp 等）

请按照 @.cursorrules 的规范重构代码"
```

#### 策略 4：使用工具辅助

- **ESLint**：自动检查代码规范
- **Prettier**：自动格式化代码
- **TypeScript**：类型检查
- **Code Review 工具**：自动检测代码质量问题

---

## 综合防御策略

### 我的三步审查流程

**第一步：功能验证（2 分钟）**
- 代码能否运行？
- 功能是否符合需求？
- 是否有明显的 Bug？

**第二步：安全审查（5 分钟）**
- 是否有安全漏洞？（SQL 注入、XSS、权限等）
- 敏感信息是否硬编码？
- 输入验证是否充分？

**第三步：代码质量审查（3 分钟）**
- 代码结构是否清晰？
- 是否易于维护？
- 是否符合规范？

**总时间：10 分钟**  
**收益：** 避免后续的巨大维护成本和安全风险

---

## 真实案例：我踩过的坑

### 案例 1：SQL 注入漏洞

**背景：** AI 生成了一段数据库查询代码

**问题代码：**
```typescript
const query = `SELECT * FROM cards WHERE key = '${cardKey}'`;
```

**发现问题：** 代码审查时发现使用字符串拼接

**修复：** 改用 Prisma ORM（自动参数化）

**教训：** 永远不要相信 AI 生成的数据库代码，必须审查

### 案例 2：硬编码 API 密钥

**背景：** AI 生成了一个调用第三方 API 的代码

**问题代码：**
```typescript
const apiKey = 'sk-1234567890';
```

**发现问题：** 代码审查时发现硬编码密钥

**修复：** 改用环境变量

**教训：** 在 `.cursorrules` 中明确禁止硬编码

### 案例 3：200 行的"超级函数"

**背景：** AI 生成了一个处理订单的函数

**问题：** 一个函数包含了验证、计算、数据库操作、通知等所有逻辑

**修复：** 拆分为 5 个函数，每个函数职责单一

**教训：** 在 `.cursorrules` 中明确函数长度限制

---

## 小结

避坑指南的核心是：**不要完全信任 AI，始终保留审查环节**

1. **幻觉陷阱**
   - 始终验证 API 是否存在
   - 使用 TypeScript 类型检查
   - 小步验证，及时发现问题

2. **安全隐患**
   - 使用参数化查询
   - 敏感信息使用环境变量
   - 权限验证不能少
   - 建立安全审查清单

3. **屎山防御**
   - 严格的 `.cursorrules` 规范
   - 代码审查清单
   - 及时重构

**记住：** AI 是强大的工具，但最终的责任在你。你的技术经验和审查能力，是避免这些陷阱的关键。

**下一章，我们将总结 Vibing Coding 的核心思想，展望超级个体的未来。**

---

[← 上一章：实战演练](../04-实战演练/README.md) | [返回目录](../../README.md) | [下一章：结语 →](../06-结语/README.md)
