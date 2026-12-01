# 第 10 课：蓝牙控制与 millis——delay 的罪状

> **阶段四 · 外接无线物联** ｜ 难度：★★★★☆ ｜ 预计用时：70 分钟（接线 15 分钟 + 写代码 35 分钟 + AT 模式实验 20 分钟）
>
> **本课材料**：Blue Pill ×1、**HC-05 蓝牙串口模块 ×1**（带 STATE/EN 引脚的版本）、按键 ×1（沿用 PB12）、LED + 220Ω（沿用 PA8）、杜邦线若干
> **无硬件替代**：Wokwi **不仿真蓝牙无线链路**——用 **Serial Monitor 当"手机"替身**：发送框里敲 `1`/`0`/`b`，代码一行不用改（真机接 HC-05 后行为完全一致）；AT 模式与配对实验**必须真机**

---

## 🎬 先看效果（10 秒演示）

![第 10 课效果预告：手机经 HC-05 遥控 Blue Pill，delay 时间轴现出原形](assets/lesson10-hero.svg)

> 你将做出：**手机上点一下，面包板上的灯立刻响应**；同一份逻辑换成 `delay` 写法，指令延迟 2 秒、偶尔丢包、心跳断档——**同一个功能，两种写法，一个能用一个"像断线"**。

前九课 `delay` 只是"不够优雅"；从这一课起它变成**罪状**：蓝牙、网络这类**随时可能来数据**的场景，`delay` 一罚站你就聋了。同时，第 2 课埋的**按键抖动**、第 5 课埋的**串口烧录口共用**，都将在这一课结清。

**本课学习目标（完成后你将拥有）：**

1. ✅ 回收第 1/3 课的雷：**delay 的三条罪状**（冻结、缓冲区溢出、心跳断档），并亲手对比验证
2. ✅ 回收第 2 课的雷：用 **millis + 时间戳**根治按键抖动（不再靠 `delay(300)` 硬压）
3. ✅ 回收第 5 课的账：认清 `PA9/PA10` **烧录口与蓝牙共用**的取舍与操作纪律
4. ✅ 接入 HC-05，实现**手机遥控 + 心跳上报**的完整非阻塞程序
5. ✅ 会用 **AT 模式**查模块参数（名称、波特率、配对密码）

---

## 🔁 开课先清算：三颗旧雷 + delay 的三宗罪

### 旧雷 ①：`PA9/PA10` 是"一女二嫁"的脚（第 5 课埋）

蓝牙模块要串口，而 `PA9/PA10`（USART1）**同时是第 1 课的串口 ISP 烧录口**。后果很实际：

> **烧录时蓝牙模块占着 RX/TX，程序可能烧不进去。**
> **操作纪律：烧录 → 拔掉 HC-05 的 TX/RX 两根线 → 烧完再插回。**

不想拔线的进阶方案：把蓝牙搬到 `Serial2`（`PA2/PA3`，实例化那一行照旧，见第 5 课挑战 3 / 第 11 课）——第 5 课挑战 3 你已经试过一次，那时是预告，现在是刚需。

### 旧雷 ②：按键抖动（第 2 课埋）

第 2 课你靠 `delay(300)` 硬把抖动压住——**代价是每次按键灯都僵 0.3 秒**。现在用第 3/4/5 课练熟的 `millis` 思维根治它，完整代码里就有。

### delay 的三宗罪（本课主角）

| 罪状 | 机制 | 用户看到的现象 |
|---|---|---|
| **① 冻结** | `delay(2000)` 期间 `loop()` 停转，`Serial.available()` 根本不会被检查 | 指令晚 2 秒才执行，"点了没反应" |
| **② 溢出** | 接收缓冲区只有 **64 字节**，冻结期攒满了，后续字节被**直接丢弃** | 偶尔丢命令，怎么都复现不了 |
| **③ 心跳断档** | 任何周期性上报出现 2 秒空窗 | 对端判你掉线、App 自动断开 |

先把这三宗罪看在眼里——**同一段遥控逻辑，两种写法对照**：

{{widget:bt-race}}

切到 **millis 版**，延迟立刻回到 100ms 级、丢弃归零。**这不是理论，是你马上要写进代码的写法。**

---

## 📡 新知识一：HC-05——把串口变成无线电

HC-05 的本质是一台"串口网线"——手机发的字节，它原样从 TXD 引脚吐出来；Blue Pill 发的字节，它原样无线上抛。**它不知道也不关心内容**——这就是"透传"。

