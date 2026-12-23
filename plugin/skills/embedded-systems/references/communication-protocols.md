# 通信协议

## I2C 主机实现

```c
#include "stm32f4xx.h"

// I2C1 使用 PB6（SCL）和 PB7（SDA）
void I2C_Init(void) {
    // 使能外设时钟
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
    RCC->APB1ENR |= RCC_APB1ENR_I2C1EN;

    // 将 GPIO 引脚配置为复用开漏输出
    GPIOB->MODER |= (2 << GPIO_MODER_MODER6_Pos) | (2 << GPIO_MODER_MODER7_Pos);
    GPIOB->OTYPER |= GPIO_OTYPER_OT6 | GPIO_OTYPER_OT7;
    GPIOB->OSPEEDR |= (3 << GPIO_OSPEEDR_OSPEEDR6_Pos) | (3 << GPIO_OSPEEDR_OSPEEDR7_Pos);
    GPIOB->PUPDR |= (1 << GPIO_PUPDR_PUPDR6_Pos) | (1 << GPIO_PUPDR_PUPDR7_Pos);
    GPIOB->AFR[0] |= (4 << GPIO_AFRL_AFRL6_Pos) | (4 << GPIO_AFRL_AFRL7_Pos);

    // 复位 I2C
    I2C1->CR1 |= I2C_CR1_SWRST;
    I2C1->CR1 &= ~I2C_CR1_SWRST;

    // APB1 时钟为 42 MHz 时，将 I2C 总线速率设为 100 kHz
    I2C1->CR2 = 42;  // FREQ = 42 MHz
    I2C1->CCR = 210;  // CCR = 42 MHz / (2 * 100 kHz) = 210
    I2C1->TRISE = 43; // TRISE = (1000 ns / 23.8 ns) + 1 ≈ 43

    // 使能 I2C
    I2C1->CR1 |= I2C_CR1_PE;
}

// 带超时检测的 I2C 写操作
bool I2C_Write(uint8_t addr, uint8_t *data, uint16_t len) {
    uint32_t timeout = 10000;

    // 产生起始条件
    I2C1->CR1 |= I2C_CR1_START;
    while (!(I2C1->SR1 & I2C_SR1_SB) && --timeout);
    if (timeout == 0) return false;

    // 发送从机地址和写位
    I2C1->DR = (addr << 1);
    timeout = 10000;
    while (!(I2C1->SR1 & I2C_SR1_ADDR) && --timeout);
    if (timeout == 0) return false;

    // 清除 ADDR 标志
    (void)I2C1->SR1;
    (void)I2C1->SR2;

    // 发送数据
    for (uint16_t i = 0; i < len; i++) {
        I2C1->DR = data[i];
        timeout = 10000;
        while (!(I2C1->SR1 & I2C_SR1_TXE) && --timeout);
        if (timeout == 0) return false;
    }

    // 等待字节传输完成（BTF 置位）
    timeout = 10000;
    while (!(I2C1->SR1 & I2C_SR1_BTF) && --timeout);
    if (timeout == 0) return false;

    // 产生停止条件
    I2C1->CR1 |= I2C_CR1_STOP;

    return true;
}

// I2C 读操作
bool I2C_Read(uint8_t addr, uint8_t *data, uint16_t len) {
    uint32_t timeout = 10000;

    // 产生起始条件
    I2C1->CR1 |= I2C_CR1_START;
    while (!(I2C1->SR1 & I2C_SR1_SB) && --timeout);
    if (timeout == 0) return false;

    // 发送从机地址和读位
    I2C1->DR = (addr << 1) | 1;
    timeout = 10000;
    while (!(I2C1->SR1 & I2C_SR1_ADDR) && --timeout);
    if (timeout == 0) return false;

    // 清除 ADDR 标志
    (void)I2C1->SR1;
    (void)I2C1->SR2;

    if (len == 1) {
        // 读取单个字节
        I2C1->CR1 &= ~I2C_CR1_ACK;
        I2C1->CR1 |= I2C_CR1_STOP;

        timeout = 10000;
        while (!(I2C1->SR1 & I2C_SR1_RXNE) && --timeout);
        if (timeout == 0) return false;

        data[0] = I2C1->DR;
    } else {
        // 读取多个字节
        I2C1->CR1 |= I2C_CR1_ACK;

        for (uint16_t i = 0; i < len; i++) {
            if (i == len - 1) {
                I2C1->CR1 &= ~I2C_CR1_ACK;
                I2C1->CR1 |= I2C_CR1_STOP;
            }

            timeout = 10000;
            while (!(I2C1->SR1 & I2C_SR1_RXNE) && --timeout);
            if (timeout == 0) return false;

            data[i] = I2C1->DR;
        }
    }

    return true;
}

// 读取 I2C 设备寄存器，先写寄存器地址再读数据
bool I2C_ReadRegister(uint8_t addr, uint8_t reg, uint8_t *data, uint16_t len) {
    if (!I2C_Write(addr, &reg, 1)) return false;
    return I2C_Read(addr, data, len);
}
```

