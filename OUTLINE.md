# STM32 从零到专家 · 15 课总大纲（Master Outline）

> 本文件是全系列唯一权威大纲。**硬约束** = 已发布课程中写死的跨课伏笔，不可更改；
> **重建** = 尚未写课，依据硬约束与教学逻辑排定。制作任何一课前先读本文件。
>
> 基准板：**STM32F103C8T6 Blue Pill**（Cortex-M3 / 64KB Flash / 20KB RAM / 72MHz / 8MHz 晶振）
> 主线框架：**Arduino（ST 官方 Arduino_Core_STM32 · STM32duino）**，第 14 课进 HAL/CubeMX。

---

## 一、课程形式约定（每课固定模板）

| 栏目 | 要求 |
|---|---|
| 🎬 10 秒效果预告 | 开头即展示成品效果 + SVG 头图 |
| 学习目标 | 3–5 条 ✅ 清单 |
| 正文知识 | 螺旋式渗透，埋雷/回收标注 |
| 逐行代码拆解 | 每个关键行给"讲人话"解释 |
| ✅ 验收 Checklist | 全部打勾才算过关（`- [ ] ` 形式） |
| 🏆 课后挑战 | 3–4 题，含选做；埋雷实验放这 |
| 🐛 常见报错诊断 | 表格：现象 / 原因 / 解决办法 |
| 🔜 下一课预告 | 衔接下一课并回收或再埋伏笔 |

**素材约定**：每课 ≥1 个交互动画组件（`widgets/*.html`，`{{widget:name}}` 内嵌）+ ≥1 张手绘 SVG 插画（`assets/*.svg`，**禁止 AI 位图生成**——引脚图会画错字）。
**渲染管线**：`node tools/render.js` → `lessons/*.md` 转 `site/*.html`。

---

## 二、五阶段总览

| 阶段 | 课次 | 主题 |
|---|---|---|
| 一 · 破冰与建立信心 | 1–3 | 点灯、按键、PWM：建立"代码 → 物理"心智模型 |
| 二 · 输入与输出 | 4–6 | 模拟输入、串口共地、引脚清算：吃透 F103 引脚全部脾气 |
| 三 · 通信 | 7–9 | I2C ×2、SPI：让芯片与模块对话 |
| 四 · 外接无线物联 | 10–12 | HC-05 蓝牙、ESP8266 AT、MQTT：裸片也能上云 |
| 五 · 进阶专家 | 13–15 | PlatformIO、STM32 HAL、AI：职业级工具链 |

> **与 ESP32 教程的关键差异**：Blue Pill **片上没有 Wi-Fi/蓝牙/ADC2 冲突**，所以阶段四改为"外接无线模块"路线——反而引出了更真实的工程问题（串口资源被模块挤占、AT 指令占用 `loop()`、电平与供电拉胯）。

---

## 三、15 课分课大纲