```
   手机 App ←—蓝牙—→ HC-05 ←—串口(PA9/PA10)—→ Blue Pill
      你敲 '1'  ──────────────────────────→  digitalWrite(PA8, HIGH)
      你敲 '0'  ──────────────────────────→  digitalWrite(PA8, LOW)
```

**三种常见引脚**：

| 引脚 | 作用 | 怎么用 |
|---|---|---|
| **VCC** | 供电 | 模块多带稳压，接板上 **5V** 最稳（**模块逻辑仍是 3.3V**，TX 输出对 Blue Pill 安全）；裸 3.3V 模块才接 3.3V |
| **TXD / RXD** | 串口收发 | **TXD → PA10（RX）、RXD ← PA9（TX）**，交叉；共地必须接 |
| **STATE / EN（KEY）** | 状态指示 / 进入 AT 模式 | STATE 输出连接状态（灯快闪=配对中）；**EN/KEY 拉高再上电 = 进入 AT 模式** |

> ⚠️ **电平安全**：Blue Pill 的 `PA9/PA10` 是 5V 耐受脚，HC-05 的 3.3V 逻辑更没问题——**这一课是全系列唯一允许用 5V 供电的模块**（因为模块板载稳压），但**信号线永远按 3.3V 理解**。

---

## 📡 新知识二：millis 状态机的两条基本套路

这一课把 `millis()` 从"定时器"升级成"状态机骨架"。两个模式背下来，后面 11/12 课反复用：

**套路 A：周期任务（心跳、刷新、采样）**

```cpp
if (millis() - lastBeat >= HEARTBEAT_MS) { lastBeat = millis(); ...干活... }
```

**套路 B：事件消抖（按键、光耦、继电器触点）**

```cpp
bool raw = digitalRead(BTN_PIN);                       // 本次原始读数
if (raw != lastRaw) { lastDebounce = millis(); lastRaw = raw; }   // 电平变了，重置计时
if (millis() - lastDebounce >= DEBOUNCE_MS && raw != stable) {    // 稳定超过 20ms
  stable = raw;                                          // 才算一次有效跳变
  if (stable == LOW) ledOn = !ledOn;                     // 按下沿翻转
}
```

**消抖的本质**：机械触点在 5–20ms 内会弹跳数次——**"电平保持 20ms 不变"才是人手的真实意图**。时间戳法不冻结、不漏检，比 `delay(300)` 高明一个量级（第 2 课的雷，正式拆除）。

---

## 🔌 接线（HC-05 ↔ Blue Pill）

断电操作！四根线（沿用第 5 课 USB-TTL 的位置）：

| 从（HC-05） | 到（Blue Pill） | 说明 |
|----|------|------|
| **VCC** | 板上 **5V** | 模块带稳压；裸模块改接 3.3V |
| **GND** | 面包板 GND 轨 | 共地（铁律） |
| **TXD** | **PA10**（RX1） | 模块发 → 板收 |
| **RXD** | **PA9**（TX1） | 板发 → 模块收（交叉） |
| **EN / KEY** | 悬空（数据模式） | 需要 AT 模式时拉到 3.3V 再上电 |

> 🧭 **口诀**：**"烧录拔线、通信插线"**——`PA9/PA10` 是三用途脚（烧录 / 打印 / 蓝牙），一次只干一件事。
>
> 🔌 **供电说明**：本课 LED、按键接线全部沿用（PA8 / PB12），只新增 HC-05 四根线。

**Wokwi 替身方案**：不接任何蓝牙元件，**Serial Monitor 就是手机**：发送框敲 `1`/`0`/`b`，代码零改动。

---

## 💡 完整代码（直接复制）

