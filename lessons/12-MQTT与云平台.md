# 第 12 课：MQTT 与云平台——数据上云

> **阶段四 · 外接无线物联** ｜ 难度：★★★★★ ｜ 预计用时：70 分钟（联网 10 分钟 + AT 的 MQTT 命令 20 分钟 + 写代码 40 分钟）
>
> **本课材料**：Blue Pill ×1、**ESP8266 模块 ×1**（沿用第 11 课接线，`PA2/PA3`）、外接 LED（`PA8` 串 220Ω）×1、按键（`PB12`）×1、**2.4GHz Wi-Fi**、手机装一个 MQTT 客户端 App（MQTTX / 任意免费 MQTT 客户端）
> **零新增硬件**：一根线都不用改——第 11 课接完的板子直接开讲
> **无硬件替代**：Wokwi 的 `board-esp-01` 元件自带 ESP-AT 固件 → 按第 11 课接线表接 `PA2/PA3` → 把 `WIFI_SSID` 改成 Wokwi 提供的免费开放热点 **`Wokwi-GUEST`**（密码留空，**自带真实互联网出口**）→ 点 Start，板子即可连上公共 broker `broker.emqx.io`；你手机上的真实 MQTT App 订阅同一主题，**仿真里的板子和真手机能真的互通**。若你的网络环境访问不了公共 broker，改用本课组件跑链路 + 真机复现

---

## 🎬 先看效果（10 秒演示）

![第 12 课效果预告：传感器数据上云与远程仪表盘](assets/lesson12-hero.svg)

> 你将做出：**板子把温度发布到互联网上的 MQTT 服务器（broker）；你在楼下便利店打开手机上的 MQTT App，温度曲线照样实时跳动——还能在 App 里点一下，让家里的灯亮起来。**

第 11 课的网页控灯有个硬伤：**你和板子必须在同一个局域网**。这一课跨出门槛的最后一步：**上云**。板子发布（Publish）、云转发、手机订阅（Subscribe）——**两端甚至不需要知道对方存在**，这就是物联网的标准姿势。

**本课学习目标（完成后你将拥有）：**

1. ✅ 理解 **发布/订阅** 模型——和 HTTP 请求-响应完全不同的世界观
2. ✅ 掌握 **主题 Topic** 的设计：层级结构、通配符、为什么它像文件路径
3. ✅ 用 ESP-AT 内置的 **`AT+MQTT*` 命令族** 连上公共 broker，完成**发布 + 订阅 + 收发双向**
4. ✅ 理解 **QoS 与保留消息 Retain**——第 10 课"回执 / 心跳"思想在云上的重生
5. ✅ 用 **URC 主动上报** 的思维解析 `+MQTTSUBRECV`，从"等回执"升级到"随时收信"

---

## 🔁 开课先接棒：请求-响应 vs 发布-订阅

先把第 11 课和本课的世界观摆在一起（顺便**回收第 11 课挑战 2**：本课代码第一件事就是把 `AT+CWMODE=2` 换成 `AT+CWMODE=1` + `AT+CWJAP`——板子从"自建热点的孤岛"变成了"局域网公民"，才有了上云的入场券）：

```
HTTP（第 11 课）：                     MQTT（本课）：
  手机 ──GET /led──→ 板子              发布者 ──主题:温度/26.4──→ [Broker 云]
  手机 ←─200 HTML── 板子               订阅者 ←──同一主题───────┘
  （我问你答，连接即断）                 （我不认识你，broker 替我转发）
```

| | HTTP（L11） | MQTT（本课） |
|---|---|---|
| 模式 | **请求-响应**（一问一答） | **发布-订阅**（广播 + 筛选） |
| 连接 | 每次请求新建、答完即断 | **长连接**（建一次，永久在线） |
| 方向 | 客户端主动问 | **任何一方都可发、都可收** |
| 找谁 | 必须知道对方 IP | **只认主题，不认人** |
| 开销 | 每次带完整 HTTP 头 | **最小 2 字节报头**（为弱网设计） |
| 谁在干活 | Blue Pill 自己跑 WebServer | **ESP8266 内置 MQTT 客户端**，Blue Pill 只发 AT |

> 💡 **一句话记住 MQTT**：**它是物联网的"公告栏"**——谁都可以往某个栏目贴条子（发布），谁订阅了这个栏目就能收到（订阅）。**贴条的人和看条的人互不认识，公告栏（Broker）负责一切**。

**为什么物联网都爱 MQTT？** ① 报头极小（省流量省电）② **长连接 + QoS**（消息不丢）③ 主题天然适合"一个工厂几百个传感器"的广播场景。**第 5 课的 UART、第 7 课的 I2C 解决"线怎么连"，MQTT 解决"数据怎么到世界另一端"**——协议栈的最后一块拼图。

