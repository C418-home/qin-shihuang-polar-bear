# 《始皇北巡》v2 · 接手与继续开发说明

> 更新时间：2026-12-16（Asia/Shanghai）
> **当前状态：v2.0.0 修订二已实施、已构建、已通过验收并发布到公网。仍在进行中的设计/施工线仅剩可选的后续打磨（其他名将、真人音乐、额外浏览器真机验证等），不是当前游戏可玩性的阻塞。**

## 30 秒恢复上下文

- 工作目录：`D:\Deepseek工作区\新建文件夹 (9)`；当前产品入口 `dist/v2.html` / `dist/index.html` / `v2.html`（三者字节相同，单文件离线游戏，1,315,823 字节，SHA-256 `9fd4e4311e4749a08acff252c15b61db6f942e40883bd90581f9d9bfd5af1133`）。
- 公网仓库：`C418-home/qin-shihuang-polar-bear`（GitHub Pages，主入口为 v2 `index.html`；旧 `game.html` 仍是 v1）。
- 用户目标原文：“按照已有方案读取内容，制作游戏并发布到网上，要求高质量，高娱乐，并优化当前画风，建模”。用户随后明确要求不换对话、继续完成整个任务和游戏，并授权直接发布；**旧文档中“等待批准进入 M0”“不得构建/发布”的闸门已被用户本轮明确授权覆盖。**
- 本轮做法：保留 v1 与 R3 样机不动；读取 `docs/v2/03`（数值宪法）、`09`（荆轲十二招）、`11/12`（契约与任务卡）后，以独立工程 `src/v2/**` 实施可玩的 v2.0，而不是按旧 R5 39 张任务卡逐项生成形式化证据。**旧 `docs/v2/12-R5` 的任务勾选/门禁表没有逐项回填**；实际交付范围与差异见 `docs/v2/13-v2交付与验收记录.md`。
- 当前版本已实现：v2 UI/中军帐四页、档案迁移与 44 项经济/档案单测、三层驰道/Boss 引擎 14 项单测、连续墙迷宫/八向输入 24 项单测、WebAudio 原创合成音乐、单文件打包；共 **82/82 单测通过**；桌面/移动 E2E 与真实键盘迷宫通关均通过（`build/e2e-*.mjs`，退出 0、0 异常、0 console error）。
- 关键文件：`src/v2/core/{economy,profile,runnerFlow,runnerEngine,intent,mapView}.js`、`src/v2/render/{stage,runnerScene,mazeScene,post}.js`、`src/v2/art/{toolkit,jingke,models-friends}.js`、`src/v2/{app.js,style.css,index.template.html,audio.js}`、`tooling/build-v2.mjs`、`test/v2/*.test.mjs`、`build/e2e-*.mjs`、`v2-shots/**`。
- 本轮修复过的关键真实缺陷（不要再回退）：① 事件队列 `queueEvent` 中载荷 `type` 覆盖事件名，已改为 `Object.assign({atMs}, data, {type})`；② `shiftLane` 曾禁止 Boss 战换道，已移除；③ 太阳充能判定用了未更新的 `state.sunCharges`，统一用 `state.starCharges` 并在初始 state 初始化为 0；④ Boss 血量低于锁血线时未触发转场，已修；⑤ 迷宫起始相机被墙封死导致白熊遮屏，已改为抬高机位俯看并保留角色；⑥ 旧经济 `spendRetinue` 会随丁口扣减最大寿命（-3/丁口），同文测试期望已按此机制修正；⑦ 默认 `createRunResources` 强制至少保留蒙恬，测试整军再战需设 `state.generalState.mengtianUsed=true`；⑧ 驰道障碍 builder 将字符串车道 `'left'|'mid'|'right'` 直接做 `(l - 1) * LANE_X` 得 NaN，全部模型/警示带不渲染——已统一走 `laneWorldX(lane)`，并修 `passGate` 的 `openLane`（字符串）与数字 index 比较错误；⑨ 障碍只显示到前方 8m（引擎窗口 105m+场景阈值 8m）——引擎窗口扩至 155m、场景显示 `-14m < z ≤ 155m`，并新增赤金/青玉警戒晶标+光柱；⑩ Boss 自动普攻原为定时直接扣血——现每 1.2s 生成 `AUTO_BULLET` 实体弹丸，约 0.4s 飞行后命中才 `dealBossDamage`；场景用 16 个对象池球体+光晕+尾焰渲染 `snap.entities.projectiles`；⑪ 迷宫第三人称/第一人称右向量取反（A 向右、D 向左）及第一人称摇杆转向反向——已改 `rx=-cos, rz=sin`、A/Left 增大 heading、D/Right 减小、摇杆右转减 heading；E2E 自动机同步更新。手游驰道改为上/左/右/下滑动（跳/换道/战吼），缓行/疾驰/技能/回春/过云梯收进右侧边栏；⑫ 读招卡原 236px/手机164px+长说明遮挡画面——桌面缩至200px、手机118×99隐藏说明与kind标签，top200px不压荆轲血条；⑬ 新增 `#rGearBtn`（与音乐/暂停同为 `.icon-btn`，手机36×36、桌面38×38，位于音乐/暂停上方/之前）；`applyRunnerHudCollapse` 切换 `#runner-hud.is-collapsed`，只保留 Boss 血条+右上三键，收起时 Boss 血条置顶（桌面top18、手机top8/left8/right52），点齿轮或桌面 H 键恢复；手机展开态 Boss 血条改 right52 避免压住暂停键；⑭ 读招卡仅在存档首次 Boss 战显示：`bossStart` 累加 `profile.counters.bossFights` 并保存、`state.runnerReadCardOn=(bossFights===1)`，`updateRunnerHud` 要求 `runnerReadCardOn && !boss.retryUsed`；整军再战/第2、3次战斗隐藏，清档后重置。
- 发布后如继续迭代：改 `src/v2/**` → `node tooling/build-v2.mjs` → 单测与相关 `build/e2e-*.mjs` → 用 `tooling/publish/pages-publish.mjs C418-home/qin-shihuang-polar-bear main "<message>" index.html=dist/index.html v2.html=dist/v2.html README.md=README.md ...` 发布（需本机 `gh` 登录 `C418-home`）。不要自动 git commit/push（未做本地 git）。

