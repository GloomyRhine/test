# EasyLogger 使用说明

> **适用工程**：`C:\Users\xiaop\Desktop\stm32_hal\usart`（STM32F407ZGT6 + Keil MDK）
> **日志通道**：USART1（PA9=TX / PA10=RX），**115200 8N1**
> **编写日期**：2026-11-26
> **库位置**：`usart\easyloger\`

---

## 目录

1. [当前配置一览](#1-当前配置一览)
2. [快速开始（三步）](#2-快速开始三步)
3. [五个打印宏](#3-五个打印宏)
4. [语法与格式符](#4-语法与格式符)
5. [实战示例](#5-实战示例)
6. [ELOG_SET_FMT 详解（每行长什么样）](#6-elog_set_fmt-详解每行长什么样)
7. [运行时过滤（不改代码）](#7-运行时过滤不改代码)
8. [编译期裁剪（省 Flash）](#8-编译期裁剪省-flash)
9. [CHECK 宏：自动带文件行号](#9-check-宏自动带文件行号)
10. [浮点怎么打](#10-浮点怎么打)
11. [注意事项与性能](#11-注意事项与性能)
12. [常见问题](#12-常见问题)
13. [代码模板（直接复制）](#13-代码模板直接复制)

---

## 1. 当前配置一览

| 项目 | 值 | 位置 |
|---|---|---|
| 输出串口 | **USART1** | `easyloger\elog_port.c` |
| 波特率 | **115200** | `Core\Src\usart.c:44` |
| 数据格式 | 8N1 | 同上 |
| 输出方式 | `HAL_UART_Transmit` 阻塞 | `elog_port_output()` |
| 行缓冲大小 | 256 字节 | `elog_cfg.h` |
| 标签最大长度 | 16 字节 | `elog_cfg.h` |
| 编译期最高级别 | `ELOG_LVL_DEBUG` | `elog_cfg.h` |
| 彩色输出 | **关闭** | `elog_cfg.h` |
| 异步模式 | **关闭** | `elog_cfg.h` |
| 缓冲模式 | **关闭** | `elog_cfg.h` |

### 移植层（`elog_port.c`）核心就一行

```c
void elog_port_output(const char *log, size_t size)
{
    HAL_UART_Transmit(&huart1, (uint8_t *)log, (uint16_t)size, 100);
}
```

> 想换通道（比如改回 RTT），只改这一行。

---

## 2. 快速开始（三步）

### ① 初始化（`main()` 里，串口初始化之后）

```c
#include "elog.h"

