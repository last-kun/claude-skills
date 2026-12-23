# 单片机编程

## STM32 的 GPIO 配置

```c
#include "stm32f4xx.h"

// 将 GPIO 引脚配置为输出
void GPIO_Init_Output(GPIO_TypeDef *port, uint32_t pin) {
    // 使能 GPIO 端口时钟
    if (port == GPIOA) RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    else if (port == GPIOB) RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
    else if (port == GPIOC) RCC->AHB1ENR |= RCC_AHB1ENR_GPIOCEN;

    // 设置为输出模式（01）
    port->MODER &= ~(0x3 << (pin * 2));
    port->MODER |= (0x1 << (pin * 2));

    // 设置为推挽输出
    port->OTYPER &= ~(1 << pin);

    // 设置为高速输出
    port->OSPEEDR |= (0x3 << (pin * 2));

    // 禁用内部上拉和下拉
    port->PUPDR &= ~(0x3 << (pin * 2));
}

// 将 GPIO 引脚配置为上拉输入
void GPIO_Init_Input_PullUp(GPIO_TypeDef *port, uint32_t pin) {
    // 使能端口时钟
    if (port == GPIOA) RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

    // 设置为输入模式（00）
    port->MODER &= ~(0x3 << (pin * 2));

    // 启用上拉（01）
    port->PUPDR &= ~(0x3 << (pin * 2));
    port->PUPDR |= (0x1 << (pin * 2));
}

// 翻转 GPIO 输出电平
static inline void GPIO_Toggle(GPIO_TypeDef *port, uint32_t pin) {
    port->ODR ^= (1 << pin);
}

// 读取 GPIO 引脚电平
static inline bool GPIO_Read(GPIO_TypeDef *port, uint32_t pin) {
    return (port->IDR & (1 << pin)) != 0;
}

// 通过 BSRR 寄存器原子地设置 GPIO 电平
static inline void GPIO_Write(GPIO_TypeDef *port, uint32_t pin, bool state) {
    if (state) {
        port->BSRR = (1 << pin);  // 置位
    } else {
        port->BSRR = (1 << (pin + 16));  // 复位
    }
}
```

## 定时器配置

```c
// TIM2 时钟为 84 MHz，配置为每秒产生 1000 次中断
void Timer_Init_1kHz(void) {
    // 使能 TIM2 时钟
    RCC->APB1ENR |= RCC_APB1ENR_TIM2EN;

    // 配置预分频器和自动重装值
    // 84 MHz / 84 = 1 MHz，1 MHz / 1000 = 1 kHz
    TIM2->PSC = 84 - 1;     // 预分频值
    TIM2->ARR = 1000 - 1;   // 自动重装值

    // 使能更新中断
    TIM2->DIER |= TIM_DIER_UIE;

    // 在 NVIC 中使能 TIM2 中断
    NVIC_SetPriority(TIM2_IRQn, 2);
    NVIC_EnableIRQ(TIM2_IRQn);

    // 启动定时器
    TIM2->CR1 |= TIM_CR1_CEN;
}

// 定时器中断服务程序
void TIM2_IRQHandler(void) {
    if (TIM2->SR & TIM_SR_UIF) {
        TIM2->SR &= ~TIM_SR_UIF;  // 清除更新标志

        // 产生 1 kHz 的系统节拍
        SystemTick();
    }
}

// 配置 PWM（占空比 50%，频率 1 kHz）
void PWM_Init(void) {
    RCC->APB1ENR |= RCC_APB1ENR_TIM3EN;

    // 配置定时器以产生 PWM 信号
    TIM3->PSC = 84 - 1;     // 1 MHz
    TIM3->ARR = 1000 - 1;   // 1 kHz

    // 将通道 1 设为 PWM 模式 1
    TIM3->CCMR1 |= (0x6 << TIM_CCMR1_OC1M_Pos);
    TIM3->CCMR1 |= TIM_CCMR1_OC1PE;

    // 占空比为 50%
    TIM3->CCR1 = 500;

    // 使能通道输出
    TIM3->CCER |= TIM_CCER_CC1E;

    // 启动定时器
    TIM3->CR1 |= TIM_CR1_CEN;
}

// 设置 PWM 占空比（0 至 1000 对应 0% 至 100%）
void PWM_SetDutyCycle(uint16_t duty) {
    TIM3->CCR1 = duty;
}
```

## 外部中断（EXTI）