## SPI 主机实现

```c
// SPI1 使用 PA5（SCK）、PA6（MISO）和 PA7（MOSI）
void SPI_Init(void) {
    // 使能外设时钟
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB2ENR |= RCC_APB2ENR_SPI1EN;

    // 配置 GPIO 引脚
    GPIOA->MODER |= (2 << GPIO_MODER_MODER5_Pos) |
                    (2 << GPIO_MODER_MODER6_Pos) |
                    (2 << GPIO_MODER_MODER7_Pos);
    GPIOA->AFR[0] |= (5 << GPIO_AFRL_AFRL5_Pos) |
                     (5 << GPIO_AFRL_AFRL6_Pos) |
                     (5 << GPIO_AFRL_AFRL7_Pos);

    // 配置 SPI 主机，采用 8 位帧，高位先发，时钟为 fPCLK/16（约 5 MHz）
    SPI1->CR1 = SPI_CR1_MSTR |        // 主机模式
                SPI_CR1_SSM |         // 软件管理片选信号
                SPI_CR1_SSI |         // 内部片选信号置高
                (3 << SPI_CR1_BR_Pos) | // 波特率设为 fPCLK/16
                SPI_CR1_SPE;          // 使能 SPI
}

uint8_t SPI_Transfer(uint8_t data) {
    // 等待发送缓冲区清空
    while (!(SPI1->SR & SPI_SR_TXE));
    SPI1->DR = data;

    // 等待接收缓冲区有数据
    while (!(SPI1->SR & SPI_SR_RXNE));
    return SPI1->DR;
}

void SPI_TransferBuffer(uint8_t *tx_data, uint8_t *rx_data, uint16_t len) {
    for (uint16_t i = 0; i < len; i++) {
        rx_data[i] = SPI_Transfer(tx_data[i]);
    }
}

// 通过 DMA 实现 SPI 高速传输
void SPI_DMA_Init(void) {
    RCC->AHB1ENR |= RCC_AHB1ENR_DMA2EN;

    // 配置发送端 DMA（DMA2 数据流 3，通道 3）
    DMA2_Stream3->CR = 0;
    while (DMA2_Stream3->CR & DMA_SxCR_EN);

    DMA2_Stream3->PAR = (uint32_t)&(SPI1->DR);
    DMA2_Stream3->CR = (3 << DMA_SxCR_CHSEL_Pos) |  // 通道 3
                       (0 << DMA_SxCR_MSIZE_Pos) |  // 存储器数据宽度为 8 位
                       (0 << DMA_SxCR_PSIZE_Pos) |  // 外设数据宽度为 8 位
                       DMA_SxCR_MINC |               // 存储器地址递增
                       DMA_SxCR_DIR_0;               // 从存储器传输到外设

    // 配置接收端 DMA（DMA2 数据流 0，通道 3）
    DMA2_Stream0->CR = 0;
    while (DMA2_Stream0->CR & DMA_SxCR_EN);

    DMA2_Stream0->PAR = (uint32_t)&(SPI1->DR);
    DMA2_Stream0->CR = (3 << DMA_SxCR_CHSEL_Pos) |
                       (0 << DMA_SxCR_MSIZE_Pos) |
                       (0 << DMA_SxCR_PSIZE_Pos) |
                       DMA_SxCR_MINC;

    // 使能 SPI 的 DMA 收发请求
    SPI1->CR2 |= SPI_CR2_TXDMAEN | SPI_CR2_RXDMAEN;
}

bool SPI_DMA_Transfer(uint8_t *tx_data, uint8_t *rx_data, uint16_t len) {
    // 配置 DMA 数据流
    DMA2_Stream3->M0AR = (uint32_t)tx_data;
    DMA2_Stream3->NDTR = len;
    DMA2_Stream0->M0AR = (uint32_t)rx_data;
    DMA2_Stream0->NDTR = len;

    // 使能 DMA 数据流
    DMA2_Stream0->CR |= DMA_SxCR_EN;
    DMA2_Stream3->CR |= DMA_SxCR_EN;

    // 等待传输完成
    uint32_t timeout = 100000;
    while ((DMA2_Stream0->CR & DMA_SxCR_EN) && --timeout);
    while ((DMA2_Stream3->CR & DMA_SxCR_EN) && --timeout);

    return timeout > 0;
}
```

