# 功耗优化

## 选择低功耗模式

```c
#include "stm32f4xx.h"

typedef enum {
    POWER_MODE_RUN,
    POWER_MODE_SLEEP,
    POWER_MODE_STOP,
    POWER_MODE_STANDBY
} PowerMode_t;

// 记录各功耗模式的持续时间和外设工作状态
typedef struct {
    uint32_t run_time_ms;
    uint32_t sleep_time_ms;
    uint32_t stop_time_ms;
    uint32_t active_peripherals;
} PowerProfile_t;

// 根据预计休眠时长选择低功耗模式
void EnterLowPower(uint32_t sleep_duration_ms) {
    if (sleep_duration_ms < 10) {
        // 间隔极短时，直接执行 WFI 等待中断
        __WFI();
    } else if (sleep_duration_ms < 1000) {
        // 间隔较短时，进入唤醒较快的睡眠模式（Sleep）
        EnterSleepMode();
    } else {
        // 间隔较长时，进入功耗更低的停止模式（Stop）
        EnterStopMode(sleep_duration_ms);
    }
}

void EnterSleepMode(void) {
    // 禁用 SysTick 中断，避免系统被提前唤醒
    SysTick->CTRL &= ~SysTick_CTRL_TICKINT_Msk;

    // 进入睡眠模式
    __WFI();

    // 重新使能 SysTick 中断
    SysTick->CTRL |= SysTick_CTRL_TICKINT_Msk;
}

void EnterStopMode(uint32_t sleep_ms) {
    // 按需配置实时时钟（RTC）唤醒
    if (sleep_ms > 0) {
        RTC_SetWakeup(sleep_ms);
    }

    // 进入停止模式前关闭闲置外设
    DisableUnusedPeripherals();

    // 将稳压器设为低功耗模式，准备进入停止模式
    PWR->CR |= PWR_CR_LPDS;
    PWR->CR &= ~PWR_CR_PDDS;
    SCB->SCR |= SCB_SCR_SLEEPDEEP_Msk;

    __WFI();

    // 唤醒后恢复系统时钟
    SystemClock_Config();

    // 重新使能外设
    RestorePeripherals();
}
```

## 动态调整时钟频率

```c
typedef enum {
    CLOCK_SPEED_LOW = 0,     // 48 MHz
    CLOCK_SPEED_MEDIUM,      // 84 MHz
    CLOCK_SPEED_HIGH         // 168 MHz
} ClockSpeed_t;

void SetSystemClock(ClockSpeed_t speed) {
    switch (speed) {
        case CLOCK_SPEED_LOW:
            // 48 MHz，适合性能要求较低的任务，功耗最低
            ConfigurePLL(8, 96, 2, 2);  // VCO = 96 MHz，SYSCLK = 48 MHz
            SystemCoreClock = 48000000;
            break;

        case CLOCK_SPEED_MEDIUM:
            // 84 MHz，中等功耗
            ConfigurePLL(8, 168, 2, 2);
            SystemCoreClock = 84000000;
            break;

        case CLOCK_SPEED_HIGH:
            // 168 MHz，全速运行
            ConfigurePLL(8, 336, 2, 2);
            SystemCoreClock = 168000000;
            break;
    }

    // 更新外设时钟
    UpdatePeripheralClocks();
}

// 根据工作负载自动调整时钟频率
void AdaptiveClock(void) {
    static uint32_t idle_ticks = 0;
    static uint32_t total_ticks = 0;

    total_ticks++;

    if (IsIdle()) {
        idle_ticks++;
    }

    // 假设每毫秒调用一次，则每秒检查一次负载
    if (total_ticks >= 1000) {
        uint32_t load_percent = 100 - (idle_ticks * 100 / total_ticks);

        if (load_percent > 80) {
            SetSystemClock(CLOCK_SPEED_HIGH);
        } else if (load_percent > 40) {
            SetSystemClock(CLOCK_SPEED_MEDIUM);
        } else {
            SetSystemClock(CLOCK_SPEED_LOW);
        }

        idle_ticks = 0;
        total_ticks = 0;
    }
}
```

## 外设功耗管理