| # | 标题 | 状态 | 核心知识点 | 本课素材（规划） |
|---|---|---|---|---|
| 1 | 认识你的新玩具 Blue Pill，点亮第一盏灯 | ✅ 已完成 | 电路回路、欧姆定律、GPIO 输出、**BOOT0 三烧录方式**、串口、环境搭建 | 4 widgets + 2 SVG |
| 2 | 数字信号与基本电路——按键点灯 | ✅ 已完成 | 数字输入、`INPUT_PULLUP`、面包板、**JTAG 占脚**（埋）、按键抖动（埋） | 2 widgets + 2 SVG |
| 3 | PWM 与呼吸灯——扔掉 delay 的第一次 | ✅ 已完成 | 定时器、占空比、`analogWrite` **仅定时器引脚可用**（埋）、非阻塞初探 | 2 widgets + 1 SVG |
| 4 | 模拟世界：ADC 与电位器 | ✅ 已完成 | **回收 L3 预告**：`analogRead()` 默认 10 位 → `analogReadResolution(12)` 才 `0–4095`、量化误差、`map()`、VREF、`millis` 定时采样；**埋**：ADC 通道表与模拟脚不耐受 5V（L6 回收）、读数抖动与滤波（L8 回收） | 1 widget（`adc-res`） + 1 SVG |
| 5 | 串口通信与共地：让两个设备对话 | ✅ 已完成 | UART `TX/RX` 交叉接线、**不共地必乱码**（回收 L1 GND 词条）、波特率与 8N1、`Serial.available()` 收发双向；**埋**：`PA9/PA10` 与 ISP 烧录口共用（L10 回收）、`Serial2` 搬家预告 | 1 widget（`uart-lab`） + 1 SVG |
| 6 | 引脚大清算：F103 的脾气 | ✅ 已完成 | **回收**：BOOT0、PC13/14/15 弱驱动、JTAG 占用 PA15/PB3/PB4、ADC 通道、5V 耐受、定时器引脚表；引脚复用/重映射；**埋**：I2C 上拉（L7 回收） | 1 widget（`pin-map`） + 1 SVG |
| 7 | I2C 总线入门：两根线挂遍模块 | ✅ 已完成 | **回收 L6 上拉雷**：开漏 + 外部 4.7kΩ 上拉、SCL/SDA、7 位地址与 ACK、总线扫描器、SSD1306 OLED 显示 Hello；**埋**：地址冲突（L8 回收） | 1 widget（`i2c-bus`） + 1 SVG |
| 8 | I2C 传感器实战：温压与姿态 | ✅ 已完成 | **回收**：地址冲突（L7 埋）、读数抖动→滑动平均（L4 埋）；BMP280 温压→海拔换算、MPU6050 零偏校准、三机并联分时通信；**埋**：SPI 速率对比（L9 回收） | 1 widget（`calib-filter`） + 1 SVG |
| 9 | SPI 高速通信：TFT 彩屏 | ✅ 已完成 | **回收 L8 速率雷**：SPI 四线全双工、CS 片选思维、RGB565、`micros()` 测速；与 I2C 选型对比；**埋**：delay 断蓝牙 → L10 | 1 widget（`spi-speed`） + 1 SVG |
| 10 | 蓝牙控制与 millis：delay 的罪状 | ✅ 已完成 | **回收三雷**：delay 三宗罪（L1/L3 埋）、按键抖动时间戳根治（L2 埋）、`PA9/PA10` 烧录口共用（L5 埋）；HC-05 透传、AT 模式、心跳上报 | 1 widget（`bt-race`） + 1 SVG |
| 11 | ESP8266 与 Web 服务器：手机浏览器控灯 | ✅ 已完成 | **回收 L5 Serial2 伏笔**：串口分家（Serial1 日志 / Serial2 给 ESP）、AT 指令四连击、AP/STA 模式、HTTP GET 最小解析与 200 响应、`+IPD` 滚动缓冲 | 1 widget（`esp-at`） + 1 SVG |
| 12 | MQTT 与云平台：数据上云 | ✅ 已完成 | **回收 L11 挑战 2（STA 模式）**：`AT+CWMODE=1`+`AT+CWJAP` 上网、ESP-AT 内置 `AT+MQTT*` 命令族（USERCFG/CONN/SUB/PUB/CLEAN）、`+MQTTSUBRECV` 长度前缀解析、URC 主动上报与 `needSub` 补订阅、Topic 分层与 `+`/`#` 通配、QoS0/1 与 Retain、`UID_BASE` 芯片唯一 clientId、`lastMqttRetry` 5 秒节奏 | 1 widget（`mqtt-lab`） + 1 SVG |
| 13 | PlatformIO 工程化——告别"草稿本" | ✅ 已完成 | **回收 L1 两处承诺**（§2.1 工具登场 + 路线③ USB bootloader 实操）：`pio project init --board bluepill_f103c8`、`platformio.ini` 锁板型/烧录协议/波特率/库版本、`src+include+lib+test` 多文件拆分、`#include <Arduino.h>` 与 Serial2 守卫块顺序坑（回收 L11/L12 的 `#if`）、串口绘图器与 Unity 单元测试、RAM 20KB/Flash 64KB 硬顶 | 1 widget（`pio-workflow`） + 1 SVG |
| 14 | STM32 HAL 与 CubeMX——揭开盖子看引擎 | ✅ 已完成 | **回收 L1 承诺**：三层结构（Arduino → HAL/CMSIS → 寄存器）、`GPIO_InitTypeDef`/`HAL_GetTick`/`Error_Handler`、CubeMX 三步走（引脚图→时钟树→生成）、启动链 8 步与 `SystemInit`/`SystemClock_Config` 分工、EXTI 回调时间戳去抖（回收 L2/L3）、`framework = stm32cube` 双环境、选型准则表 | 1 widget（`hal-vs-arduino`） + 1 SVG |
| 15 | AI 专题与毕业——嵌入式遇上大模型 | ✅ 已完成 | **回收 AI 毕业模块承诺**：三条 AI 路线（用 AI 开发/边缘 AI/云 AI）、TinyML 五步流水线、量化滑块（int8 ÷4）、可行性边界（F103 64KB/20KB 比 ESP32 更紧）、路线 A 审 AI 三颗雷（5V 进 ADC / PC13 弱驱动 / PA13 SWD 占用）、毕业进阶地图与三选一毕业设计 | 1 widget（`ai-pipeline`） + 1 SVG |

