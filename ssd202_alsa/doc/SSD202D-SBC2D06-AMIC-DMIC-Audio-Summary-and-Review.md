# SSD202D 紫色开发板 AMIC / DMIC 录音调通整理与问题检查

| 项目 | 内容 |
| --- | --- |
| 来源 | Comake AI 会话「紫色开发版本」，2026-12-14 共 11 轮，2026-12-15 新增第 12~13 轮（HPF 核查） |
| 会话链接 | https://dev.comake.online/ai/chat?threadId=0e43a0cf-290d-470a-b740-b09106e15e6c |
| 官方文档 | SigmaStarDocs SSD201/202 在线文档 https://wx.comake.online/doc/doc/SigmaStarDocs-SSD201-SIGMASTAR-202305231818/ ，版本 TAKOYAKI_DLC00V050.20230707（比板上 SDK V055 旧，引用时注意版本差） |
| 开发板链接 | https://www.industio.cn/product-item-5.html （IDO-SBC2D06 Purple Pi R1 产品页，用户 2026-12-15 提供） |
| 主控 | SigmaStar SSD202D（SSD20X 系列，用户确认；产品页页首并列 SSD201/SSD202D、规格表只写 SSD201，以实物为准） |
| 开发板 | IDO-SBC2D06-V1B（用户 2026-12-15 更正；Comake 会话第 5 轮曾写 SBC2D07-V1B，以本次更正为准） |
| SDK | V055（Comake 称 TAKOYAKI_DLS00V055，未在会话中由用户确认全称） |
| 音频路径 | Kernel ALSA，`tinymix` / `tinycap`（板上 `tinyplay` 播放暂不测） |
| DMIC 器件 | WMM7040DTHN0（Will Semiconductor，datasheet V1.3，用户 2026-12-14 提供） |
| 已实测 | AMIC 差分、DMIC 单颗（D0）各 2ch @ 8k/16k/32k/48k 录音 5s（2026-12-15 补测 16k/32k/48k，文件正常）；录制的 wav 在电脑上播放正常 |
| 未实测 | 板上播放（DAC / Lineout / 耳机座 / `tinyplay`，暂不测；板上无功放）、AMIC+DMIC 8ch 同时采集、STR、频繁切换、长跑、增益/HPF 定版 |

> 说明：本文按「用户已确认 / 已实测」和「Comake 推断 / 待验证」严格分开。Comake 在第 11 轮给出的总结文档整体可用，但其中几处把推断写成了实测结论，本文在第 5 章逐条标出，不要直接把未验证项当结论对外发。

---

## 1. 系统框图

![系统框图](ssd202d-audio-diagrams/system-block.svg)

信号流向：AMIC 差分进 ADC，DMIC 单颗 PDM 进解调与 HPF，两路经 `AI_MCH_01_SEL` 选通（1=ADC，2=DMIC）后由 ALSA/tinycap 采集。已验证范围为单路 2ch@8k 录音，录音 wav 在电脑上播放正常；板上 DAC/Lineout 播放暂不测，板上无功放，Lineout 直达耳机座。SEL23 / SEL4567 的具体路由未以代码核实，8ch 通道归属仍待录音验证。

---

## 2. 硬件连接（用户确认）

![连接图](ssd202d-audio-diagrams/connection.svg)

| 功能 | PAD / 接法 | padmux | 备注 |
| --- | --- | --- | --- |
| DMIC_CLK | `PAD_HDMITX_HPD` | `PINMUX_FOR_DMIC_MODE_2` / `MDRV_PUSE_DMIC_CLK` | 借用 HDMI TX 引脚 |
| DMIC_D0 | `PAD_HDMITX_SDA` | `PINMUX_FOR_DMIC_MODE_2` / `MDRV_PUSE_DMIC_D0` | 接单颗 DMIC 的 DATA |
| DMIC_D1 | `PAD_HDMITX_SCL` | `PINMUX_FOR_DMIC_MODE_2` / `MDRV_PUSE_DMIC_D1` | 已配 padmux，当前空置 |
| GPIO12 | `PAD_GPIO12` | `PINMUX_FOR_GPIO_MODE` / `MDRV_PUSE_AIO_AMP_PWR` | DTS 里作 amp-gpio，但原理图上无功放、GPIO12 只是扩展排针 11 脚，实际无对应电路 |
| AMIC | MICIN + MICCM 两脚都进芯片 | — | 差分接法 |
| DMIC 器件 | WMM7040DTHN0，3.3V 供电，SELECT（LR）接地 | — | 规格核对见 2.1 |
| padmux 冲突 | 三支 DMIC pad 无其他占用 | — | 用户 A1/A2 确认 |

### 2.1 DMIC 器件规格核对（WMM7040DTHN0 datasheet V1.3）

来源：用户提供的 datasheet 链接。文档落款 Will Semiconductor Ltd.（willsemi.com），器件为 top-port PDM 数字硅麦，4.00×3.00×1.00mm。

