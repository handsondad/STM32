# 第 14 课：STM32 HAL 与 CubeMX——揭开盖子看引擎

> **阶段五 · 进阶专家** ｜ 难度：★★★★★ ｜ 预计用时：60–75 分钟（本课理论密度最高）
>
> **本课材料**：完成第 13 课的电脑（PlatformIO 已装，它原生支持 `stm32cube` 框架）、ST-Link（可选，真机验证用）
> **无硬件替代**：本课重点是"看懂两种世界观"——**没有板子也能全程完成**：`pio run` 出绿色 `SUCCESS` 即算过关（CubeMX 是离线桌面软件，无硬件也能点完；Wokwi 仿真不支持 HAL 工程，见文末诊断表）

---

## 🎬 先看效果（10 秒演示）

![第 14 课效果预告：Arduino 与 STM32 HAL 双框架对照](assets/lesson14-hero.svg)

> **同一颗 LED、同一个闪灯程序，用两种框架各写一遍**——左边是你写了 13 课的 Arduino，右边是 ST 官方的 HAL。**代码量差 3 倍，但你突然"看见"了 Arduino 帮你藏起来的一切。**

第 1 课的原话到期了：

```
第 1 课：……工程化工具 PlatformIO 在第 13 课登场，
        工业级 HAL 框架是第 14 课的主角。先别贪多。
```

**兑现时刻（第二个）。** 这一课不追求"学会 HAL"（那是几十小时的事），而是**掀开盖子看清楚**：Arduino 到底替你做了什么、HAL 的世界观长什么样、**什么项目该留在 Arduino、什么必须上 HAL/CubeMX**——做出正确选型判断，你就具备了架构师的第一块能力。

**本课学习目标（完成后你将拥有）：**

1. ✅ 理解分层：**STM32 HAL/CMSIS 是地基，Arduino 框架只是跑在上面的一层"翻译"**
2. ✅ 读懂 HAL 代码：`GPIO_InitTypeDef` 结构体 / `HAL_GetTick()` / `Error_Handler`
3. ✅ 看懂 **CubeMX 的三步走**：引脚图 → 时钟树 → 生成 `main.c`，以及上电启动链的 8 个步骤
4. ✅ 亲手跑通一个 HAL 版闪灯，与 Arduino 版逐行对照
5. ✅ **回收 L1 伏笔**：建立"Arduino 快速验证 / HAL 产品量产"的选型准则

---

## 🔁 开课先接棒：你一直站在别人的肩膀上

先揭示一个多数人学完一整套教程都不知道的事实：

```
┌─────────────────────────────────────────────┐
│  你写的代码（digitalWrite / delay / Wire…）   │  ← Arduino 框架层
├─────────────────────────────────────────────┤
│  STM32 HAL / CMSIS：GPIO、USART、I2C、RCC   │  ← ST 官方驱动层
├─────────────────────────────────────────────┤
│  硬件寄存器（CRL/CRH、ODR、APB2 的物理开关）  │  ← 芯片本身
└─────────────────────────────────────────────┘
```

> **Arduino 的 `digitalWrite(PA8, HIGH)`，在 STM32duino 核心里最终变成 `GPIOA->ODR |= (1 << 8)`**——中间那一层就是 HAL（或 HAL 的封装）。你调用的每个 Arduino 函数，都在替你翻译。
>
> **所以"学 Arduino"和"学 HAL"不是二选一**：你已经会用上层，这一课往下挖一层。**这也解释了为什么 Arduino 能这么快**——它把 HAL 几百页的文档藏进十几个函数。

**为什么 ST 官方还要搞两层？** Arduino 面向**创客与快速验证**（10 分钟出原型）；HAL 面向**产品量产**（要精确的时钟树、要中断优先级、要 DMA、要低功耗模式、要 10 年维护）。**同一家芯片厂，两种交付物**——你现在要懂它们各自的边界。

---

## 📡 新知识一：HAL 的代码长什么样

同一个闪灯，HAL 版（C 语言，PlatformIO 的 `framework = stm32cube`）：

