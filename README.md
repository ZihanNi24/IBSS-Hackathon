# 啡语 Guardian：品牌内容与舆情守护 Agent

为精品咖啡品牌 Outman Coffee 做的 AI 运营 Agent：盯小红书上的热点和品牌提及，把能用的热点变成带产品信息的内容草稿，把有风险的评论及时推给主理人。

IBSS × Etron AI Agent Hackathon 参赛作品（2026 年 3 月），决赛季军。项目负责人：倪子涵（Zihan Ni）。

## 它做什么

**内容侧**
1. 搜索小红书近期的咖啡相关热点。
2. 把热点分成三类：无关热点（跳过）、泛咖啡内容（谨慎转化）、可转化的品牌热点（优先生成）。每条附一句分类理由。
3. 从产品库里挑出合适的产品，结合品牌故事生成图文草稿与配图。
4. 草稿写入飞书多维表格，等人确认后再发布，不自动外发。

**舆情侧**
1. 定时搜索品牌提及，做情感分类与风险识别。
2. 发现高风险内容时，通过飞书消息和邮件提醒主理人，并附回复建议。

## 结构

```
src/
├── agents/agent.py              对话式 Agent：注册工具、短期记忆、系统提示词
├── main.py                      HTTP 服务入口
├── main_guardian.py             同时启动 API 服务与定时任务
└── tools/
    ├── realtime_hotspots.py     热点获取
    ├── xiaohongshu_search.py    小红书搜索
    ├── hotspot_classifier.py    三层热点分类
    ├── product_recommender.py   按关键词与内容类型推荐产品
    ├── image_generator.py       配图生成
    ├── xiaohongshu_publisher.py 发布（需人工确认）
    ├── feishu_confirm.py        飞书确认流程
    ├── multi_platform_monitor.py / xiaohongshu_monitor.py / active_monitor.py   舆情监控
    ├── risk_alert_tool.py / email_alert_tool.py / feishu_message_tool.py        预警与通知
    ├── scheduler.py             定时任务
    └── llm_tools.py             文本生成与结构化输出
assets/outman_products.json      产品库：6 款产品的风味、产地、价格、适用场景
config/agent_llm_config.json     模型与工具配置
docs/                            功能清单、文件清单、能力满足清单
```

代码在压缩包 `outman-coffee-guardian_*.zip` 中。

## 运行

```bash
bash scripts/setup.sh
bash scripts/local_run.sh -m flow          # 本地运行流程
bash scripts/http_run.sh -m http -p 5000   # 启动 HTTP 服务
```

运行前需要在 `assets/config/feishu_config.json` 中填入你自己的飞书多维表格与机器人配置，并配置模型访问凭证。

## 几个设计取舍

- **先分类再生成**：不是所有热点都值得蹭。先判断热点和品牌的关系，无关的直接跳过，避免生成硬蹭的内容。
- **内容必须有产品依据**：生成时强制引用产品库里的信息，减少模型编造产品细节。
- **人在回路**：发布和对外回复都要经过飞书确认，Agent 只负责起草和提醒。

## 说明

- 项目基于 Coze 的 Agent 开发框架搭建，开发过程中使用了 AI 编程工具。
- 产品库与品牌资料为比赛用途整理，不代表品牌方的官方信息。
- 本仓库用于个人作品展示，未经许可请勿用于商业用途。
