# AGENTS.md — AI Agent 协作与扩展指南

> 本文档面向所有在此仓库工作的 AI Coding Agents（GitHub Copilot、Claude Code、Codex、OpenCode、Cursor 等）。人类读者请阅读 [`README.md`](README.md)。

---

## 1. 仓库架构与单一数据源（Single Source of Truth）

本仓库是一套**零外部运行时依赖、支持 `file://` 双击离线浏览**的交互式嵌入式实战教程《STM32 从零到专家》（基准板：STM32F103C8T6 Blue Pill）。

```text
OUTLINE.md               ← 课程体系总纲 + 跨课螺旋伏笔表 + 全系列引脚铁律（改课序/伏笔前必读）
lessons/NN-标题.md        ← 课程 Markdown 源文件（通过 {{widget:name}} 引用交互组件）
widgets/<name>.html      ← 自包含原生 HTML + CSS + SVG + IIFE JS 交互实验组件
assets/*.svg             ← 手绘矢量原理图与接线图（严禁 AI 位图生成）
tools/render.js          ← 静态构建器：将 lessons + widgets + assets 编译到 site/
tools/validate.js        ← 自动化全量校验器：检查 HTML/JS/DOM/SVG/链接/Markdown 残留
site/                    ← 构建产物目录（严禁直接手改 site/ 下的任何文件！）
.github/skills/          ← 面向 Agent 的专项扩展技能包（见第 2 节）
.github/workflows/       ← GitHub Actions 自动构建、校验并部署 ./site 到 GitHub Pages
```

**铁律**：任何内容、样式、组件或插画修改，**必须改源文件**（`lessons/`、`widgets/`、`assets/`、`tools/render.js`），随后执行 `npm test`（即 `node tools/render.js && node tools/validate.js`）同步重新生成并验证 `site/`。

---

## 2. 专项 Skills 路由表（按任务按需加载）

在执行扩展或重构前，请优先加载 `.github/skills/` 中对应的专项技能（若当前 Agent 运行时未自动注入 Skill，请直接用文件读取工具阅读对应路径的 `SKILL.md`）：

| 任务场景 | Skill 名称 | 文件路径 |
|---|---|---|
| 新增第 16+ 课、扩写现有课程、设计实战项目或伏笔 | `stm32-lesson-author` | `.github/skills/stm32-lesson-author/SKILL.md` |
| 新增或修改 `widgets/*.html` 交互仿真实验台 | `stm32-widget-builder` | `.github/skills/stm32-widget-builder/SKILL.md` |
| 绘制或修改 `assets/*.svg` 课程头图与接线图 | `stm32-svg-illustrator` | `.github/skills/stm32-svg-illustrator/SKILL.md` |
| 构建站点、排查渲染/语法/接线错误、提交前全量验收 | `stm32-tutorial-validator` | `.github/skills/stm32-tutorial-validator/SKILL.md` |

---

## 3. 全局不可违背的硬约束（Hard Invariants）

### 3.1 课程结构与伏笔连续性
1. **禁止改动第 `01`–`15` 课的文件编号与跨课伏笔承诺**：`OUTLINE.md` 第四节记录了跨课埋雷与回收映射（如 L1 埋下的 PC13 弱驱动、BOOT0、JTAG 占脚、`delay` 阻塞等分别在 L6、L10 回收）。
2. **新增扩展课规范**：新课请从 `lessons/16-<主题>.md` 起递增命名。`tools/render.js` 会自动把 `16+` 课归入首页「阶段六 · 扩展专题与实战番外」，并自动打通 L15 ↔ L16 上下课导航；若调整阶段划分，同步更新 `OUTLINE.md`、`README.md` 与 `tools/render.js` 中的 `STAGES`。
3. **每课标配产物**：每新增一课，必须至少配套 **1 个专属交互组件**（`widgets/<slug>.html`）+ **1 张手绘矢量头图**（`assets/lessonNN-hero.svg`）+ **可勾选验收 Checklist**（`- [ ] ...`）。