```c
#include "stm32f1xx_hal.h"

int main(void) {                         // ← HAL 的"入口"，不是 setup()
    HAL_Init();                          // ① 先起 SysTick（1ms 心跳）
    SystemClock_Config();                // ② 时钟树：8MHz ×9 = 72MHz
    MX_GPIO_Init();                      // ③ 一次性配置引脚（结构体说话）

    while (1) {                          // ④ 没有 loop()，自己写死循环
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_8);
        HAL_Delay(500);                  // ⑤ 依然是忙等（第 3 课的教训仍在）
    }
}
```

**和 Arduino 版逐行对照，五个关键差异**：

| # | Arduino | STM32 HAL | 说明 |
|---|---|---|---|
| 1 | `setup()/loop()` 自动被调用 | **`main()` + `while(1)`** | **谁掌控流程**：Arduino 接管，HAL 交给你 |
| 2 | `pinMode(PA8, OUTPUT)` 一句话 | **`GPIO_InitTypeDef` 结构体 + `HAL_GPIO_Init()`** | HAL 把所有选项摆在台面上——**没有隐式默认** |
| 3 | 出错通常忽略/打印 | **`HAL_RCC_OscConfig()` 返回 `HAL_OK` 才继续** | 工业级：**每个返回值都要负责**（配错时钟就进 `Error_Handler` 停机） |
| 4 | `millis()` 读起来像魔法 | **`HAL_GetTick()` 就是读 `uwTick` 全局变量** | 它由 `SysTick_Handler` 每 1ms 加一——**你写的中断在给它续命** |
| 5 | 引脚号写 `PA8` | **`GPIOA, GPIO_PIN_8`（端口 + 位掩码）** | 分开写，类型安全，也是寄存器结构的直译 |

**核心气质差异一句话**：**Arduino 帮你做决定（快），HAL 要求你做所有决定（准）**。写 Arduino 是"点菜"，写 HAL 是"进后厨"。

> 💡 **别被吓到**：`GPIO_InitTypeDef` 里你常用的字段就 4 个——`Pin`（哪个脚）、`Mode`（输入/输出/中断）、`Pull`（上拉下拉）、`Speed`（翻转速度）。第 1 课的引脚表、第 2 课的上下拉、第 3 课的速度位，**全部在这一行行结构体里对号入座**。

---

## 📡 新知识二：CubeMX 三步走与上电启动链

**CubeMX 是 ST 官方的图形化配置器**（含在 STM32CubeIDE 里，也可单独下载）——它解决的正是 HAL 最劝退的部分：**几万个配置项，凭什么让我背？**

**三步走**：

1. **引脚图**：点开一颗 STM32 芯片的俯视图，把 `PC13` 点成 `GPIO_Output`、`PB12` 点成 `GPIO_EXTI12`——**引脚复用、冲突检查它当场告诉你**（第 6 课"一根引脚四个功能"的烦恼，它替你记）
2. **时钟树**：把 8MHz 晶振拖成 `HSE → PLL ×9 → SYSCLK 72MHz`，再分出 APB1 36MHz / APB2 72MHz——**第 6 课的时钟树在这里变成一张可拖拽的图**
3. **生成代码**：一键产出 `main.c`、`stm32f1xx_it.c`（中断）、`system_stm32f1xx.c`（时钟）——**全是规范的 HAL 代码，可读、可改、可进 Git**

**CubeMX 生成的 `main()`，上电启动链是这 8 步**（本课最值得背的图）：

```
① 复位向量 → ② startup_stm32f103xb.S（汇编启动文件）
→ ③ SystemInit()（把 RCC 复位回安全的 HSI 8MHz，给个确定起点）
→ ④ main() → ⑤ HAL_Init()（打开 SysTick，每 1ms 中断一次）
→ ⑥ SystemClock_Config()（HSE 8MHz ×9 = 72MHz——真正拉高主频的是它）
→ ⑦ MX_GPIO_Init()（点名每个引脚）
→ ⑧ while (1)
```