| 项 | datasheet 规格 | 当前配置 | 判断 |
| --- | --- | --- | --- |
| 供电 VDD | 1.6~3.6V（测试条件 1.8V） | 3.3V | ✅ 在规格内，靠近上限但不超 |
| 时钟频率 | Standard Performance 1~4.8MHz；Timing 表 350kHz / 2.4MHz typ / 4.8MHz max | Comake 推 8k/16k/32k 为 4MHz，48k 为 4.8MHz | ✅ 4MHz 在规格内；⚠️ 48k 的 4.8MHz 正好顶格，无余量，且实际 CLK 未实测 |
| 时钟占空比 | 40%~60% | 8k 50.40%、16k 49.99%、48k 50.56%（2026-12-16 示波器实测） | ✅ 在规格内，接近理想 50% |
| SELECT（LR） | 接 VDD：在上升沿输出 DATA；接 GND：在下降沿输出 DATA；SELECT 内部下拉 | 接地 | ✅ 为 Mic (Low)，下降沿输出。datasheet 只定义 High/Low 与边沿，不定义左/右声道；「接地 = 左声道」取决于 SSD202 驱动约定，未证 |
| 灵敏度 / SNR | -26 dBFS typ（94dB SPL @1kHz），SNR 65 dB(A)（Normal mode） | — | 增益定版时可作参考，当前录音峰值未报告 |
| 引脚 | 1=VDD，2=SELECT，3=CLOCK，4=DATA，5~8=GND | D0 接 DATA，CLK 由 SSD202 输出 | 与接法一致；datasheet 要求所有 GND 脚接地、麦旁电容不用 Class 2 介质，板上是否满足未核对 |
| 逻辑电平 | Vih = 0.65×VDD，Vil = 0.35×VDD | VDD=3.3V 时 Vih≈2.15V | SSD202 DMIC_CLK 输出电平未在会话中给出；8k 已录通说明实际电平兼容，但定版前应确认 IO 电压域一致 |

A1~A8 原问题已由用户 2026-12-15 补齐，逐条核对结果：

| # | 要确认的事 | 用户回填 | 核对结论 |
| --- | --- | --- | --- |
| A1 | 三支 DMIC pad 是否被别的功能占用 | 没有占用 | ✅ padmux 三行均为 DMIC_MODE_2，原理图上 DMIC_R/L/CLK 只引扩展排针 36/38/40 |
| A2 | PAD_GPIO12 是否只用于 AMP_PWR | 没有其他，只作 AMP_PWR | ✅ DTS 口径成立；但原理图上 GPIO12 只是扩展排针 11 脚，板上无功放，AMP_PWR 无实际负载 |
| A3 | 功放使能极性 | `AMP_CTL On, On` | ⚠️ 无功放电路，极性问题不成立；AMP_CTL 常 On 为驱动默认行为。播放暂不测 |
| A4 | DMIC 供电电压 | 3.3V | ✅ WMM7040DTHN0 供电规格 1.6~3.6V，3.3V 在规格内；IO 电平域兼容性以 8k~48k 录音正常为据 |
| A5 | DMIC_L 的 LR 脚连接 | LR 接地 | ✅ SELECT 接地 = 下降沿输出 DATA（datasheet）；左/右声道映射取决于驱动约定，未证。两声道是否一致待波形分析 |
| A6 | AMIC 差分是否真的进芯片 | 差分两脚都进芯片 | ✅ 原理图：AUD_MIC+/− 经 C45/C46 1uF 耦合进 MICIN/MICCM。MICIN 静态电压未量 |
| A7 | MIC 偏置 / 供电电阻 | 没有 | ✅ 解读为无多余串阻；原理图偏置为 SYS_3V3 经 R82 4.7K 与 R83/R85 2K 电阻网络，属设计内偏置。咪头供电脚电压未量 |
| A8 | 喇叭/功放接法 | 功放暂不测 | ✅ 原理图确认无功放、无喇叭接口，Lineout 经 0R+4.7uF 直达 3.5mm 耳机座；输出电容为 4.7uF 非 1nF |

---

## 3. 配置（用户提供，已实测通过 8k）

### 3.1 padmux

```dts
<PAD_HDMITX_SCL   PINMUX_FOR_DMIC_MODE_2   MDRV_PUSE_DMIC_D1 >,
<PAD_HDMITX_SDA   PINMUX_FOR_DMIC_MODE_2   MDRV_PUSE_DMIC_D0 >,
<PAD_HDMITX_HPD   PINMUX_FOR_DMIC_MODE_2   MDRV_PUSE_DMIC_CLK>,
<PAD_GPIO12       PINMUX_FOR_GPIO_MODE     MDRV_PUSE_AIO_AMP_PWR>,
```

### 3.2 sound 节点

```dts
sound {
    compatible = "sstar,audio";
    interrupts = <GIC_SPI INT_IRQ_BACH IRQ_TYPE_LEVEL_HIGH>;
    playback-volume-level = <64>;    // 0~94
    capture-volume-level  = <64>;
    micin-pregain-level = <0>;       // 0~3
    micin-gain-level    = <3>;       // 0~7
    linein-gain-level   = <2>;       // 0~7
    amp-gpio = <PAD_GPIO12 1 PAD_UNKNOWN 1>;
    clocks = <&CLK_upll_384m>;
    // playback-dma-buffer = <98304>;
    // capture-dma-buffer  = <122880>;
    digmic-padmux = <2>;
    i2s-padmux = <2>;
    keep-i2s-clk = <0>;

    // dmic bck mode
    dmic-bck-mode-8k  = <7>;    // range 1~7
    dmic-bck-mode-16k = <12>;   // range 8~14
    dmic-bck-mode-32k = <15>;   // range 15
    dmic-bck-mode-48k = <16>;   // range 16

    // alsa use
    keep_adc_power_on = <0>;
    keep_dac_power_on = <1>;
    hpf-dmic4ch-level = <1 0x0>;
    debug-level = <0x0000>;

    status = "ok";
};
```