---

## 四、跨课伏笔 / 回收地图（螺旋设计总表）

**硬约束**——新课写作时不得破坏这些承诺：

| 伏笔 | 埋于 | 回收于 | 状态 |
|---|---|---|---|
| 130Ω 标准阻值悬案 | L1 挑战 4 | L2 开头破案（E12 系列） | ✅ 已回收 |
| 忘串电阻 = 烧 LED | L1 §0.3 | L2 接线实践 | ✅ 已回收 |
| `analogRead()` 默认只有 10 位 | L3 结尾预告 | **L4 开头回收**（`analogReadResolution(12)`） | ✅ 已回收 |
| ADC 模拟脚不耐受 5V / 通道表 | L4 正文与挑战（埋） | **L6 引脚清算** | ✅ 已回收 |
| ADC 读数抖动 → 滤波 | L4 挑战 2（埋） | **L8 传感器融合** | ✅ 已回收 |
| 板载灯为什么那么暗（PC13 ≤3mA 弱驱动 + 低电平点亮） | L1 板载灯现象 | **L6 引脚清算揭晓** | ✅ 已回收 |
| BOOT0 跳线的来历（改到 1 之后程序不再自启） | L1 三烧录方式 | **L6 清算** | ✅ 已回收 |
| delay 原地罚站 | L1 §3.2 + blink-timing widget | **L3 扔掉**（呼吸平滑）→ **L10 彻底告别**（蓝牙断线） | ✅ 已回收 |
| 数字只有 0/1，为何不能输出 1.5V | L1 §3.2 | **L3 PWM 答案** | ✅ 已回收 |
| `analogWrite` 在非定时器引脚上无输出 | L3 埋雷 | **L6 定时器引脚表揭晓** | ✅ 已回收 |
| 按键抖动（本系列最大坑之一） | L1 预告 + L2 目击现场 | **L10 millis 时间戳根治** | ✅ 已回收 |
| 浮空引脚 / `INPUT` vs `INPUT_PULLUP` | L2 挑战 3 | **L6 揭晓** | ✅ 已回收 |
| PA15/PB3/PB4 被 JTAG 占用，默认读不到电平 | L2 挑战（埋） | **L6 引脚清算**（AFIO 关 JTAG） | ✅ 已回收 |
| 共地是一切通讯的前提 | L1 §1.2 GND 词条 | **L5 深刻体会** | ✅ 已回收 |
| 3.3V 电平 / 部分引脚 5V 耐受的真相 | L2 正文 | **L6 完整电平真相** | ✅ 已回收 |
| USART1 既是打印口又是烧录口 | L5 串口实践 | **L10 蓝牙占用串口的取舍** | ✅ 已回收 |
| I2C 必须外部上拉（STM32 内部上拉太弱） | L6 打包 | **L7 实测回收**（拔上拉实验） | ✅ 已回收 |
| I2C 地址冲突（两模块同地址挂不上） | L7 正文（埋） | **L8 多模块并联** | ✅ 已回收 |
| SPI vs I2C 速率差一个数量级 | L8 预告（埋） | **L9 刷屏实测** | ✅ 已回收 |
| 串口只有一对，打印/蓝牙/WiFi 怎么分 | L5 挑战 3（埋） | **L11 串口分家**（Serial1 日志 / Serial2 ESP） | ✅ 已回收 |
| STA 模式连家里路由器（L11 挑战 2） | L11 挑战 2（埋） | **L12 开篇直接兑现**（`AT+CWMODE=1` + `AT+CWJAP`，板子上云前提） | ✅ 已回收 |
| `Serial2` 实例化靠 `#if` 硬扛核心版本差异 | L11/L12 代码开头的守卫块 | **L13 新知识二第 ②个坑**（守卫块必须排在 `#include <Arduino.h>` 之后） | ✅ 已回收 |
| USB bootloader 路线③（板载 micro-USB 烧录） | L1 三烧录方式（埋） | **L13 挑战 2**（`upload_protocol = dfu`） | ✅ 已回收 |
| PlatformIO 进阶篇 | L1 §2.1 | **L13** | ✅ 已回收 |
| STM32 HAL / CubeMX 工业级框架 | L1 §2.1 | **L14** | ✅ 已回收 |
| AI 专题毕业模块 | 课程总设计 | **L15（可选）** | ✅ 已回收 |

