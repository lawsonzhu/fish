# 开发任务单 · 深海垂钓 v1.3（观感打磨 · 鱼竿 + 船体模型重做）

> 提交方：游戏策划｜执行方：钓鱼小游戏开发任务｜源方案：`GDD_优化策划方案.html` 二·观感细节 / 三·观感与工程 / 五·版本排期｜目标文件：`index.html`（v1.2 基线 1960 行，单文件）｜批次：v1.3

## 一、本批范围

**鱼竿与船体模型一起重做，同一批同一验收**（用户点名）。模型换了光照必须同步调，故附观感配套与两项低风险性能项。

| 做 | 不做 |
|---|---|
| T1 船体重做、T2 鱼竿重做、T3 白昼降饱和/水下景深/底部提示、T4 海面降段数 + 鱼模型复用 | 首屏三步图示与前 3 竿气泡引导、拆 `config.js`、改玩法/数值/UI 结构、改资源文件 |

排 v1.4 的理由：引导改首屏 HTML 结构、拆 `config.js` 改变单文件加载结构，回归面大，建议单独一批；GDD 的「稀有度兑现 / 引导首屏半透明」已在 v1.1 完成。

## 二、现状诊断（实拍 + 源码）

| 对象 | 问题 | 源码 |
|---|---|---|
| 船 | 中央一整块亮米色平面（`floor` 1.9×3.7，色 `0xa8855c`）占满视野，像木板桌；船体是方块 + 4 棱锥，无船形 | L674-685 |
| 竿 | 单根 `Cylinder(.006,.035,3.16)` 近黑色细针；卷线器是米色小圆柱；无握把/线轮/导环 | L686-693 |
| 画面 | 白昼过亮、天空发白、远山与海面缺层次；底部 footer 文字 rgba(.75) 仍偏淡 | L567/599-601/633-647/100 |

## 三、建模规格 · 船体（T1）

这张表是船体重做的唯一依据；**全部部件挂在 `boatGroup` 下**，坐标是船体局部坐标（相机在 (0,1.45,+.75) 朝 -z，所有部件 z ∈ [-3.2,+2.2]、y ∈ [-.55,+.55]）。

| 部件 | 几何做法 | 色值 | 坐标 / 尺寸 |
|---|---|---|---|
| 船壳 | 自定义 `BufferGeometry`：沿 z 取 7 个站位，每站为「左舷缘(-w,.42) → 龙骨(0,-.5) → 右舷缘(w,.42)」V 形截面，相邻站连成三角面；`flatShading:true`，`side:DoubleSide` | `0x6b4a2f` | z=-3.2/-2.6/-1.8/-.6/+.8/+1.8/+2.2，半宽=.12/.55/.95/1.12/1.12/1.0/.85 |
| 舷缘护木 | 左右各 6 段 `Cylinder(.055)` 顺站位折线连接 | `0x39281a` | y≈.42，沿舷缘 |
| 舱内底 | 暗色 `Box(1.8,.04,4.2)` | `0x243239` | y=-.25 |
| 纵向踏板 | 左右各一条 `Box(.55,.06,3.4)`（**替代原整块亮平面**） | `0x77583a` | x=±.62, y=.02, z=-.2 |
| 横向肋骨 | 5 道 `Box(1.7,.05,.07)` | `0x5a4028` | z=-2.2/-1.2/-.2/.8/1.6, y=.06 |
| 座板 | 2 条 `Box(1.9,.1,.4)` + 4 根 `Cylinder(.04)` 支撑 | `0x5a4028` | z=+.95 / -.65, y=.38 |
| 船头 | 三角艏板 + 系缆桩 `Cylinder(.06,.06,.26)` + 小横杆 | `0x39281a` | (0,.5,-2.9) |
| 尾板 | `Box(1.7,.5,.12)` | `0x5a4028` | (0,.15,2.15) |
| 细节 | 缆绳圈 `Torus(.22,.04)` 平放、2 个橙白浮球 `Sphere(.13)` 挂舷侧、木桶 `Cylinder(.26,.28,.34)`、船灯 `Sphere(.08)` 暖色 | `0x8a6a45 / 0xe07a3c / 0x3f2c1d` | 分布 x=±.8, z=-1.5~+1.2，散点摆放不挡视线 |
| 删除 | 原 `hull` 方块、`bow` 4 棱锥、`floor` 整块亮平面、原两条舷墙 Box | — | — |

材质整体降亮：`wood 0x8b623c→0x6b4a2f`、`inner 0xa8855c→0x77583a`、`dark 0x5c4129→0x39281a`。**不得出现大面积 `MeshBasicMaterial` 亮色平面**。Mesh 总数 ≤ 45，不新建贴图。

## 四、建模规格 · 鱼竿（T2）

竿挂 `rodGroup`（`camera` 子物体），局部坐标：
```js
const a=new THREE.Vector3(0,0,0), b=new THREE.Vector3(-.18,.62,-3.1);
const dir=b.clone().sub(a), len=dir.length();
const q=new THREE.Quaternion().setFromUnitVectors(new THREE.Vector3(0,1,0), dir.clone().normalize());
// 部件：position = a.clone().addScaledVector(dir, t); quaternion.copy(q);
```

