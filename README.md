# 始皇北巡 · 玄冰试炼 v2

> **v2.0.0 已实施并发布**：御白熊踏雪、三层驰道破荆轲十二招、三章十八层连续墙玄冰迷宫。单文件离线可玩，零运行时依赖、零外链请求。

![始皇北巡 v2 首屏](showcase-v2.png)

## 立即游玩

| 入口 | 地址 | 说明 |
| --- | --- | --- |
| **在线主入口（推荐）** | https://c418-home.github.io/qin-shihuang-polar-bear/ | `index.html` 即 v2 完整游戏（单文件，约 1.25 MiB） |
| **在线直连 v2** | https://c418-home.github.io/qin-shihuang-polar-bear/v2.html | 与主入口字节相同 |
| **在线 v1 旧版（保留）** | https://c418-home.github.io/qin-shihuang-polar-bear/game.html | 上一阶段完整单机版，保留旧链接与对照 |
| **本地直接打开** | [dist/v2.html](dist/v2.html) · [dist/index.html](dist/index.html) | 双击即可离线游玩；同字节副本 [v2.html](v2.html) |
| 源码仓库 | https://github.com/C418-home/qin-shihuang-polar-bear | GitHub Pages 发布 |

**画质/性能**：Windows Edge Chromium 实测桌面 1440×900 与模拟手机 390×844；其余浏览器/真机尚未实测。
**声音**：需要首次点击/按键后启动 WebAudio；配乐与音效为原创程序化合成，歌词为原创占位词，**不是真人演唱**。

## 三种玩法

- **极地巡游**：自由行走的 3D 雪原，四机位、三天象切换，可跳跃、长啸，手机触控。
- **玄冰驰道**：三层三车道闯关（山脊 / 云栈 / 谷驿）。十种障碍、自动飞行攻球、六种主动/被动技能、四名将领、九张军需牌、固定三星金与「永远的太阳」。600m 名将试炼——荆轲五段十二招，P1 6s → 鱼肠雨转场 → P2 7s → 绝命千刃转场 → P3 7.4s，锁血 66%/33%，可破架势、整军再战一次。胜利携带随军丁口进入结算，编户为永久人口或授田，挣国望、解新编成。
- **玄冰迷宫**：3 章 × 6 层 = 18 层。连续墙全域堪舆、25 线 DDA 视野扇区、三视角（三巡驾/一御目/二观礼）、八向摇杆「松手锁向续行 + 圆心停步」；寻找全部星符开启天门，宝匣、金币、冰刺机关、裂纹冰墙、巡逻雪魈；通关入账星金与国望并记录首次通关。

**默认键位**

| 场景 | 操作 |
| --- | --- |
| 驰道 | `A/D` 换道 · `W` 驰道/疾驰（切回巡航）· `S` 缓行 · `Space` 跳跃 · `F` 栈口换层 · `Q` 技能一 · `E` 技能二 · `R` 回春丹 · `P/Esc` 暂歇 |
| 迷宫 | `WASD` / 方向键八向移动 · `Shift` 疾行 · `Space` 跳跃 · `R` 长啸（震裂冰墙/震退雪魈）· `V` 切换视角 · `Esc/P` 暂歇；手机左摇杆 + 右侧动作簇 |
| 巡游 | `WASD` 行走、`Shift` 加速 · 鼠标拖拽/滚轮镜头 · `Space` 跳 · `R` 长啸 · `V` 机位 · `F` 天象 · `H` 隐藏界面 |

## 实机画面

| 荆轲·图穷匕见（三车道读招 + 5 段 12 招时间轴） | 玄冰驰道（三层三车道 + 白熊御驾） |
| --- | --- |
| ![Boss 战](showcase-v2-boss.png) | ![驰道](showcase-v2-runner.png) |
| **玄冰迷宫·松风回廊** | **手机 390×844·摇杆与玄冰堪舆** |
| ![迷宫](showcase-v2-maze.png) | ![手机迷宫](showcase-v2-mobile.png) |

## 视觉与建模升级

- **统一深蓝鎏金雪原美学**：从大字号宋体标题、金漆按钮、玉璧/漆器/宫灯纹样到响应式 HUD；中军帐四页（总览、迷宫、帝国编成、设置与存档）。
- **新 3D 场景层**：`src/v2/render/runnerScene.js` 三层轨道、障碍/拾取物池、荆轲舞台与预警灯带/刀光/锁定线；`src/v2/render/mazeScene.js` 连续墙金顶 + 冰芯、宫灯松林、星符/宝匣/机关/天门、雪魈与三视角避墙相机。
- **真实程序化 3D 模型**：复用并接入 `art/jingke.js`（荆轲 313 网格 / 约 3.7 万三角面的绑定骨架与 13 组动作）和 `art/models-friends.js` 五类军士模型；白熊御驾沿用 v1 高精度模型并重调 arena 灯光/泛光，保留毛白与金甲细节。
- **统一后期**：ACES 色调映射 + UnrealBloom 选择性辉光 + 暗角/颗粒/冷暖分离/危险红边。
- **WebAudio 原创合成**：四套情绪配乐（巡游/驰道/名将/迷宫）、五声/节奏合成与 20+ 音效；不引入外部音频文件。

