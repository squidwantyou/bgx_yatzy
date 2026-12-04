# 给 BGX 维护者 / 后续会话

## 这是什么

`bgx_yatzy` 是 BGX 主仓里单人骰戏（Yatzy / 快艇骰子）的**只读镜像仓库**，同时作为 BGX 的 git submodule 挂在 `bgx_yatzy/`。它不是独立应用，不能单独构建。

- 主仓：`git@github.com:squidwantyou/boardgamex.git`
- 镜像：`git@github.com:squidwantyou/bgx_yatzy.git`
- 游戏 id：`yatzy`（显示名 `骰戏`；`name` 字段为「骰戏」）
- 人数：`minPlayers=1, maxPlayers=1`（单人）
- 可选 Joker：**不启用**

## 同步方向

**BGX 主仓 → 本仓库**，单向。不要在 submodule 里直接改规则再指望主仓自动获得；主仓的 `apps/` / `packages/` 才是构建实际读取的代码。

本仓库管理的路径（相对仓库根）：

```
packages/protocol/src/games/yatzy.ts
apps/server/src/games/yatzy/engine.ts
apps/server/src/games/yatzy/index.ts
apps/server/src/games/yatzy/engine.test.ts
apps/server/src/solo.test.ts
apps/web/src/games/yatzy/index.tsx
apps/web/src/games/yatzy/styles.css
apps/web/src/games/yatzy/labels.ts
apps/web/src/games/yatzy/resultImage.ts
apps/web/scripts/e2e-yatzy.mjs
docs/games/yatzy.md
```

`README.md` / `MANIFEST.md` / `TO_BGX.md` 是本仓库自有文件，不从主仓覆盖。

## 同步步骤（建议）

```bash
cd <bgx-checkout>
pnpm build && pnpm test
node apps/web/scripts/e2e-yatzy.mjs   # 需本地 server
# 复制上面 9 个路径到 bgx_yatzy/ 对应位置
cd bgx_yatzy
git add -A
git commit -m "sync: yatzy from BGX <主仓 commit>"
git push
cd ..
git add bgx_yatzy
git commit -m "chore: 前滚 bgx_yatzy 指针"
```

## 框架前提

主仓必须已包含单人支持：

- `packages/protocol/src/index.ts`：`isSoloGame`、`MatchView.solo`、`MatchSummary.solo`、`ProfileResult 'solo'`、`ProfileMatch.solo`、`PlayerProfile.stats.solo`
- `apps/server/src/matches.ts`：单人创建/重开不再强制 private；公开/私密由创建者选择，重开沿用原可见性；公开列表包含公开 solo
- `apps/server/src/profiles.ts`：单人终局记 `solo`，不计胜负
- 前端：`useLobby.selectedSolo`；`Preview` / `Lobby` 提供公开/私密两个入口；`MatchPage` 公开 solo 可旁观/聊天；`ProfilePage` 同时显示单人/私密标签
- `apps/web/src/games/types.ts`：`GameUiMeta` 带 `minPlayers` / `maxPlayers`

如果这些不存在，先合并主仓的单人支持提交，再拷本仓库源码。

## 验证清单

- 大厅与游戏内显示名为「骰戏」，规则第一条说明它是世界流行的「快艇骰子」（Yatzy / Yahtzee）
- 首页「选一桌」四个游戏在桌面一行显示，窄屏横向滚动
- `pnpm --filter @bgx/server test`：Yatzy 14 项 + 单人框架 4 项（含 1 条重开回归）
- `pnpm test`：全量 1508 项
- `e2e-yatzy.mjs`：公开 solo 进大厅并可旁观、私密 solo 不进大厅、开始、3 次掷骰、填 15 格、终局、逐格原始骰面、主页 solo、多人游戏仍非 solo
- 终局「保存战绩图」下载 1080×1350 PNG，每格画出填入时的五颗骰子
- 既有 `e2e-plane-bomb.mjs` 通过，确认没有破坏多人游戏
- 浏览器看等待页、对局页、终局页、`/p/:id`，桌面和移动各一次

## 注意

- 公开 solo 房必须允许旁观（只读 `view`），不要在前端把非座位用户挡掉；私密 solo 房不要出现在大厅。
- 单人 `winner` 是 `null`，不是 0；主页用 `result: 'solo'` 区分，避免被算成胜/负/和。
- `rematch` 沿用原房间的 `visibility`，不要重新强制 private；测试在 `apps/server/src/solo.test.ts`。
- 旧对局没有 `diceByCategory` 时战绩图显示 `—`，不要假设字段一定存在。
- 不要提交构建产物、`node_modules`、本地数据库或 `dist/`。
