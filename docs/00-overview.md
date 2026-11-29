# 00 总览：网站表单询盘智能分拣

## 场景

几乎每个有网站的小企业都有联系表单（Contact Form）。痛点很一致：

- 垃圾机器人天天灌表单（SEO 推销、外链广告）
- 真人询盘混在垃圾里，漏看=丢单
- 紧急件（今天要报价、系统炸了）和普通件混在一起，响应不分轻重
- 重复提交刷爆收件箱

本模板把「前台分拣员」自动化：**表单 → 校验 → AI 分类 → 分流落表 → 分级通知**。

## 全链路图

```
网站表单 POST /lead-triage
  → Set Triage Settings（全局配置：阈值/表名/告警邮箱）
  → Normalize Form Fields（归一化+校验 → ok/invalid/bot 三路）
  → Route by Form Check
      ├─ ok       → 200 即时响应 → 去重 → 加载分类清单 → AI 分类
      ├─ invalid  → 400 拒绝（带原因）
      └─ bot      → 静默 200（蜜罐命中，不告诉机器人被识破了）
  → Categorise Enquiry Agent（LangChain Agent + 工具调用取分类清单 + 结构化解析）
  → Check Category Is Allowed（白名单校验 + 双阈值 → urgent/normal/review/spam）
  → Route by Outcome
      ├─ urgent  → Enquiries 表 + 紧急告警邮件（可选 Slack）+ 可选回复草稿
      ├─ normal  → Enquiries 表（不打扰）
      ├─ review  → Review 表 + 复核请求邮件
      └─ spam    → Spam 表（零打扰）
  错误网：
      AI 步骤失败 → Errors 表（且 Check 节点兜底进 Review）
      写表失败   → 失败告警邮件（Enquiry not saved）
```

## 节点清单（31 功能节点 + 9 便签）

| 分组 | 节点 | 类型 |
|---|---|---|
| 入口 | When Form Enquiry Arrives | webhook (POST /lead-triage) |
| 响应 | Accept Valid / Reject Invalid / Accept Bot Quietly | respondToWebhook ×3 |
| 预处理 | Set Triage Settings / Normalize Form Fields | code ×2 |
| 分流① | Route by Form Check | switch |
| 去重 | Deduplicate by Email and Message | removeDuplicates |
| 清单 | Load Allowed Categories | executeWorkflow（自引用子流） |
| 汇合 | Merge Enquiry with Categories | merge (chooseBranch/waitForAll) |
| AI | Categorise Enquiry Agent + OpenAI Chat Model + Get Allowed Categories(tool) + Parse Triage Result | langchain agent/lmChat/toolWorkflow/outputParser |
| 校验 | Check Category Is Allowed | code |
| 分流② | Route by Outcome / If AI Step Failed / If Slack Alerts On / If Reply Draft Wanted | switch + if ×3 |
| 落地 | Append Enquiry/Review/Spam/Error to Sheets | googleSheets ×4 |
| 通知 | Send Urgent Alert / Review Request / Failure Alert Email | gmail ×3 |
| 可选 | Post Slack Alert / Save Gmail Reply Draft | slack / gmail |
| 兜底 | Prepare Failure Alert | set |
| 子流 | When Asked for Categories / Return Category List | executeWorkflowTrigger + code |

## 三个最值得带走的设计

1. **白名单闭环**：分类清单只有一个真源（`Return Category List`），AI 工具读它、校验节点也读它——AI 永远只能选清单内的 id，选了别的直接进人工复核。
2. **双阈值**：`min_confidence=0.6`（普通放行线）与 `min_spam_confidence=0.8`（判垃圾线）分离。错放一封垃圾只是脏一眼，错杀一封询盘可能丢一单——不对称的代价就该用不对称的阈值。
3. **错误网**：`continueErrorOutput` + 独立 Errors 表 + 失败告警邮件，任何一环挂了都有人知道、有迹可查。

## 学完你能

- 给自己的网站表单装上 AI 分拣（30 分钟跑起来）
- 掌握 LangChain Agent + toolWorkflow 自引用 + outputParserStructured 三件套
- 把「白名单 + 双阈值 + 错误网」范式迁移到任何 AI 分类场景
- 用免费栈（DeepSeek + 本地 JSON + 飞书）零成本替代全部付费节点