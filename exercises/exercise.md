# 练习：网站表单询盘智能分拣（4 题）

## 第 1 题：curl 跑通三路响应

启动工作流（测试模式或激活），用 curl 分别触发三种响应：

```bash
# a) 正常询盘
curl -X POST http://localhost:5678/webhook/lead-triage \
  -H 'Content-Type: application/json' \
  -d '{"name":"测试","email":"me@example.com","message":"想了解团队版报价"}'

# b) 坏邮箱
curl -X POST http://localhost:5678/webhook/lead-triage \
  -H 'Content-Type: application/json' \
  -d '{"name":"测试","email":"not-an-email","message":"hi"}'

# c) 蜜罐
curl -X POST http://localhost:5678/webhook/lead-triage \
  -H 'Content-Type: application/json' \
  -d '{"name":"Bot","email":"bot@x.com","message":"spam","website":"http://spam"}'
```

**问题**：三次分别返回什么 HTTP 码？蜜罐那次为什么返回码和正常的一样？

<details><summary>答案</summary>

- a) 200 `{"status":"received"}`，进 AI 分类链
- b) 400 `{"status":"invalid","error":"email is not valid"}`
- c) 200 `{"status":"received"}`——静默 200 是为了不让机器人察觉被识破（返回 403 等于邀请对方换策略再来），但工作流就此终结，不调 AI 不落表。
</details>

## 第 2 题：双阈值边界实验

把 `Set Triage Settings` 的 `min_spam_confidence` 从 0.8 改成 0.5，然后用一条明显的 SEO 垃圾询盘测试。

**问题**：改动前后，同一条垃圾询盘的分流结果可能有什么不同？为什么判垃圾的阈值要比普通放行阈值高？

<details><summary>答案</summary>

改动前：AI 判 spam 但置信度只有 0.6~0.79 时 → 进 Review 人工复核。
改动后：0.5 以上就直接进 Spam 表。
判垃圾阈值更高，是因为两种错误的代价不对称：垃圾放进 Review 只是人工多看一眼，真询盘被错杀进 Spam 可能丢一单生意。
</details>

## 第 3 题：白名单拦截

在 `Return Category List` 里删掉 `partnership` 分类，然后提交一条合作意向询盘。

**问题**：AI 会怎么处理？最终这条询盘去哪张表？`suggested` 和 `check_notes` 字段会记录什么？

<details><summary>答案</summary>

AI 可能仍选出 `partnership`（如果它根据描述推断）或选 `other`。
- 若 AI 选 `partnership`（已不在清单）→ Check 节点白名单拦截 → Review 表，`suggested="partnership"`，`check_notes="AI picked \"partnership\", which is not in Category List"`。
- 若 AI 选 `other` → 正常分流（other priority=low → normal）。
教学点：分类清单是单一真源，AI 输出永远要过确定性校验。
</details>

## 第 4 题：错误网实战

把 `Append Enquiry to Sheets` 的表 URL 改成一个不存在的表（模拟 Sheets 挂了），提交一条正常询盘。

**问题**：告警邮件的 subject 是什么？邮件正文里的询盘内容是从哪个节点捞的（用的是什么表达式）？

<details><summary>答案</summary>

Subject：`Enquiry not saved to Google Sheets`。
正文用 `$('Check Category Is Allowed').item.json.alert_text` 回捞上游 Check 节点生成的完整告警文本——就算 Sheets 挂了，询盘内容依然完整进入告警邮件，询盘永不丢。
</details>