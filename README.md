# n8n 实战课 21：网站表单询盘智能分拣（OpenAI + Google Sheets）

> 官方模板 [#21826](https://n8n.io/workflows/21826/) · 31 功能节点 · L2 三关 51 断言全绿 · 100% 免费替代链实测

网站联系表单的「AI 前台」：表单 POST 进 webhook → **蜜罐反机器人 + 邮箱校验 + 跨执行去重**三板斧 → AI Agent 带工具调用读取分类白名单，输出 分类/置信度/紧急度/摘要 → **双阈值校验**后四路分流：正常/紧急入 Enquiries 表 + 紧急件邮件告警，拿不准进 Review 人工复核，垃圾进 Spam 表，AI 出错落 Errors 表并触发失败告警。

## 为什么值得学

- ⭐ **LangChain Agent 工具调用入门范例**：`toolWorkflow` 自引用子工作流把「分类清单」喂给 Agent，AI 只能从清单里选——白名单思想贯穿全课
- ⭐ **结构化输出解析器 outputParserStructured**：JSON schema 强约束 LLM 输出，配 `continueErrorOutput` 兜底
- ⭐ **双阈值语义**：普通放行 ≥0.6，判垃圾 ≥0.8——「宁可人工多看一眼，不可错杀一封询盘」
- ⭐ **反垃圾三板斧**：蜜罐隐藏字段静默 200 / 邮箱+消息校验 400 / fingerprint(email|消息) 跨执行去重
- ⭐ **错误网设计**：AI 失败进 Review+Errors 双落账、写表失败自动发告警邮件，生产级兜底范式

## 免费替身链（零付费跑通）

| 模板节点 | 付费原版 | 免费替身（本课实测） |
|---|---|---|
| AI 分类 | OpenAI gpt-4o-mini | **DeepSeek deepseek-chat**（真跑 3/3 分类全准） |
| 数据落地 | Google Sheets ×4 tab | **本地 JSON 台账**（也可换飞书多维表格） |
| 告警通知 | Gmail ×3 | **飞书群推送**（实达验证） |
| 团队通知 | Slack | 模板默认关闭，不涉及 |

## 验证结论

| 关卡 | 结果 | 覆盖 |
|---|---|---|
| A 单元级 | **36/36** | 4 个 Code 节点忠实移植断言（双阈值/白名单/归一化/分类清单） |
| B mock 全链 | **9/9** | 正常/紧急/垃圾/低置信/AI失败/去重/蜜罐/400/写表失败告警 |
| C 免费真跑 | **6/6** | 真 DeepSeek + 真飞书推送闭环（sales_inquiry/support/spam 全准） |

## 课程包清单

- `workflow.json` — 官方模板原版（40 节点含注释便签）
- `docs/` — 7 篇文档：总览 / 快速上手 / 反垃圾三板斧 / AI 分类与双阈值 / 错误网兜底 / 免费替代改造 / 验证报告
- `workflows/` — L2 三关工作流（A 单测 / B mock / C 免费版）+ 说明
- `exercises/` — 4 道练习（含答案）
- `script/` — 短视频口播脚本
- `site/` — 课程展示页（GitHub Pages）

## 快速开始

1. n8n 里 **Import from File** 导入 `workflow.json`
2. 按 `docs/01-setup.md` 建 Google Sheets 四个 tab（Enquiries/Review/Spam/Errors），填 `Set Triage Settings` 里的 `YOUR_` 占位值
3. 激活工作流，把你的网站表单 POST 到 `https://<你的n8n>/webhook/lead-triage`
4. 没有付费账号？直接看 `docs/05-free-stack.md` 用免费替身链跑通

## 实锤坑（课程卖点）

1. **Merge `useDataOfInput` 是 1 起始的 UI 编号**——填 1 = Input 1 = 接线 index 0，接反直接 `undefined` 炸链
2. **removeDuplicates 跨执行历史真实持久**（CLI 单测也生效）——测试数据必须唯一指纹，否则「执行成功但零落账」极难排查
3. Agent 双输出（main+error）汇进同一个 Check 节点，`item.json.error && !item.json.output` 是判 AI 失败的精确语义
4. DeepSeek 对 JSON schema 约束遵守度实测 3/3——免费模型替代 OpenAI 无损（双阈值机制天然容错）

---

n8n 实战课 · 工厂流水线出品 · 模板 #21826