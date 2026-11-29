# L2 三关验证工作流包

本目录三个工作流是课程验证阶段的产物，配合本机驱动脚本可一键复跑全部断言。

| 文件 | 工作流 ID | 用途 | 复跑 |
|---|---|---|---|
| l2a-unittest.json | L2Test218260001 | A 关：4 个 Code 节点忠实移植 + 36 断言 | `n8n execute --id L2Test218260001`（executeWorkflowTrigger 入口） |
| l2b-mock.json | L2Mock218260001 | B 关：全名全连线 mock 全链，9 场景 | 驱动器逐场景写指针文件后 CLI execute |
| l2c-free.json | L2Cstm21826001 | C 关：免费替身链真跑（DeepSeek+JSON台账+飞书），6 场景 | 同上，需配 key 文件 |

## mock/免费版机制说明

- **Scenario Loader**（替身 `When Form Enquiry Arrives`）：从指针文件 `state/21826-mock/current-scenario.json` 读当前场景的表单 body 与 mock AI 输出，由驱动脚本每场景改写。
- **Sheets 替身**：append 到 `state/21826-mock/<场景ID>/*.json` 台账；mock 版支持 `fail_sheet` 注入写表失败。
- **邮件替身**：B 关写 `sent-mail.json`；C 关真发飞书群（凭证运行时从 `state/feishu-creds.json` 读，工作流内零密钥）。
- **Agent 替身**：B 关返回场景预制输出；C 关真调 DeepSeek（key 运行时从 `state/deepseek-key.json` 读）。

## 关键复跑注意

1. Code 节点用到 `fs` 需启动参数 `NODE_FUNCTION_ALLOW_BUILTIN=crypto,fs,path,querystring`。
2. **removeDuplicates 历史持久**：B/C 重复跑同指纹场景会被去重丢弃。驱动脚本已自动给测试邮箱加时间戳（S6/C6 去重场景除外，故意同指纹）。
3. 清除去重历史：换一组测试邮箱即可（历史按指纹存，无需清库）。

## 驱动器/生成器源码

存于工厂库 `n8n-lesson-factory` 项目目录 `projects/21826-triage-website-form-enquiries-with-openai-and-go/`（build-l2-mock-21826.py / run-l2-mock-21826.py / build-l2-c-21826.py / run-l2-c-21826.py），三关报告同目录（l2-report-01/02/03）。