elog_init();
elog_set_fmt(ELOG_LVL_ASSERT, ELOG_FMT_ALL);
elog_set_fmt(ELOG_LVL_ERROR,  ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME | ELOG_FMT_DIR | ELOG_FMT_LINE);
elog_set_fmt(ELOG_LVL_WARN,   ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
elog_set_fmt(ELOG_LVL_INFO,   ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
elog_set_fmt(ELOG_LVL_DEBUG,  ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
elog_start();
```

⚠️ **三个函数缺一不可**：
- 不 `elog_init()` → 崩溃
- 不 `elog_start()` → **一条日志都不输出**（最常见的坑）

### ② 打日志

```c
elog_e("UART", "register failed");
elog_i("SYS",  "boot ok, clk=%u", (unsigned)SystemCoreClock);
```

### ③ 看日志

串口助手 / VSCode 的 **Serial Monitor**：

| 参数 | 值 |
|---|---|
| 端口 | COM7（板载 CH340） |
| 波特率 | **115200** |
| 数据位/停止位/校验 | 8 / 1 / 无 |
| 模式 | 文本 / ASCII |

输出示例：

```
I/SYS  [0.512] boot ok, clk=168000000
I/UART [0.520] register ok
D/LOOP [3.123] num1=100 sum_x1000=10
```

---

## 3. 五个打印宏

| 宏 | 级别值 | 用在哪 | 例子 |
|---|---|---|---|
| `elog_a()` | 0 ASSERT | 致命错误，程序已不能继续 | 空指针、断言 |
| `elog_e()` | 1 **ERROR** | **明确出错，但能继续跑** | **校验失败、超时、越界** |
| `elog_w()` | 2 WARN | 可疑但已处理 | 重试成功、数据异常已忽略 |
| `elog_i()` | 3 INFO | 关键流程节点 | 初始化完成、模式切换 |
| `elog_d()` | 4 DEBUG | 调试用，发布可关 | 循环变量、中间值 |
| `elog_v()` | 5 VERBOSE | 极详细 | 逐字节打印 |

> 你日常说的"报错日志"，**主要用 `elog_e()`**。

---

## 4. 语法与格式符

```c
elog_级别("标签", "格式串", 参数...);
```

### 4.1 标签（tag）

- 建议用**模块名**，全大写，≤ 8 字符
- 常用：`SYS` / `UART` / `MOTOR` / `IMU` / `PID` / `CAN` / `FSM`
- 标签可用于**运行时过滤**（见第 7 节）

### 4.2 支持的格式符

| 格式 | 支持 | 说明 |
|---|---|---|
| `%d` `%i` | ✅ | `int` |
| `%u` | ✅ | `unsigned` |
| `%x` `%X` | ✅ | 十六进制 |
| `%c` | ✅ | 单个字符 |
| `%s` | ✅ | 字符串 |
| `%p` | ✅ | 指针 |
| `%ld` `%lu` | ✅ | long（**注意加 `(long)` 强转**） |
| `%lld` `%llu` | ✅ | long long |
| **`%f`** | ❌ **不支持** | 会输出乱码/0，见第 10 节 |

> ⚠️ `uint32_t` 在不同平台可能是 `unsigned int` 或 `unsigned long`，稳妥写法：
> ```c
> elog_i("SYS", "tick=%lu", (unsigned long)HAL_GetTick());
> ```

---

## 5. 实战示例

### 5.1 初始化失败

```c
usart_function = USARTRegister(&my_usart_init_config);
if (usart_function == NULL)
{
    elog_e("UART", "USARTRegister failed, check DEVICE_USART_CNT/heap");
    Error_Handler();
}
elog_i("UART", "register ok");
```

### 5.2 通信超时

```c
if (HAL_UART_Receive(&huart1, buf, len, 100) != HAL_OK)
{
    elog_w("UART", "rx timeout, len=%d", len);
}
```

### 5.3 数值越界

```c
if (sum > 6.25f || sum < 0.0f)
{
    elog_e("LOOP", "sum out of range: %d (x1000)", (int)(sum * 1000.0f));
}
```

### 5.4 状态机异常

```c
default:
    elog_e("FSM", "invalid state: %d", state);
    break;
```

### 5.5 周期性调试打印

```c
/* 每 50 圈打一次，避免刷屏 */
if (((uint32_t)num1 % 50) == 0)
{
    elog_d("LOOP", "num1=%d sum_x1000=%d", (int)num1, (int)(sum * 1000.0f));
}
```

### 5.6 上电自检

```c
elog_i("SYS", "boot ok, clk=%u Hz", (unsigned)SystemCoreClock);
elog_i("SYS", "build: %s %s", __DATE__, __TIME__);
```

---

## 6. ELOG_SET_FMT 详解（每行长什么样）

### 6.1 字段掩码表

| 宏 | 值 | 输出内容 | 示例 |
|---|---|---|---|
| `ELOG_FMT_LVL` | `1<<0` | 级别前缀 | `E/` |
| `ELOG_FMT_TAG` | `1<<1` | 标签 | `MOTOR` |
| `ELOG_FMT_TIME` | `1<<2` | 时间戳 | `[3.123]` |
| `ELOG_FMT_P_INFO` | `1<<3` | 进程名（裸机为空） | |
| `ELOG_FMT_T_INFO` | `1<<4` | 线程名（裸机为空） | |
| `ELOG_FMT_DIR` | `1<<5` | 文件路径 | `../Core/Src/main.c` |
| `ELOG_FMT_FUNC` | `1<<6` | 函数名 | `main` |
| `ELOG_FMT_LINE` | `1<<7` | 行号 | `117` |
| `ELOG_FMT_ALL` | 全 1 | 以上全部 | — |

用 `|` 组合：

```c
ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME          // 级别 + 标签 + 时间
```

### 6.2 输出顺序（源码固定）

```
[级别][标签(补齐空格)][时间] 内容
  E/    UART            [3.123] register failed
```

### 6.3 推荐的配置

```c
elog_init();

/* ASSERT：全都要（很少触发，信息越全越好） */
elog_set_fmt(ELOG_LVL_ASSERT, ELOG_FMT_ALL);

/* ERROR：要能定位到文件和行 */
elog_set_fmt(ELOG_LVL_ERROR,
             ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME | ELOG_FMT_DIR | ELOG_FMT_LINE);

/* WARN / INFO / DEBUG：简洁 */
elog_set_fmt(ELOG_LVL_WARN,  ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
elog_set_fmt(ELOG_LVL_INFO,  ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
elog_set_fmt(ELOG_LVL_DEBUG, ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);

elog_start();
```

效果：

```
A/elog   [0.000] ../Core/Src/main.c main 120 assert failed
E/UART   [3.123] ../Core/Src/main.c 117 register failed
W/MOTOR  [3.130] motor 3 offline
I/SYS    [0.512] boot ok, clk=168000000
D/LOOP   [3.123] num1=100 sum_x1000=10
```

> **标签后的空格**由 `ELOG_FILTER_TAG_MAX_LEN / 2` 决定（现在是 16/2=8，所以补得有点多）。
> 想紧凑：`elog_cfg.h` 里把它改成 `8`。

---

## 7. 运行时过滤（不改代码）

### 7.1 只看某个级别以上

```c
elog_set_filter_lvl(ELOG_LVL_ERROR);   /* 只显示 E 和 A */
```

恢复全部：

```c
elog_set_filter_lvl(ELOG_LVL_DEBUG);   /* 显示 A/E/W/I/D */
```

### 7.2 只看某个模块

```c
elog_set_filter_tag("MOTOR");   /* 只看 MOTOR 的日志 */
elog_set_filter_tag(NULL);      /* 取消标签过滤 */
```

### 7.3 组合：只看 MOTOR 的错误

```c
elog_set_filter_tag_lvl("MOTOR", ELOG_LVL_ERROR);
```

> 这三种都**不需要重新编译**，适合现场调试。

---

## 8. 编译期裁剪（省 Flash）

`easyloger\elog_cfg.h`：

```c
/* 只保留 ERROR 及以上 */
#define ELOG_OUTPUT_LVL    ELOG_LVL_ERROR
```

| 取值 | 编译进固件的级别 | 用途 |
|---|---|---|
| `ELOG_LVL_DEBUG` | A/E/W/I/D | 开发阶段（当前） |
| `ELOG_LVL_INFO` | A/E/W/I | 联调 |
| `ELOG_LVL_ERROR` | A/E | 发布 / 比赛 |
| `ELOG_LVL_ASSERT` | A | 极简 |

> 被裁掉的 `elog_x()` 会变成空语句，**连参数都不会求值**，不占 Flash 也不耗时。

---

## 9. CHECK 宏：自动带文件行号

在 `elog.h` 之后（或自己建个 `mycheck.h`）加：

```c
#define CHECK(expr)                                                        \
    do {                                                                   \
        if (!(expr)) {                                                     \
            elog_e("CHK", "%s:%d  check failed: %s",                       \
                   __FILE__, __LINE__, #expr);                             \
        }                                                                  \
    } while (0)
```

用法：

```c
CHECK(usart_function != NULL);
CHECK(sum < 6.25f);
CHECK(huart1.gState == HAL_UART_STATE_READY);
```

输出：

```
E/CHK  [3.123] ../Core/Src/main.c 130  check failed: sum < 6.25f
```

**`#expr` 会把条件原文也打出来**，调试时不用再翻代码。

---

## 10. 浮点怎么打

EasyLogger **不支持 `%f`**。三种替代：

### A. 放大成整数（推荐，省 Flash）

```c
float kp = 1.234f;
elog_d("PID", "kp_x1000=%d", (int)(kp * 1000.0f));
/* 输出：kp_x1000=1234 */
```

### B. 用 sprintf 转字符串

```c
char buf[16];
sprintf(buf, "%.3f", kp);
elog_d("PID", "kp=%s", buf);
```

> 代价：拉进浮点格式化库，Flash +2~3KB。

### C. 自己写定点格式化

```c
/* 把 float 转成 "123.456" 形式的字符串（3 位小数） */
void fmt_float(char *out, float v)
{
    int32_t i = (int32_t)(v * 1000.0f);
    if (i < 0) { i = -i; sprintf(out, "-%d.%03d", i / 1000, i % 1000); }
    else       { sprintf(out, "%d.%03d",  i / 1000, i % 1000); }
}

/* 用法 */
char s[16];
fmt_float(s, sum);
elog_d("LOOP", "sum=%s", s);
```

---

## 11. 注意事项与性能

| 坑 | 后果 | 对策 |
|---|---|---|
| **在 1kHz 中断里打日志** | 每条阻塞约 4ms，控制环直接乱 | 中断里只置标志，主循环里打 |
| **每圈都打** | 刷屏 + 拖慢主循环 | 降频：`if ((n++ % 50) == 0)` |
| **单条超过 256 字符** | 被截断 | 别打长字符串/大数组，或加大 `ELOG_LINE_BUF_SIZE` |
| **`%f`** | 乱码 / 0 | 见第 10 节 |
| **日志和波形抢串口** | 波形错乱 | 波形用 MemRW3（SWD）或另开 USART2 |
| **`elog_start()` 没调** | 一条都没有 | 检查初始化 |
| **在 `HAL_UART_Init` 之前打日志** | 发送失败 | 日志初始化放外设初始化之后 |
| **字符串常量** | 在 Flash，不可改 | 别做 `"abc"[0] = 'x'` |

### 一条日志的时间成本（115200 波特率）

| 日志长度 | 耗时 |
|---|---|
| 30 字节 | ≈ 2.6 ms |
| 50 字节 | ≈ 4.3 ms |
| 80 字节 | ≈ 6.9 ms |

> 主循环 `HAL_Delay(30)` 里有 4ms 用来打日志，可以接受；但如果一个循环打 5 条，就废了。

---

## 12. 常见问题

### Q1：编译过了，串口一个字符都没有

1. `elog_start()` 有没有调？
2. `ELOG_OUTPUT_ENABLE` 有没有定义（`elog_cfg.h`）？
3. `elog_cfg.h` 的 `ELOG_OUTPUT_LVL` 是不是比你要打的级别低？
   （比如设成 `ELOG_LVL_ERROR`，`elog_i()` 会被裁掉）
4. 串口助手波特率是不是 **115200**？
5. 烧录的是不是**最新固件**？

### Q2：输出乱码

| 现象 | 原因 |
|---|---|
| 全是 `????` | 波特率不匹配 |
| 夹杂 `AA 55` 二进制 | 还在发波形数据，占用同一个串口 |
| 中文乱码 | 终端编码不是 UTF-8（本工程日志目前全英文） |

### Q3：日志被截断

`ELOG_LINE_BUF_SIZE` 太小（现在 256）。加大到 512：

```c
#define ELOG_LINE_BUF_SIZE   512
```

### Q4：时间戳一直是 0

`elog_port_get_time()` 用的是 `HAL_GetTick()`，需要 `HAL_Init()` 已执行且 SysTick 在跑。

### Q5：想让日志走 RTT（不占串口）

改 `elog_port.c` 一行：

```c
void elog_port_output(const char *log, size_t size)
{
    SEGGER_RTT_Write(0, log, (unsigned)size);
}
```

再看 VSCode 的 `RTT ch0` 面板。

---

## 13. 代码模板（直接复制）

### 13.1 初始化（放 `main()` 的 `USER CODE 2` 里）

```c
  /* USER CODE BEGIN 2 */
  elog_init();
  elog_set_fmt(ELOG_LVL_ASSERT, ELOG_FMT_ALL);
  elog_set_fmt(ELOG_LVL_ERROR,
               ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME | ELOG_FMT_DIR | ELOG_FMT_LINE);
  elog_set_fmt(ELOG_LVL_WARN,  ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
  elog_set_fmt(ELOG_LVL_INFO,  ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
  elog_set_fmt(ELOG_LVL_DEBUG, ELOG_FMT_LVL | ELOG_FMT_TAG | ELOG_FMT_TIME);
  elog_start();

  elog_i("SYS", "boot ok, clk=%u Hz", (unsigned)SystemCoreClock);
  /* USER CODE END 2 */
```

### 13.2 检查宏（放 `elog.h` 之后）

```c
#define CHECK(expr)                                                        \
    do {                                                                   \
        if (!(expr)) {                                                     \
            elog_e("CHK", "%s:%d  check failed: %s",                       \
                   __FILE__, __LINE__, #expr);                             \
        }                                                                  \
    } while (0)
```

### 13.3 典型业务代码

```c
void Motor_Init(uint8_t id)
{
    elog_i("MOTOR", "init id=%d", id);

    if (motor[id].handle == NULL)
    {
        elog_e("MOTOR", "handle is NULL, id=%d", id);
        return;
    }

    if (Motor_CheckOnline(id) != 0)
    {
        elog_w("MOTOR", "not online yet, id=%d", id);
    }

    elog_i("MOTOR", "init done, id=%d", id);
}
```

### 13.4 主循环打点

```c
while (1)
{
    if (num1 >= 2500.0f) num1 = 0.0f;

    sum  = (num1 / 1000.0f) * (num1 / 1000.0f);
    sum2 = num1 / 1000.0f;

    if (((uint32_t)num1 % 50) == 0)
    {
        elog_d("LOOP", "num1=%d sum_x1000=%d sum2_x1000=%d",
               (int)num1, (int)(sum * 1000.0f), (int)(sum2 * 1000.0f));
    }

    num1 += 1.0f;
    HAL_Delay(30);
}
```

---

## 附：文件与接口速查

| 文件 | 作用 |
|---|---|
| `easyloger\elog.c` | 核心实现（格式化、过滤、输出调度） |
| `easyloger\elog.h` | 用户接口（`elog_e` 等宏） |
| `easyloger\elog_cfg.h` | 配置（级别、缓冲、彩色、异步） |
| `easyloger\elog_port.c` | **移植层**（输出到哪个串口） |
| `easyloger\elog_utils.c` | 字符串工具 |

| 接口 | 作用 |
|---|---|
| `elog_init()` | 初始化 |
| `elog_set_fmt(级别, 字段)` | 配置每行格式 |
| `elog_start()` | 启动输出 |
| `elog_a/e/w/i/d/v(标签, 格式, ...)` | 打日志 |
| `elog_set_filter_lvl(级别)` | 运行时按级别过滤 |
| `elog_set_filter_tag(标签)` | 运行时按标签过滤 |
| `elog_set_output_enabled(bool)` | 运行时总开关 |

---

*文档结束。日志不输出时，先检查 `elog_start()` 和波特率 115200。*