---

## 五、全系列统一硬件约定（硬约束，所有课必须遵守）

### 5.1 默认复用引脚（避免每课拆线重插）

| 用途 | 引脚 | 说明 |
|---|---|---|
| 板载 LED | **PC13** | **低电平点亮**，弱驱动 ≤3mA，亮度偏暗属正常 |
| 外接 LED | **PA8** | 经 220Ω 串联限流电阻接 LED 阳极；PA8 = TIM1_CH1，**可 PWM**，故 L02→L03 无需换脚 |
| 按键 | **PB12** | `INPUT_PULLUP`，按下读 `LOW`，另一脚接 GND |
| 电位器（L04） | **PA0** = ADC1_IN0 | 模拟输入，中脚接 3V3/GND 之间 |
| I2C1（L07+） | **SCL = PB6，SDA = PB7** | 必须外接 4.7kΩ 上拉到 3V3 |
| SPI1（L09） | **SCK = PA5，MISO = PA6，MOSI = PA7** | 屏幕 CS 自选（如 PA4） |
| USART1 | **TX = PA9，RX = PA10** | 串口监视器 + **ISP 烧录口共用**；**L10 蓝牙 HC-05 也走这里**（三用途一次只干一件事） |
| USART2（外设） | **TX = PA2，RX = PA3** | **L11 / L12 的 ESP8266 走这里**（`Serial2`），把 USART1 让给日志与烧录 |
| USART3（外设） | **TX = PB10，RX = PB11** | 第 3 对串口，本系列未占用（扩展备用） |

### 5.2 蓝牙/电平/启动铁律