## 已完成并验证的内容

| 领域 | 实现 | 证据 |
| --- | --- | --- |
| 首屏/中军帐/视觉 | 深蓝鎏金雪原首屏、白熊与宫灯松林、四页中军帐（总览/迷宫/帝国编成/设置与存档）、响应式 1440 与 390 | `v2-shots/smoke-landing.png`、`01-hub-dashboard.png`、`02-hub-{maze,empire,settings}.png`、`m01–m07*.png`；`e2e-flow.mjs`、`e2e-mobile.mjs`、`e2e-hub.mjs` |
| 驰道 | 三层三车道、栈口换层 1.8s 无人伤云星、10 障碍（实体模型+警戒晶标/警示带）、市场 3 选 1/重抽/购牌、九卡、七球、合纵、六技能/四将、三星金+太阳、六百米荆轲 Boss 五段十二招、锁血、破绽、整军再战；Boss 普攻可见 3D 金球 0.4s 飞行命中扣血 | `test/v2/runnerEngine.test.mjs` 14 项；`build/e2e-boss.mjs`、`e2e-result.mjs`、`e2e-bullets.mjs`、`e2e-obstacles.mjs`；截图 `03–05、12–21、26` 与 `obs-*.png` |
| 迷宫 | 3 章 × 6 层、连续墙堪舆、25 线视野扇区、三视角、八向摇杆/键盘、星符/宝匣/金币/冰刺/裂纹/雪魈/天门；真实键盘自动通关并结算 | `test/v2/{mapView,intent}.test.mjs` 24 项；`e2e-maze.mjs` 键盘移动/长啸/一视/折叠/暂停；`e2e-maze-run.mjs` 真实 WASD 通关 34.4s，星符 1/1，永久入账 +122 星金/+120 国望（`22-maze-real-run.png`） |
| 成长/档案 | 新档、归一化、v1 满配退款 5880 迁移、幂等防重复、原子结算、导出导入、清档二次确认、居民→管理、国望/编成/技能/将领 | `test/v2/{economy,profile}.test.mjs` 44 项；`e2e-result.mjs`、`e2e-hub.mjs` |
| 画风/建模 | 新 runner/maze 3D 场景、连续墙与宫灯松林、荆轲程序化骨骼与动作、5 类军士模型、ACES/泛光/暗角/颗粒后期、调光避免白熊过曝 | `v2-shots/` 桌面与手机实机截图（具体见 README 嵌入式展示图） |
| 发布 | 单文件构建（Three r170 内联、0 外链），发布到 GitHub Pages | 见本文末尾“发布记录” |

## 本轮验收命令（可重现）

