# 01 快速上手：30 分钟跑起来

## 三分钟跑起来：三条路任选

手机用户、没有服务器也能用 n8n，先选一条路把环境跑起来：

| 路线 | 适合 | 成本 |
|---|---|---|
| 🖥️ ① 自己电脑跑 Docker | 有电脑、能常开机 | 免费 |
| ☁️ ② n8n Cloud 试用 | 手机操作、零安装 | 免费试用额度 |
| 🛠️ ③ ¥99 远程全托管 | 不想折腾 | ¥99 一次 |

Docker 一键起：

```bash
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

## 第一步：建 Google Sheets

建一张表，开 4 个 tab，第 1 行表头如下（**列名必须完全一致**）：

**Enquiries**（正常询盘）
```
received_at, name, email, company, category, priority, urgency, confidence, summary, message
```

**Review**（人工复核）
```
received_at, name, email, company, suggested, check_notes, summary, message
```

**Spam**（垃圾）
```
received_at, email, confidence, summary, message
```

**Errors**（错误）
```
logged_at, email, step, error
```

## 第二步：填 Set Triage Settings

导入 `workflow.json` 后，打开 **Set Triage Settings** 节点，替换占位值：

```js
sheet_url: 'https://docs.google.com/spreadsheets/d/你的表ID/edit',
alert_email: 'you@example.com',   // 告警接收邮箱
```

其余默认就很好（后文讲每个参数的语义）：

| 参数 | 默认 | 语义 |
|---|---|---|
| slack_alerts | false | 开 Slack 告警（需配 Slack 凭证） |
| reply_drafts | false | 开 Gmail 回复草稿（只存草稿永不发送） |
| min_confidence | 0.6 | 低于此置信度进人工复核 |
| min_spam_confidence | 0.8 | 判垃圾需要更高置信度 |
| honeypot_field | 'website' | 蜜罐字段名（'' 关闭） |
| max_message_chars | 4000 | 超长截断，保护 AI 上下文 |

## 第三步：改分类清单（可选）

打开 **Return Category List** 节点，按你的业务改 6 个分类。字段语义：

- `id` — AI 只能选这些 id（白名单）
- `description` — 给 AI 看的判定依据（写清楚边界，AI 才分得准）
- `priority` — `high` 的分类自动升级 urgent 告警
- `draft_reply` — 是否允许为它存回复草稿

## 第四步：配凭证 + 激活

- Google Sheets 凭证（OAuth2）
- OpenAI 凭证（或按 docs/05 换 DeepSeek）
- Gmail 凭证（或按 docs/05 换飞书）

激活工作流，拿到生产 webhook：`https://<你的n8n>/webhook/lead-triage`

## 第五步：接表单 + 加蜜罐

给你的网站表单加一个**隐藏字段**（CSS 隐藏，真人永远不会填）：

```html
<input type="text" name="website" style="display:none" tabindex="-1" autocomplete="off">
```

表单 POST 到 webhook，Content-Type `application/json`：

```json
{ "name": "张三", "email": "zhang@company.com", "company": "某公司", "message": "想咨询 50 人团队的报价" }
```

## 验收清单

- [ ] 正常表单 → 200 `{"status":"received"}` → Enquiries 表新增一行
- [ ] 坏邮箱 → 400 `{"status":"invalid","error":"email is not valid"}`
- [ ] 填了蜜罐字段 → 200 但表里什么都没有
- [ ] 同内容再发一次 → 被去重，表里不重复
- [ ] 紧急件 → 告警邮件到达