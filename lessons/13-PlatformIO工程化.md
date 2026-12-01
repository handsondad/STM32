# 第 13 课：PlatformIO 工程化——从写草稿到做工程

> **阶段五 · 进阶专家** ｜ 难度：★★★★☆ ｜ 预计用时：60 分钟（装环境 15 分钟 + 迁移拆分 30 分钟 + 绘图器与测试 15 分钟）
>
> **本课材料**：电脑（Windows / macOS / Linux 均可）、VS Code、第 2–12 课任意一个能跑的项目（**推荐第 12 课**）、ST-Link（或按第 1 课路线③准备的 USB bootloader）
> **无硬件替代**：本课重点在"工程结构"——**没有板子也能全程完成**：`pio run` 编出绿色 `SUCCESS` 即算过关（烧录与串口绘图器留到有板再做，见 Checklist 注）

---

## 🎬 先看效果（10 秒演示）

![第 13 课效果预告：PlatformIO 工程结构与一键构建](assets/lesson13-hero.svg)

> **你将把一个 300 行的 `.ino` 草稿，改造成一个"正经工程"**：代码拆成多个文件、依赖锁死版本、一条命令编译上传、换台电脑（甚至换操作系统）打开照样能跑——**并且你会看到第 1 课承诺的这一刻**：

```
第 1 课原话：（进阶读者问：PlatformIO 和 HAL/CubeMX 呢？）
            ——工程化工具 PlatformIO 在第 13 课登场，
              工业级 HAL 框架是第 14 课的主角。先别贪多。
```

**兑现时刻。** 从这一课起，你不再是"Arduino 玩家"，开始成为"嵌入式工程师"。

**本课学习目标（完成后你将拥有）：**

1. ✅ 装好 PlatformIO（VS Code 插件或 CLI），理解它和 Arduino IDE 的本质区别
2. ✅ 掌握标准工程结构：`src/` `include/` `lib/` `test/` `platformio.ini`
3. ✅ 把多文件拆分（`.h` / `.cpp`）跑通——**告别 300 行单文件**
4. ✅ 用 `platformio.ini` 锁定板型、烧录协议与库版本——**"在我电脑上能跑"成为历史**
5. ✅ 用它的杀手锏：**串口绘图器、单元测试、跨平台一致性**

---

## 🔁 开课先接棒：Arduino IDE 到底哪里不够用了？

先公道地说：**Arduino IDE 教会了你一切，它没有错**——它就是为"10 分钟点亮 LED"设计的。但项目一大，它的问题逐一浮出：

| 痛点 | Arduino IDE 的现状 | PlatformIO 的答案 |
|---|---|---|
| 代码全堆一个 `.ino` | 文件一长找不到东西 | **`src/` 多文件拆分，`.h` 声明 + `.cpp` 实现** |
| 库装了什么版本？ | 装最新，**别人复现不了** | **`lib_deps` 锁死版本号** |
| 换台电脑能编译吗 | 要手动装板卡包、选上传方式、选库…… | **`platformio.ini` 一行拉起全部依赖** |
| 调试输出 | 串口监视器看文本 | **Plotter 直接画曲线（第 3 课的梦想）** |
| 测试 | 没有 | **Unity 单元测试，纯逻辑不用板子** |
| 编辑器 | 简易编辑器 | **VS Code：跳转、补全、重构、Git** |

> 💡 **一句话定位**：
> **Arduino IDE = 草稿本**（验证想法最快）；
> **PlatformIO = 工程台**（管理复杂度的工具）。
> **两者不互斥**——第 3~12 课你在草稿本上验证了所有想法，现在把它们搬上工程台。**先跑通，再工程化**——顺序不能反（直接上 PIO 会让新手卡在环境配置里，这是无数人弃坑的原因）。

---

## 📡 新知识一：标准工程长什么样

`pio project init --board bluepill_f103c8` 生成（或手动创建）的骨架：

```
my-stm32-project/
├── platformio.ini        ← 📋 工程的灵魂：板型、烧录、库、波特率全在这
├── src/
│   ├── main.cpp          ← 相当于原来的 .ino（setup / loop）
│   ├── button.h          ← 模块声明
│   └── button.cpp        ← 模块实现
├── include/
│   └── config.h          ← 全局常量（引脚号、Topic 名）
├── lib/                  ← 私有库（自己写的可复用模块放这）
├── test/                 ← 单元测试
└── .pio/                 ← 构建产物（自动生成，提交时忽略）
```