```powershell
$node = 'C:\Users\36081\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe'
& $node tooling/build-v2.mjs
& $node --test test/v2/economy.test.mjs test/v2/profile.test.mjs test/v2/mapView.test.mjs test/v2/intent.test.mjs test/v2/runnerEngine.test.mjs
# 依次运行（每项退出码 0；日志最好重定向到 build/e2e-*.log 保存）
& $node build/e2e-flow.mjs
& $node build/e2e-boss.mjs
& $node build/e2e-result.mjs
& $node build/e2e-maze.mjs
& $node build/e2e-hub.mjs
& $node build/e2e-mobile.mjs
& $node build/e2e-maze-run.mjs
& $node build/e2e-maze-keys.mjs
& $node build/e2e-mobile-runner.mjs
& $node build/e2e-bullets.mjs
& $node build/e2e-obstacles.mjs
& $node build/e2e-hud.mjs
```

结果：82/82 单测通过；`e2e-flow/boss/result/maze/hub/mobile/maze-keys/mobile-runner/bullets/obstacles` 均退出 0、不可捕获异常 0、console error 0；`e2e-maze-run` 真实输入通关（34.3s）。修订二新增 `e2e-hud`：桌面/手机真实点击齿轮、收起只剩 Boss 血条+三工具键、Boss 血条置顶不重叠、再点恢复；手机读招卡 118×99 且 top200 不压血条；首次战斗读招卡显示、retryUsed 隐藏、同一存档重载后第2/3次战斗均隐藏（bossFights 2/3），0 异常；`e2e-flow/boss/result/bullets/mobile-runner/mobile` 回归全部通过。新证据：`e2e-maze-keys` 实际按键验证 A 向 +x、D 向 -x；`e2e-mobile-runner` 实际触控验证四向滑动（上跳/左右换道/下滑战吼）与侧栏缓行/疾驰；`e2e-bullets` 逐帧记录第一枚弹丸 `t=1300ms` 生成 `z=-1.6`、`t=1692ms` `z=-10.22` 且 HP 仍 1600、`t=1700ms` 命中 HP 变 1566（400ms 飞行）；`e2e-obstacles` 截图确认实体障碍与警戒晶标可见。旧 `build/debug-*.mjs`、`build/e2e-*.mjs` 保留为调试/验收工具；`build/engine-smoke.mjs` 为早期 smoke，不是正式测试。

## 已知边界（不阻塞当前发布）

- 只在 Windows Edge Chromium（1440×900 和 390×844 触控模拟）验证；未做 Firefox/Safari 真机、读屏无障碍审计和真实 GPU 性能矩阵。WebAudio 启动无异常，但未做音频感知质量验收（音色/听感需人耳确认）。
- 荆轲是 v2 唯一完整 Boss（李信/章邯/尉缭为随行能力，无独立 Boss 战）；R5 中完整三将 Boss 本就非必做。当前游戏的免费歌词是原创占位词与合成衬音，不是真人演唱。
- Boss 胜利、编户结算由 `e2e-result.mjs` 用 `_debug.enterBoss/setBossPhase/setBossHp` 快速压测；十二招逻辑与规避窗口由引擎测试验证，P1/P2 锁血与阶段转场实机验证；未做人工连续 10 分钟完整试玩录像。
- 迷宫真实 WASD 通关测试只覆盖第 1 章第 1 层；其余 17 层由生成器与地图单测/旧压测覆盖（可继续用 `e2e-maze-run.mjs` 改层号验证）。`e2e-maze-run` 的自动机只走星符至天门，宝匣收集未在该脚本中完成（`e2e-result` 校验了宝箱与结算字段）。
- 视觉仍为程序化/低模风格（非外部美术资产）；如果需要主机级素材，可后续引入授权模型，但会改变单文件体积与离线约束。
- R5 的历史 39 张任务卡/67 项测试/门禁表没有逐项映射与签收；如未来需要正式流程审计，可据 `docs/v2/13` 补映射，不影响当前可玩发布。
- 构建与 E2E 为本地 Node/Edge 脚本，直接依赖本机 `C:\Users\36081\...` Edge/Node 路径；换环境需修改脚本中的路径或 PATH。发布脚本依赖本机 `gh` 对 `C418-home` 的登录权限。

## 可选下一步（按价值排序）