| 部件 | 几何 / 材质 | 沿竿 t |
|---|---|---|
| 竿身 4 段（渐变收细） | `Cylinder(.062,.062,len*.12,12)` 深碳灰 `0x2b3138`；`Cylinder(.055,.062,len*.18,12)` 软木 `0xb08a5a`；`Cylinder(.022,.048,len*.38,10)` 海竿蓝灰 `0x213b4d`；`Cylinder(.006,.022,len*.32,10)` 同色 | 0~.12 / .12~.30 / .30~.68 / .68~1 |
| 握把防滑纹 + 金箍 | 3 道 `Torus(.052,.006)`；2 道 `Torus(.03,.005)` 金 `0xc9a24a` | t=.16/.22/.28；t=.30/.68 |
| 导线环 | 5 个 `Torus(.035,.006,6,12)`，环面法线沿 `dir`（金属 `0xd9e2e8`）；末端 .04 | t=.55/.70/.82/.92/1 |
| 纺车轮 | 轮脚 `Box(.03,.14,.03)`；线杯 `Cylinder(.11,.11,.09,20)` 银 `0xb9c6cf`；挡板 `Cylinder(.13,.13,.012,20)` 深蓝 `0x2d4a5e`；摇柄 `Box(.16,.02,.02)` + 握球 `Sphere(.03)` 灰 `0x8d9aa3`；绕线 3 圈 `Torus(.105,.004)` 白 `0xe8eef2` | t≈.20，整体向下偏移 -.10 |
| 竿尖 | 保持原值 | `rodTipLocal=(-.18,.62,-3.1)` |

**硬约束**：`rodGroup.position(.56,-.5,-1.35)` / `rotation(-.12,-.32,-.16)` 不变；`rodTipLocal`、`getRodTip()`、`updateLine()`、`cast()` 里 `castFrom` 逻辑一律不动；竿身总长与端点不变，否则鱼线起点、抛竿起点、物理锚点全错位。Mesh 总数 ≤ 30。

## 五、改动清单

| ID | 位置 | 改法 | 验收断言 |
|---|---|---|---|
| T1 | `buildBoat()`（L674-685） | 按第三节重做，删大平面；物理体与层级不动 | 游戏内截图无大块米色平面；船壳呈 V 形有船头；外部俯视/侧视看得到舷缘、座板、浮球、木桶 |
| T2 | `buildRod()`（L687-693） | 按第四节重做 | 鱼竿可辨认为「软木握把 + 蓝灰竿身 + 银色纺车轮 + 多个导环」；鱼线仍从竿尖连到浮漂 |
| T3 | 渲染基础 L555-560 / 天空 L567 / 灯光 L599-601 / 海面色 L646-647 / 雾与昼夜 L1030 附近 / CSS L100 | `toneMappingExposure 1.08→.92`；`SKY_DAY` 三色→`0xe7c69b/0x79b3d4/0x1c538f`；`SEA_DAY→0x1f6d94`、`DEEP_DAY→0x0a3a56`；白昼 `dirLight 1.05→.88`、`hemi 1.0→.85`（夜晚仍按 nightAmt 衰减）；`Fog(0x8fbdd2,60,280)`，白昼/夜切换色同步；y=-5.2 加半透明深蓝景深平面 `0x0a3550` opacity .18（在鱼下方、深海平面上方，不遮挡）；`#footer/#compass` 颜色→rgba(.94) + 深色 text-shadow | 白昼截图明显更深、有远景层次；夜间鱼发光仍可见；底部文字可读；浮标/鱼/钓点浮标不被景深平面遮挡 |
| T4 | `SEA_SEG`（L633）/ `makeFishMesh`（L938） | `84→56`（顶点 7225→3249，`updateSea` 每帧遍历与法线计算约减 55%）；`makeFishMesh` 按 `sp.id` 缓存模板 Group，用 `clone(true)` 复用 geometry/material（**见第六节坑**） | `seaGeo` 顶点数=(56+1)²；同 id 两次 `makeFishMesh` 返回不同 Group 但共享 geometry 引用；模板数 ≤9；鱼尾摆动正常；鱼缸不受影响 |
| T5 | 文案 / 音效（不动 UI 结构） | 规则页第 9 条、footer、`fightHint` 不改；仅在 `buildBoat/buildRod` 加必要注释 | 所有既有面板、快捷键、钓点、委托、结算行为与 v1.2 完全一致 |
| T6 | 回归自测 | 按第七节逐项 | 见下 |

## 六、保护清单（禁止改动）

