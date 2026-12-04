# bgx_yatzy — 单人骰戏（Yatzy / 快艇骰子，BGX 版）

BGX 平台上的单人 **骰戏（Yatzy，快艇骰子）** 实现快照：**规则引擎 + 共享协议/Zod 校验 + React 计分表 + 单测 + e2e + 文档**。

骰戏就是世界流行的「快艇骰子」（Yatzy，北美常称 Yahtzee）：5 颗骰子、15 个格子，一个人也能开局。

- 1 人局，5 颗六面骰，15 个计分格、15 个回合
- 每回合最多掷 3 次；可保留/放回任意骰子，可提前停止
- 上区（一点~六点）小计 ≥ 63 奖励 50；下区 9 格（一对、两对、三条、四条、小顺、大顺、葫芦、机会、Yatzy）
- 不启用可选 Joker / 额外 Yatzy 规则
- 无对手、无胜负：完成后计入 BGX 玩家主页的「单人」记录，不计胜/负/和
- 单人房可选公开（大厅可进、可旁观、公开房可聊天）或私密（只凭邀请链接）；保留等待页，房主点「开始游戏」后 `setup`

## 说明：这是插件源码快照，不是独立应用

本仓库只含 Yatzy 插件本身的源码、测试与文档；它依赖 BGX 的框架（`@bgx/protocol` 核心类型、`apps/server/src/games/types.ts`、`apps/server/src/matches.ts`、Web 宿主等），**不能单独 `pnpm build`**。

要运行/验证，请把文件按下列路径拷回一份**已支持单人模式**的 BGX 检出（即包含 `isSoloGame`、`MatchView.solo`、`ProfileMatch.solo` / `stats.solo` 的版本）。

## 目录结构

本仓库按 BGX 仓库原路径镜像，方便直接拷回：

```
packages/protocol/src/games/yatzy.ts    catalog、视图、动作、Zod schema、15 格常量
apps/server/src/games/yatzy/            engine.ts + index.ts + engine.test.ts
apps/server/src/solo.test.ts            单人框架回归测试（创建/开始/终局/主页/重开）
apps/web/src/games/yatzy/               index.tsx + styles.css + labels.ts + resultImage.ts（战绩图逐格原始骰子）
apps/web/scripts/e2e-yatzy.mjs          端到端脚本
docs/games/yatzy.md                     规则、状态、动作、接入与验证
```

## 接入 BGX

把 `packages/`、`apps/`、`docs/` 下同名文件按原路径拷进 BGX 仓库（覆盖同名文件即可），然后：

```bash
cd <bgx-checkout>
pnpm install
pnpm --filter @bgx/protocol build
pnpm --filter @bgx/server build
pnpm --filter @bgx/web build
```

插件由 BGX 的 loader 自动发现（`apps/server/src/games/yatzy/index.ts` 导出 `plugin`），前端由 `import.meta.glob('./*/index.tsx')` 自动发现；不需要改 `registry.ts`、`MatchPage` 或 `Lobby`。

### 单人模式的框架前提

- `packages/protocol/src/index.ts` 有 `isSoloGame(meta)`；`MatchView` / `MatchSummary` 有 `solo` 字段；`ProfileResult` 含 `'solo'`，`ProfileMatch` 有 `solo`，`PlayerProfile.stats` 有 `solo`。
- `apps/server/src/matches.ts` 不再强制单人房私密；公开/私密由创建者选择，重开沿用原可见性；公开大厅会列出公开 solo 房。
- `apps/server/src/profiles.ts` 把已结束的单人局记为 `result: 'solo'`，不计胜负平。
- 前端 `useLobby` 暴露 `selectedSolo`；`Preview` / `Lobby` 提供公开/私密两个入口；`MatchPage` 公开 solo 可旁观/聊天，`ProfilePage` 同时显示「单人」「私密」标签。

如果目标 BGX 还没有这些改动，需要先合并对应的单人支持提交；本仓库不包含框架层文件，避免覆盖宿主。

## 验证

```bash
cd <bgx-checkout>

# 引擎 + 单人框架测试
pnpm --filter @bgx/server test

# 本地服务（另开终端；用已构建的 server）
DB_PATH=/tmp/bgx-yatzy.db PORT=8790 HOST=127.0.0.1 node apps/server/dist/index.js

# 端到端：创建 → 开始 → 掷骰/保留 → 填 15 格 → 主页统计
BGX_ORIGIN=http://127.0.0.1:8790 BGX_BASE_PATH= BGX_SOCKET_PATH=/socket.io \
  node apps/web/scripts/e2e-yatzy.mjs
```

最近一次验证（2026-12-04）：

| 项目 | 结果 |
|---|---|
| 引擎单测 | 14 passed |
| 单人框架测试 | 4 passed（含 1 条重开回归） |
| 全量单测 | 23 files / 1508 tests passed |
| `e2e-yatzy.mjs` | 18 项全部 PASS（含公开旁观 / 私密不进大厅 / 逐格骰面） |
| 既有炸飞机 e2e | 全部 PASS（多人兼容） |
| 战绩图 | 1080×1350 PNG，每格原始五颗骰子，纯前端下载 |
| 浏览器 1440×1000 / 390×844 | 等待页、对局、终局、`/p/:id` 均正常，无 pageerror / 横向溢出 |

## 设计要点

- 计分函数 `scoreCategory(category, dice)` 是纯函数；上区、对子、两对、三条/四条、顺子、葫芦、机会、Yatzy 都有独立单测。
- `YatzyState` 存 5 颗骰子、保留标记、`rollsUsed`、`round`、已填分数、每格填入时的原始骰面 `diceByCategory`、`finished`；JSON 可序列化。
- 填完一格后引擎立刻自动开始下一回合并掷出新骰子；事件流是 `scored` + `rolled`，第 15 格是 `scored` + `game_over`。
- `winner` 恒为 `null`，`resignable` 恒为 `false`，`turn` 未结束时为 0；`rankings` 仅用于记录单人分数。
- 前端只渲染 `view` 并发动作；所有合法性（回合、格子、掷骰次数）由服务端 `reduce` 再判一次。
- 终局「保存战绩图」用 Canvas 在浏览器本地绘制并下载，不上传服务器、不新增接口；旧对局没有逐格骰面时显示 `—`。

## 维护约定

- **BGX 主仓是唯一事实来源**；本仓库是快照。修规则/UI 时先在 BGX 主仓改，跑完测试，再同步到这里，避免两份代码漂移。
- 同步时保留本 README / MANIFEST / TO_BGX.md；只覆盖源码路径。
- 提交信息建议写清「同步自 BGX <commit>」，方便回溯。
