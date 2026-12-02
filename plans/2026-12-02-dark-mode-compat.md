# FoldBarChart 暗黑模式兼容修复计划

**Goal:** 把「暗色」从一次性配置变成库的一等公民：dark 预设本身可读且纹理可见、能跟随系统暗色、向浏览器声明自己的配色能力；消费方 `shuke-lab-flux` 维持浅色单主题但显式拒绝浏览器反色。修完后「条纹消失」这类问题在库侧有门禁断言兜底，不再靠肉眼看截图发现。

**背景（为什么要改）:** 消费方截图里柱状图斜纹消失。追查结论是**两层独立问题叠加**：① 浏览器侧强制反色把 1px / 28% 不透明度的低对比纹理压到不可见（环境层，库无法自救）；② 库自带的 `dark` 预设**自己就把条纹画到几乎不可见**、文字对比度不达标（库缺陷，与浏览器无关）。只修环境声明，库的 dark 预设仍然是坏的；只修库，消费方在强制反色下仍然丢纹理。两层都要动，但动的仓库不同。

---

## 事实核对（已验证，不是推测）

| 事实 | 证据 | 对设计的影响 |
| --- | --- | --- |
| dark 预设存在且已接线，但测试只断言色值字符串 | `src/theme/presets.ts:98-99` 注册 light/dark；`src/charts/fold-bar/defaults.ts:104-113` 解析；`tests/charts/fold-bar/fold-bar-chart.test.ts:439-448` 只查 `fill:#F1F5FC` / `#111B3A` / `#1A2236` | 「已接线 ≠ 已验收」：没有任何断言检查可见度/对比度，坏预设能一路绿到发布 |
| 库完全不响应系统暗色 | 全仓 grep `prefers-color-scheme\|matchMedia\|color-scheme` = 0 命中；唯一的媒体查询是 `prefers-reduced-motion`（`src/theme/default-theme.ts:262`） | 暗色只能调用方显式传 `theme`；系统切换暗色时图表不动 |
| 切主题只能全量重建 | `src/core/chart-base.ts:63-67` `update()` → `renderChart()`；`src/charts/fold-bar/index.ts:37-58` 重建 SVG 与交互 | auto 跟随必须走 update，且要处理重建带来的交互态重置（见风险表） |
| dark 预设条纹强度只有 light 的 1/18 | `presets.ts:66` `{lineColor:'#6E86B8', lineOpacity:0.16}`，周期/线宽继承 light 的 7.1/2.1（`default-theme.ts:74-75`）；合成对比度均值 CR 1.129 / ΔL* 3.75，柱顶 CR 1.026；实测调制 std 2.75 vs light 49.12 | **这是库缺陷，不是浏览器问题**：正常浅色浏览器下 dark 预设的条纹也几乎看不见 |
| dark 预设文字不达标 | `presets.ts:85-88`：label `#4E5871` 在 `#0F1420` 上 2.59:1、number `#566179` 2.96:1、axis `#5D6880` 3.29:1；tooltip softFill `#46536F` 在 `#1A2236` 上 2.06:1 | 11–11.5px 小字需 4.5:1；27px 数值属大字需 3:1，在 `#1A2236` 底上 2.55:1 也不够 |
| ThemePack 表达不全：折痕描边改不了 | `fold.creaseColor` 默认 `rgba(255,255,255,.85)` 在 `defaults.ts:161`，属 `FoldBarOptions` 而非 style/tokens；dark 预设把 `creaseGradient` 降到 .28（`presets.ts:60-65`）却管不到 .85 的描边 | 实测 dark 面板折面呈灰金属条；主题包无法完整表达暗色意图 |
| 浅色皮肤假设白底 | `default-theme.ts:68` 柱尾 `#EBF2FA`、`:87` 折面尾 `#F4F7FC`、`:99` wash 尾 `rgba(214,238,254,1)`；activeFill 深墨 `#15181F`（`:131`） | 暗底 + 浅色皮肤 = 白色尾焰/白块 + 高亮列文字几乎不可见（实测 P3 的「三 48.6k」） |
| 库不向浏览器声明配色能力 | scoped CSS（`default-theme.ts:243-264`）与 root svg 均无 `color-scheme` | 浏览器自动暗色把整页当可反色内容处理，低对比纹理最先牺牲 |
| fade 遮罩与主题无关，是正确设计 | `defs-builder.ts:140-143` 用 `#fff→#000` 亮度遮罩 | **登记为不动项**，暗色改造不要碰它 |
| 导出 PNG 默认透明底 | `src/core/exporter.ts:47-50` `background` 可选 | 已知行为，不改代码；README 补一句「暗色页面导出请传 background」 |
| 消费方只有一套浅色皮肤 | `shuke-lab-flux/src/data/crestioChartTheme.ts` 全浅色；`index.html` + `src/styles/tokens.css` 已加 `color-scheme: light`（**未提交**） | 消费方不需要暗色主题，需要的是「拒绝被反色」 |
| 消费方锁版约束 | `shuke-lab-flux/AGENTS.md` 白名单：`sk-chart-duo` 精确锁 `0.1.1`，升级需逐阶段批准并登记 | 库发新版 ≠ 消费方自动用上；升级是独立决策点 D7 |
| 页面声明挡不住 headless 强制反色 | 本会话早前实测：线上站点加 `color-scheme: light` 前后 `--force-dark-mode` 截图逐字节相同 | 声明是对「自动暗色」的防御，不是对「强制旗标/反色扩展」的防御；文档必须写清边界 |

