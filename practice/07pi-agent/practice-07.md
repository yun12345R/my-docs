# 实践课 7：Pi Agent 小组协作开发与交叉评审记录

- 姓名：王栋新（GitHub：`yun12345R`）
- 小组：SAD-OpenStudy（第 3 组，5 人）
- 小组仓库：https://github.com/SAD-OpenStudy/pi-hunnu-2026
- 小组 Project 看板：https://github.com/orgs/SAD-OpenStudy/projects/1
- 实践 06 需求 Issue：https://github.com/SAD-OpenStudy/pi-hunnu-2026/issues/1
- 本人负责任务 Issue：https://github.com/SAD-OpenStudy/pi-hunnu-2026/issues/2
- 课程仓库实践 07 提交：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/567

---

## 一、本人负责模块实现与交付（成员 3：C-01 / C-02 / C-04）

按照小组需求文档分工，本人在独立分支 `feat/task-progress-summary` 通过 Pi 扩展接口在 `.pi/extensions/workbench-tasks/` 下完成模块开发与验证，全程未改动课程版 Pi 核心代码：

1. **核心能力实现**
   - **C-01 任务跟踪**：实现 `/tasks` 命令与 `workbench_task` 工具，支持待办的增改查、标记验证与状态流转，并基于 `session_tree` 事件实现会话分支切换（`/tree`）后的状态重建与对齐。
   - **C-02 单次任务进度**：实现 `/progress` 命令，将单次任务划分为「初始化 → 执行取证 → 摘要 → 交付」四阶段，实时统计当前阶段、已完成项与缺口。
   - **C-04 任务摘要**：实现 `/summary` 命令，汇总修改文件（含 Windows 路径归一化）、产出物登记、会话耗时与未验证项，同时通过 `pi.events` 暴露统一只读快照契约（`workbench:tasks:request` / `workbench:tasks:updated`），并监听 `workbench:screenshot:captured` 自动将截图落盘产物纳入摘要。
2. **验证与合并情况**
   - **本地自测**：Vitest 单元测试 `8/8` 全部通过；在课程版 Pi `v1.5.2` RPC 模式下加载扩展并测试无 UI / 空会话边界场景正常。
   - **交叉评审与合入**：经组员 `Ottor1` 复跑四项验收用例及 8 项单元测试并给出 `APPROVED` 评审意见后，本人回应评审记录并将 PR #3 合入 `main` 分支（合并提交 `0ffcbdeb`，功能提交 `6ac4e39067e817bdb686284d14329a3dfca430f0`）。

---

## 二、交叉复测与评审贡献（评审成员 4 PR #10：C-03 / C-05）

按照组内循环评审分工（成员 3 评审成员 4），本人在 Windows 11 / Node `v24.18.0` / 课程版 Pi `v1.5.2` 环境下对成员 4 `cv123456807` 的 PR #10（分支 `feat/workbench-metrics`，提交 `e0aaca61d62025a2a89d6259485a8f12bf838de5`）进行了交叉复测与代码评审：

1. **改动范围核对**：确认 `git diff origin/main --name-only` 仅新增 `.pi/extensions/workbench-metrics/` 下 5 个文件，未改动课程版 Pi 核心代码。
2. **实测复核项目**
   - 运行 `node .pi/extensions/workbench-metrics/smoke.ts`：输出 `workbench-metrics smoke passed: 22 checks`，退出码 `0`。
   - 课程版 Pi 扩展加载：通过 RPC `get_commands` / `get_state` 验证正常注册 `usage`、`repo`、`estimate`、`metrics` 四条命令，`stderr` 为空。
   - Git 目录与非 Git 目录对比（C-05）：Git 目录返回 `available: true`、改动统计与最近 5 条提交；非 Git 目录返回 `available: false` 及「仓库状态不适用：当前目录不是 Git 仓库」。
   - 多扩展共存与回归：同时加载 `workbench-tasks` 与 `workbench-metrics` 运行 RPC `get_commands`，7 条扩展命令共存无冲突，`--version` 输出 `1.5.2`，`node scripts/check-ts-relative-imports.mjs` 退出码 `0`。
3. **评审结论**：提出 2 条不阻塞合并的后续联调建议（`session_start` 补充初始快照刷新及 `ctx.hasUI` 保护；README 命令表补充 `/estimate` 说明），提交 `APPROVED` 评审结论。

---

## 三、贡献证据链接

- 功能实现 PR（已评审合入 `main`）：https://github.com/SAD-OpenStudy/pi-hunnu-2026/pull/3
- 组员实测评审（APPROVED）：https://github.com/SAD-OpenStudy/pi-hunnu-2026/pull/3#pullrequestreview-6232653562
- 本人回应评审记录：https://github.com/SAD-OpenStudy/pi-hunnu-2026/pull/3#issuecomment-7502059438
- 功能提交记录：https://github.com/SAD-OpenStudy/pi-hunnu-2026/commit/6ac4e39067e817bdb686284d14329a3dfca430f0
- 交叉评审成员 4 的 PR（已合入 `main`）：https://github.com/SAD-OpenStudy/pi-hunnu-2026/pull/10
- 本人交叉复测评审记录（APPROVED）：https://github.com/SAD-OpenStudy/pi-hunnu-2026/pull/10#pullrequestreview-6244326964
- 小组任务 Issue：https://github.com/SAD-OpenStudy/pi-hunnu-2026/issues/2
- 课程仓库实践 07 个人提交：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/567
