# 开发任务单 · 深海垂钓 v1.2（钓点系统）

> 提交方：游戏策划｜执行方：钓鱼小游戏开发任务｜源方案：`GDD_优化策划方案.html` 三·钓点系统 / 五·版本排期｜目标文件：`index.html`（v1.1 基线 1830 行，单文件）｜批次：v1.2

## 一、本批范围

只做「钓点系统」+ 配套 UI/3D 标识 + 两项 v1.1 遗留修复。GDD 中 v1.2 的其余四条（双风险曲线、鱼缸产出、昼夜 240s、数值口径统一）已在 v1.1 的 T5~T9 提前落地，本批不重复改动。

| 不做 | 原因 |
|---|---|
| 鱼竿/船体模型重做、白昼降饱和、海面降段数、拆 `config.js` | 排入 v1.3 |
| 改委托内容、加成就/排行、改装备/鱼缸价表 | 超出钓点范围 |
| 改 `SPECIES` 的 `weight/score/reqLine` | 钓点只在选鱼函数外乘权重，不动鱼种表 |

## 二、钓点数值表

这张表是本批唯一数值依据，`SPOTS` 常量按此表实现；除表列字段外不得自行加机制。

| ID | 名称 | 解锁声望 | 浮标落点 (x, z) | 咬钩等待 | 普通鱼权重 | 稀有及以上权重 | 夜行鱼 | 大鱼(reqLine≥3) | 鲨鱼计时 | 定位 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | ⚓ 近岸 | Lv1（默认） | (-2.6, -7.2) | ×0.7 | ×1.5 | ×0.6 | 按时段 | ×1 | ×1 | 快节奏、稳收益 |
| 1 | 🪸 礁区 | Lv2（rep≥120） | (0, -10.2) | ×1.0 | ×1 | ×1.3 | **无视时段 + 权重 ×2.5** | ×1 | ×1 | 补夜行图鉴、全天可钓 |
| 2 | 🌊 深水 | Lv3（rep≥480） | (2.6, -13.2) | ×1.35 | ×1 | **×2** | 按时段 | ×1.5 | ×1.4 | 高风险高回报 |

- 权重公式：`f.weight × spotWeight(f) × (boostRare && 稀有及以上 ? 4 : 1)`，诱饵与钓点相乘叠加。
- 「无视时段」：`timeMatch(sp)` 在礁区额外放行 `sp.time==='night'`（白昼鱼仍正常入池），解决图鉴卡夜行鱼。
- 鲨鱼计时：`sharkTimer -= dt * (schoolActive?1.5:1) * SPOTS[save.spot].sharkMul`；**不改** `100+rand*50` 初值与 `90+rand*60` 复位值，近岸/礁区倍率为 1，行为与原版完全一致。
- 解锁用 `repLevel() = 1+floor(sqrt(rep/120))`，与委托加成同源；声望只增不减，无需处理降级。

## 三、改动清单