---

## 实测证据（harness 四面板，正常浅色浏览器）

复现件在仓库外：`C:\Users\zhou\.qoder\tmp\skc-dark\`（`harness.html` / `server.mjs` / `contrast.mjs` / `analyze.py` / `light.png` / `geo.json`）。四面板同数据同几何：P1 light 预设/白底、P2 dark 预设/暗底 `#0F1420`、P3 light 预设/暗底（错配）、P4 crestio 皮肤/暖白 `#faf9f5`。

| 面板 | 条纹调制 std（去垂直渐变后残差） | p99−p1 | 合成对比度均值 CR / ΔL* | 判读 |
| --- | --- | --- | --- | --- |
| P1 light/白 | 49.12 | 143.32 | 3.165 / 31.40 | 纹理清晰 |
| P2 dark/暗 | **2.75** | **9.93** | **1.129 / 3.75** | 纹理几乎不可见（light 的 1/18） |
| P3 light/暗（错配） | 49.13 | 143.51 | 同 P1 | 纹理在，但白色尾焰 + 高亮列深墨字在暗底上不可读 |
| P4 crestio/暖白 | 16.09 | 57.04 | 1.808 / 20.45 | 纹理清晰（消费方线上现状） |

文字对比度（WCAG，小字阈值 4.5:1 / ≥24px 大字 3:1）：

| token | dark 预设现值 | 在 #0F1420 | 在 #1A2236 | 判定 |
| --- | --- | --- | --- | --- |
| label `#4E5871` | 11.5px | 2.59 | 2.23 | 不达标 |
| number `#566179` | 27px | 2.96 | 2.55 | 不达标（大字线也不够） |
| axis `#5D6880` | 11px | 3.29 | 2.83 | 不达标 |
| tooltip softFill `#46536F` | 10.5px | — | 2.06 | 不达标 |

**强制暗色一栏的证据口径：** 本会话早前已在线上站点用 `--force-dark-mode --enable-features=WebContentsForceDark --blink-settings=forceDarkModeEnabled=true` 复现出消费方截图的配色（暖黑底 34,31,26 / 暗橄榄柱 / 亮金高亮 / 深色 tooltip）。本次 harness 上同旗标组合无头 Edge 静默失败（4 次尝试均 exit 0 无文件，正常模式同命令成功），**未取到 harness 的强制暗色截图**，状态表记「阻塞」，不拿模拟反色冒充实测。

---

## 结论：是否不兼容暗黑模式（分三档回答）

1. **机制层：不兼容「自动」暗色，兼容「显式」暗色。** 无 media query、无 matchMedia、无 color-scheme 声明；`theme:'dark'` 可用但只能调用方手动切。
2. **视觉层：dark 预设本身不合格。** 条纹不可见 + 四类文字不达标 + 折痕通道不可主题化。这是本轮修复的主目标。
3. **环境层：强制反色下库无法自救。** 任何低对比纹理都会被浏览器反色压没；只能靠宿主声明 `color-scheme` 挡住「自动暗色」，扩展类反色（Dark Reader 等）需宿主白名单。库侧能做的是把纹理强度提到反色后仍有余量（D2）。

