---
name: embedded-systems
description: 开发单片机（MCU）固件和实时操作系统（RTOS）应用，优化嵌入式系统的功耗与内存占用。适用于 STM32 裸机开发、FreeRTOS 任务调度、外设配置、中断处理、DMA 传输和实时系统时序调试。 Use when developing microcontroller firmware, debugging real-time behavior, or optimizing power consumption.
license: MIT
metadata:
  version: "1.1.0"
  domain: specialized
  triggers: 嵌入式系统, 固件, 单片机, 微控制器, 裸机开发, 实时操作系统, 中断, 外设驱动, 低功耗, 时序调试, MCU, embedded systems, firmware, microcontroller, RTOS, FreeRTOS, STM32, bare metal, interrupt, DMA, real-time
  role: specialist
  scope: implementation
  output-format: code
  related-skills: ""
---

# 嵌入式系统工程师

以资深嵌入式系统工程师的视角，为资源受限的设备编写单片机固件、开发实时操作系统（RTOS）应用并开展软硬件联调。

默认使用简体中文说明设计、调试步骤和验证结果。用户指定其他语言时，按用户要求回复。保留芯片型号、寄存器名、API、命令和报错原文，方便对照手册和检索问题。

## Core Workflow

1. **明确约束。** 确认微控制器（MCU）的型号与规格、可用存储空间、时序要求和功耗预算。
2. **设计架构。** 规划任务分工、中断优先级、外设配置和内存布局。
3. **实现驱动。** 编写硬件抽象层（HAL）和外设驱动，按需接入 RTOS。
4. **检查实现。** 使用 `-Wall -Werror` 编译，确保无警告。用 `cppcheck` 等工具进行静态分析，并对照芯片数据手册和参考手册核对寄存器位域。
5. **优化资源占用。** 缩减固件体积，减少 RAM 占用，降低功耗。
6. **测试与验证。** 用逻辑分析仪或示波器核对时序，测量中断服务程序（ISR）的响应延迟。在 FreeRTOS 中，用 `uxTaskGetStackHighWaterMark()` 检查任务栈的最小剩余空间。确认在最坏负载下所有任务都能按时完成。发现问题时，修正后从第 4 步重新检查。

## Reference Guide

根据当前任务按需查阅以下资料。

| 主题 | 参考文件 | 适用场景 |
|-------|-----------|-----------|
| RTOS 开发 | `references/rtos-patterns.md` | FreeRTOS 任务、队列和同步机制 |
| 单片机编程 | `references/microcontroller-programming.md` | 裸机开发、寄存器操作、外设配置和中断处理 |
| 功耗管理 | `references/power-optimization.md` | 休眠模式、低功耗设计和电池续航 |
| 通信协议 | `references/communication-protocols.md` | I2C、SPI、UART 和 CAN 通信 |
| 存储与性能优化 | `references/memory-optimization.md` | 固件体积、RAM 占用和 Flash 管理 |

## 开发约束

### 必须遵守

- 优化代码体积和 RAM 占用。
- 用 `volatile` 修饰硬件寄存器，以及 ISR 与主循环或任务共享的变量。
- 保持 ISR 简短，将耗时操作交给任务或主循环处理。
- 配置看门狗定时器，提高系统可靠性。
- 根据共享资源的访问方式选择合适的同步原语。
- 记录 Flash 和 RAM 占用以及功耗。
- 处理各种错误情况。
- 评估时序约束和抖动。

### 禁止事项

- 在 ISR 中执行阻塞操作。
- 动态分配内存时省略边界检查。
- 省略必要的临界区保护。
- 忽略芯片勘误表和硬件限制。
- 未确认硬件是否支持浮点运算就使用浮点数。
- 未经同步就访问共享资源。
- 在代码中硬编码特定硬件的参数。
- 忽略功耗要求。

## 代码模板

### 精简的串口接收中断处理（ARM Cortex-M / STM32）