自洽性检查（成立）：

- `digmic-padmux = <2>` 与 padmux 的 `PINMUX_FOR_DMIC_MODE_2` 对应。
- `amp-gpio` 的 PAD_GPIO12 与 padmux 的 `MDRV_PUSE_AIO_AMP_PWR` 对应。
- DMIC D0 接线与用户硬件一致，D1 空置与 padmux 预留不冲突。

### 3.3 tinymix contents 实测（2026-12-14，用户板上输出）

```text
Number of controls: 14
0  INT  2  DAC DPGA Volume   127, 127 (range 0->195)
1  INT  2  ADC DPGA Volume   127, 127 (range 0->195)
2  INT  2  ADC_ANOLG_GAIN    2, 2     (range 0->21)
3  INT  2  DMIC01_GAIN       0, 0     (range 0->4)
4  INT  2  DMIC23_GAIN       0, 0     (range 0->4)
5  INT  2  DAC_MIX_SEL       1, 1     (range 0->3)
6  BOOL 2  AMP_CTL           On, On
7  ENUM 1  AI_MCH_01_SEL     AI_DETACH, ADCDMICI2S_RXECHO
8  ENUM 1  AI_MCH_23_SEL     , AI_DETACHADCDMICI2S_RXECHO
9  ENUM 1  AI_MCH_4567_SEL   , AI_DETACHDMICI2S_RX
10 ENUM 1  AI_MCH_VIR_SEL    , AI_DETACHADC
11 ENUM 1  AO_VIR_MUX_SEL    , VIR_DETACHDAC
12 ENUM 1  DAC_SEL           , AO_DETACHDMAHDMI
13 ENUM 1  I2S_TX_SEL        , AO_DETACHDMA
```

ENUM 行的显示是 tinymix 的打印怪癖：所有枚举名连在一起，逗号+空格插在**当前选中项之前**。例如控件 7 显示 `AI_DETACH, ADCDMICI2S_RXECHO` 表示当前选中的是 ADC（序号 1）；显示 `AI_DETACHADC, DMICI2S_RXECHO` 表示当前选中的是 DMIC（序号 2）；控件 8~13 显示以 `, ` 开头，表示当前选中序号 0（detach）。据此，第一份 contents 时控件 7 实际处于 ADC attach 状态，不是 detach 空闲状态，本文上一版此处判断有误，已更正。

拆开读是：

| 控件 | 枚举选项（按顺序，序号从 0） | 与已验证命令的对应 |
| --- | --- | --- |
| 7 AI_MCH_01_SEL | 0=AI_DETACH，1=ADC，2=DMIC，3=I2S_RX，4=ECHO | ✅ `set 7 1`=AMIC/ADC、`set 7 2`=DMIC，与实测一致；三份 contents 分别显示选中 ADC、ADC、DMIC，attach 均生效 |
| 8 AI_MCH_23_SEL | 0=AI_DETACH，1=ADC，2=DMIC，3=I2S_RX，4=ECHO | 与 7 同一套枚举 |
| 9 AI_MCH_4567_SEL | 0=AI_DETACH，1=DMIC，2=I2S_RX | ⚠️ 没有 ADC 选项，1 在这里是 DMIC，不是 AMIC |
| 10 AI_MCH_VIR_SEL | 0=AI_DETACH，1=ADC | 虚拟通道，未用 |
| 11 AO_VIR_MUX_SEL | 0=VIR_DETACH，1=DAC | 播放侧，未测 |
| 12 DAC_SEL | 0=AO_DETACH，1=DMA，2=HDMI | `set 12 1`=DMA 与 Comake 播放命令一致，但板上播放未测 |
| 13 I2S_TX_SEL | 0=AO_DETACH，1=DMA | 未用 I2S |

由此修正两个之前的判断：

1. **8ch 命令的三个 1 不是同一个意思**：`set 7 1`=ADC（chn0/1 AMIC），`set 8 1`=ADC（chn2/3 应为 AMIC 重复），`set 9 1`=DMIC（chn4/5 为 D0，chn6/7 为 D1 空置）。所以命令本身取值不算错，但 Comake 通道表把 chn2/3 写成 D1 静音与该命令不一致。若 chn2/3 不需要，`set 8 0` detach 更干净。8ch 仍未实测，通道归属需录音验证。
2. **控件 5 不是「声道选择」**，实际是 `DAC_MIX_SEL`，INT 双值、范围 0~3、当前 1,1，属播放侧，播放暂不测则与录音无关。

增益控件与 sound 节点的对应（attach 前后不变，映射仍对不上）：

