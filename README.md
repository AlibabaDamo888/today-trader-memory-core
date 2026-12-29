# today-trader-memory-core

```yaml
skill: trader-memory-core
repo: https://github.com/AlibabaDamo888/today-trader-memory-core
for: Today (todayai.cn) local skill
category: finance
what: "交易论点账本：把每个想法从「筛选出来的候选」→「已建仓」→「已平仓」跟踪到底，记仓位与到期日，平仓后出复盘（盈亏、MAE/MFE、错在哪）；本地 JSON 存储。"
use_when:
  - "「帮我记一下这次 TSLA 的买入理由」「我持有几个论点、哪些该复查了」"
  - "给每笔交易建立可追溯的论点记录"
not_for:
  - "自动下单"
  - "实时行情（MAE/MFE 需你有价格数据或填）"
triggers:
  - "记一下这笔交易"
  - "我的交易论点列表"
  - "哪些该复查了"
  - "生成本周复盘"
skill_path: ~/.today/skills/user/trader-memory-core/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-trader-memory-core.git ~/.today/skills/user/trader-memory-core
commands:
  - "读 references/upstream-skill.md 的完整流程（tradermonty/claude-trading-skills）"
input: "论点条目（JSON）+ CLI 操作"
output: "交易论点库 + 复盘报告"
runtime: "Python 3（scripts/trader_memory_cli.py，标准库 + jsonschema）；FMP 价格可选（要 key，本版不用）"
upstream: https://github.com/tradermonty/claude-trading-skills
upstream_stars: "11,340"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（2026-12-28：11,340 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-trader-memory-core.git ~/.today/skills/user/trader-memory-core
```

说「记一下：TSLA 300 买入，理由是新车型周期，失效条件是跌破 270」。

## 实测（2026-12-28，Today Linux 沙箱）

`trader_memory_cli.py --help` 实测可用（store/ingest/review 子命令）；纯本地存储。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/export_memory_positions.py
scripts/fmp_client.py
scripts/fmp_price_adapter.py
scripts/thesis_ingest.py
scripts/thesis_review.py
scripts/thesis_store.py
scripts/trader_memory_cli.py
scripts/references/field_mapping.md
scripts/references/reconciliation-export.md
scripts/references/thesis_lifecycle.md
scripts/thesis_store_parts/lifecycle.py
scripts/thesis_store_parts/locking.py
scripts/thesis_store_parts/persistence.py
scripts/thesis_store_parts/positions_equity.py
scripts/thesis_store_parts/positions_futures.py
scripts/thesis_store_parts/queries.py
scripts/thesis_store_parts/validation.py
```

## 致谢

- 上游：[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

## 许可证

MIT，见 `LICENSE`。
