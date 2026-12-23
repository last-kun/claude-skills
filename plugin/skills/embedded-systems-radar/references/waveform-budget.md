# 从系统指标到波形与资源预算

适用于单基地雷达。先读取板上实际生效的配置。把上位机的请求值、寄存器量化值和示波器测量值分列。
若接口只提供目标列表，从协议确认更新率、量程档位与延迟，不反推不可见的波形参数。

## 先列需求与证据

| 指标 | 补齐条件 | 核查手段 |
|---|---|---|
| 最小与最大距离 | 目标雷达散射截面（RCS）、姿态、遮挡、安装高度 | 已知距离反射体，近端泄漏与远端检出率 |
| 分辨率与精度 | 两个目标能否分开，单个目标允许多大误差 | 双目标间隔扫描与单目标偏差分开测 |
| 速度范围 | 径向分量、接近方向、是否允许解模糊 | 比较正负速度和模糊边界两侧 |
| 视场与角度 | 水平或俯仰、阵列孔径、安装公差 | 转台扫描并记录旁瓣和误检 |
| 刷新与延迟 | 采样参考时刻、接收端、允许丢帧率 | 硬件触发与接收时间戳配对 |
| 运行预算 | 算力、存储、功耗、结温、总线共享 | 峰值场景与热稳态实测 |

优先识别互相制约的指标。提高帧率会缩短可用处理窗口，增加慢时间样本会加长相干观测时间。
增加轮发 TX 可增加虚拟通道，也会改变同一 TX 的重访周期。改动后重新核算速度范围、缓存和延迟。

## 时间轴与单位

- 光速 `c = 299792458 m/s`，参考波长 `λ = c / fc`。以下公式采用 Hz、s、m。
- 快时间指单次扫频或单个接收窗内的样本序列。慢时间指同一测量通道跨次重复的序列。
- `Fs` 是进入所分析处理级的每通道采样率。抽取后更新 `Fs`，不要把 I 和 Q 当作两个时间点。
- `Ns` 是有效样本数，`Ta = Ns / Fs` 是采样窗长度，数字补零不会延长观测。
- `N` 是每个 TX 的相干重复次数，`Tr` 是同一 TX 相邻观测的时间间隔。
- 标出每个时隙的实际起点、发射通道、有效采样窗、空闲和帧边界。相位不连续的突发不能直接拼接。

## 线性 FMCW

适用条件为单一线性斜率、已去斜的中频采样、已知混频符号。上扫和下扫分组处理。

1. 从有效线性段计算 `Bobs = |S| × Ta`，其中 `S` 是扫频斜率。确认 ADC 启动延迟、稳定时间、采样窗和尾部余量能放入斜坡。
2. 理想距离分辨率约为 `c / (2 Bobs)`。窗函数会改变主瓣宽度，场景与信噪比会改变实际可分辨性。
3. 长度为 `Nr` 的距离 FFT 对应网格间距 `c Fs / (2 |S| Nr)`。补零仅加密网格。
4. 单斜率的拍频含距离项 `2 S R / c` 和带符号的多普勒项。按混频、共轭和速度定义确定符号。
5. 将整个目标范围映射到可用 IF 通带。同时检查高通截止、抗混叠滤波器、模拟带宽和数字滤波器过渡带。
6. 若可用通带上沿为 `fHi`，预留最大多普勒与保护带后，可按 `c (fHi - |fD|max - guard) / (2 |S|)` 粗估上界。分子非正时方案不成立。

实采样正频率上限受 `Fs/2` 约束。复采样需查明有符号频带、单边带约定与数字频移。
不要将 IF 允许的最远距离当作检出距离。后者还需链路预算、天线方向图、目标 RCS、噪声、积累增益与实测。

## 脉冲多普勒

固定重复间隔 `PRI`、相干接收、单发。列出发射门、接收保护、接收窗起止、收发恢复和下个脉冲。