| 类别 | 现值 |
|---|---|
| 物理与层级 | `boatBody` Box(1.1,.38,2.1)、`buoyPts`、`updateBoatPhysics`、`boatGroup` 每帧由主循环同步的两行、`camera.position/rotation` 两行 |
| 竿 / 线 | `rodGroup` position/rotation、`rodTipLocal(-.18,.62,-3.1)`、`getRodTip()`、`updateLine()` 26 点插值、`fishLine` 起点 |
| v1.2 钓点 | `SPOTS` 全部数值、浮标位置与材质、`castTo`、`spotWeight`/`timeMatch`、`spot`/`spotStats` 存档与 clamp |
| 玩法手感 | 张力/冲刺/反拉扯 72/收线基速/回弹/绿区/咬钩 2.2s/脱钩 1.2s/昼夜 240s/重量系数/金币公式/鲨鱼与鱼群节奏/价表/`SPECIES` 全字段 |
| 存档与资源 | `SAVE_KEY='deep_sea_fishing_v2'`、`IMG_DIR` 位置（脚本最前）、老存档兼容 |

## 七、已知坑（务必先看）

- `buildTank()` 重建前 `tankGroup.traverse(...dispose())` 会销毁它 traverse 到的**所有** geometry/material → 缓存模板**只能**用于主场景 `makeFishMesh`；`buildTank()` 里 `buildFishModel(sp)` 的独立调用**保持原样**，绝不改成 clone 模板，否则升级/放生鱼缸会把主场景鱼模型一起销毁。
- Three.js r128 的 `Object3D.copy` 用 `JSON.parse(JSON.stringify(userData))`；模板里 `userData.tailPivot` 是 THREE.Group（含 `parent` 循环引用），直接 `clone(true)` 会抛错 → 缓存前先 `tpl.userData.tailPivot.name='tailPivot'; tpl.userData.tailPivot=null;`，clone 后 `g.userData.tailPivot=g.getObjectByName('tailPivot')`。
- `buildFishModel(sp)` 的 `night=sp.time==='night'` 按鱼种固定，缓存键只需 `sp.id`，不用加时段。
- `removeFish()` 只 `scene.remove(mesh)`，**不要** dispose 共享 geometry/material。
- 船体几何必须挂 `boatGroup`（不是 `scene`），否则不随船摇晃；船头 z<-3.4 会顶到画面中央并挡住近岸浮标。
- 竿是 `camera` 子物体、局部坐标很小，别用世界坐标写死；改 `rodTipLocal` 会让鱼线/抛竿/物理锚点全错位。
- 海面 `SEA_SEG` 改后 `seaBase` 数组随之变，`updateSea` 用 `seaPos.count` 遍历即可，不要写死 7225。
- 景深平面 y=-5.2 必须低于鱼群（鱼 y=-1~-3）且高于 `deepSea`(y=-6)，并 `depthWrite:false`，否则会把鱼洗白或挡住。
- headless Chrome 虚拟时间下 rAF 数秒后停止；DOM 断言用立即执行脚本；多个 Chrome 实例逐个跑；探针 JSON 用 `json.dumps(json.dumps(obj))`；探针页验证完删除。

## 八、验证流程（执行方必做）

1. 改前 `cp index.html /tmp/index.html.v13.bak`（不要覆盖 `/tmp/index.html.bak`、`/tmp/index.html.v12.bak`）；改完 `git diff --stat` 确认只动 `index.html`。
2. 抽取内联 JS 跑 `node --check`。
3. 起本地服务（8899 若已有 200 直接复用），无头 Chrome 截图 **6 张**：首屏、游戏内默认视角（鱼竿+船）、钓点面板、**外部俯视 45°**、**外部侧视**、鱼竿特写。外部机位做法：生成探针页时把主循环里 `camera.position.set(...)` / `camera.rotation.set(...)` 两行字符串替换为 `camera.position.set(6,3,2); camera.lookAt(0,0,-1);`（俯视改 `(5,4,3)`），**只改探针页，源码不动**，验证完删除探针。Chrome 参数沿用 v1.2 任务单。
4. `window.onerror` / `unhandledrejection` 零报错：全新存档 + v1.2 老存档（含 `spot:2, reputation:480, spotStats`）双探针 `--dump-dom`。
5. DOM / 行为断言：三钓点仍可切换、抛竿落点仍对齐浮标、`getRodTip()` 与 `fishLine` 首点一致、鱼尾 `tailPivot` 非空且摆动、鱼缸打开/升级/放生无异常、昼夜切换后鱼模型正常、面板互斥与 ESC 正常。
6. 性能断言：探针在 IIFE 末尾 `animate();` 之后注入 `window.__dbg={seaGeo,makeFishMesh,fishTemplates,SPECIES,getRodTip,boatGroup,rodGroup,rodTipLocal,SPOTS,save}`（字符串替换生成，不改源码），检查海面顶点数、共享 geometry 引用、模板数、竿尖坐标、船体 Mesh 数量。
7. 任一处运行时报错且无法在合理时间修好 → 回滚 `/tmp/index.html.v13.bak` 并如实说明，不留半成品。

## 九、回报格式与下一批

- 回报：一张表（T1~T6 → 完成/位置/一句话）+ 验证结果逐条结论（含 6 张截图路径）+ 未完成项与风险。不要长篇总结，不要改资源文件，不要提交 Git。
- 下一批 v1.4：首屏三步图示 + 前 3 竿高亮气泡引导、拆 `config.js` 存数值表、补 5 个埋点事件、云/远山层次优化。