```c
// 按需开启外设，空闲超时后关闭
typedef struct {
    uint32_t last_used_ms;
    bool is_enabled;
    uint32_t timeout_ms;
} PeripheralPower_t;

PeripheralPower_t i2c_power = {0, false, 1000};
PeripheralPower_t uart_power = {0, false, 5000};

void EnablePeripheral_I2C(void) {
    if (!i2c_power.is_enabled) {
        RCC->APB1ENR |= RCC_APB1ENR_I2C1EN;
        i2c_power.is_enabled = true;
    }
    i2c_power.last_used_ms = HAL_GetTick();
}

void DisableUnusedPeripherals(void) {
    uint32_t current_time = HAL_GetTick();

    // I2C 空闲时间超过阈值时自动关闭其时钟
    if (i2c_power.is_enabled) {
        if ((current_time - i2c_power.last_used_ms) > i2c_power.timeout_ms) {
            RCC->APB1ENR &= ~RCC_APB1ENR_I2C1EN;
            i2c_power.is_enabled = false;
        }
    }

    // UART 空闲超时后自动关闭其时钟
    if (uart_power.is_enabled) {
        if ((current_time - uart_power.last_used_ms) > uart_power.timeout_ms) {
            RCC->APB1ENR &= ~RCC_APB1ENR_USART2EN;
            uart_power.is_enabled = false;
        }
    }
}

// 关闭所有非必要外设
void MinimizePower(void) {
    // 关闭闲置 GPIO 端口的时钟
    RCC->AHB1ENR &= ~(RCC_AHB1ENR_GPIODEN | RCC_AHB1ENR_GPIOEEN);

    // 关闭闲置定时器的时钟
    RCC->APB1ENR &= ~(RCC_APB1ENR_TIM3EN | RCC_APB1ENR_TIM4EN);

    // 未使用 USB 时关闭其时钟
    RCC->AHB2ENR &= ~RCC_AHB2ENR_OTGFSEN;

    // 无需 DMA 时关闭其时钟
    RCC->AHB1ENR &= ~(RCC_AHB1ENR_DMA1EN | RCC_AHB1ENR_DMA2EN);
}
```

## GPIO 功耗优化

```c
// 配置闲置引脚以降低漏电流
void ConfigureUnusedPins(void) {
    // 将所有闲置引脚配置为模拟模式，降低功耗
    GPIOD->MODER = 0xFFFFFFFF;  // 所有引脚均设为模拟模式
    GPIOE->MODER = 0xFFFFFFFF;
    GPIOF->MODER = 0xFFFFFFFF;

    // 也可配置为输出低电平
    // GPIOD->MODER = 0x55555555;  // 所有引脚均设为输出
    // GPIOD->ODR = 0x0000;        // 所有引脚均输出低电平
}

// 配置 GPIO 以降低休眠功耗
void PrepareGPIOForSleep(void) {
    // 保存 GPIOA 当前的模式配置
    uint32_t gpioa_moder = GPIOA->MODER;

    // 将唤醒引脚以外的引脚设为模拟模式
    GPIOA->MODER = 0xFFFFFFFF;
    GPIOB->MODER = 0xFFFFFFFF;
    GPIOC->MODER = 0xFFFFFFFF;

    // 将 PA0 设为输入，用于唤醒
    GPIOA->MODER &= ~(0x3 << 0);

    // 进入停止模式
    EnterStopMode(0);

    // 恢复 GPIOA 的模式配置
    GPIOA->MODER = gpioa_moder;
}
```

## ADC 功耗优化

```c
// 按需为 ADC 上电，转换结束后断电
void ADC_LowPower_Init(void) {
    RCC->APB2ENR |= RCC_APB2ENR_ADC1EN;

    // 设置 ADC 分辨率
    ADC1->CR1 &= ~ADC_CR1_RES;  // 分辨率为 12 位

    // 启用间断转换模式
    ADC1->CR1 |= ADC_CR1_DISCEN;

    // 先关闭 ADC，需要采样时再上电
    ADC1->CR2 &= ~ADC_CR2_ADON;
}

uint16_t ADC_ReadLowPower(uint8_t channel) {
    // 为 ADC 上电
    ADC1->CR2 |= ADC_CR2_ADON;

    // 等待 ADC 就绪（通常需要几微秒）
    for (volatile int i = 0; i < 100; i++);

    // 选择采样通道
    ADC1->SQR3 = channel;

    // 启动转换
    ADC1->CR2 |= ADC_CR2_SWSTART;

    // 等待转换完成
    while (!(ADC1->SR & ADC_SR_EOC));

    uint16_t result = ADC1->DR;

    // 关闭 ADC
    ADC1->CR2 &= ~ADC_CR2_ADON;

    return result;
}
```

## 电池监测

```c
// 使用低功耗 ADC 采样方式监测电池电压
#define VREFINT_CAL_ADDR  ((uint16_t*)0x1FFF7A2A)
#define VREFINT_CAL_VREF  3300  // mV

uint16_t GetBatteryVoltage_mV(void) {
    // 读取内部基准电压
    uint16_t vrefint_data = ADC_ReadLowPower(17);  // 内部基准电压通道

    // 计算实际模拟电源电压 VDDA
    uint32_t vdda = 3300 * (*VREFINT_CAL_ADDR) / vrefint_data;

    // 读取电池分压后的电压，此处使用 ADC 通道 0
    uint16_t battery_raw = ADC_ReadLowPower(0);

    // 假设电池电压是分压后电压的 2 倍
    uint32_t battery_mv = (vdda * battery_raw / 4096) * 2;

    return battery_mv;
}

// 估算电池电量状态
typedef enum {
    BATTERY_FULL,
    BATTERY_GOOD,
    BATTERY_LOW,
    BATTERY_CRITICAL
} BatteryState_t;

BatteryState_t GetBatteryState(void) {
    uint16_t voltage = GetBatteryVoltage_mV();

    if (voltage > 3700) return BATTERY_FULL;
    else if (voltage > 3400) return BATTERY_GOOD;
    else if (voltage > 3200) return BATTERY_LOW;
    else return BATTERY_CRITICAL;
}

// 根据电量调整系统运行策略
void AdaptToBattery(void) {
    BatteryState_t state = GetBatteryState();

    switch (state) {
        case BATTERY_FULL:
        case BATTERY_GOOD:
            // 正常运行
            SetSystemClock(CLOCK_SPEED_HIGH);
            SetSamplingRate(100);  // 100 Hz
            break;

        case BATTERY_LOW:
            // 降低主频和采样率
            SetSystemClock(CLOCK_SPEED_MEDIUM);
            SetSamplingRate(10);  // 10 Hz
            break;

        case BATTERY_CRITICAL:
            // 以最低功耗运行
            SetSystemClock(CLOCK_SPEED_LOW);
            SetSamplingRate(1);  // 1 Hz
            DisableNonEssentialFeatures();
            break;
    }
}
```