## 使用中断和环形缓冲区接收 UART 数据

```c
#define UART_RX_BUFFER_SIZE 256

typedef struct {
    uint8_t buffer[UART_RX_BUFFER_SIZE];
    uint16_t head;
    uint16_t tail;
} UARTBuffer_t;

volatile UARTBuffer_t uart_rx_buffer = {0};

void UART_Init_IRQ(void) {
    // 使能外设时钟
    RCC->APB1ENR |= RCC_APB1ENR_USART2EN;
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

    // 配置 GPIO
    GPIOA->MODER |= (2 << GPIO_MODER_MODER2_Pos) | (2 << GPIO_MODER_MODER3_Pos);
    GPIOA->AFR[0] |= (7 << GPIO_AFRL_AFRL2_Pos) | (7 << GPIO_AFRL_AFRL3_Pos);

    // 配置 USART
    USART2->BRR = 0x2D9;  // 波特率为 115200（假设外设时钟为 84 MHz）
    USART2->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_RXNEIE | USART_CR1_UE;

    // 在 NVIC 中配置并使能中断
    NVIC_SetPriority(USART2_IRQn, 2);
    NVIC_EnableIRQ(USART2_IRQn);
}

void USART2_IRQHandler(void) {
    if (USART2->SR & USART_SR_RXNE) {
        uint8_t data = USART2->DR;

        uint16_t next_head = (uart_rx_buffer.head + 1) % UART_RX_BUFFER_SIZE;

        if (next_head != uart_rx_buffer.tail) {
            uart_rx_buffer.buffer[uart_rx_buffer.head] = data;
            uart_rx_buffer.head = next_head;
        }
        // 否则缓冲区已满，丢弃当前字节
    }

    if (USART2->SR & USART_SR_ORE) {
        // 清除接收溢出错误
        (void)USART2->DR;
    }
}

uint16_t UART_Available(void) {
    return (uart_rx_buffer.head - uart_rx_buffer.tail + UART_RX_BUFFER_SIZE) % UART_RX_BUFFER_SIZE;
}

bool UART_ReadByte(uint8_t *data) {
    if (uart_rx_buffer.head == uart_rx_buffer.tail) {
        return false;  // 缓冲区为空
    }

    *data = uart_rx_buffer.buffer[uart_rx_buffer.tail];
    uart_rx_buffer.tail = (uart_rx_buffer.tail + 1) % UART_RX_BUFFER_SIZE;

    return true;
}

uint16_t UART_ReadBuffer(uint8_t *buffer, uint16_t max_len) {
    uint16_t count = 0;

    while (count < max_len && UART_ReadByte(&buffer[count])) {
        count++;
    }

    return count;
}
```

## CAN 总线实现