---

## 📡 新知识一：主题 Topic——数据的门牌号

**主题是用 `/` 分隔的层级字符串**，像文件路径：

```
stm32/demo/temp            ← 板子发布：温度
stm32/demo/light/state     ← 板子发布：灯状态（只读回报）
stm32/demo/light/set       ← 人发布，板子订阅：开关命令
factory/line3/temp         ← 换个前缀就换个现场
```

三条设计规则（**背下来，这是 Topic 设计的全部心法**）：

1. **从大到小、名词化**：`设备/位置/属性/动作`——**让订阅者能"按前缀订阅"**。
2. **"状态"与"命令"分家**：`.../state`（板子发布，只读）和 `.../set`（人发布，板子订阅）——**避免控制与回报串线**，正是第 10 课"消息白名单"的云版本。
3. **通配符是订阅的利器**（只能用在订阅端）：
   - `stm32/demo/+` —— `+` 匹配**一层**任意值
   - `stm32/#` —— `#` 匹配**剩余所有层**（整棵子树全要）

**"发布者不知道谁在听"的威力**：板子只管往 `stm32/demo/temp` 发；今天订阅它的是你的手机，明天可以是服务器、是另一块板——**板子代码一个字都不用改**。这就是解耦。

---

## 📡 新知识二：QoS 与 Retain——第 10 课思想的云上重生

MQTT 给了三种 **服务质量 QoS**，专门对付"无线链路会断"这个老敌人：

| QoS | 名字 | 含义 | 对应你学过的 |
|---|---|---|---|
| **0** | 最多一次 | 发出即忘，丢了就丢了 | 第 5 课 UART 裸数据流 |
| **1** | 至少一次 | **broker 必须回 ACK**，没收到就重发 | **第 10 课 `OK` 回执** |
| **2** | 恰好一次 | 四次握手，绝不重复绝不丢失 | 银行转账级 |

**QoS 1 就是第 10 课"回执协议"的标准化版本**——你当初自己写的 `OK ON`，MQTT 帮你做成了协议规范（还内置了重发机制）。**"通信必须有确认"这条线，从第 10 课一路贯到云端。**

**保留消息 Retain**：broker 会**替你记住每个主题的最后一条**。新订阅者一连上，**立刻收到最近一次的状态**，不用等下一次发布——

> 它解决的是"App 刚打开、或断线重连后不知道当前灯是亮是灭"的问题：用 Retain 发布 `stm32/demo/light/state = ON`，**任何时刻、任何新客户端连上都知道灯是亮的**。（板子断电重启后 `ledOn` 复位为 `OFF` 并立即上报，远端显示依然和真实硬件一致。）

**心跳 Keep Alive**：MQTT 长连接要定期发 PINGREQ（ESP-AT 默认 **120 秒**，可用 `AT+MQTTCONNCFG` 改）——**broker 超时没听到就宣布你死了**。这就是第 10 课 `reportStatus()` 心跳的协议化：**让对端知道"我还活着"**。

---

## 📡 新知识三：MQTT 的 AT 命令族（本课的"新工具"）

第 11 课你已经会 `AT+CIP*` 手工搭 TCP；**本课一条 TCP 都不用碰**——ESP-AT 固件把整个 MQTT 客户端做进了芯片，Blue Pill 只管发号施令：

| AT 命令 | 干什么 | 回执 |
|---|---|---|
| `AT+MQTTUSERCFG=0,1,"cid","","",0,0,""` | 设 **clientId / 账号密码**（`1` = MQTT over TCP） | `OK` |
| `AT+MQTTCONN=0,"broker.emqx.io",1883,1,4000` | **连 broker**（第 4 参 `1` = 断线自动重连；第 5 参可选，超时毫秒，范围 3000–60000） | `+MQTTCONNECTED:...` + `OK` |
| `AT+MQTTSUB=0,"stm32/demo/light/set",1` | **订阅**主题 + QoS（最多 10 个；重复订阅回 `ALREADY SUBSCRIBE`） | `OK` |
| `AT+MQTTPUB=0,"topic","数据",1,1` | **发布**：`LinkID,主题,数据,QoS,Retain`（**整条命令 < 256 字节**） | `OK`（**发完才回**） |
| `AT+MQTTUNSUB=0,"topic"` | 退订 | `OK` |
| `AT+MQTTCLEAN=0` | 断开并释放资源（重连前清场用） | `OK` |
| `AT+MQTTSUB?` | 查已订阅列表 | `+MQTTSUB:0,6,"topic",1` |