---

## 机制选型（一句话）

库侧三件事：修 dark 预设对比度（含把折痕描边纳入主题通道）→ 增加 opt-in 的 `theme:'auto'` 跟随系统 → scoped CSS 按解析后的主题声明 `color-scheme`。消费方侧一件事：保留已加的 `color-scheme: light` 两行，不引入暗色主题。

**不做：** 不做 CSS filter 反色兜底；不做逐节点运行时换色（全量重建是既有约定）；不改 fade 亮度遮罩；不改 license 字段（GPL 口径遗留另案）。

---

## 文件结构与责任

| 文件 | 仓库 | 责任 | 动作 |
| --- | --- | --- | --- |
| `src/theme/presets.ts` | sk-chart | dark 预设条纹/文字/折痕色值 | 改色值 + 补 creaseStroke |
| `src/charts/fold-bar/types.ts` | sk-chart | `FoldBarStyleConfig` 增加折痕描边通道 | 加可选字段 |
| `src/charts/fold-bar/defaults.ts` | sk-chart | 折痕描边解析优先级、auto 解析 | 改 resolveOptions / resolveThemeRef |
| `src/theme/default-theme.ts` | sk-chart | scoped CSS 声明 color-scheme | buildScopedCss 加一行 |
| `src/charts/fold-bar/index.ts` | sk-chart | auto 的 matchMedia 订阅与摘除 | 加订阅 + onDestroy 摘 |
| `tests/charts/fold-bar/fold-bar-chart.test.ts` | sk-chart | 可见度/对比度/auto/声明断言 | 新增 describe |
| `README.md` / `AGENTS.md` | sk-chart | 主题段补 auto、color-scheme、导出 background 口径 | 追加段落（**不重排并行会话在途的改名行**） |
| `index.html` / `src/styles/tokens.css` | shuke-lab-flux | 拒绝自动反色 | 已改两行，待提交（独立于库修复） |
| `package.json` / `AGENTS.md` | shuke-lab-flux | 锁版升级 | 仅 D7 拍板升级时才动 |

---

## 分阶段任务

### P0：决策拍板（本文档，零代码）

D1–D8 回完后回写本文「当前状态」，标「某日定案」+ 实况与偏差。

验收标准：每个决策点有明确取值；被推翻的默认值保留「旧口径作废」痕迹。

### P1：修 dark 预设视觉（sk-chart）

候选色值已用脚本复算（`contrast.mjs` 同算法）：

| 通道 | 现值 | 候选默认 | 复算结果 |
| --- | --- | --- | --- |
| stripePattern | `#6E86B8` @0.16 | `#A9BCE8` @0.35 | 均值 CR 1.718 / ΔL* 14.93（对齐 crestio 线上已验证可见的 1.808/20.45 量级） |
| label.fill | `#4E5871` | `#9AA6C0` | 7.53 / 6.48（#0F1420 / #1A2236） |
| number.fill | `#566179` | `#A6B1C9` | 8.55 / 7.36 |
| axis.fill | `#5D6880` | `#8B96AF` | 6.20 / 5.34 |
| tooltip.softFill | `#46536F` | `#828EAA` | 4.83（tooltip 底 #1A2236） |

- Step 1 改 `presets.ts` 五处色值；条纹周期/线宽不动（7.1/2.1 继承）。
- Step 2 测试新增断言：dark 预设条纹 `fill-opacity` ≥0.3、label/number/axis fill 等于新值；**加一条对比度断言**（测试内联 WCAG 公式，label/number/axis 对 `#0F1420` ≥4.5，number 另按大字 ≥3 复核）。
- Step 3 harness 复截 P2，调制 std 目标 ≥12（light 49.12 的约 1/4，crestio 16.09 为参照）。

验收标准：`npm run ci` 全绿；对比度断言进测试而非只留在脚本；P2 截图 std ≥12 且肉眼可见斜纹；`git diff --stat` 只含本阶段文件。

