# 第四章：实战演练 —— 30分钟构建一个卡密验证系统

> 结合你最近的实战项目，最具说服力。

---

## 4.1 需求拆解（Decomposition）

### 从"我要个卡密系统"到可执行的步骤

**原始需求：**
```
"我要做个卡密验证系统"
```

这个需求太模糊，我们需要拆解。

### 第一步：理解业务场景

卡密验证系统通常用于：
- SaaS 产品激活
- 软件授权
- 会员购买
- 虚拟商品销售

**我们的目标：** 构建一个通用的卡密验证系统，支持：
1. 卡密生成和管理
2. 卡密验证和激活
3. 使用次数/有效期限制
4. 管理后台

### 第二步：技术栈选择

基于我的经验，选择以下技术栈：
- **后端**：Node.js + TypeScript + Express
- **数据库**：PostgreSQL + Prisma ORM
- **前端**：React + TypeScript（管理后台）
- **API 文档**：自动生成（使用 Swagger）

### 第三步：功能模块拆解

```
卡密验证系统
├── 数据库设计
│   ├── 卡密表（cards）
│   ├── 使用记录表（card_usages）
│   └── 用户表（users，如果需要关联）
├── 后端 API
│   ├── 卡密生成接口（管理端）
│   ├── 卡密验证接口（客户端）
│   ├── 卡密查询接口
│   └── 卡密管理接口（列表、详情、禁用等）
├── 管理后台
│   ├── 卡密列表页面
│   ├── 卡密生成页面
│   └── 使用记录查询
└── 安全机制
    ├── API 鉴权
    ├── 防重放攻击
    └── 参数验证
```

---

## 4.2 Vibing 过程实录

> *注：以下是实际的开发过程，展示如何用 Vibing Coding 快速实现。*

### Step 1：定义数据模型（让 AI 写 SQL/Prisma Schema）

**我的 Prompt：**
```
"创建一个卡密系统的数据库模型，使用 Prisma Schema。

需求：
1. 卡密表（Card）：
   - id: 主键
   - key: 卡密（唯一，索引）
   - status: 状态（active, used, expired, disabled）
   - maxUsage: 最大使用次数
   - usageCount: 当前使用次数
   - expiresAt: 过期时间（可选）
   - createdAt, updatedAt: 时间戳

2. 使用记录表（CardUsage）：
   - id: 主键
   - cardId: 外键关联 Card
   - userId: 用户ID（可选，用于记录使用者）
   - usedAt: 使用时间
   - ipAddress: IP地址（可选，用于安全追踪）

参考 Prisma 官方文档的最佳实践"
```

**AI 生成的 Schema：**
```prisma
model Card {
  id         String      @id @default(cuid())
  key        String      @unique @map("card_key")
  status     CardStatus  @default(ACTIVE)
  maxUsage   Int         @default(1)
  usageCount Int         @default(0)
  expiresAt  DateTime?
  createdAt  DateTime    @default(now())
  updatedAt  DateTime    @updatedAt
  usages     CardUsage[]

  @@index([key])
  @@index([status])
  @@map("cards")
}

model CardUsage {
  id        String   @id @default(cuid())
  cardId    String
  card      Card     @relation(fields: [cardId], references: [id], onDelete: Cascade)
  userId    String?
  usedAt    DateTime @default(now())
  ipAddress String?

  @@index([cardId])
  @@map("card_usages")
}

enum CardStatus {
  ACTIVE
  USED
  EXPIRED
  DISABLED
}
```

**审查结果：** ✅ 结构合理，索引正确，关联关系清晰

**时间：2 分钟**

---

### Step 2：生成 CRUD 接口（让 AI 写后端）

**我的 Prompt：**
```
"在 @prisma/schema.prisma 的基础上，创建卡密验证的 API 接口。

使用 Express + TypeScript，参考 Express 最佳实践。

需要实现：
1. POST /api/cards/validate - 验证卡密
   - 输入：{ key: string }
   - 逻辑：
     a. 查询卡密
     b. 验证状态（必须是 ACTIVE）
     c. 验证未过期
     d. 验证使用次数未超限
     e. 如果通过，增加使用次数，记录使用记录
     f. 如果达到最大使用次数，更新状态为 USED
   - 输出：{ valid: boolean, message: string, card?: CardInfo }

2. POST /api/cards/generate - 生成卡密（管理端）
   - 输入：{ count: number, maxUsage: number, expiresAt?: Date }
   - 输出：生成的卡密列表

3. GET /api/cards/:key - 查询卡密信息

错误处理使用统一的格式，参考 Express 错误处理最佳实践。
使用 Prisma Client 进行数据库操作。
```

