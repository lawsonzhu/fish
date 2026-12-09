# DEV TICKET v1.4 — 鱼的 3D 模型写实化

> 目标：把水下 3D 鱼从"顶点色低模"升级为**写实风格**，与图鉴/鱼缸里已有的照片级 PNG 素材调性一致。
> 范围：只改 `index.html`。基线：v1.3 + 船舱漏水修复（2139 行）。不提交 Git。

---

## 0. 技术选型（已做原型验证，不要改方向）

`assets/fish/*.png` 是照片级写实素材，但**直接把 PNG 整图贴到现有程序化鱼身网格会严重拉伸错位**（尾部纹理重复、花纹糊成条、嘴眼位置错乱）。原型截图 `/tmp/fish_tex_grid2.png` 已证实此路不通。

因此采用**精细几何写实化**：保留程序化网格拓扑与 `FISH_FORM` 体型表，通过"程序化鳞片法线/颜色纹理 + 真实多层鱼眼 + 鳍条细节 + 高光材质 + 体型细分"提升质感。这种做法可控、无外部资源、不会错位，且能随鱼种参数差异化。

---

## 1. 改动表

| ID | 项 | 位置 | 做法 |
|---|---|---|---|
| T1 | 程序化鳞片纹理 | `buildFishModel` 前新增工具函数 | 用离屏 canvas 生成一张 tileable 鳞片纹理（交错弧形鳞片，带高光/边缘暗部），`THREE.CanvasTexture`，`wrapS/T=RepeatWrapping`。**全局单例**缓存（9 鱼共用一张），按鱼身 UV 平铺。夜间鱼降饱和。 |
| T2 | 鱼身 UV + 材质 | `buildFishModel` 的鱼身网格（约 L1002-1026） | 给几何加 `uv`：`u=j/segs`（绕身一圈）× 重复数，`v=i/rings`（头尾方向）× 重复数；保持 `vertexColors` 作为底色渐变，叠加 `map`（鳞片纹理）。材质 `MeshLambertMaterial` → `MeshPhongMaterial`，加 `specular`/`shininess` 做湿润反光；夜间 `emissive` 保留但降到 `.18`。 |
| T3 | 体型细分 | `buildFishModel` | `segs 14→20`、`rings 22→30`，让鱼身圆润无棱角。注意顶点数增加对性能的影响（14 尾 × 620 顶点仍可控）。 |
| T4 | 真实鱼眼 | `buildFishModel` 眼睛段（约 L1089-1096） | 替换"纯黑球+浅环"为多层：瞳孔黑球 + 虹膜环（按鱼种 `F.eye` 色相，`MeshPhongMaterial` 高光）+ 角膜高光小白点（固定朝向前上方）。眼球略外凸，随 `sp` 微调大小。 |
| T5 | 鳍条细节 | `finMesh`（约 L991-999） | 在半透明鳍面内叠 5-8 条放射状鳍条（用 `LineSegments` 或细长三角形），颜色比鳍面略深/略亮，营造半透明鳍膜质感。尾鳍尤其加强。 |
| T6 | 头部/鳃盖与侧线 | `buildFishModel` | 加一条鳃盖弧线（`Line` 沿 `t≈.82` 环向半圈）和一条侧线（沿体侧 `y≈0` 从头到尾的细线），提升写实辨识度。颜色用 `F.side` 压暗。 |

---

## 2. 保护清单（严禁改动）

- **玩法数值**：`reelSpeed()`、张力公式、`springForce*.65`、冲刺力、反拉扯 72、绿区 26~74、咬钩时长、昼夜 240s、金币公式、`LINE_MAX`/`ROD_COST`/`LINE_COST`/`TANK_LEVELS`、`SPECIES` 全字段、`SPOTS` 全字段。
- **存档**：`SAVE_KEY`、`loadSave`/`persist` 结构、`IMG_DIR` 位置（脚本最前，TDZ 坑）。
- **共享资源机制（最危险）**：
  - 主场景鱼走 `fishTemplates[sp.id]` + `tpl.clone(true)`，`userData.tailPivot` 命名后置 null、clone 后按名找回——保持原样。
  - **鱼缸 `buildTank()` 内必须是独立 `buildFishModel(sp)`**（约 L1733），因为它会 dispose `tankGroup` 内所有 geometry/material。
  - 若 T1 的鳞片纹理是全局单例（`CanvasTexture`），`buildTank()` 的 dispose 只销毁 material、不销毁 texture，安全；但**不要**把纹理对象挂到会被 dispose 的 geometry 上。
  - `removeFish()` 只 `scene.remove` 不 dispose。
- **鱼尾摆动**：`f.mesh.userData.tailPivot.rotation.y=Math.sin(f.phase*9)*.5`（约 L1159）必须继续有效。
- **鱼缸缩放**：`model.traverse(o=>{if(o.material&&o.material.vertexColors)o.material.color.setRGB(...);})`（约 L1738）——改材质为 `MeshPhongMaterial` 后仍须保留 `vertexColors:true`，否则这行失效导致鱼缸鱼过亮。
- 首屏 HTML / 规则 / footer / 任何 UI 结构 / CSS / 船体 / 鱼竿 / 浮标 / shader 剔除洞：一律不动。