### P2：折痕描边进主题通道（sk-chart）

- `FoldBarStyleConfig` 加 `creaseStroke?: { color?: string; width?: number }`；`resolveOptions` 优先级：`config.fold.creaseColor/Width` > `style.creaseStroke`（含 pack）> 现默认 `rgba(255,255,255,.85)` / 1.2。
- dark 预设设 `creaseStroke: { color: 'rgba(255,255,255,.35)' }`，与它已降过的 creaseGradient .28 同档。
- 单测：pack 能改折痕色；`config.fold` 覆盖 pack；不传时与现行为逐字节一致（回归）。

验收标准：三条单测绿；P2 截图折面不再呈灰金属条；旧调用零行为变化。

### P3：opt-in 自动跟随（sk-chart）

- `ThemeRef` 增加 `'auto'`：解析为 `matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'`。
- 订阅 `change` → `this.update({ theme: <解析结果> })`；监听句柄存实例字段，`onDestroy` 摘除；无 `matchMedia` 的环境（SSR/jsdom 默认）回退 light 且不订阅。
- 重建会重置交互态：切换前记 `activeIndex`，重建后 `setActive` 还原（hover 态不还原，登记为已知行为）。
- 单测：mock matchMedia，触发 change 后 svg style 的 fill 变为 dark 值；destroy 后 listener 计数归零；无 matchMedia 不抛错。

验收标准：单测绿 + 无头浏览器 emulate `prefers-color-scheme` 两态截图各一张；默认 `theme` 不传时行为与现在逐字节一致（不默认开 auto，D4）。

### P4：color-scheme 声明（sk-chart）

- `buildScopedCss` 的 root 规则加 `color-scheme:${解析后主题 === dark ? 'dark' : 'light'}`；auto 跟随切换时随重建更新。
- 不新增配置项：声明永远等于实际渲染的皮肤，避免「谎报支持暗色」。
- 单测断言 style 文本含 `color-scheme:light` / `:dark`；无头实测自动暗色（非强制旗标）下声明 light 的页面是否被跳过反色，**如实记录结果**（强制旗标已知挡不住）。

验收标准：断言绿；实测结论写进 README 主题段与本文状态表，不写未验证的「已挡住」。

### P5：发布与消费方接线（两仓库，需授权）

- sk-chart 发 `0.1.2`（patch；走 `RELEASING.md` 既有 OIDC 流程，发布是需你授权的动作）。
- shuke-lab-flux **默认本轮不升级**（D7）：只提交已改的 `color-scheme: light` 两行，六门禁 + `cmp public/flux/index.html dist/flux/index.html` 全绿。
- 若 D7 选升级：`package.json` 精确锁 `0.1.2` + AGENTS.md 白名单登记 + 提交说明写理由，再跑六门禁。

验收标准：发布有版本端点 200 证据；消费方门禁全绿且冻结文件逐字节不变；未授权动作一律不执行。

### P6：文档同步（sk-chart，发包后）

- README 主题预设段：补 `auto`、color-scheme 声明语义与边界（挡自动暗色、不挡强制旗标/扩展）、暗色导出传 `background`、dark 预设对比度口径。
- AGENTS.md 目录地图 theme 行补「auto 跟随 + color-scheme 声明」；路线图 M1 主题包条目更新。
- 本文状态表回写 P1–P6 实况。

验收标准：README 改动落在 `#region api` 内（文档站单真源约定），发包后站点才生效的顺序写清；不重排并行会话在途行。

---

## 决策点（2026-12-02 定案：全选默认，「开始执行计划」批量放行）

以下默认值即生效口径；实现与默认有偏差处在「当前状态」表记实况与偏差。