```cpp
// ============================================
// 第 10 课：手机遥控 + 心跳 + 按键消抖（全 millis，零 delay）
// ============================================
const int LED_PIN = PA8;      // 外接 LED（沿用第 3 课）
const int BTN_PIN = PB12;     // 按键（沿用第 2 课，INPUT_PULLUP）

// —— 时间戳状态机的三组变量（各管各的，谁也不许清别人的）——
const unsigned long DEBOUNCE_MS   = 20;     // 消抖稳定窗
const unsigned long HEARTBEAT_MS  = 2000;   // 心跳周期
const unsigned long STEP_MS       = 20;     // 呼吸灯步进周期

unsigned long lastDebounce = 0;   // 消抖：上次电平跳变时刻
unsigned long lastBeat    = 0;    // 心跳：上次发送时刻
unsigned long lastStep    = 0;    // 呼吸：上次步进时刻

bool rawState = HIGH;             // 本次原始读数
bool stable   = HIGH;             // 消抖后的稳定状态
bool ledOn    = false;            // 灯开关（手机遥控的目标）
bool breathing = false;           // 呼吸模式开关（手机发 'b' 切换）
int  brightness = 0;              // 呼吸亮度 0–255
int  dir = 1;                     // 呼吸方向

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BTN_PIN, INPUT_PULLUP);
  Serial.begin(115200);           // HC-05 接的就是这一对脚
  Serial.println("L10 ready: 1=on 0=off b=breath");
}

void loop() {
  unsigned long now = millis();   // ① 全场只读一次时钟

  // —— ② 事件消抖：拆除第 2 课的雷 ——
  bool raw = digitalRead(BTN_PIN);
  if (raw != rawState) {                 // 电平一变就重置计时
    lastDebounce = now;
    rawState = raw;
  }
  if (now - lastDebounce >= DEBOUNCE_MS && raw != stable) {
    stable = raw;
    if (stable == LOW) {                 // 只在"稳定按下"时动作
      ledOn = !ledOn;
      breathing = false;                 // 手动按键优先，退出呼吸模式
      Serial.println("btn: toggle");
    }
  }

  // —— ③ 收手机指令（蓝牙透传 = 串口字节）——
  if (Serial.available() > 0) {
    char c = Serial.read();
    switch (c) {
      case '1': ledOn = true;  breathing = false; Serial.println("echo: ON");  break;
      case '0': ledOn = false; breathing = false; Serial.println("echo: OFF"); break;
      case 'b': breathing = !breathing; Serial.println(breathing ? "echo: breath ON" : "echo: breath OFF"); break;
      case '\r': case '\n': break;
      default:  Serial.print("echo: "); Serial.println(c);
    }
  }

  // —— ④ 心跳：每 2 秒报一次活（对端据此判断你在线）——
  if (now - lastBeat >= HEARTBEAT_MS) {
    lastBeat = now;
    Serial.print("alive led=");
    Serial.println(ledOn ? 1 : 0);
  }

  // —— ⑤ 输出：呼吸或开关 ——
  if (breathing) {
    if (now - lastStep >= STEP_MS) {          // 20ms 走一步，无阻塞
      lastStep = now;
      brightness += dir * 5;
      if (brightness >= 255) { brightness = 255; dir = -1; }
      if (brightness <= 0)   { brightness = 0;   dir = 1; }
      analogWrite(LED_PIN, brightness);
    }
  } else {
    analogWrite(LED_PIN, ledOn ? 255 : 0);
  }
}
```

---

## 🔍 逐行拆解（挑关键行讲人话）

**① `unsigned long now = millis();`**
一帧只读一次时钟，后面全部用 `now` 做差——**好处是本帧内时间基准完全一致**，多个时间戳任务不会因为中途时钟走动产生 1ms 级的错位。这是状态机的书写规范。

**② 消抖三行**（第 2 课的雷，正式拆除）
`raw != rawState → 重置计时` 捕捉每一次触点弹跳；`稳定 ≥20ms 才更新 stable` 把 5–20ms 的机械毛刺全部过滤。**对比第 2 课的 `delay(300)`**：那时按键会僵 300ms、期间啥也不能干；现在按键响应即时、`loop` 从不冻结。

**③ `Serial.available()` 处理手机指令**
蓝牙透传进来的字节和 USB 串口**走的是同一个 USART1 缓冲区**——所以这段代码在 Wokwi（Serial Monitor）和真机（手机 App）上**一字不差**。注意 `case '1'` 里顺手 `breathing = false`：**遥控指令优先级高于自动呼吸**，避免"关了灯还在呼吸"的逻辑打架。

**④ 心跳 `alive led=1`**
每 2 秒一行。它的作用有二：① 对端 App 靠它判断链路活着（对应罪状③）；② **它是你的调试心电图**——屏幕上心跳停了 = 程序死了，心跳在但指令没反应 = 问题在接收方向。**排障永远先看心跳。**

**⑤ 呼吸 20ms 步进**
第 3 课的呼吸灯原样搬进状态机：`STEP_MS = 20` 就是当年 `delay(20)` 的位置，但现在**到点才走一步，没到点直接跳过**——50 次/秒的步进和"读按键、收指令、发心跳"完全并发。

**三个时间戳各管各的**：`lastDebounce`、`lastBeat`、`lastStep`——**独立命名是纪律**（AGENTS 铁律：重连/重试计时器必须按职责独立命名，防止互相清零）。第 11 课接 WiFi 时，你会有第四个：`lastRetry`。

---

## ✅ 验收 Checklist（全部打勾才算过关）