2026-12-14 用户补测三份 contents：初始（ADC attach）、`set 7 1`（AMIC attach）、`set 7 2`（DMIC attach），三份的增益控件完全相同：DPGA 127,127、ADC_ANOLG_GAIN 2,2、DMIC01/23_GAIN 0,0、DAC_MIX_SEL 1,1、AMP_CTL On,On。**attach 不改变增益控件显示**，「空闲状态显示默认值」的猜测不成立。

| 控件 | 当前值 | sound 节点 | 判断 |
| --- | --- | --- | --- |
| 0 DAC DPGA Volume | 127,127（0~195） | `playback-volume-level=<64>`（注释 0~94） | 数值不直等，127 疑似由 64 映射而来（如 64×2-1），映射关系未证 |
| 1 ADC DPGA Volume | 127,127（0~195） | `capture-volume-level=<64>` | 同上 |
| 2 ADC_ANOLG_GAIN | 2,2（0~21） | `micin-pregain=<0>`、`micin-gain=<3>`、`linein-gain=<2>` | ⚠️ 对不上，且 attach AMIC/DMIC 后仍为 2,2。可能 DTS 增益直接写硬件寄存器、与 ALSA mixer 控件是两套，或模拟增益是 pregain/gain 合成的档位序号。决定性验证：改 DTS micin-gain 重启后看此控件变不变，或 `tinymix set 2` 改值录音看电平变不变 |
| 3 DMIC01_GAIN | 0,0（0~4） | sound 节点无 DMIC 增益项 | 默认 0，合理；调 DMIC 音量可从这里或 ifgain 入手，未验证 |
| 4 DMIC23_GAIN | 0,0（0~4） | 同上 | 第二组 DMIC 增益，D1 空置时无关 |
| 6 AMP_CTL | On, On | `amp-gpio` + `keep_dac_power_on=<1>` | ADC attach、AMIC attach、DMIC attach 三种状态下均为 On,On；真正的 detach 状态尚未读（需 `set 7 0` 后再 contents）。播放暂不测，此项挂起 |

### 3.4 HPF 核查（Comake 第 12~13 轮，2026-12-15 新增）

用户在 DTS 里另有 `dmic-hpf = <6>;`，Comake 指出该属性名存疑，用户随后 grep 驱动源码并 hexdump 设备树实测。证据链完整，结论成立：

- 驱动唯一解析的 DMIC HPF 属性是 `hpf-dmic4ch-level`，解析点 `kernel/sound/soc/sstar/aio/hal/infinity2m/src/hal_audio_os_api_linux.c:215`，`CamOfPropertyReadU32Array(pDevNode, "hpf-dmic4ch-level", aHpfStatus, 2)`，2 个 u32 = switch + level。
- `dmic-hpf = <6>` 确实在 DT 里（hexdump `00 00 00 06`），但在 `kernel/sound/soc/sstar/` 和 `kernel/drivers/sstar/` 里搜不到读取代码，属死属性，设了等于没设。建议从 DTS 删除，避免误导。
- 当前实际生效：`hpf-dmic4ch-level = <1 0x0>`（hexdump `00 00 00 01 00 00 00 00`），即 HPF 开、level 0。之前以为调到 6 是误会。
- DT 的 sound 节点里没有 `hpf-adc*` 属性，AMIC 侧硬件 HPF 未配置。注意：用户 grep 的模式是 `hpf_adc`（下划线），匹配不到 `hpf-adc1-dmic2ch-level` 这类连字符写法，所以「驱动是否认 AMIC HPF 属性」尚未证伪，需补一条 `grep -rn "hpf-" kernel/sound/soc/sstar/` 确认。
- level 方向未定：Comake 引 SSD22X FAQ 说等级越低作用越强，另一类平台表说 0x0 是最低截止频率，两说相反。定档前必须实测方向，不能靠文档推。
- Comake 顺带建议的 `dmic-delay = <80>`（DMIC 起始 pop 抑制）同样未经 grep 确认驱动是否解析，不要重蹈 `dmic-hpf` 的覆辙，先 grep 再加。
- 与 F0 应用的关系：若 level 0 实际是 HPF 作用最强档，80~150Hz 男声基频可能已被衰减。F0 验证前必须先定 HPF 方向和档位，必要时关 HPF（switch=0）做对照。

### 3.5 官方文档确认（SigmaStarDocs，2026-12-15 核对）

来源为用户提供的 SSD201/202 在线文档，版本 TAKOYAKI_DLC00V050.20230707。板上 SDK 是 V055，文档比 SDK 旧，规格类信息可参考，属性名/默认值类信息以板上代码和实测为准。