- **全系列 3.3V 电平**：Blue Pill 的 IO 逻辑电平是 3.3V。多数数字脚标 **FT（5V 耐受）**，但 **ADC 模拟输入脚（PA0–PA7、PB0/PB1）不耐受 5V**；教程一律按 3.3V 设计，不依赖 5V 耐受。
- **板载 LED 在 PC13，且是"灌电流"点亮**：`digitalWrite(PC13, LOW)` 才亮；引脚输出电流能力弱（≤3mA），**不要用 PC13 直接带马达/继电器**。
- **BOOT0 跳线**：`= 0` 正常从 Flash 运行程序；`= 1` 进入系统存储器（ISP 串口烧录）。烧完程序**必须把 BOOT0 拨回 0** 再按复位，否则程序不自动运行。
- **烧录三条路**：① **ST-LINK（SWD，`PA13/PA14`）** ② **串口 ISP（`BOOT0=1` + `PA9/PA10`）** ③（可选）先烧入 USB bootloader 再走板载 micro-USB。**USB 真相（易错点）**：F103 芯片**有** USB 2.0 全速外设（`PA11/PA12`，板载 micro-USB 接这两脚），但**内部 ROM bootloader 只支持串口下载、不支持 USB DFU**，出厂也没有 USB 通信固件——所以**插 USB 只供电，不会出现虚拟串口**；很多克隆板把 D+ 上拉电阻 R10 错装成 10kΩ，装了 bootloader 也认不出来。
- **`analogRead()` 默认只有 10 位**：STM32duino 为兼容 Arduino 默认返回 `0–1023`，必须 `analogReadResolution(12)` 才是硬件真实的 `0–4095`。第 4 课必须讲清这一点。
- **JTAG 占脚**：`PA15 / PB3 / PB4` 默认是 JTAG（JTDO/NJTRST/JTDI），未释放前当普通 GPIO 用会异常；SWD 模式下 `PA13/PA14` 被 SWDIO/SWCLK 占用，**不能用作普通 IO**。
- **PC13/PC14/PC15 弱驱动**：最大约 3mA，且 PC14/PC15 是 LSE 32.768kHz 晶振脚，尽量别当输出。
- **PWM 只在定时器引脚有效**：`analogWrite()` 在没有定时器通道的引脚上**不会产生波形**（不是坏了，是不支持）。本系列默认用 **PA8（TIM1_CH1）**。
- **无片上无线**：阶段四的蓝牙/Wi-Fi/MQTT 全靠外接模块，模块必须**共地**，且 HC-05/ESP8266 的 VCC 供电要单独注意（ESP8266 峰值电流可达 300mA，建议独立 3.3V/5V 供电）。
- **传感器型号准确**：`BMP280` 仅测**温度 + 气压**（`BME280` 才含湿度）；`MPU6050` 走 I2C。

### 5.3 Blue Pill 40 针两排真实排列（画图与查表唯一依据）

板子竖放、micro-USB 朝上、正面朝上，自上而下：

| 左排（20 针） | 右排（20 针） |
|---|---|
| `PB12` `PB13` `PB14` `PB15` `PA8` `PA9` `PA10` `PA11` `PA12` `PA15` `PB3` `PB4` `PB5` `PB6` `PB7` `PB8` `PB9` `5V` `GND` `3.3V` | `VBAT` `PC13` `PC14` `PC15` `PA0` `PA1` `PA2` `PA3` `PA4` `PA5` `PA6` `PA7` `PB0` `PB1` `PB10` `PB11` `NRST` `3.3V` `GND` `GND` |

**LQFP48 封装没有 `PC0–PC5`**——别把不存在的引脚画进插画。

其他板载部件：
- 另一短边的 **4 针 SWD 排针**：`3.3V` / `SWDIO`(PA13) / `SWCLK`(PA14) / `GND`
- **micro-USB**：`5V` / `D−`(PA11) / `D+`(PA12) / `GND` —— 用 USB 时 `PA11/PA12` 不能当 GPIO
- 跳帽 **BOOT0** 与 **BOOT1**（BOOT1 = `PB2`），正常运行都要拨到 `0`
- 复位键 `NRST`、电源指示灯、**用户 LED（PC13，低电平点亮）**
- 8MHz HSE 晶振；32.768kHz LSE 晶振接 `PC14/PC15`
- 板载 LDO 3.3V 输出仅约 **300mA**；**5V 引脚与 USB 5V 直连、无保护，严禁 USB 与外部供电同时接入**
- 克隆芯片常见（CKS32 / GD32 / APM32），ST-LINK 报 device ID 错误时先查芯片丝印