**URC 主动上报**（不是你问它答，而是**它随时告诉你**）——这是本课解析的全部对象：

| URC | 含义 |
|---|---|
| `+MQTTCONNECTED:0,1,"host",1883,"",1` | 连接建立（**也会在自动重连成功后再来一次**） |
| `+MQTTDISCONNECTED:0` | 连接断了（**自动重连进行中**） |
| `+MQTTSUBRECV:0,"topic",<长度>,<数据>` | **收到订阅消息**——注意带**长度前缀** |
| `+MQTTERR:...` | 异步错误（broker 拒绝 / 传输层失败） |

> 🧭 **和第 5 课 UART 的对照**：`+IPD` 是字节流里捞子串，`+MQTTSUBRECV` 是**长度前缀帧**——`<长度>,<数据>` 告诉你数据到底几个字节，**不用猜边界**。这是"帧格式"思想的又一次出现（第 9 课 SPI 的 `CS` 片选、第 10 课的 `OK/ERROR` 回执，同源）。

---

## 🔌 接线

**零新接线**——完全沿用第 11 课：

| 从（ESP8266） | 到（Blue Pill） | 说明 |
|----|------|------|
| VCC / GND | 3.3V / **共地** | 峰值电流警告与第 11 课一致 |
| **TXD** | **PA3**（RX2） | ESP 发 → 板收 |
| **RXD** | **PA2**（TX2） | 板发 → ESP 收（交叉） |
| LED | **PA8**（串 220Ω） | 外接 LED，本课被"云端"和"本地按钮"双控 |
| 按键 | **PB12**（`INPUT_PULLUP`） | 按下读 `LOW` |

**MQTT 服务器（broker）三选一：**

1. **公共测试服务器**（本课默认，零注册）：`broker.emqx.io`，端口 **1883**
2. **自建**：电脑装 MQTTX / mosquitto，同局域网用电脑 IP——**排错最方便**
3. **云平台**：EMQX Cloud / HiveMQ / 阿里云 IoT——需注册，挑战题对接

> 📌 **分串口红利再确认**：ESP 在 `Serial2`（`PA2/PA3`），日志在 `Serial1`（`PA9/PA10`）——烧录时 `PA9/PA10` 归烧录器，**互不冲突**（第 5 课挑战 3 → 第 10、11 课一路兑现）。
>
> 📌 **Wokwi 注**：`Wokwi-GUEST` 是 Wokwi 免费提供的开放热点（**自建热点 `wokwi-wifi-ap` 是付费功能**，本课用不上）；仿真里 ESP 的出口网络与你电脑同源，公共 broker 访问不了时换本地 broker 或用本课组件验证。

---

## 💻 完整代码（直接复制）