- 系列对应：Takoyaki 即 SSD20X 系列，SSD202D 属此系列。
- 音频规格（MI AI 文档表）：Takoyaki 的 Amic 支持 1 路、Dmic 支持 4 路，均支持 8/16/32/48kHz 采样率。与当前硬件一致：1 路差分 AMIC、DMIC D0/D1 两根数据线共 4 通道。
- MI_AI 设备号（Takoyaki）：0=Amic，1=Dmic，2=I2s Rx，3=Line in，4=Amic+I2sRx，5=Dmic+I2sRx。注意没有 Amic+Dmic 组合设备号，8ch AMIC+DMIC 同时采集在 MI_AI 侧无现成组合，ALSA MCH mux 路径是否可行仍需录音验证。
- 增益表（MI AI 文档）：Amic 模拟增益档位 0~21，每档 3dB，档位 2 = 0dB，档位 21 = 57dB；Dmic（Takoyaki）增益档位 0~4，每档 6dB，档位 0 = 0dB，档位 4 = 24dB；Line in 模拟增益 0~7。由此 tinymix 控件范围完全对上：`ADC_ANOLG_GAIN` 0~21 即 Amic 模拟增益，当前 2,2 = 0dB；`DMIC01/23_GAIN` 0~4 即 Dmic 增益，当前 0,0 = 0dB。增益不算高，录音电平偏小的话优先从这里加。
- 引脚复用冲突确认（I2C 使用参考）：`PAD_HDMITX_SCL/SDA` 同时是 HW I2C 的可选引脚（GROUP0 MODE1 / GROUP1 MODE2），现已被 DMIC D1/D0 占用，这两支脚上不能再挂 I2C，与用户 A1「没有占用」的确认一致。
- 文档未直接给出 `hpf-dmic4ch-level` 的 level 方向表，HPF 定档仍需实测（见 3.4）。

开发板页面核对（Industio 产品页，2026-12-15）：

- 页面型号 **IDO-SBC2D06（Purple Pi R1，双网口，兼容树莓派）**，尺寸图丝印 IDO-SBC2D06-V1B，与实际板一致（用户 2026-12-15 更正板型，Comake 会话中写的 SBC2D07-V1B 作废）。页首简介称基于 SSD201/SSD202D，规格表只写 SSD201，页面自身口径不一致；用户确认实际主控为 SSD202D，以实物为准。
- 与音频相关的页面信息：音频接口 1×3.5mm 耳机座、1×板载麦克风输入；扩展排针信号含 2×DMIC，与 D0/D1 两路 DMIC 的硬件一致；板图有 MIC 标注，反面丝印疑似 AUD_MIC+/AUD_MIC-（图片判读，未确证），与差分 AMIC 接法方向一致。
- 页面未提供：AMIC/line in/out/扬声器/功放型号、Codec 型号、音频采样参数。板上播放和功放链路仍无页面依据，维持暂不测。
- 其他规格（产品页口径）：双核 Cortex-A7 @1.2GHz、128MB DDR3L、128MB SLC NAND、双 10/100 以太网、2.4GHz WiFi、USB2.0 Host/Device、MIPI-DSI + RGB TTL、85×56mm、5V/2A。资料下载有规格书、原理图、Linux 开发手册等，SDK 经百度网盘分发。

linux-chenxing 仓库与原理图核对（用户 2026-12-15 提供 https://github.com/linux-chenxing/linux-chenxing.org/tree/master/infinity2/ido-sbc2d06 ）：

- 仓库该目录只有板图、引脚表和原理图 PDF（IDO-SBC2D06-V1，2021-04-14，10 页，AUDIO 在第 9 页），无 DTS/驱动代码。引脚表与板背丝印一致：扩展排针 36=DMIC_R、38=DMIC_L、40=DMIC_CLK、11=GPIO12、3/5=I2C1、27/28=I2C0。注意原理图版本为 V1、实际板为 V1B，主控页标 SSD201、实际主控 SSD202D，音频电路按此原理图核对，V1 到 V1B 的改动未知。
- AMIC 电路（原理图）：外接驻极体咪头接 J9（MX1.25T-2A，AUD_MIC+/AUD_MIC-），AUD_MICIN0 经 C45 1uF、AUD_MICCM0 经 C46 1uF 交流耦合进芯片，偏置由 SYS_3V3 经 R82 4.7K 与 R83/R85 2K 等电阻网络提供。差分接法在硬件上成立；1uF 耦合电容与偏置电阻构成的高通截止频率需结合芯片输入阻抗估算，F0 低频段（80~150Hz）是否被衰减未测。
- DMIC 电路：板上无 DMIC 器件，DMIC_R/L/CLK 只引到扩展排针，外接模块供电需自接 3.3V。
- 播放电路：AUD_LINEOUT_L0/R0 经 0R + 4.7uF 直达 3.5mm 耳机座 J8（PJ-326-3P），原理图上无功放芯片、无喇叭接口。DTS 里的 `amp-gpio` PAD_GPIO12 和 AMP_CTL 在这份原理图上找不到对应功放，GPIO12 只是扩展排针引脚。板上播放若将来要测，对象是耳机/Lineout，不是功放喇叭；AMP_CTL On,On 更可能是驱动默认行为，与实际电路无关。
- 实物照片确认（用户 2026-12-15）：DMIC 为外接小板模块（丝印 3V3/GND/CLK/DAT/L/R，单颗 WMM7040DTHN0），飞线接到紫色板扩展排针；AMIC 为外接驻极体咪头，飞线接到板边 AUD_MIC 焊盘。两路都是长飞线，DMIC_CLK 推算 4MHz 在长线上跑，信号完整性和串扰需留意，测时钟波形时在模块端量，不要只在板端量；AMIC 差分对未双绞，底噪测试时注意环境干扰。