- **D1（修复范围）**：默认「库修 dark 预设 + auto + 声明；消费方只留 light 声明」。备选「只修消费方声明，库不动」——代价：库 dark 预设继续不可用，文档站 dark demo 继续失真，且条纹问题下次换个宿主还会复发。
- **D2（条纹目标强度）**：默认均值 CR ≥1.35 / ΔL* ≥10，候选 `#A9BCE8` @0.35（CR 1.718）。备选「与 light 同强度 CR≈3」——暗底上白纹过炸，且反色后更容易糊成一片。
- **D3（文字达标线）**：默认 WCAG AA（小字 4.5:1、大字 3:1）。备选「维持原稿低对比风味」——公开库会被 a11y 门禁打，且消费方 crestio 皮肤早已按 AA 修过（8.21:1），库不该比消费方松。
- **D4（auto 默认开还是关）**：默认 opt-in（`theme:'auto'` 显式传），不改变现有默认外观。备选默认 auto——系统暗色的浅色宿主会突然变暗，属可感知回归。
- **D5（color-scheme 声明归属）**：默认库按解析后主题声明。备选只由宿主声明——库在文档站/第三方宿主里继续被自动反色，等于没修环境层。
- **D6（折痕通道命名）**：默认 `style.creaseStroke {color,width}`（与既有 style 通道同层）。备选新增 `ThemePack.fold` 顶层通道——多一层 merge 逻辑，收益只是命名好看。
- **D7（发 0.1.2 后消费方是否升级）**：默认发 patch 但消费方本轮不升级（AGENTS.md 锁版需单独批准）。备选同步升级并登记白名单——消费方立刻拿到修好的 dark/auto，但引入一次依赖变更验收。
- **D8（计划与复现件去向）**：默认本计划提交进 sk-chart 公开仓库（沿用 2026-10-08 计划先例）；harness/脚本/截图留仓库外 tmp，不进库（避免二进制进公开仓的历史包袱重演）。

---

## 风险与回退

| 风险 | 概率 | 应对 |
| --- | --- | --- |
| matchMedia 监听泄漏 | 中 | 句柄存实例字段 + onDestroy 摘 + 单测断言 listener 归零 |
| auto 切换全量重建重置交互态 | 确定发生 | 切换前后保存/还原 activeIndex；hover 不还原写进 README 已知行为 |
| color-scheme 声明挡不住扩展类反色 | 确定发生 | README 写明宿主白名单；不承诺「任何暗色环境都正常」 |
| 强制旗标下声明无效 | 已实测 | 状态表记实测边界，不把它写成已修复 |
| 0.1.2 的 GPL 口径遗留未决 | 已知 | 本轮不改 license 字段，另案处理 |
| 并行会话在改 README/AGENTS 改名口径 | 已知（工作区有未提交改名 diff） | 只追加段落/定点编辑，不跑全文件 prettier，不重排他们的行 |
| 无头 Edge 强制暗色截图静默失败 | 本次已发生 | 不冒充实测；改用 emulate prefers-color-scheme 验 auto，强制反色结论沿用线上站点复现 |

---

## 当前状态

状态取值（不混用）：`待开始` / `进行中` / `已交付（本地）` / `已通过（带证据）` / `阻塞`

| 阶段 | 状态 |
| --- | --- |
| 静态审计（主题接线 / 媒体查询 / 通道完整性） | 已通过（带证据，见事实核对表 file:line） |
| 对比度量化（条纹合成 + 四类文字 + 候选色复算） | 已通过（带证据，contrast.mjs 输出见上表） |
| harness 四面板实测（正常模式） | 已通过（带证据）：light.png + analyze.py，P2 std 2.75 vs P1 49.12 |
| harness 强制暗色截图 | 阻塞：Edge 无头该旗标组合 4 次静默失败；线上站点复现证据沿用本会话早前截图 |
| D1–D8 拍板 | 已通过（2026-12-02「开始执行计划」批量放行，全选默认；偏差见下） |
| P1 修 dark 预设视觉 | 已通过（带证据）：`npm run ci` 101/101 绿；复测 P2 条纹 std 20.64（≥12，修复前 2.75），P1 49.14 / P4 16.09 不变；WCAG 对比度断言已进测试 |
| P2 折痕通道 | 已通过（带证据）：pack 改色 / config.fold 覆盖 / 缺省回归三条单测绿；dark 折痕 `rgba(255,255,255,.35)`，合成截图折面不再灰金属 |
| P3 auto 跟随 | 已通过（带证据，单测层）：auto 解析 dark、change 重建并还原 activeIndex、无 matchMedia 回退 light、destroy/离开 auto 摘监听均绿；无头 emulate 两态截图**未执行**（Edge 无头本次全局失效，见下） |
| P4 color-scheme 声明 | 已通过（带证据）：light/dark 声明断言绿 + 活 DOM 实测 P2 `color-scheme:dark`、条纹 `#fff@0.3`、新文字色；「自动暗色跳过反色」的无头实测**未执行**，不写「已挡住」 |
| P5 发布与消费方接线 | 进行中：消费方 `ef69145` 已提交 + 门禁绿 + cmp 逐字节不变；sk-chart `2cda459` 已提交（README/AGENTS 只提本会话行，并行会话改名行留工作区）；发 0.1.2 与消费方升级均待授权（D7 默认本轮不升级） |
| P6 文档同步 | 已交付（本地，随 `2cda459`）：README 改动全在 `#region api` 内（auto / color-scheme 语义与边界 / 暗色导出 background / dark AA 口径），AGENTS 目录地图与 M1 定点更新；站点生效随发包 |
| 消费方 `color-scheme: light` 两行（index.html / tokens.css） | 已通过（带证据）：`ef69145`；lint/type/test/build + cmp 绿，format 见下偏差 |