- `PRF = 1 / PRI`，理想无模糊距离为 `c PRI / 2`，不保证整个区间都能接收完整回波。
- 以发射参考点为零，接收窗从 `tg` 开始。第 k 个采样对应的往返延迟为 `tg + k/Fs`，另扣除实测链路及匹配滤波延迟。
- 单站收发切换期间可能存在近距盲区。检查回波起点和尾端是否在有效接收窗内。
- 线性调频脉压的理想距离分辨率约为 `c / (2 B)`，B 为有效调制带宽。未压缩矩形脉冲可按 `c × 脉宽 / 2` 估算。
- 原始距离采样间隔为 `c / (2 Fs)`。记录抽取、匹配滤波对齐、裁剪和首个有效距离门。
- 提高 PRF 可扩大单一 PRF 下的无模糊速度区间，同时缩小无模糊距离。检查不同距离的回波是否折叠到同一个距离门。

交错 PRI、多重 PRF、非相干脉冲或跨帧空洞需要实际发射时间表和对应处理模型，不能直接套等间隔 FFT。

## 径向速度与相干处理

对于均匀复数慢时间采样，采用窄带单站近似，目标在一个相干处理区间内近似匀速。

- 同一 TX 每个时隙都发射时，`Tr` 为 chirp 周期或 PRI。轮流发射且各时隙相等时，`Tr = TX数 × 时隙长度`。
- `fD = 2 v / λ`，速度符号与约定一致。无模糊速度区间可表示为 `[-λ/(4Tr), λ/(4Tr))`。
- 未补零矩形窗的速度栅格为 `λ/(2 N Tr)`。按 N 个完整时隙计预算，首末采样起点差为 `(N-1) Tr`。
- 同时编码的 BPM、DDM 或不均匀 TX 表应先解码并确定各通道有效采样时刻。
- 若相干区间内的位移已接近距离分辨单元，检查距离迁移。快速变速时检查谱峰展宽。
- 单频连续波（CW）没有线性扫频的距离维。只输出实信号时还要确认能否辨别运动方向。

## 可运行的预算复核

在 Python 3.9 或更高版本中运行以下代码，仅使用标准库。两组示例配置只用于复核公式。
输入为每个 RX 的有效采样点数、每个 TX 的重复次数和每个时隙的长度。FMCW 的时隙含空闲时间，脉冲模式的时隙为 PRI。
缺少斜率或脉压带宽时，省略对应参数，保留时序、速度和吞吐计算。

```python
from math import isfinite

def budget(mode, *, fc_ghz, fs_msps, samples, rx, sample_bytes, repeats,
           frame_ms, slot_us, tx=1, slope_mhz_us=None, bandwidth_mhz=None):
    if mode not in ("fmcw", "pulse"):
        raise ValueError("仅支持等时隙 FMCW 或固定 PRI 脉冲模式")
    if mode == "pulse" and (tx != 1 or slope_mhz_us is not None):
        raise ValueError("脉冲模式仅支持单发，距离分辨率使用有效脉压带宽计算")
    if mode == "fmcw" and bandwidth_mhz is not None:
        raise ValueError("FMCW 请输入斜率绝对值，按有效采样窗计算带宽")
    if not all(type(n) is int and n > 0 for n in (samples, rx, sample_bytes, repeats, tx)):
        raise ValueError("样本、通道、字节和重复次数必须为正整数")
    values = [fc_ghz, fs_msps, frame_ms, slot_us]
    values.extend(x for x in (slope_mhz_us, bandwidth_mhz) if x is not None)
    if not all(isfinite(x) and x > 0 for x in values):
        raise ValueError("频率、时长、斜率绝对值和带宽必须为有限正数")
    c = 299_792_458
    wavelength = c / (fc_ghz * 1e9)
    window_us = samples / fs_msps
    revisit_us = tx * slot_us
    burst_ms = repeats * revisit_us / 1000
    if window_us > slot_us or burst_ms > frame_ms:
        raise ValueError("采样窗超出时隙或相干突发超出帧周期")
    payload = samples * sample_bytes * rx * repeats * tx
    result = dict(sample_window_us=window_us, same_tx_interval_us=revisit_us,
                  coherent_slots_ms=burst_ms, outside_slots_ms=frame_ms - burst_ms,
                  velocity_alias_boundary_m_s=wavelength * 1e6 / (4 * revisit_us),
                  velocity_bin_m_s=wavelength * 1e3 / (2 * burst_ms),
                  raw_bytes_per_frame=payload, raw_average_MB_s=payload / (1000 * frame_ms),
                  raw_during_sampling_MB_s=fs_msps * rx * sample_bytes)
    if mode == "pulse":
        result["pulse_unambiguous_range_m"] = c * slot_us / 2e6
    elif slope_mhz_us is not None:
        bandwidth_mhz = slope_mhz_us * window_us
    if bandwidth_mhz is not None:
        result["effective_bandwidth_MHz"] = bandwidth_mhz
        result["ideal_range_resolution_m"] = c / (2e6 * bandwidth_mhz)
    return result

print(budget("fmcw", fc_ghz=77, fs_msps=5, samples=256, rx=4, sample_bytes=4,
             repeats=64, frame_ms=20, tx=2, slot_us=60, slope_mhz_us=20))
print(budget("pulse", fc_ghz=10, fs_msps=20, samples=1024, rx=2, sample_bytes=4,
             repeats=128, frame_ms=20, slot_us=100, bandwidth_mhz=10))
```