### 3.6 内核启动打印分析（2026-12-15，用户板上日志）

| 打印 | 含义 | 影响 |
| --- | --- | --- |
| `sstar_minor_dummy_codec_probe success` | dummy codec 探活成功 | 正常 |
| `HalAudApiDtsInit, Failed to gpio_request amp-gpio chn1` | `amp-gpio = <PAD_GPIO12 1 PAD_UNKNOWN 1>` 第二路是 PAD_UNKNOWN，申请 GPIO 必然失败；chn0 的 GPIO12 未报错 | 无影响，板上本无功放。定版时可删掉第二路消除报错，改 DTS 前需用户确认 |
| `HalAudAtopSetAdcMux eAdcPath = 2 / 3, error` | ADC 通路 2、3 配置失败（当前只用 AMIC 一路，疑为未配置的 LineIn/第二路 ADC） | 不影响已验证的 AMIC/DMIC 录音；eAdcPath 枚举含义未查驱动源码，属推断 |
| `Property 'sstar,headset-codec' missing/invalid` | DTS 未配耳机检测 codec | 无影响，板上无耳机插入检测需求 |
| `no dapm match for AUDIO_IN --> ADC/ECHO --> AI_MCH_4567_SEL` | 驱动通用路由表里 ADC/ECHO 到 4567 选择器的路由不存在，与 tinymix 实测一致：AI_MCH_4567_SEL 只有 DMIC/I2S_RX，无 ADC | 无影响，且反证 chn4~7 不能接 AMIC，8ch 时 AMIC 只能在 chn0~3 |
| `EMAC Link Down` | 网口无链路 | 与音频无关 |
| `[sstar_pcm_probe] irq id is 49` | PCM 中断号 | 正常 |

结论：以上打印不影响当前 AMIC/DMIC 录音（8k~48k 已实测），均为未用功能或通用路由表的预期报错。

---

## 4. 测试命令与已验证结论

### 4.1 已验证（用户实测，8k）

```bash
# AMIC 录音（差分，2ch）
tinymix set 7 0
tinymix set 7 1
tinycap rec.wav -D 0 -d 0 -c 2 -r 8000 -b 16 -p 1024 -n 4 -t 10

# DMIC 录音（单颗，接 D0）
tinymix set 7 0
tinymix set 7 2
tinycap rec1.wav -D 0 -d 0 -c 2 -r 8000 -b 16 -p 1024 -n 4 -t 10
```

更正（用户 2026-12-14 确认）：板上播放暂不测。会话第 6 轮列出的 `tinyplay` 命令和「录音回放正常」，指的是录制的 wav 在电脑上播放正常，不是板上 DAC / Lineout / 功放播放已验证。Comake 第 11 轮把播放写成已验证，是误读。

结论（仅限上述范围）：

1. ALSA 采集通路在 V055 上可用，`tinymix` 控件 7（AI_MCH_01_SEL：0=detach，1=AMIC，2=DMIC）按上述用法有效。控件 12 和板上播放未验证。
2. AMIC 差分硬件接法下 2ch@8k 可录；DMIC 单颗 D0 下 2ch@8k 可录；录音文件在电脑上播放正常。
3. padmux 与 sound 节点对应关系成立（见 3.2）。

以下现象是 Comake 的预测，用户未在会话中报告波形核对结果，不能算已观测：

- AMIC 两通道数据一致、取 chn0；
- 单颗 DMIC 两通道数据相同、取 chn0；
- LR 接地即左声道（WMM7040DTHN0 datasheet 只定义 SELECT High/Low 对应的输出边沿，左/右映射取决于 SSD202 驱动约定）。

### 4.2 待验证命令（Comake 给出，未实测）

16k/32k/48k DMIC、AMIC+DMIC 8ch、功放使能检查的命令见第 11 轮原文。8ch 命令取值已用 tinymix contents 核对（见 3.3），但通道归属仍未录音验证，不要直接照抄定版。

---

## 5. 问题检查

没有发现会推翻「8k 单路 AMIC/DMIC 已调通」的硬错误。问题主要在：未验证项被写得过实、几组命令/数值未经核对、关键器件参数缺失。

### 5.1 定版前必须确认（P1）