| ID | 位置 | 具体改法 | 验收断言 |
|---|---|---|---|
| T1 | 存档 `defSave/loadSave`（L374-412）+ `SPECIES` 表后（L441） | 新增 `SPOTS` 常量（照第二节）；存档加 `spot:0`、`spotStats:[0,0,0]`；`loadSave` 校验 `spot` 为 0~2 整数、`spotStats` 为长度 3 数字数组、越界回落默认；**在 `save=loadSave()` 之后**用纯函数 `spotUnlocked(i,rep)` 做 `if(!spotUnlocked(save.spot,save.reputation))save.spot=0` | 老存档（无两字段）载入零报错、`spot=0`；声望不足却存了 `spot=2` 的脏存档自动回落近岸 |
| T2 | `timeMatch` / `pickSpecies`（L713-720） | 加 `spotWeight(sp)`（普通/稀有/夜行/大鱼四个乘数）；`pickSpecies` 的 pool 过滤与累计权重都乘 `spotWeight`；`boostRare` 的 ×4 保留并相乘 | 近岸稀有占比 < 深水；礁区白昼能抽到夜行鱼；诱饵竿稀有占比高于普通竿 |
| T3 | `cast`（L1109-1122）/ `toWait`（L1202）/ `updateShark`（L1053）/ `showCatch`（L1190） | `castTo` 改为落在当前浮标附近 `SPOTS[save.spot].x/z ± .6`（保留小随机，不再用 `±3.5 / -7~-13`）；抛竿时 `save.spotStats[save.spot]++` 并 persist；`toWait` 的 `timer` 乘 `waitMul`；`sharkTimer` 递减乘 `sharkMul`；`catchExtra` 追加「· 钓点名」；抛竿/等待提示带钓点名 | 切钓点后浮漂落点与浮标一致；深水等待明显长于近岸；结算卡显示钓点；使用次数随抛竿累加 |
| T4 | HTML：topRight（L195-203）新增 `#spotChip`；新增 `#spotOverlay`（仿 L330 questOverlay，wideCard + closeX） | chip 文案 `⚓ 近岸 ▾`；面板 3 张 `upCard`：名称/图标、解锁条件、效果逐条、该钓点抛竿次数、选择按钮；未解锁按钮禁用并显示「需声望 LvN（当前 LvM）」；已选中显示「当前钓点 ✅」；`#spotOverlay` 加入 `PANELS` 复用互斥/遮罩/ESC 关闭；首屏规则加第 9 条、`#footer` 加 `G 钓点` | 3 卡齐全无溢出；默认礁区/深水禁用；声望 120 后礁区可选；面板可关闭、与其他面板互斥；手机端复用现有 media query 不改 CSS |
| T5 | 事件（L1709-1735）+ 新增 `selectSpot(i)` | `G` 打开面板；`Digit1/2/3` 直选对应钓点；**仅 `state===S.READY` 允许切换**，其他状态 toast「收竿后再切换钓点」并 return；未解锁时 toast「需声望 LvN」；切换成功 `persist()` + 刷新 chip/面板/浮标 + toast + beep | 战斗中按 2 不生效；READY 按 3 未解锁有提示；解锁后按 2 立即切换并落盘，刷新页面仍保留 |
| T6 | 3D：bobber 之后（L664 附近）新增 `spotBuoys`；`updateSpotBuoys(dt)` 在 animate 调用 | 3 个浮标 Group（球体+锥体+立杆+水平光环），位置取 `SPOTS.x/z`，y 随 `waveH` 浮动；各自配色（近岸绿 / 礁区蓝 / 深水金）；选中者放大+光环脉冲+亮度提高，未解锁灰暗；切换只改材质/缩放，不重建 mesh | 首屏与游戏内均可见 3 个浮标；选中态与 chip 一致；未解锁灰暗；无内存泄漏、无每帧新建对象 |
| T7 | `applyDailyReset`（L419-426）/ `cast` 诱饵分支（L1111-1116） | 修两项遗留：① `logDate` 为空串时只写入今日**不清空** `catches`（老存档首次登录不再丢渔获日志）；② 诱饵 `repopulate(true)` 前若 `schoolActive` 先 `endSchool()`，避免鱼群标记残留 | 老存档首次载入渔获日志保留；诱饵竿后 `schoolChip` 归 0 |
| T8 | 文案与音效 | 切换钓点 toast + beep（复用现有 `showToast/beep`）；`questOverlay` 的 hint 或 `spotOverlay` 里写明「声望 = 累计得分」；`fightHint` 不改 | 所有新增文案可读、无错字；不新增 CSS 类，复用 `.chip/.panel/.wideCard/.upCard/.btn/.closeX` |

## 四、保护清单（v1.1 已标定，禁止改动）

| 参数 | 现值 |
|---|---|
| 张力 / 冲刺 / 反拉扯 | `springForce*.65*(.65+power*.42)*rodAbsorb()`、`(38+size*14)*(.65+power*.18)`、`72` |
| 收线基速 / 回弹 / 绿区 | `2.2+(rod-1)*.45`、`0.18`、26~74 ×1.25 / >74 ×0.85 + 进度回退 |
| 咬钩 / 脱钩 / 昼夜 | 2.2s（前 3 竿 2.8s）、1.2s、240s 且 dayTime 存盘 |
| 数值口径 | 重量 `.6+w/max*.8`、金币 `pts*.6*稀有倍率`、`fishLength()` 体长、稀有倍率表 |
| 价表与节奏 | `LINE_MAX` / `ROD_COST` / `LINE_COST` / `TANK_LEVELS`；鲨鱼 `100+rand*50`、鱼群 `26~40s` / `11~19s` |
| 鱼种表 / 存档 | `SPECIES` 全部字段、`SAVE_KEY='deep_sea_fishing_v2'`、`IMG_DIR` 必须留在脚本最前 |