### 两发四收，等间隔 TDM-FMCW

| 核对项 | 预期值 |
|---|---|
| 单次采样窗、有效扫频带宽 | 51.2 µs，1024 MHz |
| 同一 TX 间隔、每帧总 chirp 数 | 120 µs，128 |
| 完整采集时隙、帧内剩余时长 | 7.68 ms，12.32 ms |
| 理想距离分辨率、速度栅格 | 0.1464 m，0.2535 m/s |
| 无模糊速度边界 | 约 ±8.11 m/s |
| 原始载荷、整帧平均、采样峰值 | 512 KiB，26.2144 MB/s，80 MB/s |

如果要求无模糊测速达到 ±12 m/s，此配置不满足要求。保持载频时需将同一 TX 的间隔缩至约 81 µs 以下。
双发轮流等时隙时单个时隙不足 41 µs，原 51.2 µs 采样窗无法容纳。需联合调整采样率、点数、斜率或发射方式，再复核测距指标。

### 单发脉冲多普勒

预期采集占 12.8 ms，原始载荷 1 MiB，理想无模糊距离约 14.99 km，速度边界约 ±74.95 m/s。
51.2 µs 接收窗只覆盖约 7.67 km 的距离跨度。还需给出窗起点和脉冲宽度才能确定完整回波覆盖范围。

### 工具边界

- 每帧只有一个连续相干突发。`repeats` 按单个 TX 计数，`sample_bytes` 包括同一点的全部分量。
- 速率使用十进制 MB/s。载荷不含包头、填充、重传、总线编码和额外内存读写。
- `outside_slots_ms` 表示完整时隙之外的时间。处理是否能与采集重叠取决于真实调度和资源冲突。
- 工具拒绝采样窗超过时隙或突发超过帧周期的输入。通过检查后仍需核对硬件稳定时间、占空比、模拟带宽、板上存储和热设计。

## 参数依据

- [TI SWRA553A，FMCW 时序与参数选择](https://www.ti.com/lit/an/swra553a/swra553a.pdf) 给出了扫频、采样和硬件时序约束的关系。
- [TI SWRA554A，MIMO 雷达](https://www.ti.com/lit/an/swra554a/swra554a.pdf) 说明 TDM 与 BPM 的虚拟通道构造。
- [MathWorks 相控阵系统工具箱指南](https://www.mathworks.com/help/pdf_doc/phased/phased_ug.pdf) 可用于核对脉冲匹配滤波、慢时间处理和模糊区间。