```cpp
// ============================================
// 第 12 课：MQTT 发布/订阅 —— 数据上云（ESP-AT 版）
// ESP 接 Serial2（PA2=TX2 / PA3=RX2）；调试日志走 Serial1（PA9/PA10）
// 零第三方库：只用第 11 课的 AT 手艺 + ESP-AT 固件内置的 MQTT 命令
// ============================================

// —— 实例化 Serial2（Blue Pill 默认只启用了 Serial1，Serial2 要手动"点名"）——
#if !defined(HAVE_HWSERIAL2)                    // 环境已自动实例化时跳过，避免重复定义
  #if defined(STM32_CORE_VERSION) && (STM32_CORE_VERSION >= 0x03000000)
Uart Serial2(PA3, PA2);      // 核心 3.x：类名 Uart
  #else
HardwareSerial Serial2(PA3, PA2);   // 核心 2.x：类名 HardwareSerial
  #endif
#endif

// —— 联网配置（真机换前两行；Wokwi 填 Wokwi-GUEST + 空密码）——
const char *WIFI_SSID  = "你的WiFi名";
const char *WIFI_PASS  = "你的WiFi密码";
const char *MQTT_HOST  = "broker.emqx.io";   // 公共测试 broker，零注册
const int   MQTT_PORT  = 1883;

// —— 三个 Topic：状态与命令分家（新知识一规则 2）——
const char *TOPIC_TEMP  = "stm32/demo/temp";          // 我发布：温度
const char *TOPIC_STATE = "stm32/demo/light/state";   // 我发布：灯状态（Retain）
const char *TOPIC_SET   = "stm32/demo/light/set";     // 我订阅：开关命令

const int LED_PIN = PA8;                  // 外接 LED（第 3 课）
const int BTN_PIN  = PB12;                // 按键，INPUT_PULLUP（第 7 课）

bool ledOn   = false;
bool wifiOk  = false;    // STA 已连上路由器
bool mqttUp  = false;    // 「连上 broker + 订阅成功」全流程走完
bool needSub = false;    // 连接在、订阅还没补（AT 自动重连之后用）

unsigned long lastMqttRetry = 0;   // MQTT 重连节奏：5s
unsigned long lastWifiRetry = 0;   // Wi-Fi 复检节奏：10s（只在 MQTT 不通时查）
unsigned long lastPublish   = 0;   // 温度上报节奏：5s
unsigned long lastChange    = 0;   // 按键去抖（第 10 课）
int lastRaw = HIGH, stableState = HIGH;
const unsigned long DEBOUNCE_MS = 25;

char clientId[24] = "stm32-boot";   // setup 里用芯片 96 位 UID 填
char cmdBuf[96];                   // 拼 AT 命令用
char rxBuf[192];                   // Serial2 收字节滚动缓冲（按行切）
int  rxLen = 0;
char atReply[160];                 // 最近一次 AT 回包（第 11 课是直接扔掉的，本课留着打印）

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BTN_PIN, INPUT_PULLUP);
  Serial.begin(115200);            // 调试日志（PA9/PA10）
  Serial2.begin(115200);           // ESP8266（PA2/PA3）

  Serial.println("L12 boot...");
  if (!sendAT("AT", "OK", 1000))               Serial.println("!! ESP no response (电源/接线)");
  if (!sendAT("AT+CWMODE=1", "OK", 1000))      Serial.println("!! CWMODE fail (要 STA 模式)");
  sendAT("AT+CWAUTOCONN=1", "OK", 1000);       // 掉线自动回连，失败不致命

  // —— 加入你的路由器（第 11 课挑战 2 的兑现）：20 秒有界等待，只允许发生在 setup ——
  snprintf(cmdBuf, sizeof(cmdBuf), "AT+CWJAP=\"%s\",\"%s\"", WIFI_SSID, WIFI_PASS);
  wifiOk = sendAT(cmdBuf, "OK", 20000);
  Serial.println(wifiOk ? "WiFi OK" : "!! WiFi join failed (SSID/密码/必须 2.4GHz)");
  if (wifiOk && sendAT("AT+CIFSR", "STAIP", 1500)) {
    Serial.print("IP: ");
    Serial.println(atReply);      // +CIFSR:STAIP,"192.168.x.x"
  }

  makeClientId();                  // 芯片 96 位 UID → clientId（防公共 broker 撞车）
}

void loop() {
  pumpRx();                        // ① 收包解析：订阅消息 / 断连 URC

  // ② Wi-Fi 健康复检：只在 MQTT 不通时查——分层定位，且不打扰正常收包
  if (!mqttUp && millis() - lastWifiRetry >= 10000) {
    lastWifiRetry = millis();
    bool up = sendAT("AT+CIFSR", "STAIP", 1500);
    if (up != wifiOk) {
      wifiOk = up;
      Serial.println(up ? "WiFi 回来了（AT 已自动重连）" : "WiFi 掉了——等 AT 自动重连");
    }
  }

  connectMqtt();                   // ③ 保持 broker 在线（5 秒节奏，断了按节奏重连）

  // ④ 每 5 秒发布一次温度（QoS0：丢一条无所谓，下一秒又来了）
  if (mqttUp && millis() - lastPublish >= 5000) {
    lastPublish = millis();
    int t10 = 200 + random(0, 150);                  // 20.0 ~ 34.9（演示值，整数运算避开 %f 坑）
    char buf[8];
    snprintf(buf, sizeof(buf), "%d.%d", t10 / 10, t10 % 10);
    publishMsg(TOPIC_TEMP, buf, 0, 0);
    Serial.print("已发布温度: ");
    Serial.println(buf);
  }

  pollButton();                    // ⑤ 按键（第 10 课去抖）
}

// —— 用芯片出厂唯一的 96 位 UID 造 clientId：同名 clientId 会互相顶掉 ——
void makeClientId() {
#if defined(UID_BASE)
  uint32_t u0 = *(volatile uint32_t *)(UID_BASE);
  uint32_t u1 = *(volatile uint32_t *)(UID_BASE + 4);
  snprintf(clientId, sizeof(clientId), "stm32-%08lX%08lX", (unsigned long)u0, (unsigned long)u1);
#else
  snprintf(clientId, sizeof(clientId), "stm32-%04X", (unsigned)random(0xFFFF));
#endif
}

// —— 连接 broker：5 秒节奏，不疯狂重试（公共 broker 会限流封你）——
void connectMqtt() {
  if (!wifiOk || mqttUp) return;                       // 没网不白费力气；在线不重复连
  if (millis() - lastMqttRetry < 5000) return;
  lastMqttRetry = millis();

  if (!needSub) {
    sendAT("AT+MQTTCLEAN=0", "OK", 2000);               // 清残留；没连过会回 ERROR，故意忽略
    snprintf(cmdBuf, sizeof(cmdBuf),
              "AT+MQTTUSERCFG=0,1,\"%s\",\"\",\"\",0,0,\"\"", clientId);
    if (!sendAT(cmdBuf, "OK", 2000)) { Serial.println("!! USERCFG fail"); return; }

    snprintf(cmdBuf, sizeof(cmdBuf), "AT+MQTTCONN=0,\"%s\",%d,1,4000", MQTT_HOST, MQTT_PORT);
    if (!sendAT(cmdBuf, "OK", 6000)) { Serial.println("!! broker fail，5s 后重试"); return; }
    needSub = true;
  }

  snprintf(cmdBuf, sizeof(cmdBuf), "AT+MQTTSUB=0,\"%s\",1", TOPIC_SET);
  if (!sendAT(cmdBuf, "OK", 4000)) { Serial.println("!! SUB fail"); return; }

  needSub = false;
  mqttUp = true;
  publishMsg(TOPIC_STATE, ledOn ? "ON" : "OFF", 1, 1);  // 上线先报状态（Retain）
  Serial.print("MQTT up + subscribed, clientId=");
  Serial.println(clientId);
}

// —— 发一条消息：AT+MQTTPUB=0,"topic","data",qos,retain ——
bool publishMsg(const char *topic, const char *data, int qos, int retain) {
  if (!mqttUp) return false;
  snprintf(cmdBuf, sizeof(cmdBuf), "AT+MQTTPUB=0,\"%s\",\"%s\",%d,%d", topic, data, qos, retain);
  if (!sendAT(cmdBuf, "OK", 4000)) { Serial.println("!! publish fail"); return false; }
  return true;
}

// —— 每圈 loop 都要跑：把 Serial2 的字节攒成行，逐行交出去 ——
void pumpRx() {
  while (Serial2.available()) {
    char c = (char)Serial2.read();
    if (c == '\r') continue;
    if (c == '\n') {
      rxBuf[rxLen] = 0;
      if (rxLen > 0) onLine(rxBuf);
      rxLen = 0;
      continue;
    }
    if (rxLen >= (int)sizeof(rxBuf) - 1) rxLen = 0;    // 超长垃圾行：丢弃重来
    rxBuf[rxLen++] = c;
  }
}

// —— 一行里只认三件事：订阅消息 / 连上 / 断了 ——
void onLine(char *line) {
  if (strncmp(line, "+MQTTSUBRECV:", 13) == 0) {
    // 形状：+MQTTSUBRECV:0,"topic",<len>,<data> —— 先切主题，再按长度切数据
    char *t0 = strchr(line + 13, '"');
    if (!t0) return;
    char *t1 = strchr(t0 + 1, '"');
    if (!t1) return;
    *t1 = 0;
    char *rest = t1 + 1;                        // 剩下 ",<len>,<data>"
    int len = atoi(rest + 1);                   // 跳过逗号读长度
    char *data = strchr(rest + 1, ',');
    if (!data) return;
    data++;
    char payload[48];
    int n = len < (int)sizeof(payload) - 1 ? len : (int)sizeof(payload) - 1;
    if (n < 0) n = 0;
    memcpy(payload, data, n);
    payload[n] = 0;
    handleCommand(t0 + 1, payload);
    return;
  }
  if (strncmp(line, "+MQTTDISCONNECTED", 17) == 0) {
    mqttUp = false; needSub = false;
    Serial.println("MQTT 断了，等 AT 自动重连（reconnect=1）");
  } else if (strncmp(line, "+MQTTCONNECTED", 14) == 0) {
    if (!mqttUp) { needSub = true; Serial.println("MQTT 自动重连成功，去补订阅"); }
  }
}

// —— 白名单校验（第 10 课协议习惯，云上照样要）：只认 set 主题 + ON/OFF ——
void handleCommand(const char *topic, const char *data) {
  Serial.print("收到 ["); Serial.print(topic); Serial.print("]: "); Serial.println(data);
  if (strcmp(topic, TOPIC_SET) != 0) { Serial.println("非白名单主题，忽略"); return; }
  if (strcmp(data, "ON") == 0)       ledOn = true;
  else if (strcmp(data, "OFF") == 0) ledOn = false;
  else { Serial.println("未知命令，忽略"); return; }

  digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
  publishMsg(TOPIC_STATE, ledOn ? "ON" : "OFF", 1, 1);   // 执行后回报状态（Retain）
}

// —— 按钮去抖（第 10 课原样搬）：按下 → 翻转 → 同步云端 ——
void pollButton() {
  int raw = digitalRead(BTN_PIN);
  if (raw != lastRaw) {
    lastRaw = raw;
    lastChange = millis();
  }
  if (millis() - lastChange >= DEBOUNCE_MS && raw != stableState) {
    stableState = raw;
    if (stableState == LOW) {                    // 按下（INPUT_PULLUP）
      ledOn = !ledOn;
      digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
      if (publishMsg(TOPIC_STATE, ledOn ? "ON" : "OFF", 1, 1))
        Serial.println(ledOn ? "BTN -> ON (已同步云端)" : "BTN -> OFF (已同步云端)");
    }
  }
}

// —— 发一条 AT 并等指定回执（毫秒轮询，零 delay）——
bool sendAT(const char *cmd, const char *token, unsigned long timeout) {
  Serial2.println(cmd);
  return waitReply(token, timeout);
}

// —— 从 Serial2 收字节，直到超时或命中 token / 失败信号 ——
bool waitReply(const char *token, unsigned long timeout) {
  unsigned long start = millis();
  atReply[0] = 0;
  int n = 0;
  while (millis() - start < timeout) {
    while (Serial2.available()) {
      char c = (char)Serial2.read();
      if (n < (int)sizeof(atReply) - 1) { atReply[n++] = c; atReply[n] = 0; }
      if (strstr(atReply, token))              return true;
      if (strstr(atReply, "ALREADY SUBSCRIBE")) return true;   // 重复订阅也算成功
      if (strstr(atReply, "ERROR") || strstr(atReply, "FAIL")) return false;
    }
  }
  return false;
}
```

