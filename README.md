# Agent Platform

**本地多 agent 第三方上游 skill 管理平台：快照同步、兼容补丁、运行时软链与启停控制。**

[职责分工](#职责分工) · [高频命令](#高频命令) · [支持的 Runtime](#支持的-runtime) · [上游策略与验证](#上游策略与验证)

> [!NOTE]
> 本仓只管理**第三方上游 skill 快照与运行时分发**，不存放自研 skill（自研 skill 位于 [`agent-skills`](https://github.com/yuanhaorannnnnn/agent-skills)）。安装脚本只替换 repo-managed symlink，遇到同名普通目录会拒绝覆盖。

---

## 职责分工

| 仓库 | 定位 | 负责内容 |
|---|---|---|
| [`agent-skills`](https://github.com/yuanhaorannnnnn/agent-skills) | 自有 skill 产品 | 自研工作流与工具 skill（`neutralize`、`traceback`、`acquisition` 等） |
| **`agent-platform`**（本仓） | 第三方 skill 治理层 | `migration/upstream-manifest.yaml` 上游清单、本地快照同步、runtime symlink、全局/单端 disable 状态 |
| [`scaffold`](https://github.com/yuanhaorannnnnn/scaffold) | 独立 Shell 基座 | 默认位于 `~/scaffold`（可用 `SCAFFOLD_DIR` 覆盖）；本仓内 `scaffold/` 仅作不破坏 Git 历史的 legacy 保留 |

---

## 高频命令

仓库根目录运行（需 Python 3 与 PyYAML）：

```bash
# 1. 查看当前禁用状态（全局或按上游筛选）
bash scripts/show_disabled_status.sh
skill-status --upstream <upstream>

# 2. 按全局或单个 agent 启停上游 skill
skill-disable [--agent <agent>] <upstream> <skill>
skill-enable  [--agent <agent>] <upstream> <skill>

# 3. 同步指定上游快照并刷新软链
python3 scripts/sync_upstream_skills.py --upstream-id impeccable
bash scripts/install_links.sh
```

---

## 支持的 Runtime

| Agent | Runtime 目录 |
|---|---|
| `agents` | `~/.agents/skills` |
| `claude` | `~/.claude/skills` |
| `codex` | `~/.codex/skills` |
| `kimi` | `~/.kimi/skills` |
| `pi` | `~/.pi/agent/skills` |

---

## 上游策略与验证

[migration/upstream-manifest.yaml](migration/upstream-manifest.yaml) 显式声明每个外部来源的三项治理属性：

- `ownership: owned | forked | subscribed` — 内容演进归属
- `update_policy: pinned | tracking` — 固定快照或跟踪上游分支
- `local_patch: true | false` — 同步时是否应用兼容补丁（例如当前启用的 curated bundle 为 Ponytail 五件套，同步时自动移除 Codex 不支持的 `argument-hint`，不暴露 `ponytail-gain` 或 plugin hooks）

<details>
<summary><strong>目录结构、运行时状态文件与测试入口</strong></summary>

```text
scripts/
├── disable_upstream_skill.sh       # skill-disable / skill-dis
├── enable_upstream_skill.sh        # skill-enable / skill-en
├── show_disabled_status.sh         # skill-status / skill-disabled
├── install_links.sh                # 创建并校验 runtime symlink
├── sync_upstream_skills.py         # 同步单个上游
├── sync_all_upstreams.py           # 批量同步全部上游
└── install_upstream_sync_timer.sh  # 定时同步安装脚本
migration/upstream-manifest.yaml    # 上游清单与 curated skill 追踪
tests/test_sync_upstream_skills.py  # 上游同步规则单测
```

运行时未跟踪目录：`state/disabled-upstreams.yaml`（禁用状态）、`upstream/`（上游快照）、`upstream/.disabled/`（物理禁用区）。

验证命令：

```bash
python3 -m unittest discover -s tests -p 'test_*.py'
```

</details>
