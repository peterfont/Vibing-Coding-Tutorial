# 第三章：内功心法 —— Context Engineering（上下文工程）

> 这是教程的核心技术壁垒，也是你"架构师"身份的体现。

---

## 3.1 投喂的艺术

### 别让 AI 猜：如何正确引用文件

**新手常见错误：**
```
"帮我实现登录功能"
```
AI：？？？哪个项目？用什么框架？有什么现有代码？

**正确做法：**
```
"参考 @auth.ts 的实现方式，在 @user-service.ts 中添加登录功能"
```
AI：明白了！我知道你的代码风格和架构模式。

### `@Files` 的正确使用

在 Cursor 中，使用 `@` 符号可以引用文件、函数、甚至代码块。

**引用文件：**
```
@src/models/User.ts
```

**引用函数：**
```
@validateEmail 函数
```

**引用代码块：**
```
查看 @database.ts 中的连接配置
```

**实战技巧：**

1. **引用相关文件**：不只是引用一个文件，可以引用多个相关文件
   ```
   "参考 @auth.ts 和 @user-service.ts，实现类似的权限验证逻辑"
   ```

2. **引用配置文件**：让 AI 理解项目配置
   ```
   "根据 @.cursorrules 的规范，实现一个新的 API 接口"
   ```

3. **引用依赖文件**：说明外部依赖
   ```
   "使用 @package.json 中的库，实现数据验证功能"
   ```

### "洋葱剥皮法"：复杂需求的拆解策略

遇到复杂需求时，新手容易犯的错误是：把所有信息一股脑扔给 AI。

**错误示例：**
```
"我要做一个电商系统，包含用户管理、商品管理、订单管理、支付系统、
库存管理、物流跟踪、优惠券系统、评价系统、推荐系统..."
[然后贴了 10 个文件的代码]
```

AI：信息过载！无法处理！

**正确做法：洋葱剥皮法**

**第一层：核心需求**
```
"我需要一个电商系统的订单模块，参考 @user-service.ts 的代码风格"
```

**第二层：数据模型**
```
"订单需要包含以下字段：订单号、用户ID、商品列表、总金额、状态。
参考 @models/User.ts 的数据模型定义方式"
```

**第三层：API 接口**
```
"实现订单创建接口，需要：
1. 验证用户身份（参考 @auth.ts）
2. 检查商品库存（参考 @inventory-service.ts）
3. 创建订单记录
4. 返回订单信息"
```

**第四层：业务逻辑细节**
```
"订单创建后，需要：
1. 发送通知（使用 @notification-service.ts 的 sendEmail 方法）
2. 更新库存（调用 @inventory-service.ts 的 updateStock 方法）
3. 记录日志（使用 @logger.ts）"
```

**关键原则：**
- 每次只给 AI 一层信息
- 让 AI 完成一层后，再给下一层
- 每层都引用相关文件，保持上下文连贯

---

## 3.2 伪代码编程（Pseudocode Programming）

### 不要写具体逻辑，写注释、写结构

伪代码编程是 Vibing Coding 的高级技巧：你不需要写实现代码，只需要写"代码的骨架"。

**传统方式（30分钟）：**
```typescript
async function validateCard(key: string): Promise<boolean> {
  try {
    const card = await db.cards.findUnique({ where: { key } });
    if (!card) return false;
    if (card.status !== 'active') return false;
    if (card.expiresAt < new Date()) return false;
    if (card.usageCount >= card.maxUsage) return false;
    await db.cards.update({
      where: { key },
      data: { usageCount: { increment: 1 } }
    });
    return true;
  } catch (error) {
    logger.error(error);
    return false;
  }
}
```

**伪代码方式（5分钟）：**
```typescript
async function validateCard(key: string): Promise<boolean> {
  // 1. 查询卡密记录（使用 Prisma）
  // 2. 验证卡密存在
  // 3. 验证卡密状态为 active
  // 4. 验证未过期（检查 expiresAt）
  // 5. 验证使用次数未超限（usageCount < maxUsage）
  // 6. 如果验证通过，增加使用次数
  // 7. 返回验证结果
  // 错误处理：记录日志并返回 false
}
```

然后告诉 AI："帮我实现这个函数的逻辑"。

**优势：**
1. **思考更快**：写注释比写代码快 10 倍
2. **逻辑清晰**：注释帮你理清思路
3. **易于修改**：改注释比改代码容易
4. **AI 理解准确**：注释比代码更容易被 AI 理解

### 案例演示：5 行注释生成完整登录鉴权模块

**我的 Prompt：**
```typescript
// 实现一个登录鉴权模块：
// 1. 接收邮箱和密码
// 2. 验证用户存在且密码正确（使用 bcrypt 对比）
// 3. 生成 JWT token（包含用户ID和过期时间1小时）
// 4. 返回 token 和用户基本信息
// 5. 错误处理：用户不存在/密码错误/服务器错误
```