## 验证证据

**自动化测试（2026-12-16）**

- 单元测试：**81 / 81 通过，0 失败**（`node --test test/v2/*.test.mjs`）。分布：经济/档案迁移 44 项、连续墙地图与八向输入 24 项、驰道与 Boss 引擎 13 项；本文件发布前对 `runnerEngine` 的核对覆盖换道/Boss 十二招、锁血、太阳、三技能、军需台、整军再战。
- 桌面 E2E：`build/e2e-flow.mjs`（首屏/中军帐四页/驰道运行/暂停）、`build/e2e-boss.mjs`（军需台重抽购牌→Boss→锁血转场）、`build/e2e-result.mjs`（Boss 胜→编户结算→入账；迷宫结算→入账）、`build/e2e-maze.mjs`（移动/长啸/一称/折叠地图/暂停）、`build/e2e-hub.mjs`（编成转职、导出导入、清档确认、画质切换）均退出 0，**0 未捕获异常 / 0 console error**。
- 真实输入迷宫通关：`build/e2e-maze-run.mjs` 只用真实 `WASD` 键盘沿 BFS 路径走到星符，天门打开，穿过天门触发三级结算并永久入账（34.4s，1/1 星符，星金 +122、国望 +120；非调试传送）。
- 移动端：`build/e2e-mobile.mjs` 在 390×844 触控模拟中，真实触控进入中军帐、启动驰道、显示七键；迷宫摇杆按下滑动触发方向锁存并移动（z 向位移 1.79m），无横向溢出（scrollWidth=innerWidth=390）。
- 单文件体积：**1,306,756 字节**（1.247 MiB），SHA-256 `46e0e81ee7f9e879…`；运行时无外链库/图片/音频请求。Three.js r170 内联。

**边界与说明**

- 本环境未做真实音频率采集、Firefox/Safari 真机、读屏无障碍专项与多设备 GPU 性能矩阵。
- Boss 完整胜利用 `_debug` 快速置血检验了阶段与 UI 结算；十二招规避/锁血/重试由引擎单测与实机演示分别验证，没有进行 10 分钟人工全流程试玩录像。
- 荆轲为 v2 唯一完整 Boss；其余将领为编成/加护效果，不含独立 Boss 战。
- 本仓库为纯本地单机：无账号/云存档/联机/内购/广告/遥测；存档在 `localStorage`，可导出/导入 JSON 与清空（旧 v1 档案备份保留、迁移不覆盖 v1 键）。
- 旧 v1 文件、原型与历史文档未删除；本轮以独立 `src/v2/**` 与 `tooling/build-v2.mjs` 实施。旧总说明归档于 [docs/README-v1-archive.md](docs/README-v1-archive.md)。
- 详细交付与验收记录：[docs/v2/13-v2交付与验收记录.md](docs/v2/13-v2交付与验收记录.md)；接手说明：[NEXT_ROUNDS_HANDOFF.md](NEXT_ROUNDS_HANDOFF.md)。

## 工程结构与命令

```text
src/v2/
  core/      economy.js profile.js runnerFlow.js runnerEngine.js intent.js mapView.js
  render/    stage.js runnerScene.js mazeScene.js post.js
  art/       toolkit.js jingke.js models-friends.js
  app.js     index.template.html style.css audio.js
tooling/build-v2.mjs    esbuild 打包 → 内联 CSS/JS/Three → dist/v2.html、dist/index.html、v2.html
test/v2/               economy / profile / mapView / intent / runnerEngine
build/e2e-*.mjs        桌面/移动端/迷宫真实输入/结算验收（Edge headless + 原生 CDP）
v2-shots/              桌面 1440×900 与移动 390×844 实机截图
showcase-v2*.png       README 用展示图
```

```powershell
# 构建（使用本会话 Node 24.22.3；任意 Node ≥20 + esbuild 可重现）
node tooling/build-v2.mjs
# 全部单元测试
node --test test/v2/economy.test.mjs test/v2/profile.test.mjs test/v2/mapView.test.mjs test/v2/intent.test.mjs test/v2/runnerEngine.test.mjs
# 浏览器 E2E（需先构建；使用 tooling/cdp-client.mjs 启动 Edge headless）
node build/e2e-flow.mjs
node build/e2e-boss.mjs
node build/e2e-result.mjs
node build/e2e-maze.mjs
node build/e2e-maze-run.mjs
node build/e2e-mobile.mjs
node build/e2e-hub.mjs
```

> 自由巡游、旧 v1 基线、R3 展示样机与历史设计文档仍保留在工作区；本 README 只描述当前已发布 v2。