**四个目录的分工，背下来**：

- **`src/`**：你的代码。**拆分原则**：一个功能模块一对 `.h/.cpp`（button、esp_at、mqtt、sensor……）
- **`include/`**：全局头文件。**所有引脚号、Topic 名只在这出现一次**——第 1 课就强调"常量集中管理"，现在有了物理上的专属位置
- **`lib/`**：你自己写的、想跨项目复用的库（比如把第 10 课防抖状态机打包进去）
- **`test/`**：单元测试，**跑它不需要板子**

### `platformio.ini`——整个工程的"一句话配置"

```ini
[env:bluepill]
platform  = ststm32
board     = bluepill_f103c8
framework = arduino
upload_protocol = stlink
monitor_speed   = 115200
lib_deps =
    adafruit/Adafruit SSD1306@^2.5.18
```

逐行拆解（这 8 行是本课最重要的代码）：

```
[env:bluepill]        环境名——一个文件可以定义多个环境（stlink 烧 / dfu 烧 / 另一块板）
platform              平台包 ststm32：自动下载 ARM 工具链（编译器、烧录工具）
board                 板型 bluepill_f103c8（官方板库名）＝ Arduino IDE 的"选开发板"
framework             用 Arduino 写法（第 14 课会加 stm32cube 框架做对比）
upload_protocol       📌 烧录协议＝第 1 课讲的三条烧录路，这里只是换了个名字
monitor_speed         串口监视器波特率：115200（不用每次手点）
lib_deps              📌 库名@版本号——锁版本的核心
```

> 🧭 **STM32 专属对照（和第 11、12 课一一对上）**：
> `platform = ststm32`（**不是** `espressif32`，那是 ESP32 的）；`board = bluepill_f103c8` 就是第 1 课的 **STM32F103C8T6 Blue Pill**，64KB Flash / 20KB RAM；
> `upload_protocol = stlink` = **路线① ST-Link/SWD（`PA13/PA14`）**，默认值；改成 `dfu` = **路线③ USB bootloader**（要先按第 1 课烧入 bootloader，课后挑战 2 实操）；串口 ISP 走 **路线②（BOOT0=1 + `PA9/PA10`）**，在这个板型的 PIO 配置里不是内置选项，仍按第 1 课的方式烧。
> **两条硬顶**：`RAM 20KB`、`Flash 64KB`——构建结束时 PIO 会打印百分比，**超了当场告诉你**，而不是等到跑起来才卡死。

**`@^2.5.18` 的含义**：接受 2.5.18 及以上、但不到 3.0.0 的更新（语义化版本的"兼容更新"）。**锁版本解决的是"依赖地狱"**：你今天 `pio run` 成功，半年后换台电脑——**拉到的库版本一模一样，编译结果一模一样**。这是 Arduino IDE 完全做不到的（它永远拉最新，新版本一改 API 你的旧项目就崩了）。

> 📌 **工程第一铁律**：**`platformio.ini` 必须和代码一起提交进 Git**，而 **`.pio/` 必须进 `.gitignore`**。前者是"这台机器如何复现构建"的唯一说明书，后者是几个 GB 的工具链与构建产物。

---

## 📡 新知识二：多文件拆分——.h 与 .cpp 的分工

把第 10 课的防抖逻辑拆成模块，这是"从草稿到工程"的核心动作：

**`include/config.h`**（全局常量，唯一出处）：

```cpp
#pragma once                    // 防止头文件被重复包含（记住这个咒语）
const int LED_PIN = PA8;        // 外接 LED（第 3 课）
const int BTN_PIN = PB12;       // 按键，INPUT_PULLUP（第 7 课）
const unsigned long DEBOUNCE_MS = 25;
```

**`src/button.h`**（声明：有什么）：

```cpp
#pragma once
void pollButton();              // 只报函数名，不写实现
```

**`src/button.cpp`**（实现：怎么做）：