**AI 生成的代码（完整实现）：**
```typescript
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';
import { db } from './db';
import { logger } from './logger';

export async function login(email: string, password: string) {
  try {
    // 1. 查询用户
    const user = await db.user.findUnique({ where: { email } });
    if (!user) {
      throw new Error('用户不存在');
    }

    // 2. 验证密码
    const isValid = await bcrypt.compare(password, user.passwordHash);
    if (!isValid) {
      throw new Error('密码错误');
    }

    // 3. 生成 JWT
    const token = jwt.sign(
      { userId: user.id },
      process.env.JWT_SECRET!,
      { expiresIn: '1h' }
    );

    // 4. 返回结果
    return {
      token,
      user: {
        id: user.id,
        email: user.email,
        name: user.name,
      },
    };
  } catch (error) {
    logger.error('登录失败', error);
    throw error;
  }
}
```

**时间对比：**
- 手写代码：15-20 分钟
- 伪代码 + AI：2-3 分钟（写注释 1 分钟 + 审查 1-2 分钟）

**效率提升：5-10 倍！**

---

## 3.3 对话即开发

### 如何用自然语言描述业务逻辑（Articulation）

**关键技能：能够清晰、准确地描述你的需求。**

**不好的描述：**
```
"做个登录"
```
问题：太模糊，AI 不知道具体要什么。

**好一点的描述：**
```
"实现用户登录功能"
```
问题：还是不够具体。

**好的描述：**
```
"实现用户登录功能：
- 输入：邮箱和密码
- 验证：检查用户是否存在，密码是否正确
- 输出：JWT token 和用户信息
- 错误：用户不存在、密码错误、服务器错误"
```

**更好的描述（加上上下文）：**
```
"在 @auth.ts 中添加登录函数，参考现有的 @register.ts 的实现方式。
要求：
- 输入：邮箱和密码
- 使用 @db.ts 查询用户
- 使用 @bcrypt.ts 验证密码（参考注册时的加密方式）
- 使用 @jwt.ts 生成 token
- 错误处理使用 @error-handler.ts 的统一格式"
```

**描述技巧：**
1. **结构化描述**：使用列表、分段，而不是大段文字
2. **引用现有代码**：用 `@` 引用相关文件
3. **明确输入输出**：说清楚函数的接口
4. **说明约束条件**：业务规则、性能要求、安全要求

### 当 AI "发疯"或"死循环"时，如何通过 Prompt 把它拉回来

**常见问题 1：AI 生成的代码不符合要求**

**错误做法：**
```
"不对，重写"
```

**正确做法：**
```
"这个实现有问题：
1. 缺少错误处理（参考 @error-handler.ts）
2. 没有使用类型定义（参考 @types.ts）
3. 性能有问题（需要添加缓存，参考 @cache.ts）

请按照 @.cursorrules 的规范重新实现"
```

**常见问题 2：AI 理解偏了方向**

**错误做法：**
```
"不是这样的"
```

**正确做法：**
```
"我重新说明一下需求：
核心目标是 X（不是 Y）
关键约束是 A、B、C
请参考 @example.ts 的实现方式"
```

**常见问题 3：AI 陷入死循环（反复生成类似的错误代码）**

**解决方案：**
1. **明确停止当前方向**
   ```
   "停止当前的实现方式，我们换个思路"
   ```

2. **提供新的参考**
   ```
   "参考 @alternative-approach.ts 的实现方式，而不是之前的方法"
   ```

3. **分解问题**
   ```
   "我们先解决第一步：X。完成后再处理 Y"
   ```

4. **重置上下文**
   ```
   "让我重新描述整个需求：[清晰的描述]"
   ```

**真实案例：**

我在做卡密系统时，AI 最初生成的代码使用了错误的数据库查询方式，导致性能问题。我这样修复：

```
"当前的查询方式有问题，会导致 N+1 查询问题。
请参考 @optimized-query.ts 的方式，使用 JOIN 查询一次性获取所有数据。
关键点：
1. 使用 Prisma 的 include 选项
2. 避免在循环中查询数据库
3. 参考 @performance-guide.md 的最佳实践"
```

AI 立即理解了问题，并生成了优化后的代码。

---

## 实战练习

### 练习 1：洋葱剥皮法拆解需求

选择一个你熟悉的复杂功能（如"购物车结算"），使用洋葱剥皮法拆解成 4 层，每层写一个 Prompt。

### 练习 2：伪代码编程

选择一个中等复杂度的函数，先用伪代码（注释）描述逻辑，然后让 AI 实现，对比时间和代码质量。

### 练习 3：修复 AI 错误

故意给 AI 一个模糊的需求，观察它的错误，然后练习如何用清晰的 Prompt 纠正它。

---

## 小结

Context Engineering 是 Vibing Coding 的核心技能：

1. **投喂的艺术**
   - 正确使用 `@Files` 引用
   - 使用洋葱剥皮法拆解复杂需求
   - 不要让 AI 猜，要给它足够的上下文

2. **伪代码编程**
   - 写注释比写代码快 10 倍
   - 让 AI 实现，你负责审查
   - 思考时间 > 实现时间

3. **对话即开发**
   - 清晰、结构化地描述需求
   - 引用现有代码和规范
   - 当 AI 出错时，用清晰的 Prompt 纠正

**下一章，我们将通过一个完整的实战项目，综合运用这些技巧，30 分钟构建一个卡密验证系统。**

---

[← 上一章：神兵利器](../02-神兵利器/README.md) | [返回目录](../../README.md) | [下一章：实战演练 →](../04-实战演练/README.md)