1. 人耳听感调音与移动端真实设备触摸/横竖屏回归；检查音频首次交互后的延迟。
2. 补第 2–18 层 + 有雪魈/陷阱/裂纹层的自动通关脚本，或延长 `e2e-maze-run` 收集宝匣；做一小时试玩平衡（Boss 伤害/蓝耗/市场价值）。
3. 若产品继续迭代：追加更多名将 Boss、更多荆轲走位/弹幕可读性优化、排行榜/每日挑战（保持纯本地优先）、可选高画质建筑细模。
4. 如仅维护：保持三份构建副本同步，修改后重跑 82 单测与至少 flow/boss/result/maze/mobile/maze-keys/bullets/mobile-runner，再发布。

## 发布记录

- 主入口：https://c418-home.github.io/qin-shihuang-polar-bear/ （v2 完整游戏，`index.html`）
- 直连 v2：https://c418-home.github.io/qin-shihuang-polar-bear/v2.html
- 旧 v1 保留：https://c418-home.github.io/qin-shihuang-polar-bear/game.html
- 发布文件：`index.html`, `v2.html`, `showcase-v2.png`, `showcase-v2-boss.png`, `showcase-v2-runner.png`, `showcase-v2-maze.png`, `showcase-v2-mobile.png`, `showcase-v2-mobile-maze.png`, `showcase-v2-obstacles.png`, `README.md`, `NEXT_ROUNDS_HANDOFF.md`, `docs/v2/13-v2交付与验收记录.md`。
- **发布提交**：`d2c9e952b279998dcf361244eb5b397b9aceaae2`（`release: v2.0.0 single-file game, showcase, README and handoff`，2026-12-16 19:24 北京时间）；GitHub Pages build `built`。本地没有执行任何 git commit/push。
- **线上验收**：GitHub API 确认远端 `index.html`/`v2.html` blob `bcb4f325fdfab61a2d938ca29d0eccf60319b9d7`、1,306,756 字节；公网根入口完整下载后 SHA-256 与本地 `dist/index.html` 一致（`46e0e81ee7f9e879…`）；`build/e2e-public.mjs` 用 Edge headless 加载公网根入口成功进入 `landing`，标题正确、1 个 WebGL Canvas、0 未捕获异常、0 console error/warning。网络从本机访问 GitHub Pages 较慢（下载约 105 秒），但内容与本地一致。截图使用 `showcase-v2.png` / `v2-shots/smoke-landing.png`（本地稳定态）；`24-public-live.png` 是转场中瞬间截图，不建议用于宣传。
- **修订一发布（2026-12-16 晚）**：提交 `3f7aeda262893226f99961c80566e680ee43bde6`（`release: v2.0.0 rev1 visible hazards, 3D boss bullets, mobile sidebar gestures, maze AD fix`，北京时间 19:58:34），GitHub Pages build `built`。远端 `index.html`/`v2.html` blob `433c04f820e7a99e0bd16ea1c4df2d4b3979a0a6`、1,312,889 字节；公网根入口下载 SHA-256 `0F7BEFDEFC97B99023EC284251929AD6600F6452D25D5B174C36F237259383D9` 与本地一致；`build/e2e-public.mjs` 线上加载成功（landing、1 Canvas、0 异常/0 console error）。发布 11 个文件含更新后的 README/HANDOFF/docs 与 6 张 showcase 图。
- **修订二发布（2026-12-16 晚）**：提交 `0021a8dee2698998b4f9f8546156a0d82bc7f133`（`release: v2.0.0 rev2 compact read card, gear collapse HUD, first-fight-only read card`，北京时间 20:21:18），GitHub Pages build `built`（20:22:02）。远端 `index.html`/`v2.html` blob `db2b314cb69bf2cdcc44f397bc3324944799a5ad`、1,315,823 字节；公网根入口下载 SHA-256 `9FD4E4311E4749A08ACFF252C15B61DB6F942E40883BD90581F9D9BFD5AF1133` 与本地一致；`build/e2e-public.mjs` 线上加载成功（landing、1 Canvas、0 异常/0 console error）。发布 8 个文件含更新后的 README/HANDOFF/docs、showcase-v2-boss 与两张 HUD 展示图。

## 旧资料的定位

- `prototype/ui-r3/**` 是设计样机与 3D 工坊历史交付，仍可打开作为视觉参考，不是当前游戏运行依赖。
- `docs/v2/00–12` 是前 5 轮方案/数值/契约文档：数值与冻结规则仍是依据，但其中“等待批准进入 M0”“v2 尚未写代码”的状态说明均已被本轮实际交付取代；**以本文件、README 和 `docs/v2/13` 为准**。
- `docs/README-v1-archive.md` 是上一版 README 原文；根 `始皇北巡.html`、旧 `index.html`（本地旧 v1）、`game.html` 等 v1 文件未被本轮覆盖，保留历史回滚。
