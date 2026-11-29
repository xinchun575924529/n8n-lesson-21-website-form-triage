# 02 反垃圾三板斧：蜜罐 / 校验 / 去重

表单分拣的第一道防线根本不用 AI——三个确定性机制把 80% 的垃圾挡在门外，**零 AI 成本**。

## 板斧一：蜜罐（Honeypot）

原理：在表单里放一个**真人永远看不见**的隐藏字段（默认名 `website`）。机器人无脑填满所有字段，真人留空。

```js
// Normalize Form Fields（模板原文）
const honeypot = cfg.honeypot_field ? clean(body[cfg.honeypot_field]) : '';
const route = error ? 'invalid' : honeypot ? 'bot' : 'ok';
```

命中蜜罐的处理非常讲究——**静默 200**（Accept Bot Quietly）：

- 返回和真人一模一样的 `200 {"status":"received"}`，机器人无法察觉被识破（不会换策略再来）
- 工作流在此终结：不调 AI（省钱）、不落表（干净）

> 教学要点：反爬的最高境界是「让对手以为成功了」。返回 403 等于告诉机器人「我被识破了，快换招」。

关闭蜜罐：`honeypot_field: ''`（如你的表单框架不支持自定义隐藏字段）。

## 板斧二：入参校验

```js
if (!email) error = 'email is required';
else if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email)) error = 'email is not valid';
else if (!message) error = 'message is required';
```

校验失败 → **400 + 具体原因**，前端可以直接把错误展示给用户。同时做了三层归一化：

| 处理 | 细节 |
|---|---|
| 空白折叠 | 连续空白（含换行）压成单空格：`'  Alice   Wang  '` → `'Alice Wang'` |
| 邮箱小写 | `' Alice@Example.COM '` → `'alice@example.com'`（保证去重指纹一致） |
| 长度截断 | name/email/company 各 200 字符，message 截到 4000（保护 AI 上下文=省钱） |

容错设计：body 不是对象（空 POST）也不炸，按 `email is required` 走 400。

## 板斧三：跨执行去重

```js
// 去重指纹（Normalize 节点生成）
const fingerprint = email + '|' + message.toLowerCase().replace(/\s+/g, ' ');
```

`Deduplicate by Email and Message` 节点（removeDuplicates，`removeItemsSeenInPreviousExecutions`，historySize=10000）拿这个指纹跨执行判重：**同邮箱同内容只处理一次**。

- 用户网络卡了连点三次提交 → 只进一次
- 指纹归一化（小写+空白折叠）保证 `'Hello  WORLD'` 和 `'hello world'` 算同一条

### ⚠️ 实锤坑：去重历史真实持久（测试陷阱）

我们 L2 验证时踩实了这个坑：第一次测试运行把指纹写进历史后，**后续所有同指纹测试都被静默丢弃**——工作流显示「执行成功」，但下游零落账，极难排查。

教训（做自动化测试必记）：
- 测去重以外的场景：**每次用唯一测试指纹**（邮箱带时间戳）
- 测去重本身：同指纹连跑两次，断言第二次零落账（本课 S6/C6 场景就是这么验的）

## 三板斧的成本账

| 板斧 | 拦什么 | AI 成本 |
|---|---|---|
| 蜜罐 | 无脑机器人（占表单垃圾大头） | 0 |
| 校验 | 坏数据、空提交 | 0 |
| 去重 | 重复提交、重试风暴 | 0 |

AI 只处理「看起来真」的询盘——这就是「能免费不付费」的第一层功夫。