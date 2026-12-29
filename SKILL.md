---
name: trader-memory-core
description: "交易论点账本：把每个想法从「筛选出来的候选」→「已建仓」→「已平仓」跟踪到底，记仓位与到期日，平仓后出复盘（盈亏、MAE/MFE、错在哪）；本地 JSON 存储。用户说「记一下这笔交易」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# trader-memory-core（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「帮我记一下这次 TSLA 的买入理由」「我持有几个论点、哪些该复查了」
- **用**：给每笔交易建立可追溯的论点记录
- **不用**：自动下单
- **不用**：实时行情（MAE/MFE 需你有价格数据或填）

## 怎么做

1. `python3 scripts/trader_memory_cli.py store ...`（看 `--help` 子命令：list / transition / postmortem）。
2. 建仓时记：论点一句话、失效条件、入场/止损、仓位、复查日。
3. 平仓后跑 postmortem，输出复盘；每周用 weekly-performance-digest 汇总。

## 规则

- 论点与失效条件必须一句话写清（写不清就别买）。
- 状态变更只追加不抹掉历史。

> 价格：MAE/MFE 需要价格序列，上游用 FMP（要 key）。本版可手填，或只用已记录的数据。
