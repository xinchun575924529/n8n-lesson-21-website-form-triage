# 06 验证报告：L2 三关 51 断言全绿

本课工作流经过「单元级 → mock 全链 → 免费真跑」三关验证，共 **36 + 9 + 6 = 51 项断言/场景**，全部通过。

## A 关：单元测试 36/36

4 个 Code 节点的 jsCode 原文忠实移植，逐条断言（工作流 `workflows/l2a-unittest.json`）：

| 组 | 对象 | 断言数 | 覆盖 |
|---|---|---|---|
| S | Set Triage Settings | 4 | 四表配置/双阈值 0.6<0.8/蜜罐默认/截断 4000 |
| R | Return Category List | 5 | 6 分类/id 唯一/必备键/恰好一个 spam 且 priority=none/取值域 |
| N | Normalize Form Fields | 11 | ok/缺email/坏email/缺message/蜜罐bot/归一化/截断/折叠/空body/蜜罐开关/指纹格式 |
| C | Check Category Is Allowed | 16 | 分流七分支/双路urgent/越界钳制/非法urgency回退/needs_review改写/两个边界值(0.60,0.80)/wants_draft开关 |

边界值专项：conf=0.60 恰好放行、conf=0.80 恰好判垃圾、conf=1.7 钳到 1.0。

## B 关：mock 全链 9/9

保留模板**全节点名+全连线**，外部依赖（OpenAI/Sheets/Gmail/webhook）换 mock，9 个真实业务场景（工作流 `workflows/l2b-mock.json` + 驱动器）：

| 场景 | 断言 | 结果 |
|---|---|---|
| S1 正常询盘 | 200 + Enquiries 落表 + 零邮件 | ✅ |
| S2 紧急询盘 | urgent 分支 + 告警邮件 | ✅ |
| S3 垃圾 0.85 | Spam 落表 + 零打扰 | ✅ |
| S4 低置信 0.5 | Review + 复核邮件 | ✅ |
| S5 AI 失败 | Review(needs_review) + Errors + 复核邮件三落账 | ✅ |
| S6 重复提交 | 第二次被跨执行去重丢弃 | ✅ |
| S7 蜜罐机器人 | 静默 200 + 全链零落账 | ✅ |
| S8 坏邮箱 | 400 + 全链零落账 | ✅ |
| S9 写表失败 | 失败告警邮件「Enquiry not saved」 | ✅ |

### B 关踩坑实录（已写入 docs/03、docs/02）

1. Merge useDataOfInput 1 起始编号接反 → `cfg` undefined 炸链
2. removeDuplicates 历史污染 → 「执行成功但零落账」幽灵故障

## C 关：免费真跑 6/6

替身链（真 DeepSeek + 本地 JSON 台账 + 真飞书推送）端到端（工作流 `workflows/l2c-free.json`）：

| 场景 | DeepSeek 判定 | 结果 |
|---|---|---|
| C1 售前询盘 | sales_inquiry / high → Enquiries + 飞书告警实达 | ✅ |
| C2 客户投诉 | support / high → Enquiries + 飞书告警实达 | ✅ |
| C3 SEO 垃圾 | spam ≥0.8 → Spam 表 | ✅ |
| C4 蜜罐 | 静默 200（零 DS 调用） | ✅ |
| C5 坏邮箱 | 400（零 DS 调用） | ✅ |
| C6 去重 | 二次提交被丢弃（零 DS 调用） | ✅ |

## 复跑方式

```bash
# A 关
n8n execute --id L2Test218260001
# B 关（9 场景自动断言）
python run-l2-mock-21826.py
# C 关（真 DeepSeek，需 state/deepseek-key.json + state/feishu-creds.json）
python run-l2-c-21826.py
```

生成器与驱动器全部随包附赠（`workflows/` 目录说明页），改动分类清单或阈值后可一键回归。