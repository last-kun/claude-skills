# 内存优化

## 缩减代码体积

```c
// 用于缩减固件体积的编译和链接选项
// -Os                                   优先优化代码体积
// -ffunction-sections -fdata-sections   为每个函数和数据对象生成独立的段
// -Wl,--gc-sections                     链接时移除未使用的段

// 用 const 声明只读数据，便于将其放入 Flash，节省 RAM
const uint8_t lookup_table[256] = {
    0x00, 0x01, 0x02, /* ... */
};

// 用 static 将函数的可见范围限制在当前源文件内，便于编译器优化
static void InternalFunction(void) {
    // 仅在本文件中调用
}

// 内联短小的函数
static inline uint16_t Min(uint16_t a, uint16_t b) {
    return (a < b) ? a : b;
}

// 选择合适的数据类型
uint8_t small_value;      // 用 8 位无符号整数代替 int
bool is_ready;            // 用布尔类型代替 int
uint16_t medium_value;    // 16 位足够时，无需使用 uint32_t

// 用位域紧凑存储结构体成员
typedef struct {
    uint8_t status : 3;      // 0-7
    uint8_t mode : 2;        // 0-3
    uint8_t error : 1;       // 0-1
    uint8_t ready : 1;       // 0-1
    uint8_t reserved : 1;
} __attribute__((packed)) StatusReg_t;

// 避免引入多余的头文件
// 只包含当前文件需要的声明
```

## 减少 RAM 占用

```c
// 条件允许时共享缓冲区
#define BUFFER_SIZE 256
static uint8_t shared_buffer[BUFFER_SIZE];

void ProcessA(void) {
    // 使用 shared_buffer
    memset(shared_buffer, 0, BUFFER_SIZE);
    // 处理数据……
}

void ProcessB(void) {
    // 复用同一缓冲区，确保本函数与 ProcessA 不会同时执行
    memset(shared_buffer, 0, BUFFER_SIZE);
    // 处理数据……
}

// 用联合体让多个成员共用同一块存储空间
typedef union {
    uint8_t bytes[4];
    uint32_t word;
    float value;
} DataUnion_t;

// 比较栈分配和堆分配
void BadExample(void) {
    uint8_t *buffer = malloc(1024);  // 从堆分配，有产生内存碎片的风险
    // 使用缓冲区……
    free(buffer);
}

void GoodExample(void) {
    uint8_t buffer[1024];  // 栈空间充足时可在栈上分配
    // 使用缓冲区……
}  // 函数返回时自动释放

// 采用静态分配，使内存占用可预测
#define MAX_MESSAGES 10
typedef struct {
    CANMessage_t messages[MAX_MESSAGES];
    uint8_t count;
} MessageQueue_t;

static MessageQueue_t message_queue;  // 容量固定，无需调用 malloc

// 用内存池实现动态分配
#define POOL_SIZE 10
typedef struct {
    uint8_t buffer[64];
    bool in_use;
} MemBlock_t;

static MemBlock_t mem_pool[POOL_SIZE];

MemBlock_t* AllocBlock(void) {
    for (int i = 0; i < POOL_SIZE; i++) {
        if (!mem_pool[i].in_use) {
            mem_pool[i].in_use = true;
            return &mem_pool[i];
        }
    }
    return NULL;  // 内存池已耗尽
}

void FreeBlock(MemBlock_t *block) {
    if (block >= mem_pool && block < mem_pool + POOL_SIZE) {
        block->in_use = false;
    }
}
```

## Flash 存储管理

```c
// 在 AVR 上用 PROGMEM 将常量放入 Flash
// 在 ARM 上用 const 声明，通常由链接脚本将常量放入 Flash

// 大型查找表
const uint16_t sine_table[360] = {
    0, 17, 34, 52, 69, 87, /* ... */
};

// 存放在 Flash 中的字符串常量
const char error_msg[] = "Error: Invalid parameter";

// 在 ARM 上直接访问 Flash 中的数据
void UseFlashData(void) {
    uint16_t value = sine_table[90];  // 从 Flash 读取表项
    printf("%s\n", error_msg);        // 读取 Flash 中的字符串
}

// 用 Flash 模拟 EEPROM，依次写入各记录槽以分散磨损
#define FLASH_PAGE_SIZE 2048
#define FLASH_START_ADDR 0x0807F000

typedef struct {
    uint16_t id;
    uint16_t data;
    uint32_t checksum;
} FlashRecord_t;

bool Flash_WriteRecord(uint16_t id, uint16_t data) {
    // 查找下一个空闲记录槽
    uint32_t addr = FLASH_START_ADDR;

    while (addr < FLASH_START_ADDR + FLASH_PAGE_SIZE) {
        FlashRecord_t *record = (FlashRecord_t*)addr;

        if (record->id == 0xFFFF) {
            // 找到空闲记录槽
            FlashRecord_t new_record = {
                .id = id,
                .data = data,
                .checksum = id + data
            };

            HAL_FLASH_Unlock();
            HAL_FLASH_Program(FLASH_TYPEPROGRAM_WORD, addr, *(uint32_t*)&new_record);
            HAL_FLASH_Lock();

            return true;
        }

        addr += sizeof(FlashRecord_t);
    }

    // 当前页已满，擦除后重新写入
    HAL_FLASH_Unlock();
    FLASH_EraseInitTypeDef erase = {
        .TypeErase = FLASH_TYPEERASE_PAGES,
        .PageAddress = FLASH_START_ADDR,
        .NbPages = 1
    };
    uint32_t error;
    HAL_FLASHEx_Erase(&erase, &error);
    HAL_FLASH_Lock();

    return Flash_WriteRecord(id, data);
}
```

