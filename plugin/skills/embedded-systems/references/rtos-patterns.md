# RTOS 常用开发模式

## 任务的创建与管理

```c
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"
#include "semphr.h"

// 任务优先级从 0（最低）到 configMAX_PRIORITIES - 1（最高）
#define PRIORITY_SENSOR     (tskIDLE_PRIORITY + 2)
#define PRIORITY_PROCESSING (tskIDLE_PRIORITY + 1)
#define PRIORITY_COMM       (tskIDLE_PRIORITY + 3)

// 栈大小以字（word）为单位，每个字的字节数取决于移植平台
#define STACK_SIZE_SENSOR   (256)
#define STACK_SIZE_PROCESS  (512)

void vSensorTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    const TickType_t xFrequency = pdMS_TO_TICKS(100);  // 周期为 100 ms

    for (;;) {
        // 读取传感器数据
        uint16_t sensor_value = ADC_Read();

        // 将采样值发送到处理队列
        xQueueSend(xProcessQueue, &sensor_value, pdMS_TO_TICKS(10));

        // 等待下一个周期的起点，避免累计误差
        vTaskDelayUntil(&xLastWakeTime, xFrequency);
    }
}

void vProcessingTask(void *pvParameters) {
    uint16_t received_data;

    for (;;) {
        // 阻塞等待队列中的数据
        if (xQueueReceive(xProcessQueue, &received_data, portMAX_DELAY) == pdPASS) {
            // 处理采样值
            uint16_t result = ProcessSensorData(received_data);

            // 处理完成后释放信号量，通知其他任务
            xSemaphoreGive(xProcessDoneSemaphore);
        }
    }
}

// 在 main() 中调用此函数创建任务
void CreateTasks(void) {
    xTaskCreate(vSensorTask, "Sensor", STACK_SIZE_SENSOR, NULL,
                PRIORITY_SENSOR, &xSensorTaskHandle);
    xTaskCreate(vProcessingTask, "Process", STACK_SIZE_PROCESS, NULL,
                PRIORITY_PROCESSING, &xProcessTaskHandle);
}
```

## 通过队列通信

```c
// 创建和使用队列
QueueHandle_t xDataQueue;
QueueHandle_t xCommandQueue;

void InitQueues(void) {
    // 创建可容纳 10 个 uint32_t 元素的队列
    xDataQueue = xQueueCreate(10, sizeof(uint32_t));

    // 创建存放命令结构体的队列
    xCommandQueue = xQueueCreate(5, sizeof(Command_t));

    if (xDataQueue == NULL || xCommandQueue == NULL) {
        // 处理堆空间不足的错误
        Error_Handler();
    }
}

// 生产者任务
void vProducerTask(void *pvParameters) {
    uint32_t data = 0;

    for (;;) {
        data++;

        // 非阻塞发送，超时时间设为 0
        if (xQueueSend(xDataQueue, &data, 0) != pdPASS) {
            // 队列已满，丢弃旧数据以处理溢出
            DiscardOldData();
        }

        vTaskDelay(pdMS_TO_TICKS(50));
    }
}

// 消费者任务
void vConsumerTask(void *pvParameters) {
    uint32_t received;

    for (;;) {
        // 一直阻塞到队列中有数据可读
        if (xQueueReceive(xDataQueue, &received, portMAX_DELAY) == pdPASS) {
            ProcessData(received);
        }
    }
}
```

## 互斥量与临界区

```c
SemaphoreHandle_t xI2CMutex;
SemaphoreHandle_t xUARTMutex;

void InitMutexes(void) {
    xI2CMutex = xSemaphoreCreateMutex();
    xUARTMutex = xSemaphoreCreateMutex();

    if (xI2CMutex == NULL || xUARTMutex == NULL) {
        Error_Handler();
    }
}

// 安全访问共享资源
bool I2C_Write(uint8_t addr, uint8_t *data, size_t len) {
    // 尝试获取互斥量，等待时间有上限
    if (xSemaphoreTake(xI2CMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
        // 进入临界区，独占 I2C 总线
        bool result = HAL_I2C_Write(addr, data, len);

        // 无论写入是否成功，都要释放互斥量
        xSemaphoreGive(xI2CMutex);

        return result;
    }

    return false;  // 等待超时
}

// 仅在极短的临界区内屏蔽中断
void UpdateSharedCounter(void) {
    taskENTER_CRITICAL();
    g_shared_counter++;
    taskEXIT_CRITICAL();
}
```

## 用二值信号量通知任务

```c
SemaphoreHandle_t xDataReadySemaphore;

// 在中断中通知任务
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef* hadc) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    // 在 ISR 中释放信号量
    xSemaphoreGiveFromISR(xDataReadySemaphore, &xHigherPriorityTaskWoken);

    // 若唤醒了更高优先级的任务，则请求切换上下文
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

// 任务等待中断通知
void vADCTask(void *pvParameters) {
    for (;;) {
        // 等待 ISR 通知 ADC 转换完成
        if (xSemaphoreTake(xDataReadySemaphore, portMAX_DELAY) == pdTRUE) {
            uint16_t adc_value = HAL_ADC_GetValue(&hadc1);
            ProcessADCValue(adc_value);
        }
    }
}
```

