# 给 BGX 维护者 / 后续会话

## 这是什么

`bgx_yatzy` 是 BGX 主仓里 **骰戏（Yatzy / 快艇骰子，1–4 人）** 的**只读镜像仓库**，同时作为 BGX 的 git submodule 挂在 `bgx_yatzy/`。它不是独立应用，不能单独构建。

- 主仓：`git@github.com:squidwantyou/boardgamex.git`
- 镜像：`git@github.com:squidwantyou/bgx_yatzy.git`
- 游戏 id：`yatzy`（显示名 `骰戏`；`name` 字段为「骰戏」）
- 人数：`minPlayers=1, maxPlayers=4`（1–4 人同时行动）
- 可选 Joker：**不启用**
- AI 对手：可选 0–3 个，服务端精确解算器 `precisit/yatzy-solver`（MIT）

## 同步方向

**BGX 主仓 → 本仓库**，单向。不要在 submodule 里直接改规则再指望主仓自动获得；主仓的 `apps/` / `packages/` 才是构建实际读取的代码。

本仓库管理的路径（相对仓库根）：

```
packages/protocol/src/games/yatzy.ts
apps/server/src/games/yatzy/engine.ts
apps/server/src/games/yatzy/ai.ts
apps/server/src/games/yatzy/index.ts
apps/server/src/games/yatzy/engine.test.ts
apps/server/src/games/yatzy/ai.test.ts
apps/server/src/solo.test.ts
apps/web/src/games/yatzy/index.tsx
apps/web/src/games/yatzy/styles.css
apps/web/src/games/yatzy/labels.ts
apps/web/src/games/yatzy/resultImage.ts
apps/server/assets/yatzy-scandinavian.f32.yzt.gz
apps/server/assets/README.md
apps/server/assets/LICENSE-yatzy-solver.txt
apps/web/scripts/e2e-yatzy.mjs
apps/web/scripts/e2e-yatzy-ai.mjs
docs/games/yatzy.md
```

`README.md` / `MANIFEST.md` / `TO_BGX.md` 是本仓库自有文件，不从主仓覆盖。

## 同步步骤（建议）

```bash
cd <bgx-checkout>
pnpm build && pnpm test
node apps/web/scripts/e2e-yatzy.mjs      # 需本地 server
node apps/web/scripts/e2e-yatzy-ai.mjs   # 需本地 server
# 复制上面列出的源码/资源路径到 bgx_yatzy/ 对应位置
cd bgx_yatzy
git add -A
git commit -m "sync: yatzy from BGX <主仓 commit>"
git push
cd ..
git add bgx_yatzy
git commit -m "chore: 前滚 bgx_yatzy 指针"
```

## 框架前提

主仓必须已包含 1–4 人同时行动 / 事件流支持：

- `packages/protocol/src/games/yatzy.ts` 的 catalog 为 `minPlayers=1,maxPlayers=4`
- `packages/protocol/src/index.ts`：`MatchView.solo`、`MatchSummary.solo`、`ProfileResult 'solo'`、`ProfileMatch.solo`、`PlayerProfile.stats.solo`
- `apps/server/src/matches.ts`：1–4 人房；`rematch` 复制座位、沿用 `visibility`，发起重开者成为新房主
- `apps/server/src/profiles.ts`：按实际入座人数判定单人；1 人记 `solo`，2–4 人记胜负平
- `packages/game-kit/src/web.ts`：`GamePanelProps.events?: GameEvent[]`
- `packages/game-kit/src/server.ts`：`GameEngine.botCount?` / `botAction?`
- `apps/server/src/matches.ts`：`botCount` 补座、`scheduleBots` 串行调度、`resumeBotMatches` 重启恢复、`rematch` 过滤 bot
- `apps/server/package.json`：`yatzy-solver@1.0.0`；`apps/server/assets/` 精确 f32 表（gzip 4.5MB）
- `apps/web/src/pages/MatchPage.tsx`：把 update 事件传入 Panel，并按 `view.seq` 去重（React StrictMode socket 重挂载）
- 前端：`useLobby.selectedSolo`；`Preview` / `Lobby` 公开/私密两个入口；`ProfilePage` 单人/私密标签

如果这些不存在，先合并主仓对应提交，再拷本仓库源码。

## 验证清单

- 大厅与游戏内显示名为「骰戏」，规则第一条说明它是世界流行的「快艇骰子」（Yatzy / Yahtzee）
- 首页「选一桌」四个游戏在桌面一行显示，窄屏横向滚动
- `pnpm --filter @bgx/server test`：Yatzy 18 项 + AI 2 项 + 1–4 人框架 6 项
- `pnpm test`：全量 102 项（14 files）
- `e2e-yatzy.mjs`：1/2/4 人、公开旁观、私密不进大厅、同时行动、等待、下一轮重置、终局排名、逐格原始骰面、主页 solo/胜负平、reversi 兼容
- 对局页玩家标签页可切换只读查看，实况每条事件只出现一次（StrictMode 不重复）
- 终局「保存战绩图」下载 1080×1350 PNG，含当前玩家每格原始五颗骰子、名次/总人数
- AI 房：开局后按选项补 1–3 个 AI 座位，AI 自动行动到 15 轮；`e2e-yatzy-ai.mjs` 9 项通过
- 既有 `e2e-plane-bomb.mjs` 通过，确认没有破坏多人游戏
- 浏览器看等待页、对局页、终局页、`/p/:id`，桌面 1440 和移动 390 各一次

## 注意

- 公开房必须允许旁观（只读 `view`）；私密房不要出现在大厅。
- 一人骰戏在主页仍是 `result: 'solo'`；2–4 人按唯一最高分记胜负，同分记平。`winner` 在单人/平局时是 `null`，不是 0。
- `rematch` 沿用原房间的 `visibility`，不要重新强制 private；发起重开者是新房主。测试在 `apps/server/src/solo.test.ts`。
- 旧对局没有 `diceByCategory` 时战绩图显示 `—`，不要假设字段一定存在。
- 不要提交构建产物、`node_modules`、本地数据库或 `dist/`。