### 5.4 代码铁律

- **旧核心语法禁用**：`pinMode(pin, PWM)` 与 `pwmWrite()` 属已退役的 Maple / Roger Clark 核心，在本教程使用的 STM32duino 上**编译不过**；一律写 `analogWrite(PA8, 值)`。
- **I2C1 可重映射**：默认 `PB6/PB7`，重映射后 `PB8/PB9`（`Wire.setSCL(PB8); Wire.setSDA(PB9);`）。`PB10/PB11` 同时是 **I2C2 与 USART3**，二选一。
- **「完整代码（直接复制）」零占位符**：严禁 `{ /* 上节防抖函数原样放这里 */ }` 之类残缺片段，复制进 Arduino IDE / Wokwi / PlatformIO 必须一次编译通过。
- **引脚写法**：统一用 STM32duino 的端口别名（`PA8`、`PB12`、`PC13`），不用 Arduino 数字序号，避免板卡变体映射错乱。
- **非阻塞规范**：第 10 课及之后的业务 `loop()` 严禁阻塞式 `delay()`（仅允许 `setup()` 初始化短暂等待），且每个状态机持有**独立**时间戳（`lastBtRetry` / `lastMqttRetry` 不得互相清零）。
- **100% 离线可用**：`site/` 页面双击 `file://` 打开，严禁引入任何外部 CDN 脚本、字体或远程图片。

---

## 六、生产流程（每课标准工序）

1. 写 `lessons/NN-标题.md`（固定模板 + 伏笔地图核对）
2. 写交互动画 `widgets/*.html`（≥1 个）
3. 手绘 `assets/lessonNN-*.svg`（≥1 张）
4. `node tools/render.js` 渲染
5. 验证：`node tools/validate.js` 零报错（组件无 `widget-missing`、图片无占位、首页目录标签正确）
6. 浏览器打开人工过一遍交互
7. `git add -A && git commit && git push`

---

## 七、进度表

| 课 | 状态 | 备注 |
|---|---|---|
| 1 | ✅ 已完成 | 骨架 + 管线已就绪，4 widgets + 2 SVG |
| 2 | ✅ 已完成 | 2 widgets + 2 SVG |
| 3 | ✅ 已完成 | 2 widgets + 1 SVG |
| 4 | ✅ 已完成 | 1 widget（`adc-res`） + 1 SVG |
| 5 | ✅ 已完成 | 1 widget（`uart-lab`） + 1 SVG |
| 6 | ✅ 已完成 | 1 widget（`pin-map`） + 1 SVG |
| 7 | ✅ 已完成 | 1 widget（`i2c-bus`） + 1 SVG |
| 8 | ✅ 已完成 | 1 widget（`calib-filter`） + 1 SVG |
| 9 | ✅ 已完成 | 1 widget（`spi-speed`） + 1 SVG |
| 10 | ✅ 已完成 | 1 widget（`bt-race`） + 1 SVG |
| 11 | ✅ 已完成 | 1 widget（`esp-at`） + 1 SVG |
| 12 | ✅ 已完成 | 1 widget（`mqtt-lab`） + 1 SVG |
| 13 | ✅ 已完成 | 1 widget（`pio-workflow`） + 1 SVG |
| 14 | ✅ 已完成 | 1 widget（`hal-vs-arduino`） + 1 SVG |
| 15 | ✅ 已完成 | 1 widget（`ai-pipeline`） + 1 SVG |

> 📌 **全 15 课已完成，`npm test` 零报错**（15 节课程 · 16 个页面 · 20 个组件）。
