---
title: "别急着给编码 Agent 装代码搜索插件：先用同一个真实需求测出工具的价值"
date: 2026-12-01
source_url: "https://zenn.dev/techu_jp/articles/2bb2c62077eac7"
source_title: "AIコーディングにコード解析ツールは本当に必要か？ — 約20万行のOSSでGraphify・Serenaを実践検証"
source_date: 2026-11-28
source_author: "TECHU Solutions (techu)"
tools: ["Claude Code 2.1.326", "Claude Sonnet 5.5 (high)", "Graphify 0.9.120", "Serena 2.1.0", "Intelephense 1.14.4", "Snipe-IT v8.8.4"]
evidence_level: B
score: 91
score_breakdown: {technical: 18, reuse: 19, evidence: 17, independent: 13, novelty: 14, traceability: 10}
caveats:
  - "每种配置仅一次正式运行，单模型、单需求、单代码库；未独立复跑"
  - "运行时长不含工具安装和索引构建；人工时间、返工和实际账单未公开"
  - "引用搜索基准由文本搜索建立；Serena remind hook 被关闭；原始会话未公开"
tags: ["coding-agent", "tool-selection", "code-search", "MCP", "LSP", "evaluation"]
---

# 别急着给编码 Agent 装代码搜索插件：先用同一个真实需求测出工具的价值

**先让原生 Agent 在你的项目里完成一次有代表性的需求，再决定要不要接入 Graphify、Serena 之类的代码分析工具。** 工具应该减少找错代码、遗漏调用方和重复探索的代价，而不是仅仅增加 Agent 能调用的接口。一个工具连接成功，不代表模型会使用它，更不代表最终改动会变好。

## 在一个近 20 万行的项目里做同一件事

TECHU Solutions 11 月 28 日公开了一次很适合借鉴的工具选型实验：用 Claude Code 修改 Laravel 资产管理系统 Snipe-IT v8.8.4（commit `60fe074`）。需求不是找一个函数，也不是回答代码架构问题，而是禁止借出仍有未完成维修记录的资产。

这条业务规则牵涉 Web、批量操作、REST API 和 MCP。作者把需求拆成可验收的行为：批量借出允许部分成功；失败的 API 更新不能顺便保存其他字段；维修结束后恢复借出；已经借出的资产仍然允许归还。业务负责人确认了若干取舍。源码定位和实现路径则留给 Agent。

想给编码 Agent 加代码分析插件的人，往往希望它少扫文件、更准确地发现调用关系。作者把这一假设变成三种配置的对照，而不是从宣传材料推断收益。

## 先测搜索，再测交付，两者不能混为一谈

Graphify 通过预构建的关系图查依赖；Serena 借助语言服务器找符号和引用；原生 Claude Code 可以直接做文本搜索并阅读源码。作者先直接查询 `Asset::checkOut()` 的调用方：

| 搜索方法 | 找到的文件 |
|---|---:|
| grep | 11/11 |
| Graphify | 8/11 |
| Serena | 5/11 |

这里的基准是人工检查 `grep -rn -- '->checkOut(' app/` 的匹配结果：11 个文件里的 15 个调用位置，另外还有一条注释。搜索词已知，所以天然有利于 grep；字符串不匹配的间接调用可能根本没进入基准。

Serena 遗漏了部分通过 Eloquent 查询或循环变量进行的调用，作者认为与接收者类型推断有关。Graphify 的三处遗漏也集中在查询结果、循环变量附近，但原因尚未确定。遗漏的文件包括预定义套件借出服务和 MCP 相关入口。对于跨入口的业务约束，少找一个调用方就可能留下旁路；不能因为工具输出是一张图，就把它当作完整的调用关系。

接下来才是更有价值的实验：把同一份业务需求交给三套独立环境。统一使用 Claude Sonnet 5.5（high）、Claude Code 2.1.326，单次最多 90 分钟，原始任务不指定必须使用哪个搜索工具。Graphify 已建图并安装提示 hook；Serena 已建立索引，保留 SessionStart hook，但关闭了 `remind` hook。

需求明确无人在线答疑，允许自己读代码、写测试，禁止推送和创建 PR；通过 `q2wsl 'php artisan test --parallel'` 在准备好的 WSL 环境运行测试，WSL 命令无网络访问。评估方另有 Agent 看不到的测试。这一安排把工具是否有效与人的临场提示尽可能分离开来。

## 真正跑完任务，差异有多大？