### 逐段拆解

**开头的 `#if ... Serial2 ... #endif` 与 `setup()` 里的五条 AT**
第 11 课原样搬来（核心 3.x 是 `Uart`、2.x 是 `HardwareSerial`），**但第 3 条换了**：`AT+CWMODE=2`（自建热点）→ `AT+CWMODE=1`（STA）+ `AT+CWJAP`——**这就是第 11 课挑战 2 的兑现**。`AT+CWAUTOCONN=1` 让固件掉线后自己回连，`AT+CIFSR` 把拿到的 IP 打出来（回包存在 `atReply` 里，不再像第 11 课那样直接扔掉）。

**`AT+MQTTUSERCFG` 的 clientId 必须唯一**
公共 broker 上**同名 clientId 会互相顶掉**（后来者踢掉先来者）。本课不 `random`，而是读**芯片出厂烧死的 96 位唯一 ID**（`UID_BASE` 起的三段 32 位寄存器，取前两段）——**每片 Blue Pill 永不撞车**，这就是"设备身份"的雏形（MQTT 里叫 Device ID，云平台靠它认设备）。`#if defined(UID_BASE)` 兜底：换到没有 UID 的芯片也不编译失败，退化成随机后缀。

**`connectMqtt()` 的 5 秒节奏 + `needSub` 状态位**
第 11 课 `maintainWiFi` 的翻版：**断线重连必须有节奏**。两个布尔位把状态压缩成三句话：
① `!mqttUp && !needSub` → 走完"清场 → 设配置 → 连接"三步；
② 连上了 `needSub = true` → 下一轮只补一条订阅；
③ 订阅成功 `mqttUp = true` → **loop 从此不再碰 AT 的 MQTT 命令**。
`AT+MQTTCLEAN=0` 那行**失败也照样往下走**（没连过会回 `ERROR`，是预期的）——**"知道哪条命令的报错可以忽略"，是读 AT 手册的真正回报**。

