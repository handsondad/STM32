---
name: stm32-lesson-author
description: Author new STM32 tutorial lessons (Lesson 16+) or expand existing lessons in lessons/*.md following the spiral curriculum template, Blue Pill hardware pinout invariants, CommonMark rules, and OUTLINE.md foreshadowing contracts.
---

# STM32 Lesson Author Skill

Use this skill whenever creating a new lesson (`lessons/NN-<主题>.md`), adding a bonus project module, or editing existing lesson content in this repository.

## 1. Pre-Authoring Checklist

1. Read `OUTLINE.md` (especially §一 template, §二 stages, §四 foreshadowing map, **§五 hardware invariants**) before writing.
2. **Never renumber Lessons `01`–`15`** or break cross-lesson promises embedded in published lessons.
3. Name new extension lessons sequentially starting at `lessons/16-<中文标题>.md` (two-digit zero-padded prefix, no spaces in filename).
   - `tools/render.js` automatically places Lesson `16+` into「阶段六 · 扩展专题与实战番外」on `site/index.html` and wires Prev/Next navigation with Lesson 15.
4. Plan at least **1 interactive widget** (`widgets/<slug>.html`, see `stm32-widget-builder` skill) and **1 hand-crafted SVG** (`assets/lessonNN-hero.svg`, see `stm32-svg-illustrator` skill) for every new lesson.

---

## 2. Canonical Lesson Markdown Template

Every lesson **must** follow this exact 8-section structure so `tools/render.js` and `tools/validate.js` parse metadata, stars, duration, and interactive checklists accurately:

```markdown
# 第 16 课：<主标题>——<副标题/核心痛点>

> **阶段六 · 扩展专题与实战番外** ｜ 难度：★★★★☆ ｜ 预计用时：50–60 分钟
>
> **本课材料**：Blue Pill ×1、ST-LINK 或 USB 转 TTL ×1、LED（PA8 经 220Ω）×1、按键（PB12）×1、<本课新增模块>
> **无硬件替代**：Wokwi `board-stm32-bluepill` 在线仿真（若某外设/外设时序仿真未实现，给出串口打印验证法或真机替代验证法，并明确标注"仿真无法验证"）

---

## 🎬 先看效果（10 秒演示）

![第 16 课效果预告：<简述>](assets/lesson16-hero.svg)

> 你将做出：**一句话描述可见、可玩、有成就感的最终成品效果**。

**本课学习目标（完成后你将拥有）：**

1. ✅ <目标 1>
2. ✅ <目标 2>
3. ✅ <目标 3>
4. ✅ <目标 4>

---

## 🔁 开课先接棒：<衔接前序课程知识>

（用人话与物理比喻引入新概念，回收前课伏笔或对比旧方案痛点）

{{widget:your-widget-slug}}

---

## 🔌 硬件接线（如涉及新外设）

| 模块引脚 | 接 Blue Pill 引脚 | 说明 |
|---|---|---|
| VCC | 3V3（大电流模块需独立供电） | ESP8266 等峰值大电流模块不要挂板上 3V3 |
| GND | GND | **必须共地**是一切通信的前提（L5） |

---

## 💡 完整代码（直接复制）

```cpp
// ============================================
// 第 16 课：<标题>
// ============================================
// 必须包含全部 #include、引脚常量、辅助函数与完整 setup()/loop()
// 严禁留下 { /* 上节函数原样放这里 */ } 之类的残缺占位符！
```

---

## 🔍 逐行拆解（挑关键段讲人话）

（解释每一处核心 API 背后的物理或系统行为，不要只翻译函数名）

---

## ✅ 验收 Checklist（全部打勾才算过关）

- [ ] 接线核对无误（电源未反接、外接 LED 已串 220Ω、信号脚未误接 `PA13/PA14` SWD 与 `PC14/PC15` 晶振脚）
- [ ] 代码一次编译上传通过，串口监视器（115200）输出正常
- [ ] <核心实验现象验证项 1>
- [ ] <核心实验现象验证项 2>
- [ ] <反向/边界验证项：亲手制造一次典型错误并观察现象>

---

## 🏆 课后挑战（10 分钟，做完再进下一课）

1. **基础巩固**：<改一个参数验证理解>
2. **组合联动**：<结合前序课程的 OLED / 按钮 / MQTT 联动>
3. **进阶思考（选做）**：<引出下一课或工程实战场景>

---

## 🐛 常见报错诊断（遇到怪现象先查这里）

| 现象 / 报错关键词 | 原因 | 解决办法 |
|---|---|---|
| <高频现象 1> | <物理/软件根因> | <一步到位的排查动作> |
| <高频现象 2> | <物理/软件根因> | <一步到位的排查动作> |

---

## 🔜 下一课预告

（总结本课收获，预告下一课主题或进阶方向）

---

*本课程系列：从点亮一盏灯，到设计一台会自己思考的机器。*
```