- [ ] 接线核对：HC-05 VCC→5V、GND 共地、TXD→PA10、RXD→PA9（交叉），EN 悬空
- [ ] 一次编译上传无报错（**烧录时拔掉 TX/RX 两根线**，烧完插回）
- [ ] 串口监视器看到 `L10 ready` 与每 2 秒一次的 `alive led=0`
- [ ] 手机（或 Wokwi Serial Monitor）发 `1` → 灯亮回显 `echo: ON`；发 `0` 灭；发 `b` 进入呼吸
- [ ] **拆雷实验 A（delay 三宗罪）**：把心跳段临时包进 `delay(2000);`——记录：指令延迟多少秒、连发 10 条丢几条、心跳变成什么样。**现象抄进笔记本，然后改回 millis 版**
- [ ] **拆雷实验 B（按键消抖）**：快速连按 20 次，每次只翻转一次灯（第 2 课的旧账当面对清）
- [ ] 能向外行解释三句话：①delay 为什么会让蓝牙"像断线" ②消抖的时间戳原理 ③HC-05 是不是"串口变无线"

**全部打勾 → 无线的第一根天线已经接上。进入第 11 课，把控制权从 App 搬到浏览器。**

---

## 🏆 课后挑战（10 分钟，做完再进下一课）

1. **遥控呼吸（必做）**：新增指令 `s` = 停止呼吸并保持当前亮度（提示：记录 `brightness` 后关掉 `breathing`）。
2. **状态回传（重点）**：手机发 `?` 时回传 `state: ON/OFF breathing=0/1`——**遥控系统的"状态查询"是标配**。
3. **双时间戳合并测试（选做）**：把 `HEARTBEAT_MS` 改成 500、`STEP_MS` 改成 5，确认三组时间戳互不干扰——**故意把它们写成同一个变量**再试一次，看看会出什么鬼（这就是"独立命名"铁律的反证实验）。
4. **AT 模式实操（真机，重点）**：EN/KEY 接 3.3V 重新上电 → 串口监视器改 **38400** → 发 `AT+NAME?`、`AT+PIN?`、`AT+UART?`——记录模块的名称、密码、波特率。**AT 指令是第 11 课 ESP8266 的预演**（同样是"发文本指令、收 OK 回应"的对话模型）。

---

## 🐛 常见报错诊断（遇到怪现象先查这里）

| 现象 / 报错关键词 | 原因 | 解决办法 |
|---|---|---|
| 手机搜不到设备 | ① HC-05 没上电 ② 已被别的手机连走 | 查 STATE 灯（快闪=可配对）；关掉其他已配对设备的蓝牙 |
| 配对成功但发指令没反应 | ① TX/RX 没交叉 ② 波特率不一致（模块默认多为 9600 或 38400） | 核对接线；`Serial.begin(9600)` 或用 AT 改成 115200 |
| 烧录失败、时好时坏 | **HC-05 占着 PA9/PA10**（本课的账） | 烧录时拔掉 TX/RX 两根线 |
| 指令偶尔丢失 | 缓冲区溢出（罪状②）——检查是否还残留长 `delay` | 用本课代码；用组件复现对照 |
| 心跳有、指令无 | 接收方向问题：模块 TX → PA10 那根线 | 单查这一根 |
| 灯自己开始呼吸/乱变 | 串口监视器自动发送了字符，或有幽灵指令 | 关掉自动发送；看 `echo:` 回显判断来源 |
| AT 模式发指令无回应 | ① EN/KEY 没拉高就上电 ② 波特率应为 38400 | 断电 → EN 接 3.3V → 上电 → 监视器改 38400 |
| `delay(2000)` 改回去后一切"其实也能用" | 单发指令时延迟不明显 | 用组件开"自动连发"对比，或连发 10 条数丢包——**低频测试测不出并发问题** |

---

## 🔜 下一课预告

蓝牙的射程只有 10 米，控制权还在屋里。**第 11 课：ESP8266 与 Web 服务器——手机浏览器控灯**：接上 ESP8266，用 AT 指令让它连路由器，Blue Pill 起一个最小 Web 服务器——**手机浏览器打开一个网址就能开关灯、看传感器读数**。到时你会撞上本系列最经典的一次"资源争夺"：**串口只有一对，打印口、蓝牙、WiFi 怎么分？**（第 5 课埋的账，第 11 课给出最终方案——ESP 走 `Serial2`、日志留在 `PA9/PA10`，各归各位。）

---

*本课程系列：从点亮一盏灯，到设计一台会自己思考的机器。*