> 🧭 **分工别搞混（易错点）**：`SystemInit()` 只负责**回到安全的 8MHz**；把主频拉到 72MHz 的是 CubeMX 按你的时钟树生成的 `SystemClock_Config()`。这也回答了第 6 课的遗留问题——**"上电后到底谁把晶振用起来的"**：是这条链，而不是魔法。
>
> 💡 **看懂这条链，你就看懂了 Arduino 的 `setup()` 到底替你干了什么**：它替你做了 ⑤⑥⑦（`init()` 里配时钟与引脚），然后把 ⑧ 交给你。

---

## 📡 新知识三：中断进 HAL——回调里必须去抖

第 2 课的按键抖动、第 7 课的 EXTI，到了 HAL 里换了身衣服，但**道理一条没变**：

```c
/* CubeMX 把 PB12 配成 EXTI 下降沿后，你要做的只有两件事： */
void EXTI15_10_IRQHandler(void)          // 中断入口（PB12 属于 15_10 线组）
{
  HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_12); // ① 转发给 HAL
}

void HAL_GPIO_EXTI_Callback(uint16_t Pin) // ② HAL 统一把回调抛给你
{
  if (Pin == GPIO_PIN_12) {
    static uint32_t lastBtnMs = 0;
    uint32_t now = HAL_GetTick();
    if (now - lastBtnMs >= 25) {          // ③ 25ms 时间戳去抖——第 2 课原样搬来
      lastBtnMs = now;
      HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
    }
  }
}
```

**变化的只是语法，不变的是纪律**：中断里**不能 `HAL_Delay()`**（它是忙等，会卡死整条中断链），**必须用时间戳**（`HAL_GetTick()` 就是 HAL 版 `millis()`）。第 2、10 课的全部结论在 HAL 里逐字成立。

> 📌 **选型准则（本课毕业金句，背下来）**：
>
> | 场景 | 选择 | 理由 |
> |---|---|---|
> | 学习、验证想法、创客作品 | **Arduino**（你已会） | 最快出原型，生态库多 |
> | 3~6 个月的产品、团队协作 | **Arduino + PlatformIO**（L13） | 工程化够用 |
> | 量产、精确时钟/DMA/低功耗、要维护 5 年+ | **STM32 HAL + CubeMX** | ST 官方一手支持、外设全开、可裁剪 |
> | 要用 Arduino 又要 HAL 能力 | **混合**：PIO 的 arduino 框架里也能直接调 HAL（STM32duino 核心本身就是 HAL 封装） | 官方支持的"逃生舱" |

---

## 🛠️ 动手：在第 13 课的工程里跑 HAL 版闪灯

第 13 课的工程**加一个环境就能切框架**——这就是 L13 挑战 4 说的"双环境"：

```ini
[env:bluepill_hal]        ; ← 新增：同一工程，第二个世界观
platform   = ststm32
board      = bluepill_f103c8
framework  = stm32cube     ; ← 关键：arduino → stm32cube
monitor_speed = 115200
```

**然后把 Arduino 那份 `src/main.cpp` 挪开（或改名 `main.cpp.ino.bak`），新建 `src/main.c`**，粘入下面这份**完整可直接编译**的 HAL 代码（与第 12 课行为对应：1 秒心跳 + 按键去抖翻转，零占位符）：

