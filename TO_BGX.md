# 给 BGX 维护者 / 后续会话

## 这是什么

`bgx_yatzy` 是 BGX 主仓里单人 Yatzy 的**只读镜像仓库**，同时作为 BGX 的 git submodule 挂在 `bgx_yatzy/`。它不是独立应用，不能单独构建。

- 主仓：`git@github.com:squidwantyou/boardgamex.git`
- 镜像：`git@github.com:squidwantyou/bgx_yatzy.git`
- 游戏 id：`yatzy`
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
- `apps/server/src/matches.ts`：单人创建/重开强制 private，公开列表过滤 solo
- `apps/server/src/profiles.ts`：单人终局记 `solo`，不计胜负
- 前端：`useLobby.selectedSolo`，`Preview` / `Lobby` / `MatchPage` / `ProfilePage` 单人分支
- `apps/web/src/games/types.ts`：`GameUiMeta` 带 `minPlayers` / `maxPlayers`

如果这些不存在，先合并主仓的单人支持提交，再拷本仓库源码。

## 验证清单

- `pnpm --filter @bgx/server test`：Yatzy 13 项 + 单人框架 3 项
- `pnpm test`：全量 1507 项
- `e2e-yatzy.mjs`：创建私密、开始、3 次掷骰、填 15 格、终局、主页 solo、多人游戏仍非 solo
- 既有 `e2e-plane-bomb.mjs` 通过，确认没有破坏多人游戏
- 浏览器看等待页、对局页、终局页、`/p/:id`，桌面和移动各一次

## 注意

- 单人房即使客户端传 `public` 也会被服务端强制 `private`；不要只靠前端隐藏。
- 单人 `winner` 是 `null`，不是 0；主页用 `result: 'solo'` 区分，避免被算成胜/负/和。
- `rematch` 也要保持单人房私密；测试在 `apps/server/src/solo.test.ts`。
- 不要提交构建产物、`node_modules`、本地数据库或 `dist/`。