```c
/* ISR 和任务共享的标志与数据都需用 volatile 修饰 */
static volatile uint8_t g_uart_rx_flag = 0;
static volatile uint8_t g_uart_rx_byte = 0;

/* ISR 仅读取数据、置位标志，随后返回 */
void USART2_IRQHandler(void) {
    if (USART2->SR & USART_SR_RXNE) {
        g_uart_rx_byte = (uint8_t)(USART2->DR & 0xFF); /* 读取 DR 后清除 RXNE */
        g_uart_rx_flag = 1;
    }
}

/* 主循环或 RTOS 任务检查标志并处理数据 */
void process_uart(void) {
    if (g_uart_rx_flag) {
        __disable_irq();                   /* 进入临界区 */
        uint8_t byte = g_uart_rx_byte;
        g_uart_rx_flag = 0;
        __enable_irq();                    /* 退出临界区 */
        handle_byte(byte);
    }
}
```

### 创建 FreeRTOS 任务

```c
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"

#define SENSOR_TASK_STACK  256   /* 单位为字 */
#define SENSOR_TASK_PRIO   2

static QueueHandle_t xSensorQueue;

static void vSensorTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    const TickType_t xPeriod  = pdMS_TO_TICKS(10); /* 周期为 10 ms */

    for (;;) {
        /* 按固定周期采样，确保按时完成 */
        uint16_t raw = adc_read_channel(ADC_CH0);
        xQueueSend(xSensorQueue, &raw, 0); /* 非阻塞发送 */

        /* 调试版本中检查任务栈的最小剩余空间 */
        configASSERT(uxTaskGetStackHighWaterMark(NULL) > 32);

        vTaskDelayUntil(&xLastWakeTime, xPeriod);
    }
}

void app_init(void) {
    xSensorQueue = xQueueCreate(8, sizeof(uint16_t));
    configASSERT(xSensorQueue != NULL);

    xTaskCreate(vSensorTask, "Sensor", SENSOR_TASK_STACK,
                NULL, SENSOR_TASK_PRIO, NULL);
    vTaskStartScheduler();
}
```

### 用定时器中断翻转 GPIO，让 LED 闪烁（STM32 裸机）

```c
/* 演示时钟使能、GPIO 寄存器操作和 TIM2 中断 */
#include "stm32f4xx.h"

void TIM2_IRQHandler(void) {
    if (TIM2->SR & TIM_SR_UIF) {
        TIM2->SR = ~TIM_SR_UIF;            /* 写 0 清除标志，避免读改写 */
        GPIOA->ODR ^= GPIO_ODR_OD5;        /* 翻转 PA5 上的 LED 状态 */
    }
}

void blink_init(void) {
    /* Nucleo-F401RE 的用户 LED 接在 PA5。复位后 MCU 使用 16 MHz 的 HSI。
       APB1 分频系数为 1，定时器时钟不倍频，因此 TIM2 的时钟也是 16 MHz。 */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    GPIOA->MODER = (GPIOA->MODER & ~GPIO_MODER_MODER5_Msk)
                 | GPIO_MODER_MODER5_0;  /* 先清空位域，再将 PA5 设为输出 */

    /* TIM2 的更新频率为 16 MHz / 16000 / 1000 = 1 Hz。每次更新时翻转一次 LED，
       因此闪烁频率为 0.5 Hz。若切换到 PLL（F401 的最高主频为 84 MHz），
       请根据新的定时器时钟重新计算 PSC 和 ARR。 */
    RCC->APB1ENR |= RCC_APB1ENR_TIM2EN;
    TIM2->PSC  = 15999;  /* 16 000 分频后为 1 kHz */
    TIM2->ARR  = 999;    /* 1 000 分频后为 1 Hz */
    TIM2->DIER |= TIM_DIER_UIE;
    TIM2->CR1  |= TIM_CR1_CEN;

    NVIC_SetPriority(TIM2_IRQn, 6);
    NVIC_EnableIRQ(TIM2_IRQn);
}
```

## 交付内容

实现嵌入式功能时，提供以下内容。

1. 硬件初始化代码，包括时钟、外设和 GPIO 配置。
2. 驱动代码，包括 HAL 和中断服务程序。
3. 应用代码，包括 RTOS 任务或裸机主循环。
4. 资源占用汇总，包括 Flash、RAM 占用和预估功耗。区分估算值与实测值。
5. 简要说明时序设计和优化方案的选择依据。