---

## 3. STM32 / Blue Pill Hardware & Code Accuracy Rules

- **Default Reusable Wiring** (see `OUTLINE.md` §五): onboard LED = `PC13` (**active LOW**, ≤3mA), external LED = `PA8` (series `220Ω`, TIM1_CH1 → PWM-capable), button = `PB12` (`INPUT_PULLUP`, active `LOW`), potentiometer = `PA0` (ADC1_IN0).
- **Pin Naming**: always write `PA8` / `PB12` / `PC13` port aliases, **never** bare Arduino numeric pin numbers (mapping differs between board variants and causes "wrong pin" bugs).
- **Pin Restrictions (F103C8 Blue Pill)**:
  - Never use `PA13` / `PA14` as GPIO — they are SWDIO/SWCLK (loses ST-LINK debugging mid-flight).
  - `PA15 / PB3 / PB4` default to JTAG (JTDO/NJTRST/JTDI); they need AFIO JTAG disable before acting as GPIO.
  - `PC14 / PC15` are the 32.768kHz LSE crystal pins; `PC13/14/15` are weak-drive (~3mA) — never power relays/motors from them.
  - `analogWrite()` only produces a waveform on timer-capable pins; on others it silently does nothing. The series uses `PA8` (TIM1_CH1).
  - ADC pins `PA0–PA7`, `PB0/PB1` are **not** 5V-tolerant in analog mode; keep everything at 3.3V.
  - F103 **does** have a USB 2.0 full-speed peripheral (`PA11/PA12`, wired to the onboard micro-USB), but the ROM bootloader supports **serial download only — no USB DFU**, and the board ships with no USB communication firmware. So plugging in USB gives **power only**: no virtual COM port appears, and you cannot upload until a USB bootloader is flashed first (some clone boards also fit 10kΩ instead of 1.5kΩ on the D+ pull-up R10, so USB never enumerates). Never claim "plug in USB and it shows a COM port".
- **Non-Blocking Loop**: From Lesson 10 onward, `loop()` must use `millis()` state machines rather than blocking `delay()`. Separate retry timers by subsystem (e.g., `lastBtRetry` vs `lastMqttRetry`).
- **Radio**: the Blue Pill has no radio — any Wi-Fi/Bluetooth lesson must name the external module (HC-05 / ESP8266), require a **common GND**, and warn about ESP8266 supply current.

---

## 4. Markdown / CommonMark Pitfalls (`marked`)

- **CJK + Fullwidth Parentheses inside Bold**: In CommonMark, `——**心跳（Heartbeat）**是` fails to parse `**` because `）` is punctuation followed immediately by a non-punctuation CJK character after `**` while preceded by `——`.
  - **Fix**: Add spaces around bold spans when adjacent to fullwidth punctuation/brackets, e.g. `—— **心跳（Heartbeat）** 是`, or put parentheses outside bold: `**心跳**（Heartbeat）是`.
- Always run `npm test` (`node tools/render.js && node tools/validate.js`) after editing—`tools/validate.js` automatically scans rendered HTML for any unrendered `**`, `` ` ``, or `[]()` leaks.