```c
/* ============================================================
 * 第 14 课 · STM32 HAL 版：心跳 LED + 按键中断去抖翻转
 * 放进 PlatformIO 工程的 src/main.c（framework = stm32cube）
 * 行为与 Arduino 版一一对应，可直接复制编译
 * ============================================================ */
#include "stm32f1xx_hal.h"

/* ---- 常量唯一出处（第 1 课的"常量集中管理"） ---- */
#define LED_PORT      GPIOC
#define LED_PIN       GPIO_PIN_13     /* 板载 LED：低电平点亮 */
#define BTN_PORT      GPIOB
#define BTN_PIN       GPIO_PIN_12     /* 按键：内部上拉，按下 = 下降沿 */
#define DEBOUNCE_MS   25U
#define BLINK_MS      1000U

static void SystemClock_Config(void);
static void MX_GPIO_Init(void);
void Error_Handler(void);

static volatile uint32_t lastBtnMs = 0;   /* 去抖时间戳（ms） */

/* SysTick：HAL 的心跳源——millis() 的真身就是它 */
void SysTick_Handler(void)
{
  HAL_IncTick();
}

/* PB12 属于 EXTI15_10 线组，中断入口在这里 */
void EXTI15_10_IRQHandler(void)
{
  HAL_GPIO_EXTI_IRQHandler(BTN_PIN);
}

/* HAL 把所有 EXTI 回调统一抛给你——时间戳去抖写在这（回收第 2 课） */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  if (GPIO_Pin == BTN_PIN) {
    uint32_t now = HAL_GetTick();
    if (now - lastBtnMs >= DEBOUNCE_MS) {   /* 25ms 内的重复边沿丢掉 */
      lastBtnMs = now;
      HAL_GPIO_TogglePin(LED_PORT, LED_PIN);
    }
  }
}

int main(void)
{
  HAL_Init();                 /* ① SysTick 1kHz，uwTick 从 0 起 */
  SystemClock_Config();       /* ② HSE 8MHz ×9 = 72MHz */
  MX_GPIO_Init();             /* ③ 点名 PC13 / PB12 */

  uint32_t lastBlink = HAL_GetTick();

  while (1) {                 /* ④ 没有 loop()，这就是 loop */
    if (HAL_GetTick() - lastBlink >= BLINK_MS) {   /* 非阻塞心跳（回收 L3） */
      lastBlink = HAL_GetTick();
      HAL_GPIO_TogglePin(LED_PORT, LED_PIN);
    }
  }
}

/* ---- 时钟树：8MHz 晶振 ×9 = 72MHz（CubeMX 生成的也是这一段） ---- */
static void SystemClock_Config(void)
{
  RCC_OscInitTypeDef osc = {0};
  RCC_ClkInitTypeDef clk = {0};

  osc.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  osc.HSEState       = RCC_HSE_ON;
  osc.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
  osc.PLLState       = RCC_PLL_ON;
  osc.PLLSource      = RCC_PLLSOURCE_HSE;
  osc.PLLMUL         = RCC_PLL_MUL9;
  if (HAL_RCC_OscConfig(&osc) != HAL_OK) Error_Handler();

  clk.ClockType      = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK |
                       RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  clk.SYSCLKSource   = RCC_SYSCLKSOURCE_PLLCLK;
  clk.AHBCLKDivider  = RCC_SYSCLK_DIV1;
  clk.APB1CLKDivider = RCC_HCLK_DIV2;      /* APB1 最高 36MHz（第 6 课铁律） */
  clk.APB2CLKDivider = RCC_HCLK_DIV1;
  if (HAL_RCC_ClockConfig(&clk, FLASH_LATENCY_2) != HAL_OK) Error_Handler();
}

/* ---- 引脚初始化：CubeMX 的 MX_GPIO_Init 生成的就是这种代码 ---- */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef g = {0};

  __HAL_RCC_GPIOA_CLK_ENABLE();
  __HAL_RCC_GPIOB_CLK_ENABLE();
  __HAL_RCC_GPIOC_CLK_ENABLE();

  /* PC13 板载 LED：先写高电平（熄灭），再切推挽输出 */
  HAL_GPIO_WritePin(LED_PORT, LED_PIN, GPIO_PIN_SET);
  g.Pin  = LED_PIN;
  g.Mode = GPIO_MODE_OUTPUT_PP;
  g.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(LED_PORT, &g);

  /* PB12 按键：内部上拉 + 下降沿中断（第 2 课的 EXTI） */
  g.Pin  = BTN_PIN;
  g.Mode = GPIO_MODE_IT_FALLING;
  g.Pull = GPIO_PULLUP;
  HAL_GPIO_Init(BTN_PORT, &g);

  HAL_NVIC_SetPriority(EXTI15_10_IRQn, 0, 0);
  HAL_NVIC_EnableIRQ(EXTI15_10_IRQn);
}

/* 配置失败就停机：工业级的"不带病运行" */
void Error_Handler(void)
{
  __disable_irq();
  while (1) { }
}
```

