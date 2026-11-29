# 03 AI 分类：Agent 工具调用 + 白名单 + 双阈值

这是全课的技术核心。三个机制层层递进，把「不可信的 LLM 输出」关进「确定性的笼子」。

## 机制一：Agent 工具调用（toolWorkflow 自引用）

模板用 LangChain Agent 节点，并给它配了一个工具 **Get Allowed Categories**——类型是 `toolWorkflow`，指向**本工作流自己**（`workflowId: {{ $workflow.id }}`）的子流：

```
When Asked for Categories (executeWorkflowTrigger) → Return Category List (code)
```

Agent 的系统提示第一句就是「先调工具拿分类清单」。运行时序：

1. Agent 收到询盘 → 决定调 `Get_Allowed_Categories` 工具
2. n8n 执行子流 → 返回 6 个分类（id/description/priority）
3. Agent 拿着清单做判断 → 输出结构化结果

**为什么这样设计**：分类清单只有一个真源。业务改了分类，AI 工具看到的、校验节点读到的，永远是同一份。

> 教学要点：`maxIterations: 4` 限制 Agent 最多思考 4 轮，防止工具调用死循环烧钱。

## 机制二：结构化输出解析器

**Parse Triage Result**（outputParserStructured）用 JSON schema 强约束输出：

```json
{
  "category": "string（清单内的精确 id）",
  "confidence": "number 0~1",
  "urgency": "high|normal|low",
  "summary": "string",
  "reply_draft": "string"
}
```

五个字段全 required。LLM 输出不合 schema 直接走 Agent 的 error 输出（`continueErrorOutput`），进错误网——**不给脏数据任何流入下游的机会**。

实测（L2-C）：DeepSeek deepseek-chat 对该 schema 遵守度 3/3，免费模型替代 OpenAI 无损。

## 机制三：白名单校验 + 双阈值（Check Category Is Allowed）

就算过了 schema，也不信 AI。Check 节点做七重确定性校验：

```js
// 判定优先级（模板原文逻辑）
if (aiError)                    → review「AI step failed」
else if (!cat)                  → review「不在白名单」
else if (conf === null)         → review「缺置信度」
else if (conf < 0.6)            → review「低置信度」
else if (spam && conf < 0.8)    → review「疑似垃圾」
else if (spam)                  → spam
else                            → urgent / normal
```

**白名单**：AI 选的 id 必须在清单里，选了 `billing`（清单没有）也进人工复核，`suggested` 字段记录它的选择供人参考。

**双阈值语义**：

| 阈值 | 值 | 管什么 | 为什么不对称 |
|---|---|---|---|
| min_confidence | 0.6 | 普通放行线 | 错放进 Review 只是人工多看一眼 |
| min_spam_confidence | 0.8 | 判垃圾线 | 错杀一封真询盘可能丢一单生意 |

**双路升级 urgent**：

```js
route = cat.priority === 'high' || urgency === 'high' ? 'urgent' : 'normal';
```

分类本身高优（如 sales_inquiry/support 标了 priority high）**或** AI 判断紧急——任一为真即 urgent。确定性（人工标的 priority）与智能判断（AI 的 urgency）互为备份。

**越界防护**（实测断言）：confidence=1.7 钳到 1.0、urgency 非法值回退 normal、缺 summary 不炸。

## 实测：DeepSeek 的真实表现（L2-C 场景）

| 输入 | DeepSeek 判定 | 分流结果 |
|---|---|---|
| 「50 席位报价，今天想定」 | sales_inquiry / 0.9+ / high | ✅ urgent + 告警 |
| 「仪表盘今早一直崩，今天必须修」 | support / 0.9+ / high | ✅ urgent + 告警 |
| 「Google 排名不行了吧？500 外链 $9」 | spam / ≥0.8 | ✅ Spam 表零打扰 |

三次分类全部命中，urgency 判断符合业务直觉。

## ⚠️ 实锤坑：Merge useDataOfInput 是 1 起始的 UI 编号

`Merge Enquiry with Categories`（chooseBranch + waitForAll + useDataOfInput=1）等待两个分支都到齐后，输出 **Input 1**（接线 index 0）的数据。

我们搭 mock 时把「询盘」和「分类清单」两根线接反了，Check 节点读到分类清单分支，`cfg.min_confidence` 直接 undefined 炸链。

记法：**useDataOfInput 填的是界面上看到的「Input N」编号（1 起始），不是 connections 里的 index（0 起始）**。