| # | 问题 | 证据 | 风险 / 建议 |
| --- | --- | --- | --- |
| 1 | DMIC 时钟已实测（2026-12-16，Siglent SDS1204X-C） | 8k：3.99998MHz，占空比 50.40%；16k：3.99999MHz，49.99%；48k：4.79998MHz，50.56%；高电平约 3.3V（1V/div 波形估读）。32k 未量 | ✅ 与 bck 档位推算一致，档位真生效；占空比在 40%~60% 规格内。48k 的 4.8MHz 正好顶格（器件上限），无余量但未超。下降沿有小幅下冲振铃，疑长飞线/探头地线，定版走线后应复测 |
| 2 | 采样率已补测 16k/32k/48k | 2026-12-15 AMIC/DMIC 各录 5s，文件正常。DMIC 48k 初用 `-p 1024` 报错 `period 1024 not divisible by rate 48`、hw_params -22、文件只有 44 字节；改 `-p 960` 后正常 | 驱动要求 period 能被 rate/1000 整除：48k 时 period 用 480/960/1440 等 48 的倍数，16k/32k 用 1024 可整除。设备树不用改，bck 四档已配、驱动按采样率选档。波形/底噪定量与 DMIC_CLK 示波器读数仍待测 |
| 3 | AMIC「差分」只证了硬件接法 | sound 节点里看不到差分/单端开关；无静音底噪、无 MIC 偏置电压读数 | 不能证明驱动按差分处理、共模抑制生效。录静音看底噪，量 MICIN 静态偏置，再判断 |
| 4 | AMP_CTL 常 On, On 原因未定，板上播放未测 | 用户 A3 读到 On, On，A8 功放暂不测；2026-12-14 更正：播放是录音 wav 在电脑上放，板上 DAC/Lineout/功放/tinyplay 均未验证 | Comake 把播放写成已验证是误读，本文已更正。`keep_dac_power_on=<1>` 本身就可能让功放使能保持，patch 202086 是否适用于 V055 未证。播放暂不测则此项可挂起；将来测播放时再读 AMP_CTL 并量 PAD_GPIO12 |
| 5 | A1~A8 问题清单已补齐 | 第 10 轮只有答案，原问题用户 2026-12-15 补上 | 逐条核对见 2.1 后 A1~A8 表；A3/A8 因板上无功放而不成立，A7 为无多余串阻 |

### 5.2 命令和数值不可直接照抄（P1/P2）

| # | 问题 | 说明 |
| --- | --- | --- |
| 6 | 8ch 同时采集命令已部分核对，通道表仍不一致 | 2026-12-14 tinymix contents 实测：控件 9 的枚举是 AI_DETACH/DMIC/I2S_RX，`set 9 1`=DMIC；控件 7/8 的 1=ADC。所以 `set 7 1; set 8 1; set 9 1` 取值成立，但 chn2/3 应为 AMIC 重复，不是 Comake 通道表写的 D1 静音。8ch 仍未录音验证，chn2/3 不需要时建议 `set 8 0` |
| 7 | tinymix 控件表已实测更正，增益映射仍对不上 | 2026-12-14 contents 实测共 14 个控件：5=DAC_MIX_SEL（非声道选择），12=DAC_SEL（AO_DETACH/DMA/HDMI）。但 ADC_ANOLG_GAIN 当前 2,2 与 sound 节点 micin-gain=<3> 等三项对不上，DPGA 127 与 volume-level 64 的映射未证；attach AMIC/DMIC 后复读增益不变（2026-12-14 三份 contents），疑 DTS 与 mixer 两套 |
| 8 | 增益/HPF 具体数值无数据支撑，HPF 属性名已纠正 | `capture-volume 64→40~56`、`micin-gain 3→4~5` 仍是经验建议，无波形数据。HPF 方面第 12~13 轮已证 `dmic-hpf=<6>` 是死属性，实际生效 `hpf-dmic4ch-level=<1 0x0>`，但 level 方向（大=强还是小=强）两说相反、官方文档无表，必须 A/B 实测后定档；`dmic-delay=<80>` 建议同样未经 grep 确认 |
| 9 | `i2s-padmux=<2>` 改 `<0>` 建议未核实 | 用户提供的 padmux 里没有 I2S 相关行，无法判断模式 2 占用了哪些脚、0 是否为合法释放值、是否与 SDIO 冲突。查 padmux 全表后再改，不要盲改 |
| 10 | 补丁清单不可执行 | STR 补丁、detach 计数溢出补丁、patch 202086，文件名多处被截断为 `…zip`，且未确认 V055 是否已包含。需要确切补丁名和 SDK 变更记录；不做 STR/不频繁切换则可不打 |

### 5.3 表述过实 / 需降级为待验证（P2）

| # | 问题 | 说明 |
| --- | --- | --- |
| 11 | 板型口径 | 会话第 5 轮用户写 IDO-SBC2D07-V1B，2026-12-15 更正为 IDO-SBC2D06-V1B；第 1~2 轮按 SBC2D06 的规格描述与实际板一致，可引用，但主控以用户确认的 SSD202D 为准（产品页规格表写 SSD201） |
| 12 | kernel 配置、声卡名 | 第 11 轮 3.3 节的 kernel 选型和 `sstar-asoc-card` 名称用户未确认；能录音只证明声卡存在 |
| 13 | DMA buffer 注释值 | `playback/capture-dma-buffer` 注释里的数值是否为默认值，未核实 |
| 14 | CONFIG_HZ=1000、长跑丢音等 | 均为通用提醒，会话中未读 `/proc/config.gz`，未做长跑 |
| 15 | 系统框图 | SEL/WDMA 路由是示意模型，未以代码或手册核实，不宜作架构依据 |

### 5.4 与后续 F0 应用的衔接提醒

若这条 AMIC/DMIC 链路后续要用于频闪喉镜 F0 提取：当前只通了 8k。F0 本身在 70~500Hz，8k 采样并非不能用，但此前 USB 麦方案是按 48k、2048 点帧长做的验证，两条链路的帧长、延迟、底噪不能直接等同。至少先补 16k 录音验证，再决定 F0 帧参数，不要直接把 8k 结论搬过去。