**AI 生成的代码（核心部分）：**
```typescript
import { Router } from 'express';
import { PrismaClient } from '@prisma/client';
import { z } from 'zod';

const router = Router();
const prisma = new PrismaClient();

// 验证卡密
router.post('/validate', async (req, res, next) => {
  try {
    const { key } = z.object({ key: z.string() }).parse(req.body);
    
    const card = await prisma.card.findUnique({
      where: { key },
      include: { usages: { orderBy: { usedAt: 'desc' }, take: 1 } },
    });

    if (!card) {
      return res.json({ valid: false, message: '卡密不存在' });
    }

    if (card.status !== 'ACTIVE') {
      return res.json({ valid: false, message: '卡密已失效' });
    }

    if (card.expiresAt && card.expiresAt < new Date()) {
      await prisma.card.update({
        where: { id: card.id },
        data: { status: 'EXPIRED' },
      });
      return res.json({ valid: false, message: '卡密已过期' });
    }

    if (card.usageCount >= card.maxUsage) {
      return res.json({ valid: false, message: '卡密使用次数已达上限' });
    }

    // 验证通过，增加使用次数
    const newUsageCount = card.usageCount + 1;
    const updateData: any = {
      usageCount: newUsageCount,
    };

    if (newUsageCount >= card.maxUsage) {
      updateData.status = 'USED';
    }

    await prisma.$transaction([
      prisma.card.update({
        where: { id: card.id },
        data: updateData,
      }),
      prisma.cardUsage.create({
        data: {
          cardId: card.id,
          userId: req.user?.id,
          ipAddress: req.ip,
        },
      }),
    ]);

    return res.json({
      valid: true,
      message: '验证成功',
      card: {
        id: card.id,
        key: card.key,
        status: card.status,
        maxUsage: card.maxUsage,
        usageCount: newUsageCount,
      },
    });
  } catch (error) {
    next(error);
  }
});

export default router;
```

**审查发现的问题：**
1. ❌ 缺少参数验证的详细错误处理
2. ❌ 事务处理可以优化
3. ❌ 缺少防重放攻击机制
4. ✅ 逻辑基本正确

**修复 Prompt：**
```
"当前代码有几个问题需要修复：
1. 添加防重放攻击：使用 Redis 记录最近 5 分钟内使用过的卡密（参考 @redis-client.ts）
2. 改进错误处理：使用 @error-handler.ts 的统一格式
3. 优化事务：使用 Prisma 的 transaction API

其他逻辑保持不变"
```

**修复后的代码：** ✅ 问题解决

**时间：5 分钟（生成 3 分钟 + 审查修复 2 分钟）**

---

### Step 3：一句话生成后台 UI（使用 v0 或 Bolt 配合）

**我的 Prompt（给 v0.dev）：**
```
"创建一个卡密管理后台页面，包含：
1. 卡密列表（表格，显示：卡密、状态、使用次数、创建时间）
2. 生成卡密表单（数量、最大使用次数、过期时间）
3. 搜索和筛选功能

使用 React + TypeScript + Tailwind CSS，参考现代 SaaS 后台的设计风格"
```

**或者，如果使用 Cursor + React：**
```
"创建卡密管理后台页面 @admin-page.tsx

参考 @api-client.ts 调用后端 API
使用 @table-component.tsx 展示列表
使用 @form-component.tsx 处理表单

功能：
1. 卡密列表展示
2. 生成新卡密
3. 搜索和状态筛选"
```

**AI 生成的管理后台：** ✅ 功能完整，UI 现代化

**时间：3 分钟**

---

### Step 4：缝合与调试（这是人类介入的关键点）

#### 集成测试

**我的测试流程：**
1. 启动数据库和服务
2. 测试卡密生成接口
3. 测试卡密验证接口（正常流程）
4. 测试边界情况（过期、超限、不存在的卡密）
5. 测试并发场景（同一卡密同时验证）

**发现的问题：**
- ❌ 并发情况下可能出现重复使用（竞态条件）
- ❌ 错误信息不够友好

