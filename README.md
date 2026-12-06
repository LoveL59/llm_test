# llm_test

大模型测试相关仓库，汇集评测 skill、实战手册与评估文档，供测试工程师快速上手大模型 / RAG / Agent 的功能、安全、鲁棒性与性能评测。

个人学习使用，仅供参考

## 仓库结构

```
llm_test/
├── skills/
│   ├── llm-testing-qa/                 # WorkBuddy 评测 Skill（可直接复制到 ~/.workbuddy/skills/ 使用）
│   │   ├── SKILL.md                    # Skill 入口：测试点清单 + 高可信框架速查 + 引用纪律
│   │   ├── references/
│   │   │   ├── test_points.md          # 测试点全覆盖清单（能力/安全/鲁棒性/合规/训练过程等模块）
│   │   │   ├── verified_frameworks.md  # 已核实框架/数据集（含星标、版本、官方地址，禁止虚构）
│   │   │   └── executable_templates.md # 可直接执行的 pytest 用例模板（RAGAS v0.4 兼容）
│   │   └── scripts/                    # 可运行评测脚本（conftest + 4 类用例 + Locust 压测 + mock 服务）
│   └── sjqq-web-autotest/              # 应用宝(sj.qq.com) Web UI 自动化测试 Skill（Playwright + pytest 动态识别）
│       ├── SKILL.md                    # Skill 入口：大白话用例翻译为 S/G/W/T + 内嵌每步截图报告 + 执行模式对齐
│       └── assets/sjqq_autotest/       # 可直接落地的测试框架模板（cases / config / core / tests）
└── docs/
    ├── DeepEval评测AI智能体实战指南.md  # 整理自 Jacar 文章：DeepEval 以 pytest 方式评测 LLM / Agent（G-Eval、工具正确性、CI 门禁）
    ├── AI时代怎么做CodeReview.md        # 整理自 grapeot 思维导图：AI 时代代码评审三支柱（机器复核 / 上下文对齐 / 签字担责）与落地
    ├── 大模型测试工程师实战手册.md       # 大模型测试总纲：认知 + 11 测试维度 + 框架选型 + 落地流程 + 功能测试 + 用例模板
    ├── AI评测体系.md                     # 评测体系专论：黄金集/断言评分/LLM裁判/质量门禁/平台/工程化 + 拿到 API 后怎么开展评测
    ├── AI应用测试补充.md                 # 专项补充：RAG/Agent Skills/MCP/文生图/图转视频/视觉多模态 Agent 六方向概念与测试方法
    ├── AI测试入门分享.md                 # 团队分享入口：给普通测试看的 AI 测试地图（常规功能/RAG/Agent + 26 测试点案例速查 + 判定深度）
    ├── 自动化测试高频面试题_pytest与playwright.md  # pytest + Playwright 自动化测试面试高频题（含 fixture/conftest 速查）
    ├── 测试岗_高频面试题.md              # 测试岗通用面试题：SQL / 网络(HTTP·HTTPS·WebSocket) / 综合实战场景
    └── 大模型评估/                      # 精简评估知识大纲
        ├── 大模型评估.md
        └── 图片和附件/                  # 文中引用的配图
```

## 阅读文档

- 想系统上手：读 `docs/大模型测试工程师实战手册.md`（总纲：测什么、怎么测、用什么框架）
- 想搭评测体系（黄金集 / 断言评分 / LLM 裁判 / 质量门禁 / 平台 / 拿到 API 后怎么开展评测）：读 `docs/AI评测体系.md`
- 想补专项方向（RAG / Agent Skills / MCP / 文生图 / 图转视频 / 视觉多模态 Agent）：读 `docs/AI应用测试补充.md`
- 想给团队做 AI 测试分享 / 给普通测试建立整体认知：读 `docs/AI测试入门分享.md`（含 26 个测试点—案例速查表与判定深度）
- 想了解 DeepEval 如何以 pytest 方式评测 LLM / Agent、接 CI 门禁：读 `docs/DeepEval评测AI智能体实战指南.md`
- 想了解 AI 时代怎么做代码评审（多 Agent 协审、上下文对齐、签字担责）：读 `docs/AI时代怎么做CodeReview.md`
- 想快速查评估框架/数据集：读 `skills/llm-testing-qa/references/verified_frameworks.md`
- 想了解精简评估知识：读 `docs/大模型评估/大模型评估.md`
- 想做 Web UI 自动化测试（应用宝官网、或同类"UI 元素易变"的站点）：用 `skills/sjqq-web-autotest/`（Playwright + pytest 动态识别，大白话用例自动翻译为 S/G/W/T 规范，Allure 风格内嵌每步截图报告）
- 想复习自动化测试（pytest / Playwright）面试：读 `docs/自动化测试高频面试题_pytest与playwright.md`
- 想复习测试岗通用面试题（SQL / 网络 / WebSocket / 综合实战场景）：读 `docs/测试岗_高频面试题.md`

## 引用纪律
所有框架 / 数据集 / arXiv 编号 / 星标均经联网核实，禁止虚构；版本相关 API（如 RAGAS v0.4）以 `verified_frameworks.md` 与 `executable_templates.md` 标注为准。