```c
// 配置 PA0 外部中断，采用上升沿触发
void EXTI_Init_PA0(void) {
    // 使能 GPIOA 和 SYSCFG 时钟
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB2ENR |= RCC_APB2ENR_SYSCFGEN;

    // 将 PA0 配置为输入
    GPIOA->MODER &= ~GPIO_MODER_MODER0;

    // 将 PA0 映射到 EXTI0
    SYSCFG->EXTICR[0] &= ~SYSCFG_EXTICR1_EXTI0;
    SYSCFG->EXTICR[0] |= SYSCFG_EXTICR1_EXTI0_PA;

    // 配置 EXTI0
    EXTI->IMR |= EXTI_IMR_MR0;      // 解除中断屏蔽
    EXTI->RTSR |= EXTI_RTSR_TR0;    // 上升沿触发

    // 在 NVIC 中使能 EXTI0 中断
    NVIC_SetPriority(EXTI0_IRQn, 3);
    NVIC_EnableIRQ(EXTI0_IRQn);
}

// EXTI0 中断服务程序
void EXTI0_IRQHandler(void) {
    if (EXTI->PR & EXTI_PR_PR0) {
        EXTI->PR = EXTI_PR_PR0;  // 清除中断挂起标志

        // 处理按键按下事件
        Button_Pressed();
    }
}
```

## ADC 配置

```c
// 将 ADC1 配置为单次转换模式
void ADC_Init(void) {
    // 使能 ADC1 时钟
    RCC->APB2ENR |= RCC_APB2ENR_ADC1EN;

    // 配置 ADC
    ADC1->CR2 = 0;
    ADC1->CR1 = 0;

    // 分辨率为 12 位
    ADC1->CR1 &= ~ADC_CR1_RES;

    // 单次转换模式
    ADC1->CR2 &= ~ADC_CR2_CONT;

    // 转换结果右对齐
    ADC1->CR2 &= ~ADC_CR2_ALIGN;

    // 规则转换序列的长度为 1
    ADC1->SQR1 = 0;

    // 为 ADC 上电
    ADC1->CR2 |= ADC_CR2_ADON;
}

// 读取指定 ADC 通道
uint16_t ADC_Read(uint8_t channel) {
    // 设置规则转换序列中的通道
    ADC1->SQR3 = channel;

    // 启动转换
    ADC1->CR2 |= ADC_CR2_SWSTART;

    // 等待转换完成
    while (!(ADC1->SR & ADC_SR_EOC));

    // 返回转换结果
    return ADC1->DR;
}

// 用 DMA 传输 ADC 连续转换结果
void ADC_Init_DMA(void) {
    // 使能 DMA2 时钟
    RCC->AHB1ENR |= RCC_AHB1ENR_DMA2EN;

    // 为 ADC1 配置 DMA2 数据流 0 的通道 0
    DMA2_Stream0->CR = 0;
    while (DMA2_Stream0->CR & DMA_SxCR_EN);  // 等待数据流关闭

    DMA2_Stream0->PAR = (uint32_t)&(ADC1->DR);
    DMA2_Stream0->M0AR = (uint32_t)adc_buffer;
    DMA2_Stream0->NDTR = ADC_BUFFER_SIZE;

    DMA2_Stream0->CR = (0 << DMA_SxCR_CHSEL_Pos) |  // 通道 0
                       (1 << DMA_SxCR_MSIZE_Pos) |  // 存储器数据宽度为 16 位
                       (1 << DMA_SxCR_PSIZE_Pos) |  // 外设数据宽度为 16 位
                       DMA_SxCR_MINC |               // 存储器地址递增
                       DMA_SxCR_CIRC |               // 循环模式
                       DMA_SxCR_EN;                  // 使能数据流

    // 使能 ADC 的 DMA 模式
    ADC1->CR2 |= ADC_CR2_DMA | ADC_CR2_DDS;

    // 使能连续转换
    ADC1->CR2 |= ADC_CR2_CONT;

    // 启动转换
    ADC1->CR2 |= ADC_CR2_SWSTART;
}
```

## UART 通信

```c
// 配置 USART2（波特率 115200，帧格式 8N1）
void UART_Init(void) {
    // 使能 USART2 和 GPIOA 时钟
    RCC->APB1ENR |= RCC_APB1ENR_USART2EN;
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

    // 将 PA2（TX）和 PA3（RX）配置为复用功能
    GPIOA->MODER |= (2 << GPIO_MODER_MODER2_Pos) | (2 << GPIO_MODER_MODER3_Pos);
    GPIOA->AFR[0] |= (7 << GPIO_AFRL_AFRL2_Pos) | (7 << GPIO_AFRL_AFRL3_Pos);

    // 配置 USART2
    // 假设外设时钟为 84 MHz，则 84 MHz / 115200 ≈ 729 = 0x2D9
    USART2->BRR = 0x2D9;

    // 使能发送、接收和 USART 外设
    USART2->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_UE;
}

// 发送一个字节
void UART_SendByte(uint8_t data) {
    while (!(USART2->SR & USART_SR_TXE));
    USART2->DR = data;
}

// 接收一个字节
uint8_t UART_ReceiveByte(void) {
    while (!(USART2->SR & USART_SR_RXNE));
    return USART2->DR;
}

// 发送字符串
void UART_SendString(const char *str) {
    while (*str) {
        UART_SendByte(*str++);
    }
}
```