**`AT+MQTTCONN=... ,1,4000`：第 4 参 `1` 是断线自动重连**
选了 `1` 之后，**Wi-Fi 断了、broker 踢了你，ESP 自己会重连并吐 `+MQTTCONNECTED`**。所以你的板子代码**不负责传输层重连，只负责两件事**：第一次连上、以及**重连后补订阅**（`onLine` 里 `+MQTTCONNECTED` → `needSub = true` 就是这一步）。**第 5 参 `4000` 把这条命令的最坏耗时锁死在 4 秒内**（默认 15 秒会把 loop 卡太久）。

**`onLine()` 只认三行——这就是"事件驱动"**
第 11 课是"我问它答"（`waitReply` 等回执），本课多了**它主动告诉我**：`+MQTTSUBRECV`（来消息）、`+MQTTCONNECTED` / `+MQTTDISCONNECTED`（链路状态）。**按行切、只匹配行首 13/17/14 个字符**，其余一律丢弃——**解析器的健壮性来自"认得少"，不是"认得多"**。

**`+MQTTSUBRECV` 为什么要按 `<长度>` 切数据**
因为数据里**可能包含逗号、引号、`\n`**——从字符串里"数逗号"迟早翻车，**长度前缀是唯一不会错的边界**（和第 9 课 SPI 一包一包定长、第 5 课 `Serial.parseInt` 的思路同源）。本课 payload 只有 `ON/OFF` 和一个数字，但解析器是按长度写的，**换成 JSON 也不用改**。（注：行切割意味着**数据里别放换行符**，要放就换 `AT+MQTTPUBRAW` + 二进制解析，留作挑战。）