**修复 Prompt：**
```
"发现并发问题：同一卡密同时验证时可能被重复使用。

解决方案：
1. 在数据库层面添加唯一约束或使用 SELECT FOR UPDATE
2. 或者使用 Redis 分布式锁（参考 @redis-lock.ts）

请实现 Redis 分布式锁的方案"
```

**修复后的代码：** ✅ 并发问题解决

**时间：5 分钟（测试 3 分钟 + 修复 2 分钟）**

---

## 4.3 遇到 Bug 怎么办？

### 展示如何直接把 Error Log 扔给 AI，让它自我修复

**真实场景：**

运行代码后遇到错误：
```
Error: Cannot read property 'findUnique' of undefined
    at /app/src/routes/cards.ts:15:23
```

**我的 Prompt：**
```
"遇到以下错误：

```
Error: Cannot read property 'findUnique' of undefined
    at /app/src/routes/cards.ts:15:23
```

相关代码：
@routes/cards.ts（第 10-20 行）

请分析问题并修复"
```

**AI 分析：**
```
问题分析：
Prisma Client 未正确初始化。需要检查：
1. Prisma Client 是否正确导入
2. 是否在数据库连接建立前就使用了

修复方案：
确保 Prisma Client 在使用前已初始化
```

**修复后的代码：**
```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

// 确保连接
prisma.$connect().then(() => {
  console.log('Database connected');
});
```

✅ **Bug 修复完成**

---

### 其他常见的 Bug 修复场景

#### 场景 1：类型错误

**错误信息：**
```
Type 'string | null' is not assignable to type 'string'
```

**Prompt：**
```
"类型错误：@file.ts（第 X 行）
错误信息：[粘贴错误信息]

请修复类型问题，参考 @types.ts 的类型定义"
```

#### 场景 2：逻辑错误

**问题描述：**
```
"卡密验证逻辑有问题：已经使用过的卡密还能继续使用"
```

**Prompt：**
```
"检查 @validate-card.ts 的逻辑，发现已使用的卡密还能继续使用。

当前逻辑：[描述当前逻辑]
预期逻辑：[描述预期逻辑]

请修复"
```

#### 场景 3：性能问题

**问题描述：**
```
"卡密列表查询很慢，有 1000+ 条记录时响应时间 > 3 秒"
```

**Prompt：**
```
"性能问题：@list-cards.ts 查询慢

当前实现：[描述当前实现]
数据量：1000+ 记录

请优化：
1. 添加分页
2. 添加索引（检查 @schema.prisma）
3. 优化查询（只查询必要字段）

参考 @performance-optimization.md"
```

---

## 实战时间统计

| 步骤 | 任务 | 传统方式 | Vibing 方式 | 效率提升 |
|------|------|---------|------------|---------|
| Step 1 | 数据模型设计 | 15 分钟 | 2 分钟 | 7.5x |
| Step 2 | API 接口开发 | 60 分钟 | 5 分钟 | 12x |
| Step 3 | 管理后台 UI | 90 分钟 | 3 分钟 | 30x |
| Step 4 | 集成调试 | 30 分钟 | 5 分钟 | 6x |
| **总计** | | **195 分钟** | **15 分钟** | **13x** |

**实际时间：15-20 分钟（包含思考和审查时间）**

---

## 关键经验总结

1. **需求拆解是关键**：清晰的拆解 = 准确的代码
2. **分层实现**：先模型，再接口，再 UI
3. **及时审查**：每步完成后立即审查，不要等到最后
4. **错误是学习机会**：把错误信息给 AI，让它帮你分析和修复
5. **人类的价值在决策**：架构设计、业务逻辑、代码审查

---

## 小结

通过这个实战项目，我们看到了 Vibing Coding 的威力：
- **13 倍效率提升**：从 3 小时到 15 分钟
- **质量不降反升**：AI 生成的代码遵循最佳实践
- **专注核心价值**：你的时间花在思考和决策上

**但记住：** 这 15 分钟的高效，建立在你：
1. 清晰的架构设计能力
2. 准确的需求描述能力
3. 敏锐的代码审查能力

**下一章，我们将学习如何避开 Vibing Coding 的常见陷阱，这是新手与老手的生死线。**

---

[← 上一章：内功心法](../03-内功心法/README.md) | [返回目录](../../README.md) | [下一章：避坑指南 →](../05-避坑指南/README.md)