## 系统时钟配置

```c
// 将 STM32F405/407 的系统时钟配置为 168 MHz（F401 最高为 84 MHz）
void SystemClock_Config(void) {
    // 使能外部高速时钟（HSE）
    RCC->CR |= RCC_CR_HSEON;
    while (!(RCC->CR & RCC_CR_HSERDY));

    // 配置 Flash 访问延迟，168 MHz 时设置 5 个等待周期
    FLASH->ACR = FLASH_ACR_PRFTEN | FLASH_ACR_ICEN | FLASH_ACR_DCEN | FLASH_ACR_LATENCY_5WS;

    // 配置锁相环（PLL），HSE 为 8 MHz，VCO 为 336 MHz，SYSCLK 为 168 MHz
    // PLL_VCO = (HSE / PLLM) * PLLN = (8 / 8) * 336 = 336 MHz
    // SYSCLK = PLL_VCO / PLLP = 336 / 2 = 168 MHz
    RCC->PLLCFGR = (8 << RCC_PLLCFGR_PLLM_Pos) |
                   (336 << RCC_PLLCFGR_PLLN_Pos) |
                   (0 << RCC_PLLCFGR_PLLP_Pos) |  // PLLP = 2
                   RCC_PLLCFGR_PLLSRC_HSE |
                   (7 << RCC_PLLCFGR_PLLQ_Pos);

    // 使能 PLL
    RCC->CR |= RCC_CR_PLLON;
    while (!(RCC->CR & RCC_CR_PLLRDY));

    // 配置 AHB、APB1 和 APB2 预分频器
    RCC->CFGR = RCC_CFGR_HPRE_DIV1 |   // AHB = 168 MHz
                RCC_CFGR_PPRE1_DIV4 |  // APB1 = 42 MHz
                RCC_CFGR_PPRE2_DIV2;   // APB2 = 84 MHz

    // 将系统时钟源切换为 PLL
    RCC->CFGR |= RCC_CFGR_SW_PLL;
    while ((RCC->CFGR & RCC_CFGR_SWS) != RCC_CFGR_SWS_PLL);

    // 更新 SystemCoreClock 变量
    SystemCoreClock = 168000000;
}
```

## 看门狗定时器

```c
// 配置独立看门狗（IWDG）
void Watchdog_Init(void) {
    // 允许写入 IWDG 寄存器
    IWDG->KR = 0x5555;

    // 设置 64 分频（40 kHz / 64 = 625 Hz）
    IWDG->PR = IWDG_PR_PR_2;

    // 设置重装值，计数频率为 625 Hz 时约 1 秒超时
    IWDG->RLR = 625;

    // 重装计数器
    IWDG->KR = 0xAAAA;

    // 启动看门狗
    IWDG->KR = 0xCCCC;
}

// 刷新看门狗计数器（喂狗）
void Watchdog_Refresh(void) {
    IWDG->KR = 0xAAAA;
}
```

## 低功耗模式

```c
// 进入睡眠模式（Sleep），CPU 停止执行，外设继续运行
void Enter_Sleep(void) {
    __WFI();  // 等待中断
}

// 进入停止模式（Stop），除 LSI 和 LSE 外的时钟均停止
void Enter_Stop(void) {
    // 清除唤醒标志
    PWR->CR |= PWR_CR_CWUF;

    // 置位 SLEEPDEEP
    SCB->SCR |= SCB_SCR_SLEEPDEEP_Msk;

    // 进入停止模式
    PWR->CR &= ~PWR_CR_PDDS;
    PWR->CR |= PWR_CR_LPDS;

    __WFI();

    // 唤醒后重新配置时钟
    SystemClock_Config();
}

// 进入待机模式（Standby），功耗最低，RAM 数据丢失
void Enter_Standby(void) {
    // 使能唤醒引脚
    PWR->CSR |= PWR_CSR_EWUP;

    // 清除唤醒标志
    PWR->CR |= PWR_CR_CWUF;

    // 置位 SLEEPDEEP
    SCB->SCR |= SCB_SCR_SLEEPDEEP_Msk;

    // 进入待机模式
    PWR->CR |= PWR_CR_PDDS;

    __WFI();
}
```

## 实践建议

- 始终通过 `volatile` 访问硬件寄存器。
- 在支持位带（bit-band）的存储区内，可用位带操作原子地修改单个位。
- 在 ISR 中按手册规定清除中断标志，避免重复进入中断。
- 先配置时钟树，再使能外设。
- 用 BSRR 寄存器原子地设置 GPIO 输出电平。
- 根据实时性要求设置优先级并使能中断。
- 为轮询操作添加超时检测。
- 当读改写（RMW）操作可能受到并发访问影响时，用临界区保护。
