# 04 错误网兜底：任何一环挂了都有人知道

生产级工作流和玩具的分水岭，就是错误处理。本模板的错误网分两层。

## 第一层：AI 失败兜底

Agent 节点 `onError: continueErrorOutput`——LLM 超时、schema 解析失败、额度用尽，都不炸链，而是走 error 输出继续。

Check Category 节点的精确判定语义：

```js
const aiError = item.json.error && !item.json.output
  ? String(item.json.error.message || item.json.error).slice(0, 200) : '';
```

> 教学要点：`error && !output` 双重判定——有 error 但也有 output 的不算失败（部分成功按成功处理），只有「纯失败」才进错误网。

AI 失败后**双落账**：

1. Check 节点判 route=review（「AI step failed: ...」）→ Review 表 + 复核邮件——**询盘不丢**，人工接手
2. `If AI Step Failed` 分支 → Errors 表记录技术细节——**故障可查**

这个设计值得抄：**业务兜底（人能看见）和技术留痕（工程师能查）分开两张表**。

## 第二层：写表失败告警

四个 Google Sheets 节点全是 `onError: continueErrorOutput`，error 输出统一汇到：

```
Prepare Failure Alert (set) → Send Failure Alert Email
```

告警内容（Prepare Failure Alert 原文）：

```
Subject: Enquiry not saved to Google Sheets
Body: Error 详情 + $('Check Category Is Allowed').item.json.alert_text（完整询盘上下文）
```

注意它用 `$('Check Category Is Allowed').item` 回捞上游节点数据——就算 Sheets 节点挂了，询盘内容依然能完整放进告警邮件。**询盘永不丢**。

## 错误网全景

| 故障点 | 行为 | 业务兜底 | 技术留痕 |
|---|---|---|---|
| LLM 超时/挂掉 | error 输出继续 | Review 表+复核邮件 | Errors 表 |
| LLM 输出不合 schema | 解析器失败→error 输出 | 同上 | 同上 |
| AI 选了白名单外的分类 | Check 拦截 | Review 表+复核邮件 | check_notes 记录原因 |
| Sheets 配额满/断网 | error 输出 | 失败告警邮件（含完整询盘） | 邮件里的 Error 详情 |
| Slack 挂了 | 不影响主链（可选分支） | — | — |

## 实测证据（L2-B S5/S9）

- **S5 AI 失败**：注入 `error: LLM timeout` → Review 表 1 行（needs_review）+ Errors 表 1 行 + 复核邮件 1 封，三处全中
- **S9 写表失败**：Sheets mock 抛错 → 失败告警邮件 1 封，subject 精确命中「Enquiry not saved」

## 迁移清单（搬到你自己的工作流）

1. 所有外部调用节点：`onError: continueErrorOutput`
2. AI 类节点：error 输出接到「业务兜底链」（人能看见的地方）
3. 落地类节点：error 输出接失败告警，且告警内容用 `$('上游').item` 回捞完整上下文
4. 技术错误集中一张 Errors 表，定期巡检