**白名单 + 执行后回报**
`strcmp(topic, TOPIC_SET)` + 只认 `ON/OFF`：第 10 课的协议纪律原样上云。**执行完立刻往 `.../state` 发 Retain**——控制与状态分主题，**任何订阅 `state` 的客户端都会自动更新**，App 上看到的永远是真实灯态。

**温度为什么用整数运算**
`t10 = 200 + random(0,150)` 存"253"表示 25.3℃，`%d.%d` 直接拼——**绕开 newlib-nano 默认不支持 `%f` 打印浮点的深坑**（第 4 课 ADC 已经踩过一次 `analogRead` 的坑，这是同一类"板子比你抠"的问题）。真机接上第 8 课的 BMP280 后，把这一段换成 `bmp.readTemperature()` 乘 10 即可（挑战 1）。

**QoS 的选择**
温度 `qos=0`：5 秒一条，**丢一条无所谓**；状态 `qos=1, retain=1`：**回执 + 记住最后一条**。**按数据的重要性选 QoS，不是越高越好**（QoS 2 开销大，公共 broker 基本用不上）。

**五个泵的 `loop()`**
`pumpRx`（收信）→ Wi-Fi 复检 → `connectMqtt`（保活）→ 温度上报 → `pollButton`（本地输入）。**和第 10 课蓝牙、第 11 课 WebServer 的骨架完全同构**——每多一项技能，就多一个有独立计时器、独立职责的泵。

---

## 🎯 亲眼看消息流动

{{widget:mqtt-lab}}

上图是完整链路：**板子发布 `stm32/temp` → broker 手一挥 → 手机 / 仪表盘 / 另一块板全部收到**；**手机发布 `home/living/led = ON` → broker 转发 → 板子解析执行 → 回发状态**。点"＋ 新订阅者加入"看 Retain 的魔法：**新订阅者一进来就拿到历史值**；再点"断开连接"观察 `lastMqttRetry` 节奏重连——**组件里的每一步，代码里都有一行对应**。

---

## ✅ 验收 Checklist（全部打勾才算过关）

- [ ] 接线零改动（沿用第 11 课），串口 115200 看到 `L12 boot...`，四条 AT 无 `!!`，`WiFi OK` 且打印出 `+CIFSR:STAIP,...`
- [ ] 串口打印 `MQTT up + subscribed, clientId=stm32-XXXXXXXXXXXXXXXX`（16 位十六进制 = 芯片 UID）
- [ ] 手机 MQTT App 连 `broker.emqx.io:1883`，订阅 `stm32/demo/#`，**看到每 5 秒一条温度**
- [ ] 手机发布 `stm32/demo/light/set` 内容 `ON` → **板上 PA8 灯亮**，App 收到 `stm32/demo/light/state = ON`
- [ ] 发布 `OFF` → 灯灭；发布 `XYZ` → 串口"未知命令，忽略"（白名单生效）
- [ ] **Retain 验证**：手机断开 App 重连（或换另一台设备新订阅）→ **立刻收到最近一次的 `light/state`**，不用等板子下次操作
- [ ] **本地与云端双向同步**：按板上 `PB12` 切换灯 → App 上的 `light/state` 同步刷新；**关路由器 30 秒再开** → 串口先见 `WiFi 掉了`、后见 `MQTT 自动重连成功，去补订阅`，链路自动恢复

**全部打勾 → 你的设备已经接入真正的互联网，完成了"物联网"的最后一跳。进入进阶篇。**

---

## 🏆 课后挑战（10 分钟，做完再进下一课）

