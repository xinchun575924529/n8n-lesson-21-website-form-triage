# 05 免费替代改造指南：零付费跑通全链

模板的四个付费依赖全部有成熟免费替身，本课 L2-C 已用替身链**真跑 6/6 全绿**。改造只需动 4 个节点。

## 替身总表

| 模板节点 | 付费原版 | 免费替身 | 改造量 |
|---|---|---|---|
| OpenAI Chat Model | gpt-4o-mini | DeepSeek deepseek-chat | 改 1 个凭证+模型名 |
| Google Sheets ×4 | 谷歌表 | 本地 JSON 台账 / 飞书多维表格 | 换节点 |
| Gmail ×3 | 谷歌邮箱 | 飞书群推送 | 换节点 |
| Slack | 工作区 | 模板默认关闭 | 不动 |

## ① OpenAI → DeepSeek

DeepSeek 提供 OpenAI 兼容接口，两种改法任选：

**改法 A（最省事）**：OpenAI Chat Model 节点不动，凭证改成 DeepSeek 的：

- Base URL：`https://api.deepseek.com/v1`
- API Key：你的 DeepSeek key
- 模型：`deepseek-chat`

**改法 B（我们 L2-C 的做法）**：把 Agent 换成单个 Code 节点直调 chat/completions：

```js
const resp = await this.helpers.httpRequest({
  method: 'POST', url: 'https://api.deepseek.com/chat/completions',
  headers: { Authorization: 'Bearer ' + key },
  body: {
    model: 'deepseek-chat', temperature: 0,
    response_format: { type: 'json_object' },  // JSON 模式替代 outputParser
    messages: [
      { role: 'system', content: SYS_PROMPT_含分类清单 },
      { role: 'user', content: `Name: ${e.name}\nCompany: ${e.company}\nMessage:\n${e.message}` },
    ],
  }, json: true,
});
return { json: { output: JSON.parse(resp.choices[0].message.content) } };
```

要点：
- `response_format: json_object` + 提示词里写明 schema → DeepSeek 输出合法 JSON（实测 3/3）
- 分类清单内联进系统提示（替代 toolWorkflow 工具调用），语义与模板一致
- try/catch 返回 `{json:{error:{message}}}` → 模板错误网照常工作

成本：单次分类约几百 token，分毫级。

## ② Google Sheets → 本地 JSON 台账

四个 Sheets 节点换成 Code 节点，append 本地 JSON 文件：

```js
const fs = require('fs');
const FILE = 'D:/triage-data/enquiries.json';  // 每表一个文件
let arr = [];
try { arr = JSON.parse(fs.readFileSync(FILE, 'utf8')); } catch (e) {}
arr.push({ received_at: j.received_at, name: j.name, email: j.email, /* ... */ });
fs.writeFileSync(FILE, JSON.stringify(arr, null, 2));
```

> 注意：Code 节点用 `fs` 需要启动参数 `NODE_FUNCTION_ALLOW_BUILTIN=crypto,fs,path,querystring`。

团队共用场景可换**飞书多维表格**（免费额度足够小企业用），节点换成 HTTP 调 OpenAPI 即可。

## ③ Gmail → 飞书群推送

三个邮件节点换成 Code 节点调飞书 OpenAPI（自建应用免费）：

```js
// 1. 取 tenant_access_token
const tok = (await this.helpers.httpRequest({
  method: 'POST', url: 'https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal',
  body: { app_id: APP_ID, app_secret: APP_SECRET }, json: true,
})).tenant_access_token;
// 2. 发群消息
await this.helpers.httpRequest({
  method: 'POST',
  url: 'https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=chat_id',
  headers: { Authorization: 'Bearer ' + tok },
  body: { receive_id: CHAT_ID, msg_type: 'text',
          content: JSON.stringify({ text: `[紧急询盘] ${j.alert_subject}\n\n${j.alert_text}` }) },
  json: true,
});
```

自建应用所需权限：`im:message`、`im:message:send_as_bot`，把机器人拉进告警群即可。

## ④ Slack → 不启用

模板默认 `slack_alerts: false`，本就不产生费用。需要团队频道通知时用上面的飞书推送即可。

## 安全红线

- API key / app_secret **不要硬编码进工作流 JSON**（导出分享=泄密）。运行时从本地文件或 n8n 凭证读取（我们放 `state/deepseek-key.json`、`state/feishu-creds.json`，工作流里只有文件路径）
- 课程包发布前做脱敏扫描（本课包 4 个 JSON 全 CLEAN）

## 改造后验收（复跑 L2-C）

本课 `workflows/l2c-free.json` 就是改造完成的成品，配 `run-l2-c-21826.py` 驱动器一键复跑 6 场景：售前/投诉/垃圾/蜜罐/坏邮箱/去重，全部真 DeepSeek + 真飞书。