# bgx_yatzy — 骰戏（Yatzy / 快艇骰子，1–4 人，BGX 版）

BGX 平台上的 **1–4 人同时行动骰戏（Yatzy，快艇骰子）** 实现快照：**规则引擎 + 共享协议/Zod 校验 + React 标签页/实况/计分表 + 单测 + e2e + 文档**。

骰戏就是世界流行的「快艇骰子」（Yatzy，北美常称 Yahtzee）：5 颗骰子、15 个格子。支持 1–4 人：一人也能开局；多人则同一轮各自掷骰、各自填一格，等所有人都填完才进入下一轮，最后比总分。

- 1–4 人，每人独立 5 颗六面骰、15 个计分格、15 个回合
- 每回合最多掷 3 次；可保留/放回任意骰子，可提前停止
- 上区（一点~六点）小计 ≥ 63 奖励 50；下区 9 格（一对、两对、三条、四条、小顺、大顺、葫芦、机会、Yatzy）
- 不启用可选 Joker / 额外 Yatzy 规则
- 终局按总分排名：唯一最高分获胜，同分并列；一人局在 BGX 玩家主页仍记「单人」，2–4 人记胜负平
- 房间可选公开（大厅可进、可旁观、公开房可聊天）或私密（只凭邀请链接）；保留等待页，房主点「开始对局」后 `setup`
- 对局页用玩家标签页切换计分表，右侧「实况」显示掷骰/保留/填分/每轮开始

## 说明：这是插件源码快照，不是独立应用

本仓库只含 Yatzy 插件本身的源码、测试与文档；它依赖 BGX 的框架（`@bgx/protocol` 核心类型、`apps/server/src/games/types.ts`、`apps/server/src/matches.ts`、Web 宿主等），**不能单独 `pnpm build`**。

要运行/验证，请把文件按下列路径拷回一份**已支持 1–4 人同时行动 / 事件流**的 BGX 检出。

## 目录结构

本仓库按 BGX 仓库原路径镜像，方便直接拷回：

```
packages/protocol/src/games/yatzy.ts    catalog、多玩家视图、动作、Zod schema、15 格常量
apps/server/src/games/yatzy/            engine.ts + index.ts + engine.test.ts
apps/server/src/solo.test.ts            1–4 人接入框架回归测试（创建/开始/同时行动/主页/重开）
apps/web/src/games/yatzy/               index.tsx + styles.css + labels.ts + resultImage.ts
apps/web/scripts/e2e-yatzy.mjs          端到端脚本（23 项）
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

### 1–4 人同时行动的框架前提

- `packages/protocol/src/games/yatzy.ts` 的 `yatzyCatalog` 为 `minPlayers=1, maxPlayers=4`；`MatchView`/`MatchSummary` 带 `solo` 字段（骰戏为 false）。
- `apps/server/src/matches.ts` 支持 1–4 人房；`start` 按实际人数 `setup`；`rematch` 复制座位、沿用 `visibility`，发起重开者成为新房主。
- `apps/server/src/profiles.ts` 按实际入座人数判定单人：1 人 `result='solo'`、`stats.solo`，2–4 人按胜负平；不再依赖 `isSoloGame(meta)`。
- `packages/game-kit/src/web.ts` 的 `GamePanelProps` 有可选 `events`；`apps/web/src/pages/MatchPage.tsx` 把对局 update 的事件流传入 Panel，并用 `view.seq` 去重（React StrictMode 下 socket effect 会重挂载）。
- 前端 `useLobby` 暴露 `selectedSolo`；`Preview` / `Lobby` 提供公开/私密两个入口；`MatchPage` 公开房可旁观/聊天；`ProfilePage` 同时显示单人/私密标签。

如果目标 BGX 还没有这些改动，需要先合并对应提交；本仓库不包含框架层文件，避免覆盖宿主。

## 验证

```bash
cd <bgx-checkout>

# 引擎 + 1–4 人框架测试
pnpm --filter @bgx/server test

# 本地服务（另开终端；用已构建的 server）
DB_PATH=/tmp/bgx-yatzy.db PORT=8790 HOST=127.0.0.1 node apps/server/dist/index.js

# 端到端：公开房 → 两人同时行动 → 一轮结束 → 15 轮 → 主页
BGX_ORIGIN=http://127.0.0.1:8790 BGX_BASE_PATH= BGX_SOCKET_PATH=/socket.io \
  node apps/web/scripts/e2e-yatzy.mjs
```

最近一次验证（2026-12-05）：

| 项目 | 结果 |
|---|---|
| 引擎单测 | 18 passed |
| 1–4 人框架测试 | 5 passed（含非房主重开回归） |
| 全量单测 | 13 files / 99 tests passed |
| `e2e-yatzy.mjs` | 23 项全部 PASS（含 1/2/4 人、公开旁观 / 私密不进大厅 / 同时行动 / 逐格骰面） |
| 既有炸飞机 e2e | 全部 PASS（多人兼容） |
| 战绩图 | 1080×1350 PNG，当前玩家每格原始五颗骰子，纯前端下载 |
| 浏览器 1440×1000 / 390×844 | 2/4 人标签页、实况、等待/对局/终局、`/p/:id` 均正常，无 pageerror / 横向溢出 |

## 设计要点

- 计分函数 `scoreCategory(category, dice)` 是纯函数；上区、对子、两对、三条/四条、顺子、葫芦、机会、Yatzy 都有独立单测。
- `YatzyState` 存共享 `round` 和 `players[]`：每人 `dice/held/rollsUsed/scores/diceByCategory`；旧单人存档通过 `normalize()` 迁移。
- 回合屏障：每人本轮最多填一格；先填完的人 `waiting=true`、`dice=[]`；所有人填完后 `round+1`，重置骰子但保留分数和逐格骰面。
- 终局 `winner` 返回唯一最高分座位，同分/单人返回 `null`；`turn` 恒为 `null`，`resignable` 恒为 `false`。
- 前端只渲染 `view` 并发动作；所有合法性（座位、轮次、格子、掷骰次数）由服务端 `reduce` 再判一次。
- 终局「保存战绩图」用 Canvas 在浏览器本地绘制并下载，不上传服务器、不新增接口；旧对局没有逐格骰面时显示 `—`。

## 维护约定

- **BGX 主仓是唯一事实来源**；本仓库是快照。修规则/UI 时先在 BGX 主仓改，跑完测试，再同步到这里，避免两份代码漂移。
- 同步时保留本 README / MANIFEST / TO_BGX.md；只覆盖源码路径。
- 提交信息建议写清「同步自 BGX <commit>」，方便回溯。