```cpp
#include <Arduino.h>
#include "button.h"
#include "config.h"

static int lastRaw = HIGH;      // static = 模块私有，别人看不见
static int stableState = HIGH;
static unsigned long lastChange = 0;

void pollButton() {
  int raw = digitalRead(BTN_PIN);
  if (raw != lastRaw) {
    lastRaw = raw;
    lastChange = millis();
  }
  if (millis() - lastChange >= DEBOUNCE_MS && raw != stableState) {
    stableState = raw;
    if (stableState == LOW) {                 // 按下（INPUT_PULLUP）
      digitalWrite(LED_PIN, !digitalRead(LED_PIN));
      Serial.println("BTN -> toggle");
    }
  }
}
```

**`src/main.cpp`**（主程序瘦成骨架，可直接复制编译）：

```cpp
#include <Arduino.h>
#include "config.h"
#include "button.h"

// —— Serial2 实例化守卫（第 11/12 课原样搬来）——
// 注意顺序：必须在 #include <Arduino.h> 之后，否则 STM32_CORE_VERSION
// 与 HAVE_HWSERIAL2 还没被定义，守卫会掉进错误分支。
#if !defined(HAVE_HWSERIAL2)
  #if defined(STM32_CORE_VERSION) && (STM32_CORE_VERSION >= 0x03000000)
Uart Serial2(PA3, PA2);         // 核心 3.x：类名 Uart
  #else
HardwareSerial Serial2(PA3, PA2);   // 核心 2.x：类名 HardwareSerial
  #endif
#endif

unsigned long lastBlink = 0;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BTN_PIN, INPUT_PULLUP);
  Serial.begin(115200);
  Serial2.begin(115200);        // 第 12 课的 ESP8266 还挂在 PA2/PA3 上
  Serial.println("L13 pio project ready");
}

void loop() {
  pollButton();                 // 防抖模块：一行调用
  if (millis() - lastBlink >= 1000) {
    lastBlink = millis();
    digitalWrite(LED_PIN, !digitalRead(LED_PIN));
    Serial.println("heartbeat");
  }
}
```

**拆分的三条规矩**（新手最常问的"什么时候拆"）：

1. **一个职责一个模块**：按钮、LED、ESP、MQTT、传感器各管各的——**改 MQTT 不会碰坏按钮**（第 10 课"任务并行"思想在文件结构上的映射）。
2. **`.h` 只放"别人需要知道的"**：函数原型、常量、结构体；**变量实现藏进 `.cpp` 加 `static`**——**接口与实现分离**，这就是封装。
3. **`#pragma once` 放头文件第一行**——防止重复包含的编译错误（`redefinition` 报错的解药）。

**注意两个坑**：
① PlatformIO 里**主文件必须叫 `main.cpp` 且第一行 `#include <Arduino.h>`**（`.ino` 的自动 include 特性没有了）——这是从 IDE 迁移的第一大报错来源。
② **守卫块必须排在 `#include <Arduino.h>` 之后**：`STM32_CORE_VERSION`（定义在 `stm32_def.h`）和 `HAVE_HWSERIAL2`（定义在 `WSerial.h`）都要靠 Arduino.h 的包含链带进来。顺序反了，`defined(STM32_CORE_VERSION)` 判假 → 掉进 2.x 分支 → 报 `'HardwareSerial' was not declared`。**第 11 课那个"救命的 #if"，在工程里也得守规矩。**

---

## 🛠️ 动手：三步迁移你的第 12 课代码

**Step 1：装环境**
1. VS Code → 扩展市场搜 **PlatformIO IDE** → 安装（会自动下载工具链）；或命令行 `pip install platformio`
2. 命令行一条命令建工程（**板型名直接抄这里**）：
   ```bash
   pio project init --board bluepill_f103c8 --ide vscode
   ```
   （图形界面也行：左侧蚂蚁图标 → New Project → Board 搜 `BluePill F103C8` → Framework 选 `Arduino`）