**构建**：

```bash
pio run -e bluepill_hal          # 编译 HAL 环境（首次会下载 STM32Cube 源码包）
pio run -e bluepill_hal -t upload   # 有 ST-Link 就烧录看效果
```

**灯按 1 秒闪、按下按键立刻翻转且不抖——你已经用两种框架驱动过同一颗芯片了。** 注意两个工程的差异：`main.c`（C 语言）对 `main.cpp`（C++），`while(1)` 对 `loop()`，结构体对一句话——**语法全变了，硬件全没变**。

> 💡 **对照实验（本课的仪式感）**：把 `framework` 切回 `arduino` 却留着 `main.c` 的 HAL 代码，编译会报一堆错——**两种世界观语法不兼容，但寄存器是同一批**。理解这一点，你就能看懂招聘要求里"熟悉 Arduino/STM32 HAL 任意其一"的真正含义：**框架是工具，底层能力是通用的**。

{{widget:hal-vs-arduino}}

上图是两种框架"闪灯"的逐行对照与三层结构——**点左侧任意一行看翻译**（`digitalWrite` → `HAL_GPIO_WritePin` → `GPIOA->ODR` 的一位），点「上电跑一遍」看 8 步启动链依次点亮。

---

## ✅ 验收 Checklist（全部打勾才算过关）

- [ ] 能画出三层结构：Arduino 框架 → STM32 HAL/CMSIS → 寄存器，并说出 Arduino 的每个函数最终落到哪个寄存器
- [ ] 能读懂 HAL 闪灯代码的五处关键差异（`main` 入口 / 结构体配置 / 返回值检查 / `HAL_GetTick` 真身 / 端口+位掩码）
- [ ] 在第 13 课工程新增 `[env:bluepill_hal]`，`pio run -e bluepill_hal` 出绿色 `SUCCESS`（无板只做到编译也算过）
- [ ] 完整 `main.c` 行为与 Arduino 版一致：1 秒心跳 + 按键 25ms 时间戳去抖翻转，能指出 `SysTick_Handler` / `EXTI15_10_IRQHandler` / `HAL_GPIO_EXTI_Callback` 各自的职责
- [ ] 能按顺序背出上电启动链 8 步，并解释 `SystemInit` 与 `SystemClock_Config` 的分工（谁回 8MHz、谁拉 72MHz）
- [ ] 背下**选型准则表**：什么项目留 Arduino、什么上 HAL/CubeMX
- [ ] 回收 L1 伏笔确认：第 1 课"PlatformIO 第 13 课登场、HAL 第 14 课是主角"——两句承诺均已兑现 ✅；能向外行解释一句话：**"Arduino 是 HAL 上的一层翻译，学 HAL 是往下挖一层，不是推倒重来"**

**全部打勾 → 你打通了从创客到工程师的最后一层认知。最后一课，看看 AI 如何改变嵌入式的开发方式。**

---

## 🏆 课后挑战（10 分钟，做完再进下一课）