### 3.2 STM32 硬件与嵌入式代码铁律（基准板：STM32F103C8T6 Blue Pill · Arduino_Core_STM32）
编写课程代码、接线表、测验题与 SVG 图时，必须严格遵守真实硬件物理特性（完整清单见 `OUTLINE.md` 第五节）：
- **统一默认安全引脚**：板载 LED = `PC13`（**低电平点亮**，弱驱动 ≤3mA）；外接 LED = `PA8`（串 220Ω，PA8 是 TIM1_CH1 可 PWM）；按键 = `PB12`（`INPUT_PULLUP`，按下读 `LOW`）；电位器 = `PA0`（ADC1_IN0）。
- **烧录三条路**：① **ST-LINK/SWD（`PA13/PA14`）** ② **串口 ISP（`BOOT0=1` + `PA9/PA10`）** ③（可选）先烧入 USB bootloader 后走板载 micro-USB。**USB 真相**：F103 **有** USB 2.0 全速外设（`PA11/PA12`，板载 micro-USB 就接这两脚），但内部 ROM bootloader **只支持 USART1 串口下载、不支持 USB DFU**，出厂也未预装 USB 通信固件——**插上 USB 只有供电，不会凭空出现虚拟串口**，不得写成"插 USB 即可烧录/出串口"。
- **BOOT0 必须复位回 0** 才能正常运行用户程序；`PA13/PA14` 被 SWD 占用，**禁止**当普通 IO 使用。
- **`PA15 / PB3 / PB4` 默认 JTAG**，未释放前不可当普通 IO；`PC14 / PC15` 是 LSE 32.768kHz 晶振脚。
- **PWM 仅定时器引脚**：`analogWrite()` 在无定时器通道的引脚上不产生波形；本系列用 `PA8`（TIM1_CH1）。
- **ADC**：硬件 12 位，通道 `IN0–IN7 = PA0–PA7`、`IN8/IN9 = PB0/PB1`；**STM32duino 为兼容 Arduino，`analogRead()` 默认只返回 10 位（`0–1023`），必须先调用 `analogReadResolution(12)` 才是 `0–4095`**；**ADC 模拟输入脚不耐受 5V**。
- **电平与驱动**：逻辑 3.3V；常规 IO 推荐 ±8mA（最大 ±20mA），`PC13/14/15` 仅约 3mA；**不得**用 `PC13` 带继电器/马达。
- **默认外设引脚**：I2C1 `SCL=PB6 / SDA=PB7`（**必须外接 4.7kΩ 上拉**）；SPI1 `SCK=PA5 / MISO=PA6 / MOSI=PA7`；USART1 `PA9/PA10`（与 ISP 共用）、USART2 `PA2/PA3`、USART3 `PB10/PB11`。
- **无片上无线**：Wi-Fi/蓝牙必须写明使用外接模块（HC-05、ESP8266），且**必须共地**；ESP8266 供电峰值电流大，需独立供电建议。
- **传感器型号准确**：`BMP280` 仅测温度 + 气压（`BME280` 才含湿度）；`MPU6050` 走 I2C。
- **Wokwi 兼容性标注**：Wokwi 支持 `board-stm32-bluepill`（GPIO/USART/I2C/SPI/EXTI/TIM1-4 已模拟，**DMA、IWDG、RTC 未实现，ADC 仅 ADC1 基本转换**）。涉及未实现外设的课必须注明"仿真中无法验证"，并给真机替代验证法。

### 3.3 代码块与离线运行铁律
- **「完整代码（直接复制）」零占位符**：严禁 `{ /* 上节防抖函数原样放这里 */ }` 之类残缺片段——读者复制进 Arduino IDE / Wokwi / PlatformIO 必须一次编译通过。
- **引脚写法**：统一用 STM32duino 端口别名（`PA8`、`PB12`、`PC13`），禁止用 Arduino 数字序号（板卡变体之间映射不一致，极易接错灯）。
- **非阻塞规范**：第 10 课及之后的所有业务 `loop()` 严禁阻塞式 `delay()`（仅允许 `setup()` 初始化阶段短暂等待），重连/重试计时器必须按职责独立命名（如 `lastBtRetry` 与 `lastMqttRetry` 分离，防止互相清零）。
- **100% 离线可用**：`site/` 下的页面通过双击 `file://` 打开，严禁在 `widgets/` 或 `tools/render.js` 中引入任何外部 CDN 脚本、字体或远程图片。

### 3.4 Markdown 排版陷阱（`marked` 渲染器）
- **全角括号紧贴粗体**：`——**心跳（Heartbeat）**是` 在 CommonMark 里可能解析失败。**修法**：在粗体两侧补空格（`—— **心跳** 是`），或把括号挪到粗体外（`**心跳**（Heartbeat）是`）。
- **组件内部禁止 Markdown**：`widgets/*.html` 在 `marked.parse()` **之后**内联，里面写 `**粗体**` 或 `` `反引号` `` 会原样显示给读者，必须用 `<b>` / `<code>`。
- 修改后务必跑 `npm test`——`tools/validate.js` 会扫描渲染后 HTML 中残留的 `**`、`` ` ``、`[]()`。

---

## 4. 标准构建与验收流水线

完成任何修改后，必须在仓库根目录执行以下命令并确保零报错退出：

```bash
# 1. 重新编译生成 site/*.html 并同步复制 assets/*.svg -> site/assets/
npm run build        # 等价于 node tools/render.js

# 2. 运行全量静态与语法校验（HTML / 内联 JS / Widget DOM ID / SVG XML / Markdown 残留）
npm run validate     # 等价于 node tools/validate.js

# 或一键执行构建 + 校验：
npm test
```

**`tools/validate.js` 会拦下的典型问题**：
1. `lessons/*.md` 缺少对应 `site/*.html`（忘记 build）
2. 一级标题不是 `# 第 N 课：...`、缺少 `- [ ] ` 验收条目
3. 页面残留 `<div class="widget-missing">`、图片占位框、未替换的 `{{widget:...}}`
4. 内联 `<script>` 语法错误（`vm.Script` 编译）、`getElementById()` 找不到对应 `id`
5. 本地 `href`/`src` 指向不存在的文件、SVG 标签未闭合
6. 渲染后残留的 Markdown 粗体/反引号/链接语法

**人工领域自查**（脚本查不出，见 `stm32-tutorial-validator` Skill 第 3 节）：接线是否违反 `OUTLINE.md` 第五节引脚铁律、`analogWrite` 是否用在非定时器引脚、PC13 是否被当大电流负载驱动、BOOT0 是否被写错、完整代码是否漏 `#include` 或漏定义被调用的函数。
