---
name: stm32-tutorial-validator
description: Build, validate, and audit the STM32 tutorial repository end-to-end (HTML generation, inline JS syntax, widget DOM IDs, SVG XML integrity, Markdown rendering leaks, and hardware accuracy).
---

# STM32 Tutorial Validator Skill

Use this skill after modifying any lesson, widget, SVG illustration, or build script, or when asked to audit/review the tutorial for bugs and inconsistencies.

---

## 1. Automated Build & Validation Commands

Always execute both steps from the repository root:

```bash
# Step 1: Compile lessons/*.md + widgets/*.html + assets/*.svg -> site/
npm run build        # runs: node tools/render.js

# Step 2: Run full static & syntax validation suite
npm run validate     # runs: node tools/validate.js
```

Or run both in one step:

```bash
npm test
```

---

## 2. What `tools/validate.js` Verifies Automatically

1. **Build Sync**: Every `lessons/*.md` has a matching `site/*.html`, and every lesson is linked on `site/index.html`.
2. **Completeness**:
   - Zero `<div class="widget-missing">` or unreplaced `{{widget:...}}` placeholders.
   - Zero `<figure class="img-placeholder">` missing-image boxes.
   - Zero `{ /* ...原样放这里... */ }` incomplete function stubs in lesson code.
   - Interactive `.task-cb` checkboxes exist on every lesson page with zero `disabled` checkboxes.
3. **JavaScript & Widget Integrity**:
   - Compiles every inline `<script>` across all `site/*.html` pages with Node's `vm.Script` to catch any `SyntaxError`.
   - Verifies every `document.getElementById('...')` call in `widgets/*.html` matches an actual `id="..."` attribute inside that widget, and checks for `dataset.bound` idempotency guards.
4. **Asset & Link Integrity**:
   - Confirms every relative `href="..."` and `src="..."` in `site/*.html` resolves to an existing file in `site/`.
   - Parses tag stacks for every `.svg` in `assets/` and `site/assets/` to ensure balanced XML tags.
5. **Markdown Leak Detection**:
   - Strips `<pre>`, `<code>`, `<script>`, and `<style>` from rendered HTML and checks for unrendered `**bold**`, `` `code` ``, or `[text](url)` syntax leaks.

---

## 3. Manual Domain Audit Checklist (Hardware & Pedagogy)

Automated checks catch syntax/structural errors; perform these domain checks when reviewing new or edited content:

- **Header Includes & Symbols**: Does every `💡 完整代码（直接复制）` include all required headers (e.g., `#include <Wire.h>`, `#include <HardwareTimer.h>`) and define every helper called in `setup()` / `loop()`? Is `pinMode()` called before `analogWrite()` (STM32duino requires `OUTPUT` mode for PWM)?
- **Blue Pill Pin Safety**:
  - Are `PA13` / `PA14` kept free of GPIO use (SWD), and are `PA15 / PB3 / PB4` either avoided or explicitly released from JTAG?
  - Is `PC13` used only as an active-LOW indicator LED, never as a power source for relays/motors (~3mA)?
  - Are `PA0–PA7` / `PB0` / `PB1` in analog mode kept at 3.3V (no 5V injection)?
  - Is `analogWrite()` only called on timer-capable pins (the series uses `PA8` = TIM1_CH1)?
  - Does any lesson claim a USB upload or virtual COM port works out of the box on Blue Pill? (USB exists on `PA11/PA12`, but the ROM bootloader is serial-only and ships without USB firmware — power only until a USB bootloader is flashed. Real paths: SWD, USART1 ISP with `BOOT0=1`, or a pre-installed USB bootloader.)
  - Does the ADC lesson call `analogReadResolution(12)`? STM32duino's `analogRead()` defaults to 10-bit (`0–1023`) for Arduino compatibility; `0–4095` requires it.
  - Are port aliases (`PA8`, `PB12`, `PC13`) used instead of bare Arduino numeric pin numbers?
- **Timer Independence**: When multiple `millis()` intervals exist (e.g., heartbeat + module reconnect + MQTT reconnect + button debounce), does each state machine have its own `unsigned long lastXxx` timestamp variable?
- **Unit & Formula Sanity**: Check Bit vs Byte (`÷ 8`), kHz vs MHz, ADC 12-bit (`0–4095`) vs 10-bit, resistor Ohm's Law (`(3.3V - Vf) / R`), and sensor capabilities (e.g., `BMP280` = temperature + pressure only; `BME280` adds humidity).