## 软件定时器

```c
TimerHandle_t xWatchdogTimer;
TimerHandle_t xBlinkTimer;

void vWatchdogCallback(TimerHandle_t xTimer) {
    // 定期检查系统运行状态
    if (!SystemHealthCheck()) {
        SystemReset();
    }
}

void vBlinkCallback(TimerHandle_t xTimer) {
    HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
}

void InitTimers(void) {
    // 每 5 秒触发一次看门狗检查，pdTRUE 表示自动重装
    xWatchdogTimer = xTimerCreate("Watchdog", pdMS_TO_TICKS(5000),
                                   pdTRUE, 0, vWatchdogCallback);

    // 自动重装定时器
    xBlinkTimer = xTimerCreate("Blink", pdMS_TO_TICKS(500),
                               pdTRUE, 0, vBlinkCallback);

    // 启动定时器
    xTimerStart(xWatchdogTimer, 0);
    xTimerStart(xBlinkTimer, 0);
}
```

## 事件组

```c
EventGroupHandle_t xSystemEvents;

#define EVENT_SENSOR_READY   (1 << 0)
#define EVENT_COMM_READY     (1 << 1)
#define EVENT_CALIBRATED     (1 << 2)
#define EVENT_ALL_READY      (EVENT_SENSOR_READY | EVENT_COMM_READY | EVENT_CALIBRATED)

void vInitTask(void *pvParameters) {
    // 初始化各子系统
    InitSensor();
    xEventGroupSetBits(xSystemEvents, EVENT_SENSOR_READY);

    InitComm();
    xEventGroupSetBits(xSystemEvents, EVENT_COMM_READY);

    Calibrate();
    xEventGroupSetBits(xSystemEvents, EVENT_CALIBRATED);

    vTaskDelete(NULL);  // 删除初始化任务
}

void vMainTask(void *pvParameters) {
    // 等待所有子系统就绪
    xEventGroupWaitBits(xSystemEvents, EVENT_ALL_READY, pdFALSE, pdTRUE, portMAX_DELAY);

    // 系统初始化完成
    for (;;) {
        RunMainLoop();
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

## 内存管理

```c
// 在 FreeRTOSConfig.h 中配置
#define configTOTAL_HEAP_SIZE           ((size_t)(20 * 1024))  // 堆大小为 20 KiB
#define configMINIMAL_STACK_SIZE        ((uint16_t)128)
#define configUSE_MALLOC_FAILED_HOOK    1

// 监测堆使用情况
void PrintHeapStats(void) {
    size_t free_heap = xPortGetFreeHeapSize();
    size_t min_ever_free = xPortGetMinimumEverFreeHeapSize();

    printf("Heap Free: %u bytes\n", free_heap);
    printf("Min Ever Free: %u bytes\n", min_ever_free);
}

// 栈溢出钩子函数，需在 FreeRTOSConfig.h 中启用
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    printf("STACK OVERFLOW: %s\n", pcTaskName);
    Error_Handler();
}

// 内存分配失败时调用的钩子函数
void vApplicationMallocFailedHook(void) {
    printf("MALLOC FAILED\n");
    Error_Handler();
}
```

## 轻量级任务通知

```c
TaskHandle_t xWorkerTaskHandle;

// ISR 直接通知任务，开销通常小于使用信号量
void EXTI_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    // 发送通知并设置对应的事件位
    xTaskNotifyFromISR(xWorkerTaskHandle, 0x01, eSetBits, &xHigherPriorityTaskWoken);

    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

// 任务等待通知
void vWorkerTask(void *pvParameters) {
    uint32_t ulNotificationValue;

    for (;;) {
        // 用任务通知代替信号量来等待事件
        if (xTaskNotifyWait(0x00, 0xFFFFFFFF, &ulNotificationValue, portMAX_DELAY) == pdTRUE) {
            // 根据通知值处理对应事件
            HandleEvent(ulNotificationValue);
        }
    }
}
```

## 实践建议

- 周期性任务使用 `vTaskDelayUntil()`，避免唤醒时间逐周期漂移。
- 保持 ISR 简短，通过队列或信号量把耗时操作交给任务。
- 用 `uxTaskGetStackHighWaterMark()` 监测栈的最小剩余空间，据此调整任务栈大小。
- 场景允许时，优先用任务通知代替信号量，降低开销。
- 优先用互斥量保护共享资源。仅当代码执行时间极短时，才考虑用屏蔽中断的临界区。
- 为正式发布的固件配置看门狗。
- 监测堆的使用情况，防范内存碎片问题。
- 使用支持优先级继承的互斥量，缓解优先级反转。