---

## 3. 已知坑

1. `buildFishModel` 在脚本初始化时经 `repopulate()`（约 L1136）即刻调用，任何新常量/工具函数必须在此之前定义。
2. `r128` 的 `Object3D.copy` 用 `JSON.parse(JSON.stringify(userData))`，模板 `userData.tailPivot` 含循环引用 → 缓存前命名后置 null、clone 后按名找回，别破坏。
3. canvas 纹理需 `tex.needsUpdate=true`（`CanvasTexture` 构造时已置位，确认即可）；颜色空间 r128 用 `tex.encoding=THREE.sRGBEncoding`（若 scene 已设 outputEncoding）。
4. 鳞片纹理重复数别太高（建议绕身 6~8、头尾 10~14），否则摩尔纹；用 `minFilter=LinearMipmapLinearFilter` 生成 mipmap。
5. 鳍条用 `LineSegments` 时，`linewidth` 在 WebGL 恒为 1，够用；别依赖加粗。
6. 夜间鱼的 `emissive` 用 `sp.color` 但降 intensity，避免发光鱼被鳞片纹理盖住。

---

## 4. 验证（必做，逐项报告）

1. 改前 `cp index.html /tmp/index.html.v14.bak`；改完 `git diff --stat` 只动 index.html；抽取内联 `<script>` 跑 `node --check`。
2. 服务 `http://127.0.0.1:8899`（已运行，先 `curl` 确认 200）。
3. 无头 Chrome 截图 **4 张**（`--headless --no-sandbox --disable-dev-shm-usage --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --window-size=1280,900 --virtual-time-budget=4000 --screenshot=...`）：
   - **9 鱼特写拼图**：替换主循环相机两行（约 L2115-2116）为固定机位 `camera.position.set(0,.2,8.5); camera.lookAt(0,0,0);`，注入脚本把 9 种鱼固定在 3×3 网格（做法见下）→ 存 `/tmp/fish_v14_grid.png`。
   - **游戏内第一人称**（白天）：存 `/tmp/fish_v14_ingame.png`，确认水下鱼可见、有质感、不过亮。
   - **夜间第一人称**：存 `/tmp/fish_v14_night.png`。
   - **鱼缸面板**：注入打开鱼缸，存 `/tmp/fish_v14_tank.png`。
   - 9 鱼特写注入脚本模板：
     ```js
     document.getElementById('startBtn').click();
     setInterval(function(){var d=window.__dbg;if(!d||window.__arranged)return;
       d.fishes.length=0;
       ['mackerel','seabass','snapper','tuna','marlin','lantern','moonfish','ghostfin','abyss'].forEach(function(id,idx){
         var sp=d.SPECIES.filter(function(x){return x.id===id;})[0];
         var m=d.spawnFish(true,sp);d.fishes.pop();
         m.mesh.position.set(((idx%3)-1)*2.5,(1-Math.floor(idx/3))*1.7,-.5);
         m.mesh.scale.setScalar(Math.max(1,sp.size));m.mesh.rotation.y=0;});
       window.__arranged=true;},16);
     ```
     需在 IIFE 末尾 `  animate();\n})();` 处注入 `window.__dbg={spawnFish:spawnFish,SPECIES:SPECIES,fishes:fishes};`。
4. `window.onerror`/`unhandledrejection` 零报错：全新存档 + v1.2 老存档（`spot:2,reputation:480,spotStats:[1,2,3]` + 1 尾鱼缸鱼）双探针 `--dump-dom`。
5. DOM/行为断言：鱼尾 `tailPivot` 非空且摆动；抛竿起点与竿尖距离 0；鱼缸打开/升级/放生无异常且鱼身不变白；三钓点切换、面板互斥、ESC 正常；海面剔除洞 shader 仍在（`seaHullW`）。
6. 性能断言：探针注入 `window.__dbg={fishTemplates:fishTemplates,fishes:fishes,makeFishMesh:makeFishMesh,SPECIES:SPECIES}` → 同 id 两次 `makeFishMesh` 返回不同 Group 但共享 geometry；模板数 ≤9；鱼缸 `openTank()` 后共享 geometry 泄漏数 0。
7. 自查：对照 `/tmp/fish_tex_grid2.png`（失败原型）与 `/tmp/fish_v14_grid.png`，确认新鱼身有鳞片层次、鱼眼有神、鳍有条纹、无纹理错位。若某项不达标继续微调。
8. 验证完删除所有探针文件（仓库无 `__` 开头残留）。失败无法及时修好 → 回滚 `/tmp/index.html.v14.bak` 并如实说明。

## 5. 回报格式

一张表：T1~T6 → 完成/位置/一句话；4 张截图路径；验证结论（语法/零报错/断言/性能）；自查结论逐条。不要长篇总结，不要改资源文件，不要提交 Git。