```c
// CAN 使用 PB8（RX）和 PB9（TX）
void CAN_Init(void) {
    // 使能外设时钟
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
    RCC->APB1ENR |= RCC_APB1ENR_CAN1EN;

    // 配置 GPIO
    GPIOB->MODER |= (2 << GPIO_MODER_MODER8_Pos) | (2 << GPIO_MODER_MODER9_Pos);
    GPIOB->AFR[1] |= (9 << GPIO_AFRH_AFRH0_Pos) | (9 << GPIO_AFRH_AFRH1_Pos);

    // 进入初始化模式
    CAN1->MCR |= CAN_MCR_INRQ;
    while (!(CAN1->MSR & CAN_MSR_INAK));

    // 配置 CAN 位时序（APB1 时钟为 42 MHz）
    // 按下方位域计算，42 MHz / (6 * (1 + 14 + 2)) ≈ 411.8 kbit/s，未达到 500 kbit/s 的目标
    CAN1->BTR = (1 << CAN_BTR_SJW_Pos) |   // SJW = 2
                (13 << CAN_BTR_TS1_Pos) |  // TS1 = 14
                (1 << CAN_BTR_TS2_Pos) |   // TS2 = 2
                (5 << CAN_BTR_BRP_Pos);    // BRP = 6

    // 配置过滤器，接收所有报文
    CAN1->FMR |= CAN_FMR_FINIT;
    CAN1->FA1R &= ~CAN_FA1R_FACT0;
    CAN1->FM1R &= ~CAN_FM1R_FBM0;   // 掩码模式
    CAN1->FS1R |= CAN_FS1R_FSC0;    // 32 位宽
    CAN1->sFilterRegister[0].FR1 = 0;
    CAN1->sFilterRegister[0].FR2 = 0;
    CAN1->FA1R |= CAN_FA1R_FACT0;
    CAN1->FMR &= ~CAN_FMR_FINIT;

    // 退出初始化模式
    CAN1->MCR &= ~CAN_MCR_INRQ;
    while (CAN1->MSR & CAN_MSR_INAK);

    // 使能接收 FIFO 中断
    CAN1->IER |= CAN_IER_FMPIE0;
    NVIC_EnableIRQ(CAN1_RX0_IRQn);
}

bool CAN_Transmit(uint32_t id, uint8_t *data, uint8_t len) {
    // 检查发送邮箱 0 是否空闲
    if (!(CAN1->TSR & CAN_TSR_TME0)) return false;

    // 设置报文标识符
    CAN1->sTxMailBox[0].TIR = (id << CAN_TI0R_STID_Pos);

    // 设置数据长度
    CAN1->sTxMailBox[0].TDTR = len;

    // 写入报文数据
    CAN1->sTxMailBox[0].TDLR = ((uint32_t)data[3] << 24) |
                               ((uint32_t)data[2] << 16) |
                               ((uint32_t)data[1] << 8) |
                               ((uint32_t)data[0]);
    CAN1->sTxMailBox[0].TDHR = ((uint32_t)data[7] << 24) |
                               ((uint32_t)data[6] << 16) |
                               ((uint32_t)data[5] << 8) |
                               ((uint32_t)data[4]);

    // 请求发送
    CAN1->sTxMailBox[0].TIR |= CAN_TI0R_TXRQ;

    return true;
}

typedef struct {
    uint32_t id;
    uint8_t data[8];
    uint8_t len;
} CANMessage_t;

bool CAN_Receive(CANMessage_t *msg) {
    if (!(CAN1->RF0R & CAN_RF0R_FMP0)) {
        return false;  // 没有待接收的报文
    }

    // 读取报文标识符
    msg->id = (CAN1->sFIFOMailBox[0].RIR >> CAN_RI0R_STID_Pos) & 0x7FF;

    // 读取数据长度
    msg->len = CAN1->sFIFOMailBox[0].RDTR & CAN_RDT0R_DLC;

    // 读取报文数据
    uint32_t low = CAN1->sFIFOMailBox[0].RDLR;
    uint32_t high = CAN1->sFIFOMailBox[0].RDHR;

    msg->data[0] = (low >> 0) & 0xFF;
    msg->data[1] = (low >> 8) & 0xFF;
    msg->data[2] = (low >> 16) & 0xFF;
    msg->data[3] = (low >> 24) & 0xFF;
    msg->data[4] = (high >> 0) & 0xFF;
    msg->data[5] = (high >> 8) & 0xFF;
    msg->data[6] = (high >> 16) & 0xFF;
    msg->data[7] = (high >> 24) & 0xFF;

    // 释放 FIFO 中的当前报文
    CAN1->RF0R |= CAN_RF0R_RFOM0;

    return true;
}
```

## 实践建议

- 为所有等待操作设置超时，避免陷入死循环。
- 实现错误处理和通信恢复机制。
- 高速传输优先使用 DMA。
- 用中断减少轮询。
- 用临界区保护共享缓冲区。
- 用 CRC 或校验和验证接收数据的完整性。
- 按协议规定实现状态机，处理正常和异常状态转换。
- 根据引脚复用表配置 GPIO。
- 根据实际外设时钟计算波特率和总线时序。