1. **真实传感器（必做）**：把第 8 课的 BMP280 接上（`PB6/PB7`，`Adafruit_BMP280` 库），`int t10 = (int)(bmp.readTemperature() * 10);` 替换演示值——**从"假数据"到"真数据"**，曲线才有意义。
2. **通配符实验（选做）**：手机分别订阅 `stm32/demo/+` 和 `stm32/#`，看各自收到什么——**亲手验证 `+` 与 `#` 的一层/全层差别**。
3. **本地与云端的"数字孪生"（选做）**：让板子**开机即发**一次 Retain 状态（本课已做），再故意在 App 断线期间按按钮——重连后 App 是不是立刻追平了？**想清楚"Retain 到底替谁省了一次等待"**。
4. **完全非阻塞（进阶）**：把 `waitReply` 改成状态机（记录"当前在等什么回执"，`loop` 每圈只推进一小步），消除 `connectMqtt` 最坏 4 秒的卡顿——**对照第 11 课挑战 4，你已经有两份同款作业了**。
5. **换你自己的云（进阶）**：注册 EMQX Cloud / HiveMQ 免费实例或本地 mosquitto，改 `MQTT_HOST` + 账号密码（`AT+MQTTUSERCFG` 的第 4、5 参）——**公共节点只是练习场，工程里都是自己的 broker**（排错顺序依旧是：先本地，再上云）。

---

## 🐛 常见报错诊断（遇到怪现象先查这里）

| 现象 / 报错关键词 | 原因 | 解决办法 |
|---|---|---|
| `!! WiFi join failed` | ① SSID/密码错 ② 路由器是 5GHz ③ Wokwi 里没填 `Wokwi-GUEST` | ESP8266 只认 **2.4GHz**；逐字核对 SSID（大小写敏感） |
| `!! broker fail，5s 后重试` 反复出现 | ① 公共 broker 被网络策略挡住 ② DNS 解析不了域名 ③ 端口不是 1883 | 先 `AT+CIFSR` 确认有 IP；换 `broker.emqx.io` / 自建 broker / 改用 IP |
| 连上又立刻断，两台设备互踢 | **clientId 撞车** | 本课已用芯片 UID；查串口打印的 `clientId=` 是否和另一台重复 |
| `!! publish fail` | ① 链路刚断（`mqttUp` 还没翻）② Topic 超长 ③ 整条命令 ≥256 字节 | 看串口是否有 `+MQTTDISCONNECTED`；缩短主题/数据，长数据用 `AT+MQTTPUBRAW` |
| 手机收不到消息 | ① 主题拼错（大小写敏感）② 订阅的不是同一个串 ③ 发布时链路没通 | 全程**复制粘贴** Topic；先订阅 `#` 通吃再收紧 |
| 手机收不到历史状态 | 没开 Retain | `publishMsg(..., 1, 1)` 第 3、4 个参数是 `qos` / `retain` |
| `!! SUB fail` 但 MQTT 明明连上了 | 订阅命令回 `ALREADY SUBSCRIBE` 而 `OK` 还没到 | 本课 `waitReply` 已把 `ALREADY SUBSCRIBE` 当成功；自己改过的话加回这条 |
| 收到消息但灯没反应 | ① 订阅的不是 `.../light/set` ② payload 不是 `ON`/`OFF`（含空格/换行） | 看串口"收到 [...]"那行的原文；`ON` 后多一个空格都会被白名单拒 |
| 串口偶尔少一条命令 / 解析错行 | 日志和 AT 挤在同一条串口，或数据里含 `\n` | 日志归 `Serial1`、ESP 归 `Serial2`；payload 里别放换行 |
| 温度不发布、也没节奏 | `loop` 里卡了（`delay`）或 `lastPublish` 写错 | 全文搜 `delay(`；时间差一律用减法（第 3 课的肌肉记忆） |
| 公共 broker 限流/连不上 | 公共节点有并发与频率限制 | 降发布频率（5s 已经够省）；或自建 broker |
| `undefined reference to Serial2` | Blue Pill 默认未启用 Serial2 / 新旧核心类名不同 | 直接用本课代码开头的实例化块（已按核心版本自动二选一，见第 11 课） |

---

## 🔜 下一课预告

数据已经上云，但你手里的还是 **Arduino IDE + 一个 .ino 文件**——当项目涨到几千行、要分文件、要团队协作、要一键部署时，它就撑不住了。**第 13 课（进阶篇开篇）：PlatformIO 工程化**——兑现第 1 课埋下的承诺：标准工程目录 `src/` + `platformio.ini`、库版本锁定、一键编译烧录、跨平台一致、串口绘图器与单元测试，**并顺手解决第 11、12 课"核心版本差异"这类靠 `#if` 硬扛的环境问题**。**从"写草稿"升级到"做工程"**。

---

*本课程系列：从点亮一盏灯，到设计一台会自己思考的机器。*