## 栈空间优化

```c
// 在 FreeRTOS 中监测任务栈使用情况
void CheckStackUsage(void) {
    UBaseType_t high_water = uxTaskGetStackHighWaterMark(NULL);
    printf("Stack remaining: %u words\n", high_water);
}

// 减少局部变量占用的栈空间
void BadFunction(void) {
    uint8_t large_buffer[2048];  // 占用大量栈空间
    // ...
}

void GoodFunction(void) {
    static uint8_t large_buffer[2048];  // 存放在 BSS 段，节省栈空间
    // ...
}

// 限制递归深度
#define MAX_RECURSION_DEPTH 5

int RecursiveFunction(int n, int depth) {
    if (depth > MAX_RECURSION_DEPTH) {
        return -1;  // 防止栈溢出
    }

    if (n <= 1) return n;
    return RecursiveFunction(n - 1, depth + 1) + RecursiveFunction(n - 2, depth + 1);
}

// 用迭代代替递归
int IterativeFunction(int n) {
    if (n <= 1) return n;

    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int current = prev1 + prev2;
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

## 数据结构优化

```c
// 使用紧凑布局减少结构体填充，节省 RAM
typedef struct {
    uint32_t timestamp;
    uint16_t value;
    uint8_t status;
    uint8_t checksum;
} __attribute__((packed)) DataRecord_t;  // 各字段共占 8 字节

// 用环形缓冲区高效实现先进先出队列（FIFO）
typedef struct {
    uint8_t buffer[256];
    uint8_t head;
    uint8_t tail;  // 索引从 255 自动回到 0，无需显式取模
} RingBuffer_t;

void RingBuffer_Put(RingBuffer_t *rb, uint8_t data) {
    rb->buffer[rb->head++] = data;  // uint8_t 索引会自动回绕
}

uint8_t RingBuffer_Get(RingBuffer_t *rb) {
    return rb->buffer[rb->tail++];  // 索引自动回绕
}

// 用位运算管理标志
typedef struct {
    uint32_t flags;  // 用 4 字节存储 32 个布尔标志
} SystemFlags_t;

#define FLAG_READY      (1 << 0)
#define FLAG_ERROR      (1 << 1)
#define FLAG_CALIBRATED (1 << 2)

void SetFlag(SystemFlags_t *sf, uint32_t flag) {
    sf->flags |= flag;
}

void ClearFlag(SystemFlags_t *sf, uint32_t flag) {
    sf->flags &= ~flag;
}

bool CheckFlag(SystemFlags_t *sf, uint32_t flag) {
    return (sf->flags & flag) != 0;
}

// 紧凑的状态机
typedef enum {
    STATE_IDLE = 0,
    STATE_INIT,
    STATE_ACTIVE,
    STATE_ERROR
} State_t;

typedef struct {
    State_t state : 3;  // 为 4 个状态分配 3 位，预留扩展空间
    uint8_t retry_count : 5;
} StateMachine_t;
```

## 内存使用监测

```c
// 链接脚本中定义的符号
extern uint32_t _estack;
extern uint32_t _sdata;
extern uint32_t _edata;
extern uint32_t _sbss;
extern uint32_t _ebss;
extern uint32_t _heap_start;
extern uint32_t _heap_end;

// 计算各段的内存占用
void PrintMemoryUsage(void) {
    uint32_t data_size = (uint32_t)&_edata - (uint32_t)&_sdata;
    uint32_t bss_size = (uint32_t)&_ebss - (uint32_t)&_sbss;
    uint32_t heap_size = (uint32_t)&_heap_end - (uint32_t)&_heap_start;

    printf("Data: %u bytes\n", data_size);
    printf("BSS: %u bytes\n", bss_size);
    printf("Heap: %u bytes\n", heap_size);
    printf("Total RAM: %u bytes\n", data_size + bss_size + heap_size);
}