## 五、已知坑（历史踩过，务必先看）

- `repopulate()` 在 L871 初始化时即调用 → `SPOTS` 常量必须定义在它之前（建议放 L441 SPECIES 表后），否则 TDZ 崩页。
- `schoolActive/schoolFish` 在 L926/508 才声明，`repopulate()` 内部**不可访问** `schoolActive`（TDZ）→ T7 的鱼群复位只能写在 `cast()` 里。
- `loadSave()` 执行时 `save` 尚未赋值 → clamp 必须用不依赖 `save` 的纯函数 `spotUnlocked(i,rep)`，且放在 `save=loadSave()` 之后。
- `timeMatch` 改钓点逻辑后，昼夜切换 `repopulate()` 会按新池重刷，属预期行为，不要额外加缓存。
- 浮标别放到 `z > -2`（会被船体遮挡/超出海面视锥）；材质用 `MeshLambertMaterial`，灰暗改 `material.color`，不要设 `transparent` 影响深度。
- topRight 已有 7 个 chip，手机端 `flex-wrap` 已支持，不要改 `@media`；chip 文案控制在 8 字内。
- headless Chrome 虚拟时间下 rAF 数秒后停止、setTimeout 探针常不执行；DOM 断言用立即执行脚本，多个 Chrome 实例逐个跑，探针页验证完删除。
- 探针注入 JSON 用 `json.dumps(json.dumps(obj))`，不要 `repr().replace("'",'"')`（上一轮踩过，会静默失败）。

## 六、验证流程（执行方必做）

1. 改前 `cp index.html /tmp/index.html.v12.bak`（不要覆盖 v1.1 的 `/tmp/index.html.bak`）；改完 `git diff --stat` 确认只动 `index.html`。
2. 抽取内联 `<script>` 跑 `node --check`。
3. 本地 `python3 -m http.server 8899 --bind 127.0.0.1`（目录 fish），无头 Chrome 截图 4 张：首屏、游戏内（近岸浮标）、钓点面板、解锁深水后的抛竿落点。Chrome 路径 `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`，参数 `--headless --no-sandbox --disable-dev-shm-usage --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --user-data-dir=/tmp/chrome-fish-v12 --window-size=1280,800 --virtual-time-budget=3500 --screenshot=...`；自动点击用注入探针页，验证完删除。
4. `window.onerror` / `unhandledrejection` 零报错：全新存档 + v1.1 老存档双探针（`--dump-dom` 收集）。
5. DOM 断言：3 张卡片、默认近岸、未解锁禁用、声望 120 后礁区可选、切换后 chip/浮标/castTo 一致、面板互斥与关闭、`G` / `1` `2` `3` 行为、老存档 `spot=0`。
6. 权重断言：探针在 IIFE 末尾 `animate();` 之后注入 `window.__dbg={SPOTS,pickSpecies,spotWeight,timeMatch,save,repLevel}`（字符串替换生成，不改源码），三钓点各抽 2000 次统计稀有占比与夜行鱼占比，确认「近岸 < 深水」「礁区白昼含夜行鱼」。
7. 任一处改完运行时报错且无法在合理时间修好 → 回滚 `/tmp/index.html.v12.bak` 并如实说明，不留半成品。

## 七、回报格式与下一批

- 回报：一张表（T1~T8 → 完成/位置/一句话）+ 验证结果逐条结论 + 未完成项与风险。不要长篇总结，不要改资源文件，不要提交 Git。
- 下一批 v1.3：鱼竿与船体模型重做、白昼降饱和与水下景深、海面降段数 / 顶点着色器、拆 `config.js` 存数值表。