**Step 2：迁移代码**
1. 把第 12 课代码粘进 `src/main.cpp`，**第一行加 `#include <Arduino.h>`**，守卫块紧跟其后
2. 按上面的拆分规矩拆出 `include/config.h`、`src/button.h/.cpp`（ESP/AT 部分可以整块留在 `main.cpp`，拆它当挑战 1）
3. 第 12 课**零第三方库**（AT 走串口，MQTT 在 ESP 固件里）——所以 `lib_deps` 可以先空着；需要显示就按新知识一加 `adafruit/Adafruit SSD1306@^2.5.18`

**Step 3：构建上传**
```
底部状态栏：✓ Build（编译）  →  ✓ Upload（烧录）  →  🖥 Monitor（串口）
```
或者终端敲（**这三个命令背下来，以后全靠它们**）：

```bash
pio run              # 编译
pio run -t upload    # 编译并上传（协议看 ini 里的 upload_protocol）
pio device monitor   # 串口监视器（115200 来自 ini）
```

**看到绿色 `SUCCESS` + `RAM: [==] 12.1%` + 监视器里熟悉的 `L12 boot...`——迁移完成。** 同样的代码、同样的行为，但它现在是一个**工程**了。

---

## 🎯 杀手锏演示：串口绘图器

第 3 课你用 Arduino IDE 的绘图器看过呼吸曲线——**PlatformIO 的绘图器更强大**（能同时画多条、能导出 CSV）：

```cpp
// 在 loop 里打印 CSV 格式（逗号分隔 = 多条曲线）
Serial.print(analogRead(PA0));   // 第 4 课的电位器：原始值
Serial.print(",");
Serial.println(millis() % 1000); // 附加一条参考线
```

`pio device monitor` 打开 → 点右上角**波形图标** → 实时曲线。**第 8 课挑战 4 收集的"传感器噪声证据"，现在可以直接画出来看抖动幅度**——把数据变成图，是工程师和玩家的分水岭。

{{widget:pio-workflow}}

上图是完整工作流与 Arduino IDE 的对照：**写 → build → upload → monitor** 四步在 PlatformIO 里如何对应，以及 `platformio.ini` 如何"一行顶十步"（切换板型与烧录协议，看配置与终端输出怎么跟着变）。

---

## ✅ 验收 Checklist（全部打勾才算过关）

- [ ] VS Code + PlatformIO 扩展安装成功（或 `pio --version` 有输出），左侧出现蚂蚁图标
- [ ] `pio project init --board bluepill_f103c8` 建好工程，目录结构符合标准骨架，`platformio.ini` 内容与新知识一一致
- [ ] 第 12 课代码迁入 `src/main.cpp`：**首行 `#include <Arduino.h>`、守卫块紧跟其后**，`pio run` 出绿色 `SUCCESS` 与 RAM/Flash 百分比（无板只做到 `pio run` 也算过）
- [ ] 至少拆出 2 个模块（`include/config.h` + `src/button.h/.cpp`），编译通过，`loop()` 里每模块只剩一行调用
- [ ] `monitor_speed = 115200` 生效：`pio device monitor` 直接出日志（不用手选波特率）
- [ ] `lib_deps` 实践一次：加 `adafruit/Adafruit SSD1306@^2.5.18` 并锁版本，看懂 `^` 的含义
- [ ] **Git 检查**：`platformio.ini` 已提交、`.pio/` 已加入 `.gitignore`；能向外行解释三句话：① PIO 和 Arduino IDE 的本质区别 ② `.h` 和 `.cpp` 分别放什么 ③ 为什么要锁库版本

**全部打勾 → 你拥有了管理任意规模项目的能力。下一课，深入它下面的那一层。**

---

## 🏆 课后挑战（10 分钟，做完再进下一课）