// 通过填充特征值分析栈用量。此示例会覆盖当前栈帧，切勿直接运行 PaintStack
void PaintStack(void) {
    extern uint32_t _estack;
    uint32_t stack_top = (uint32_t)&_estack;
    uint32_t current_sp;

    __asm volatile("MOV %0, SP" : "=r"(current_sp));

    for (uint32_t addr = current_sp; addr < stack_top; addr += 4) {
        *(uint32_t*)addr = 0xDEADBEEF;
    }
}

uint32_t GetStackUsage(void) {
    extern uint32_t _estack;
    uint32_t stack_top = (uint32_t)&_estack;
    uint32_t addr = stack_top - 1024;  // 假设栈大小为 1 KiB

    while (addr < stack_top) {
        if (*(uint32_t*)addr != 0xDEADBEEF) {
            break;
        }
        addr += 4;
    }

    return stack_top - addr;
}
```

## 编译期内存分析

```c
// 用静态断言检查大小限制
_Static_assert(sizeof(DataRecord_t) <= 16, "DataRecord too large");
_Static_assert(sizeof(StatusReg_t) == 1, "StatusReg not packed");

// 在编译期计算数组长度
#define ARRAY_SIZE(x) (sizeof(x) / sizeof((x)[0]))

const uint8_t config_data[] = {1, 2, 3, 4, 5};
#define CONFIG_SIZE ARRAY_SIZE(config_data)  // 编译时即可确定

// 在编译期检查索引类型能否覆盖数组范围
void SetConfig(uint8_t index, uint8_t value) {
    _Static_assert(CONFIG_SIZE < 256, "Config index must fit in uint8_t");

    if (index < CONFIG_SIZE) {
        // 索引在有效范围内，可以安全访问
    }
}
```

## 优化方法汇总

```c
// 1. 选用能满足取值范围的最小数据类型
uint8_t  counter;        // 用 8 位无符号整数代替 int
bool     flag;           // 用布尔类型代替 int

// 2. 使用紧凑布局的结构体
typedef struct {
    uint16_t id;
    uint8_t status;
    uint8_t checksum;
} __attribute__((packed)) Header_t;

// 3. 用 const 声明只读数据，便于放入 Flash
const uint8_t lookup[256] = { /* ... */ };

// 4. 共享缓冲区
static uint8_t work_buffer[512];

// 5. 用内存池代替 malloc
static Block_t pool[10];

// 6. 限制栈空间占用
static uint8_t large_array[1024];  // 静态分配，不占用栈空间

// 7. 用位域存储标志
typedef struct {
    uint8_t ready : 1;
    uint8_t error : 1;
    uint8_t mode : 3;
} Flags_t;

// 8. 启用编译和链接优化
// -Os -ffunction-sections -fdata-sections -Wl,--gc-sections

// 9. 监测内存使用情况
printf("Free heap: %u\n", xPortGetFreeHeapSize());
printf("Stack high water: %u\n", uxTaskGetStackHighWaterMark(NULL));

// 10. 分析和测量实际占用
// 查看 .map 文件，找出占用空间较大的符号
// 运行 arm-none-eabi-size firmware.elf 查看各段大小
```

## 自定义链接脚本

```ld
/* 在链接脚本中自定义存储区和段 */
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM (rwx)   : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
    .text : {
        *(.isr_vector)
        *(.text*)
        *(.rodata*)
    } > FLASH

    .data : {
        _sdata = .;
        *(.data*)
        _edata = .;
    } > RAM AT > FLASH

    .bss : {
        _sbss = .;
        *(.bss*)
        *(COMMON)
        _ebss = .;
    } > RAM

    /* 为堆预留空间 */
    .heap : {
        _heap_start = .;
        . = . + 10K;
        _heap_end = .;
    } > RAM
}
```

## 实践建议

- 用 `const` 声明所有只读数据。
- 优先采用静态分配。
- 确认目标平台的对齐要求后，按需用 `__attribute__((packed))` 紧凑排列结构体成员。
- 选择能覆盖所需取值范围的最小数据类型。
- 各任务使用缓冲区的时间互不重叠时，可共用缓冲区。
- 定期监测堆和栈的使用情况。
- 用 `-flto` 启用链接时优化。
- 配合使用 `-ffunction-sections` 和 `-Wl,--gc-sections`，移除未使用的函数。
- 结合 `.map` 文件和 `size` 工具分析各段占用。
- 在最小内存配置下测试固件。