以下数字来自公开的 [official-runs.json](https://github.com/tavandinh/techu-qiita02-evidence/blob/main/results/official-runs.json)，而非产品宣传：

| 指标 | 原生 | + Graphify | + Serena |
|---|---:|---:|---:|
| 隐藏测试 | 40/40 | 40/40 | 40/40 |
| 原有回归测试 | 6994/6994 | 6994/6994 | 6994/6994 |
| UI 验收项 | 3/3 | 3/3 | 3/3 |
| 执行耗时 | 48.2 分钟 | 36.5 分钟 | 45.1 分钟 |
| 累计处理 token | 4214410 | 3584249 | 3674399 |
| API 等价估算费用 | $1.04 | $0.91 | $0.95 |
| 总工具调用 | 63 | 59 | 53 |
| 新增工具查询 | — | 1 | 0 |

Graphify 的一次查询确实定位到 `Asset::availableForCheckout()`。此后模型主要回到 Bash 和文件操作。Serena 已连接，但正式运行中一次都没有使用；事前明确要求调用时能够正常工作。

公开 JSON 还显示，Graphify 组触发了 41 次 PreToolUse hook，仅两次附加上下文；Serena 组记录的只有一次 SessionStart。工具安装、提醒与实际调用是三个不同的事实。

不能据此宣传 Graphify 固定节省 15% token：Serena 的预实验约处理 282 万 token，正式实验约 367 万，相差 85 万，超过原生和 Graphify 的差值。预实验之后还修复过 TEMP/TMP 配置，所以这甚至不是严格的重复试验。累计 token 中约 97% 为缓存读取，不等同于上下文窗口占用；表中金额也不是订阅实际支出。

三个补丁均通过自动检查，不表示代码质量完全相同。公开结果里的总体需求状态仍为 `pending_manual_checklist`；Web 错误提示模式的一项要求，README 说明是通过 ChatGPT 辅助静态审查判断的，并无两位独立人工审查者。

## 为什么工具装上了却不用？

以下是对机制的解释，而非原实验已经证明的因果关系。

Agent 选择工具时依据的是当前上下文中的任务、接口描述与历史执行反馈。对已经知道名字的函数，文本搜索往往很容易表达，返回结果也容易直接核对。语义搜索则需要语言、索引和项目激活正确，模型还需要知道何时切换到它。如果两种工具的用途重叠，仅把它们同时暴露给模型，不会自动产生更合理的分工。

这在独立社区也有迹可循：[Graphify Discussion #921](https://github.com/orgs/Graphify-Labs/discussions/921) 中，用户反馈即使写了记忆规则，Claude Code 仍习惯使用 grep。维护者建议通过 PreToolUse hook 在搜索发生前提醒。此次实测已经安装 Graphify hook，却依旧只出现一次查询；提醒机制不是收益保证。

[Serena 官方文档](https://oraios.github.io/serena/02-usage/030_clients) 将提醒 hook 定位为可选项，常规使用并不推荐默认启用。强制每次先查符号，既可能减少无效全文搜索，也可能在动态语言中引入额外漏检与往返。另一份 [2025 年 Rails 重构实测](https://zenn.dev/minedia/articles/serena-mcp-token-benchmark) 记录加入 Serena 后上下文消耗从 83k 增至 108k、费用接近；当时工具定义本身也占据上下文。那是不同版本下的单次案例，不能外推到现在，但足以反驳“插件必定节约 token”。

## 明天怎么试：把安装插件改成一个小型交付实验

不必先搭一个大型评测平台。挑一个你近期本来就要做、又确实涉及多个模块的需求，以独立工作树从同一提交出发：

1. 先用原生工具完成，给清楚的业务边界、可运行环境、验收条件；记录人工介入次数、总完成时间、漏改和返工。
2. 只有当基线暴露了定位或引用分析瓶颈时，再加一个工具，以相同任务验证。陌生架构可尝试关系图；类型信息可靠的语言可尝试符号引用。动态调用仍要结合文本搜索、源码和测试。
3. 分别检查连接是否可用、真实任务有没有调用、调用是否解决原先的瓶颈。明确调用场景的提示可以作为另一组，而不要同时修改模型、提示和插件后归功于某一个因素。
4. 把冷启动、索引更新、人工维护和最终审查算进去。跨多项任务重复观察；若插件不再提供可见价值，就移除它，而不是继续添规则逼模型使用。

原实验未记录完整人工投入，也没有独立复跑。作者的公开仓库还记录了调度脚本 stdin 被子进程消耗、导致每轮后需要恢复运行的问题；他们报告没有重跑正式样本。这里不把单次耗时当作生产率结论。

在 Agent 能完成工作之后，工具选择的价值应由它能否在**保持验收质量的前提下减少整项任务代价**决定。不是由工具数量决定。

## 来源与核查

- [TECHU Solutions 原文（2026-11-28）](https://zenn.dev/techu_jp/articles/2bb2c62077eac7)
- [公开实验材料：需求、隐藏测试、补丁和运行器](https://github.com/tavandinh/techu-qiita02-evidence)
- [实际任务指令](https://github.com/tavandinh/techu-qiita02-evidence/blob/main/prompt/scenario-a-prompt.txt)
- [正式运行数据](https://github.com/tavandinh/techu-qiita02-evidence/blob/main/results/official-runs.json)；[预实验数据](https://github.com/tavandinh/techu-qiita02-evidence/blob/main/results/pilot-run-not-official.json)
- [Graphify 社区讨论 #921](https://github.com/orgs/Graphify-Labs/discussions/921)
- [Serena 官方客户端配置与可选 hooks](https://oraios.github.io/serena/02-usage/030_clients)
- [独立 Rails 重构对照实践（2025-08-29，后更新）](https://zenn.dev/minedia/articles/serena-mcp-token-benchmark)

证据等级 B，评分 91/100。评分是编辑判断，不是统计置信度。已查阅上述公开任务指令和正式、预实验汇总 JSON；未执行作者的测试、未验证全部补丁，也未取得未公开的原始会话。来源中的实验数据和观点属于原作者，本文的行动建议属于据此提出的工程判断。