1. **完整迁移（必做）**：把第 12 课整体搬进 PIO，拆成 `config.h` + `button.cpp` + `esp_at.cpp` 三个模块——**体会"每个模块一行调用"的主循环**（`esp_at.cpp` 里要自己带 `#include <Arduino.h>`，守卫块的顺序坑见新知识二）。
2. **烧录路线③实操（重点，兑现第 1 课承诺）**：按第 1 课先把 USB bootloader 烧进板子，然后 `upload_protocol = dfu` → `pio run -t upload`，**走板载 micro-USB 完成烧录**——三条烧录路你亲历两条（ST-Link + DFU），第三条（BOOT0 串口 ISP）第 1 课已走过。
3. **单元测试（进阶）**：把"气压 → 海拔"公式（第 8 课）抽成纯函数放 `lib/`，在 `test/test_main.cpp` 写断言 `1013.25 hPa → ≈0 米`，跑 `pio test`——**不用板子也能测逻辑**，这是工程化的标志性能力。
4. **双环境（选做）**：在同一个 ini 里写 `[env:bluepill_stlink]` 与 `[env:bluepill_dfu]` 两段，`pio run -e bluepill_dfu -t upload` 切换烧录方式——**一份代码，多种构建目标**。
5. **复现性实验（重点）**：把工程文件夹拷到 U 盘 / 另一台电脑，只靠 `platformio.ini` 从零构建——**记录哪些是 ini 自动搞定的**（工具链、板卡定义、库），哪些还要手动（VS Code、PIO 本身）。**这份"复现清单"就是工程化的意义。**

---

## 🐛 常见报错诊断（遇到怪现象先查这里）

| 现象 / 报错关键词 | 原因 | 解决办法 |
|---|---|---|
| `'Arduino.h' file not found` | `main.cpp` 忘了 include（.ino 时代的自动习惯） | 文件第一行加 `#include <Arduino.h>` |
| `'HardwareSerial' was not declared` / `undefined reference to Serial2` | 守卫块排在 `#include <Arduino.h>` **前面**（版本宏还没定义，掉进 2.x 分支） | 守卫块挪到 include 之后，照抄新知识二的 `main.cpp` |
| `Could not find a board named 'xxx'` | 板型名写错 | 用官方名 **`bluepill_f103c8`**（全小写下划线），不是 `BluePill_F103C8` |
| 上传报 `open failed` / `Couldn't find target`（ST-Link） | ① SWD 接错 ② 没共地 ③ 驱动没装 ④ COM 被监视器占着 | 接 `PA13(SWDIO)/PA14(SWCLK)` + **共地**；关掉 monitor 再上传；装 ST-Link 驱动 |
| 烧录成功但板子不跑 | **BOOT0 被拨到 1**（第 1 课的老坑） | 拨回 0 再复位，程序才自启 |
| `Flash: 106.4%` 超出 | 程序大于 64KB（开了 USB CDC / 库太多） | 裁剪库与日志；注意市面"128KB"蓝丸多为 64KB 伪容量片 |
| `LDF: library not found` | `lib_deps` 库名写错 | 名字从库管理器页复制，格式 `作者/库名@版本` |
| 首次构建疯狂下载工具链卡住 | 首次要下载数 GB 工具链（正常） | 等待；或配置国内镜像（见社区教程） |
| monitor 打开是乱码 | 波特率不是 115200 | `monitor_speed = 115200` 写进 ini（别手动选） |
| `.pio` 文件夹巨大被误提交 | 没忽略构建产物 | `.gitignore` 加 `.pio/` |
| 从 .ino 迁移后中文注释乱码 | 文件编码不是 UTF-8 | VS Code 右下角编码 → Save with Encoding → UTF-8 |
| 仿真里想跑 PIO 工程 | Wokwi 网页版的 STM32 构建服务是私有的，核心版本与本机不一致 | 用 Wokwi 的 VS Code 扩展 + `wokwi-cli init` 生成 `wokwi.toml` 指向 `.pio/build/bluepill/firmware.elf`——**本地构建 + 仿真**；`#if` 守卫块照样留着 |

---

## 🔜 下一课预告

PlatformIO 让你"更舒服地写 Arduino"——但 Arduino 框架本身是一层**翻译**：它把你的 `digitalWrite` 翻译成真正的寄存器操作。**第 14 课：STM32 HAL 与 CubeMX——揭开盖子看引擎**：你会用 ST 官方的 CubeMX 图形化配置引脚与时钟，生成 `main.c` 与 HAL 代码，看 `HAL_GPIO_WritePin()` 背后到底发生了什么——**同一颗灯，两种世界观各写一遍**；你会明白**什么项目该用 Arduino（快速验证），什么该上 HAL/CubeMX（产品量产）**——第 1 课埋的"工业级框架"伏笔，届时正式回收。

---

*本课程系列：从点亮一盏灯，到设计一台会自己思考的机器。*