## RTC 唤醒

```c
// 配置 RTC 周期性唤醒
void RTC_Init_Wakeup(void) {
    // 使能电源控制器（PWR）时钟
    RCC->APB1ENR |= RCC_APB1ENR_PWREN;

    // 允许访问 RTC 所在的备份域
    PWR->CR |= PWR_CR_DBP;

    // 使能内部低速时钟（LSI）
    RCC->CSR |= RCC_CSR_LSION;
    while (!(RCC->CSR & RCC_CSR_LSIRDY));

    // 选择 LSI 作为 RTC 时钟源
    RCC->BDCR |= RCC_BDCR_RTCSEL_1;
    RCC->BDCR |= RCC_BDCR_RTCEN;

    // 解除 RTC 写保护
    RTC->WPR = 0xCA;
    RTC->WPR = 0x53;

    // 配置唤醒定时器
    RTC->CR &= ~RTC_CR_WUTE;
    while (!(RTC->ISR & RTC_ISR_WUTWF));

    // 设置自动重装值，假设唤醒计数时钟为 37 kHz，目标唤醒频率为 1 Hz
    RTC->WUTR = 37000 - 1;

    // 使能唤醒定时器及其中断
    RTC->CR |= RTC_CR_WUTIE | RTC_CR_WUTE;

    // 在 EXTI 中使能 RTC 唤醒中断
    EXTI->IMR |= EXTI_IMR_MR22;
    EXTI->RTSR |= EXTI_RTSR_TR22;

    // 在 NVIC 中使能 RTC 唤醒中断
    NVIC_EnableIRQ(RTC_WKUP_IRQn);
}

void RTC_WKUP_IRQHandler(void) {
    if (RTC->ISR & RTC_ISR_WUTF) {
        RTC->ISR &= ~RTC_ISR_WUTF;  // 清除 RTC 唤醒标志
        EXTI->PR = EXTI_PR_PR22;     // 清除 EXTI 挂起标志

        // 执行周期性唤醒任务
        PeriodicTask();
    }
}
```

## 功耗估算与测量

```c
// 估算平均工作电流
typedef struct {
    uint32_t cpu_active_ms;
    uint32_t cpu_sleep_ms;
    uint32_t peripherals;  // 用位图记录处于工作状态的外设
    ClockSpeed_t clock_speed;
} PowerStats_t;

float EstimatePower_mA(PowerStats_t *stats) {
    float power = 0.0f;

    // 根据主频和运行时间占比估算 CPU 电流
    switch (stats->clock_speed) {
        case CLOCK_SPEED_HIGH:
            power += 30.0f;  // 168 MHz 时为 30 mA
            break;
        case CLOCK_SPEED_MEDIUM:
            power += 20.0f;  // 84 MHz 时为 20 mA
            break;
        case CLOCK_SPEED_LOW:
            power += 12.0f;  // 48 MHz 时为 12 mA
            break;
    }

    // 计入睡眠期间的电流
    float sleep_ratio = (float)stats->cpu_sleep_ms / (stats->cpu_active_ms + stats->cpu_sleep_ms);
    power = power * (1.0f - sleep_ratio) + 0.5f * sleep_ratio;  // 睡眠电流为 0.5 mA

    // 累加各外设的工作电流
    if (stats->peripherals & PERIPH_UART) power += 1.0f;
    if (stats->peripherals & PERIPH_I2C) power += 0.5f;
    if (stats->peripherals & PERIPH_SPI) power += 1.5f;
    if (stats->peripherals & PERIPH_ADC) power += 2.0f;

    return power;
}
```

## 实践建议

- 预计休眠超过 1 秒时，优先考虑停止模式。
- 根据外部电路，将闲置引脚配置为模拟模式或输出低电平。
- 外设闲置时关闭其时钟。
- 在低功耗模式下，优先使用 RTC 代替 SysTick 定时唤醒系统。
- 负载较低时降低主频。
- 用 DMA 减少 CPU 唤醒次数。
- 合并处理多项操作，降低唤醒频率。
- 监测电池电量，动态调整运行策略。
- 用电流表测量各工作模式下的实际电流，结合供电电压评估功耗。