1. **CubeMX 实操（必做）**：装 STM32CubeIDE（内含 CubeMX），新建 `STM32F103C8` 工程，点出 `PC13` 输出 + `PB12` EXTI 下降沿、把时钟树拖到 72MHz、生成代码——**逐行对比它生成的 `main.c` 和本课这份**（结构应当一模一样，注释风格可能不同）。**差异不超过 30% 就算你真看懂了。**
2. **双环境对照（必做）**：同一工程里 `[env:bluepill]`（arduino）与 `[env:bluepill_hal]`（stm32cube）交替构建——体会"**一份硬件，两套世界观**"，记录两边各自的报错类型。
3. **回调里直接摸寄存器（进阶）**：把 `HAL_GPIO_EXTI_Callback()` 里的 `HAL_GPIO_TogglePin(LED_PORT, LED_PIN)` 换成 `LED_PORT->ODR ^= LED_PIN;`，编译烧录——**确认行为一致**，亲身体会"HAL 只是寄存器的可读包装"。
4. **中断里不许延时**（排错演练）：故意在 `HAL_GPIO_EXTI_Callback()` 里加一句 `HAL_Delay(1000)`，观察按键失灵与全局卡死——**用事故记住 "中断里只有时间戳" 这条纪律**。
5. **选型答辩（重点）**：给这三个项目写选型判断并说明理由：①周末自动浇花玩具 ②卖 5000 台的温控器 ③公司产品原型 demo——**用新知识三的准则表作答**，这就是架构师的日常。

---

## 🐛 常见报错诊断（遇到怪现象先查这里）

| 现象 / 报错关键词 | 原因 | 解决办法 |
|---|---|---|
| `'stm32f1xx_hal.h' file not found` | 当前环境不是 `stm32cube` 框架 | 确认 `framework = stm32cube`，用 `pio run -e bluepill_hal` 指定环境 |
| `undefined reference to HAL_Init` / 一堆 `HAL_` 符号缺失 | 同上：arduino 环境编译了 HAL 代码 | 切到 `bluepill_hal` 环境；或把 HAL 代码放 `main.c`、Arduino 代码放 `main.cpp` 分环境构建 |
| `Error_Handler` 重复定义 | 自己写了一份，CubeMX 生成的工程里也有一份 | 二选一；本课工程用本课这份即可 |
| 灯的行为反了（亮当灭、灭当亮） | **PC13 低电平点亮**（第 1 课铁律） | 极性反了恰好证明你配的是推挽输出；要正常极性就反转 `GPIO_PIN_SET/RESET` |
| 按一下灯狂闪 | 回调里没做时间戳去抖 | 照抄 `HAL_GPIO_EXTI_Callback` 的 25ms 判断 |
| `HAL_Delay()` 卡死不动 | 在中断里调用，或 `HAL_Init()` 还没执行 | `HAL_Init()` 必须最先调；**中断里永远用 `HAL_GetTick()` 时间戳** |
| 编译过但灯不闪 | PC13 弱驱动（≤3mA）接了大负载，或时钟没配成 | 板载 LED 只能带自身；外接负载走 PA8 + 220Ω（第 3 课） |
| 时钟配好但串口乱码 | 波特率按 72MHz 算，实际时钟没到 | 确认 `HAL_RCC_OscConfig()` 返回 `HAL_OK`（HSE 晶振 8MHz 起振正常） |
| 首次构建下载 STM32Cube 源码包 | `stm32cube` 框架包首次下载（正常） | 等待；之后离线可构建 |
| CubeMX 生成的代码和本课不同 | CubeMX / HAL 版本差异 | 以结构为准：入口、时钟、引脚三段的写法基本一致 |
| Wokwi 里想跑 HAL 工程 | **Wokwi 的 STM32 仿真按 Arduino 写法编译，不支持 `stm32cube` 框架** | **仿真中无法验证**——真机替代：ST-Link 烧录；或只以 `pio run` 出 `SUCCESS` 为验收 |
| 想读 PC13 的电平读不准 | F1 的 PC13–15 弱驱动且读回受限（第 1 课讲过） | 用变量维护状态，别读引脚本身 |

---

## 🔜 下一课预告

两层地基都看过了——最后一课，把目光投向正在改变一切的变量：**AI**。**第 15 课（毕业模块）：AI 专题**——从"用 AI 写代码"（本教程你已经在用的对话式开发），到"让 AI 跑在板子上"（边缘 AI / TinyML：语音唤醒、手势识别、异常检测的概念与路线图）。你会得到一份**毕业后的进阶地图**：学什么、做什么项目、往哪个方向深入——**14 课点的灯，最后一课把火交到你手里**。

---

*本课程系列：从点亮一盏灯，到设计一台会自己思考的机器。*