### 偏差与取证口径（2026-12-02 实现回写）

- **D2 候选色偏差**：计划候选 `#A9BCE8@0.35` 均值 CR 1.718 达标，但柱顶端点合成 CR 1.195 < 1.35（端点比均值严）。实改 `#fff@0.30`：均值 CR 2.074 / ΔL* 20.40，两端点 CR 1.454 / 2.680 全程 ≥1.35，沿用 light 的白纸 lined-paper 语言但降强度。
- **P4「不新增配置项」偏差**：`ThemePack` 增 `scheme?: 'light'|'dark'` 元数据字段（主题包声明，非用户 config 项），供自定义包如实声明色彩能力；scoped 声明仍永远等于解析后实际皮肤，未开任何用户开关。
- **P1 验收「diff 只含本阶段文件」**：批量放行下 P1–P4 同批实现，`git diff --stat` 含四阶段文件，未按阶段拆提交。
- **无头截图取证改道**：Edge 无头本次全局静默失败（tiny.html 探针与 `--headless=old` 均 exit 0 无文件），emulate / 强制旗标截图记**未执行/阻塞**。改在活页内用 canvas 把各 SVG 栅格化为 2x PNG（与 `--force-device-scale-factor=2` 同尺度），`analyze2.py` 按 svg 局部坐标复算调制；另把 P2 合成到 `#0F1420` 底目视确认。强制反色结论沿用本会话早前线上站点复现，不冒充实测。
- **消费方 format:check 全仓红非本次改动**：`prettier --check .` 被并行会话未跟踪的 `docs/superpowers/plans/2026-11-18-studio-workbench-motion.md` 挡红；按纪律不格式化他人文件，改对改动文件 scoped `prettier --check index.html src/styles/tokens.css` 绿，其余门禁全绿。
- **README/AGENTS 选择性暂存**：两文件含并行会话在途改名行，用「HEAD + 仅本会话编辑」的 blob 走 `update-index --cacheinfo` 暂存，工作区保留他们的行不提；提交后 `git status` 仍见两文件 M 即 theirs 残留。

### 复现命令（仓库外 scratch）

```bash
cd C:/Users/zhou/.qoder/tmp/skc-dark
node contrast.mjs                 # 对比度与候选色
node server.mjs                   # 5199 静态 + /geo 接收
# 修复前四面板截图（输出路径必须 cwd 相对，绝对路径本次静默失败）→ light-before.png
msedge --headless=new --disable-gpu --no-first-run --user-data-dir=<scratch>/profile2 \
  --force-device-scale-factor=2 --window-size=760,1420 --virtual-time-budget=8000 \
  --timeout=10000 --screenshot=light.png http://127.0.0.1:5199/harness.html
python analyze.py                 # 修复前：条纹调制 std / p99-p1
# 修复后：Edge 无头全局失效，改在活页内 canvas 栅格化各 SVG 为 2x PNG
# （p1-light.png / p2-dark.png / p4-crestio.png），再：
python analyze2.py                # 修复后：P2 std 20.64 / P1 49.14 / P4 16.09
```