---

## 6. 待验证清单（按优先级）

1. [x] 量 DMIC_CLK 实际频率和占空比（2026-12-16：8k/16k 均为 4.00MHz、48k 4.80MHz，占空比约 50%，均在规格内；48k 顶格无余量，32k 未量）
2. [x] 16k/32k/48k 各录 5s（AMIC 和 DMIC 分别测，2026-12-15 文件正常；DMIC 48k 须 `-p 960`，period 须被 rate/1000 整除）；波形、底噪定量待分析
3. [x] `tinymix contents` 全文已贴并核对（2026-12-14，见 3.3）；attach AMIC/DMIC 后复读增益控件不变，映射问题转为 DTS 与 mixer 是否两套。剩余：`set 7 0` 后读一次 contents 确认 AMP_CTL 在 detach 时的状态
4. [ ] 板上播放暂不测（已更正：电脑播放录音 wav 正常）；将来测播放时再查 AMP_CTL / PAD_GPIO12 / DAC 路径
5. [ ] AMIC 静音底噪 + MICIN 偏置电压，确认差分是否被软件按差分处理
6. [x] 补齐 A1~A8 原问题（2026-12-15），逐条核对完成；MICIN 静态电压、咪头供电脚电压未量
7. [ ] 增益定版：官方增益表已确认 ADC_ANOLG_GAIN 2=0dB（每档 3dB）、DMIC_GAIN 0=0dB（每档 6dB）；先定改 DTS 还是改 mixer 控件，再逐档 A/B
11. [ ] HPF：从 DTS 删除死属性 `dmic-hpf=<6>`；`grep -rn "hpf-" kernel/sound/soc/sstar/` 确认 AMIC HPF 属性名和 `dmic-delay` 是否被驱动解析；level 0x0/0x6/0xC 三段 A/B 定方向和档位（F0 验证前必做）
8. [ ] 查 padmux 全表后决定 `i2s-padmux` 是否改动
9. [ ] 按产品需求决定是否测：8ch 同时采集、频繁 attach/detach、STR、长跑；需要时先拿到确切补丁名
10. [ ] `zcat /proc/config.gz | grep CONFIG_HZ` 确认 CONFIG_HZ

---

## 7. 会话轮次索引

| 轮次 | 用户输入要点 | 结果 |
| --- | --- | --- |
| 1 | 紫色开发版本 | Comake 猜测板型/规格 |
| 2 | SSD202 SBC2D06，想调通 AMIC+DMIC 录音 | 给出通用调通流程和 tinycap 命令 |
| 3 | SDK055 | 补充 V055 已知问题和验证命令 |
| 4 | AMIC 差分，DMIC 接 D0，1 个 | 给出针对性预期和验证顺序 |
| 5 | IDO-SBC2D07-V1B（后更正为 SBC2D06-V1B） | 当时按 2D07 继续，流程不变；2026-12-15 用户更正实际板为 IDO-SBC2D06-V1B |
| 6 | 8k AMIC/DMIC 录音命令，录音回放正常 | 单路 8k 录音调通；回放为电脑播放录音 wav，板上播放未测（用户 2026-12-14 更正） |
| 7 | sound 节点全文 | Comake 逐项点评增益/HPF/功放等 |
| 8 | dmic-bck-mode 四档是否正确 | Comake 称推荐组合，提醒器件最高时钟 |
| 9 | padmux 四行 | 与 sound 节点对照一致 |
| 10 | A1~A8 回填 | AMP_CTL On, On 被标为待查，其余基本通过 |
| 11 | 要求总结 md | Comake 给出调通总结文档（本文第 5 章对其做了问题检查） |
| 12 | 贴 digmic/i2s padmux 与 `dmic-hpf=<6>` | Comake 指出 dmic-hpf 属性名存疑，真正的是 hpf-dmic4ch-level |
| 13 | grep 驱动源码 + hexdump 设备树实测 | 证实 dmic-hpf 是死属性，实际生效 hpf-dmic4ch-level=<1 0x0> |

---

## 8. 参考资料

| 资料 | 链接 / 说明 |
| --- | --- |
| Comake 会话「紫色开发版本」 | https://dev.comake.online/ai/chat?threadId=0e43a0cf-290d-470a-b740-b09106e15e6c |
| SigmaStarDocs SSD201/202 在线文档 | https://wx.comake.online/doc/doc/SigmaStarDocs-SSD201-SIGMASTAR-202305231818/ （TAKOYAKI_DLC00V050，比 SDK V055 旧） |
| IDO-SBC2D06 产品页 | https://www.industio.cn/product-item-5.html |
| linux-chenxing 板级资料 | https://github.com/linux-chenxing/linux-chenxing.org/tree/master/infinity2/ido-sbc2d06 （引脚表 + 原理图 PDF） |
| WMM7040DTHN0 datasheet V1.3 | https://www.omnivision-group.com/files/product/files/WMM7040DTHN0%20Datasheet_V1.3.pdf |
| 本文图示 | `ssd202d-audio-diagrams/system-block.svg`、`ssd202d-audio-diagrams/connection.svg` |
