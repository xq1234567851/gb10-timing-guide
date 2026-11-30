# DGX Spark (GB10) 实测机时手册

这是一本面向公众的机时成本手册:把在一台 NVIDIA DGX Spark(GB10)上真跑出来的各类开源模型耗时,整理成一张人能读、机器也能读的表。它可信的原因只有一条:实测、厂商参考、估读三种口径在表里严格分开,每个实测数字都记了实测日和运行条件。

## English

This handbook collects wall-clock times for running open-source models on an NVIDIA DGX Spark (GB10 Grace Blackwell superchip with 128 GB of unified memory). The table covers image generation, video generation, speech and audio, visual understanding, 3D generation, image detection, and model download/loading. Every number belongs to one of three strictly separated kinds: `measured` (wall-clock time actually observed on this machine), `vendor` (figures published by vendors or measured on other hardware, for order-of-magnitude reference only), and `estimated` (derived from measured points, never actually run). The machine-readable table is `data/timing.csv`; the `kind` and `date` columns tell you which kind a number is and when it was measured. All measured entries are single-run, single-machine observations, not rigorous benchmarks — expect them to shift with software versions and parameters. Every measured number comes from a dated run, with its setup listed alongside. Issues adding new measured data points (in the same CSV format) are welcome.

## 怎么读这张表

表中有三种数字口径,由 `kind` 列区分:

- **measured(实测)**:在这台 GB10 上真实跑出来的墙钟时间,单机单次,`date` 列为实测日。
- **vendor(厂商参考)**:厂商发布或他人在别的硬件上测得的数字,只当量级参考,不能当成这台机器的成绩。
- **estimated(估读)**:由实测点按经验公式推导,没有真跑过,一律标「估」。

所有数字都是单机单次、非严格基准,会随软件版本、参数与运行环境变化;同一条目换个版本或换组参数,读数可能明显不同。

## 测试机

- 机型:NVIDIA DGX Spark(GB10 Grace Blackwell 超级芯片,GPU 与 CPU 共享统一内存)
- 内存:128 GB LPDDR5x 统一内存(模型权重、激活与系统共用,没有传统「显存不够」的硬墙,但受内存带宽限制)
- 系统与驱动版本以各条目的实测日为准;本手册不绑定特定 CUDA / PyTorch 版本

## 实测数据点

### 图像生成

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Qwen-Image-2.1 | T2I 1024² @40 步 | 91.5s | bf16 | 31G | 2026-11-17 |
| Qwen-Image-2.1 + P-Q 蒸馏 LoRA | T2I 1024² @6 步(蒸馏 LoRA) | 12.6s(≈7.3×) | bf16 | +0.69G | 2026-11-17 |
| P-Q-Image-2.1-Remove-Object | 去物 1–1.8MP @6 步 | 16–18s/张 | bf16 | +0.17G | 2026-11-17 |
| Kandinsky-ImageSR-2.0 | 512 短边输入,x2 各 4 图,输出缩回原尺寸 | 1.99–2.93s |  | 10.45GB | 2026-11-27 |
| Kandinsky-ImageSR-2.0 | 512 短边输入,x4 各 4 图,输出缩回原尺寸 | 11.85–12.12s |  | 10.45GB | 2026-11-27 |

**怎么跑的(Qwen-Image-2.1)**

- diffusers 0.41.0.dev0 / transformers 5.17.0 / torch 2.14.0+cu130,权重 31G bf16。
- 基线 T2I 1024² @40 步 91.5s;挂蒸馏 LoRA(@1.0)后 6 步 12.6s(≈7.3×),true_cfg=1.0。
- 去物 LoRA(@0.7)与蒸馏件同挂,1–1.8MP @6 步,16–18s/张;成功例掩码外像素几乎不动。
- 该系模型为 Qwen Research License(非商用)。

**怎么跑的(Kandinsky-ImageSR-2.0)**

- 4 张原图短边缩到 512 后推理,输出缩回原图尺寸,与同尺寸 bicubic 对比;x2 与 x4 是相关样本,不是 8 个独立样本。
- x2 约 1.99–2.93s,x4 约 11.85–12.12s;属生成式细节重建,不是保真放大。

### 视频生成

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Open-H3-Regenerate-2K | 768P 121f 草稿→2K 三步精修,端到端 | 34.8min |  | +20.85G 适配件 | 2026-10-29 |
| LTX-2.5 IC-LoRA | V2V 6 跑(含 2 大档),总墙钟 | 31min | int8 |  | 2026-09-11 |
| MiniMax-H3(stock) | 768P 视频单跑(124f) | 989.9s |  |  | 2026-11-27 |
| MiniMax-H3(Variable Clock LoRA) | 768P 视频单跑(73f + hold map) | 1,026.3s |  | H3+0.876GB LoRA | 2026-11-27 |
| LTX-2.5 slow-motion LoRA | 同题视觉对照,121f | 125.1s |  |  | 2026-11-27 |

**怎么跑的(Open-H3-Regenerate-2K)**

- 原生 ComfyUI 24 节点链:768P 草稿(turbo8,8 步)→ 3D-conv latent 放大至 2560×1440 → 2K LoRA 精修(ManualSigmas 3 步,euler)→ Sol fast VAE 解码。
- 121 帧;整链端到端 34.8min,期间内存 available 46G、swap 7G,未 OOM。
- 链路缺 Sharp 分支,不是作者参考实现的完整版本;定位是离线精修,不能进实时链。

**怎么跑的(LTX-2.5 IC-LoRA)**

- ComfyUI 上跑 V2V,输出 960×544@24fps 97 帧(源 1280×720),大档 1920×1088。
- 6 件 V2V 能力件:去模糊、去压缩、上色、去物、水模拟、日转夜;seed 固定 42。
- 31min 为整批 6 跑的总墙钟(含 2 个大档)。

**怎么跑的(MiniMax-H3 stock / Variable Clock)**

- 768P 视频单跑;stock 124 帧 @24fps(片长 5.167s),variable 73 帧 @24fps(片长 3.042s)+ hold map(73 项合计 124)。
- Variable Clock 的慢速段按 hold 归一后帧差约为正常段的一半,时钟机制确实生效;但快拳段有重影,没有采用。

**怎么跑的(LTX-2.5 slow-motion)**

- 同题同 seed(20260923),LoRA strength 1.0,121 帧 @24fps 输出,motion frame_rate=48。
- 与 H3 Variable Clock 非同严格对照,只能当视觉参考,不能据此判引擎优劣。

### 语音与音频

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Breeze-TTS-2 | zh 短句(3.1s 音频),命令行每次重载模型 | 3.22s | q8_0 | 3.57GB | 2026-11-30 |
| Breeze-TTS-2 | zh 长句(11.4s 音频),命令行每次重载模型 | 7.30s | q8_0 | 3.57GB | 2026-11-30 |
| Breeze-TTS-2 | 纯生成 RTF(总耗时口径含模型重载) | RTF 1.84~1.99 | q8_0 | 3.57GB | 2026-11-30 |
| Breeze-TTS-2 | 首包延迟 | 0.28~0.54s | q8_0 | 3.57GB | 2026-11-30 |
| Inworld Voice Isolator v1(离线档) | 9.5s 带噪对白隔离 | 4.9~7.5s/条 |  | 0.49GB | 2026-11-30 |
| Inworld Voice Isolator v1(离线档) | 模型加载 | 2.33s |  | 0.49GB | 2026-11-30 |
| VoxLock | 9.5s 带噪对白隔离(3 秒干净参考) | 1.1~1.4s/条 | int8 | 0.65GB | 2026-11-30 |
| VoxLock | 模型加载 | 0.15s | int8 | 0.65GB | 2026-11-30 |

**怎么跑的(Breeze-TTS-2)**

- GGUF q8_0(3.57GB,3,568,844,480 字节),Breeze-TTS-2.cpp 的 CUDA 后端,在 aarch64 上从源码构建。
- 24kHz 单声道;每条先暖机一次,表中为第二轮读数。
- 总耗时含每次命令行调用重新加载模型(约 1.5~2.5s);纯生成 RTF 1.84~1.99,首包 0.28~0.54s。
- 进程峰值内存 0.84~0.86GB,不含 GPU 侧权重。

**怎么跑的(Inworld Voice Isolator v1)**

- 离线档,64M 参数,0.49GB;输入为 9.5s 自制中文带噪对白(22050Hz,非真人录音)。
- 加载 2.33s,峰值内存 1.68GB;环境噪声场景表现最好,多人重叠 0dB 时会把主讲人当背景削掉。

**怎么跑的(VoxLock)**

- 0.65GB,int8 ONNX,说话人嵌入内嵌;靠 3 秒干净参考保住目标说话人。
- 加载 0.15s,峰值内存 0.27GB;多人重叠 0dB 时比 Voice Isolator 稳,代价是背景残留更多。

### 视觉理解

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Shot Reader 8B(transformers 路径) | 6~8s 镜头→机位/场景 JSON(233~669 新 token) | 22.7~63.4s/镜 | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 模型加载(750 个权重分片) | 118.2s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 真实参考片静图镜(0.9~1.9s)→JSON | 22~58s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 真实参考片实拍动态镜(御剑 6.2s)→JSON | 71.6s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 真实参考片实拍动态镜(夜街 13.1s)→JSON | 107.7s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 真实参考片实拍动态镜(监控 7.0s)→JSON | 128.6s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(vLLM 0.34) | 14 镜片,加载 | 45.3s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(vLLM 0.34) | 14 镜片,整批生成(5152 token,82 tok/s) | 62.5s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(vLLM 0.34) | 14 镜片,本机整条命令(抽帧→上传→推理→取回→渲染) | 118s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 同帧 transformers 串行,加载 | 109.2s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(transformers 路径) | 同帧 transformers 串行,生成 | 498.5s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(vLLM 0.34) | 单镜生成(739 token) | 54.6s | bf16 | 18.3GB | 2026-11-30 |
| Shot Reader 8B(vLLM 0.34) | 单镜加载(首次含编译 18s) | 67s | bf16 | 18.3GB | 2026-11-30 |

**怎么跑的(Shot Reader 8B,transformers 路径)**

- bf16,18.3GB;transformers + sdpa(flash-attn 在 aarch64 上没装),16 帧均匀采样 448×256,贪心解码。
- 加载 118.2s(750 个权重分片),显存峰值 17.21GiB。
- 生成式 6~8s 镜头 22.7~63.4s/镜(233~669 新 token,约 10 tok/s)。
- 正式参考片测试(4 条真实参考片共 17 镜):静图镜(0.9~1.9s)22~58s;实拍动态镜 御剑(6.2s)71.6s、夜街(13.1s)107.7s、监控(7.0s)128.6s。

**怎么跑的(Shot Reader 8B,vLLM 0.34 路径)**

- 同一份 bf16 权重,vLLM 0.34,14 镜一起算:加载 45.3s + 整批生成 62.5s(5152 token,82 tok/s)。
- 本机整条命令(抽帧→上传→推理→取回→渲染)118s;同帧 transformers 串行为加载 109.2s + 生成 498.5s。
- 单镜:生成 54.6s(739 token)+ 加载 67s(首次含编译 18s);急切模式(enforce_eager)反而更慢,已弃用。
- 显存预算上限 42GB(gpu_util 0.35)按需真占;高层字段(运镜/俯平/机高/人数/事件)与 transformers 路径 14/14 一致。

### 3D生成

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Kaze-3D-v0.2 | 单图→50,000 面网格,28 步 | 6.26–10.83s/件 |  | 0.806GB | 2026-11-27 |

**怎么跑的(Kaze-3D-v0.2)**

- 28 步 / guidance 4,单图→固定 50,000 面网格,5 件全跑通,6.26–10.83s/件。
- 输出均不水密、无 UV 与 baseColor 贴图,只能当灰模形状原型。

### 图像检测

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Smaug-AI-Image-Detector | 单张图,长边缩到 1024,3 crop | 0.112s/张 | bf16 | 0.91GB | 2026-11-30 |
| Smaug-AI-Image-Detector | 模型加载 | 6.14s | bf16 | 0.91GB | 2026-11-30 |

**怎么跑的(Smaug-AI-Image-Detector)**

- bf16,0.91GB;单张图长边缩到 1024,3 crop,阈值 0.5。
- 加载 6.14s,显存峰值 989MiB,主机 RSS 2.36GiB;单张 0.112s(含预处理)。

### 下载与装载

| 模型 | 任务 | 耗时 | 精度 | 体量 | 实测日 |
|---|---|---|---|---|---|
| Qwen-Image-2.1(管线装载) | 管线装载 冷启 | 238s | bf16 | 31G | 2026-11-17 |
| Qwen-Image-2.1(管线装载) | 管线装载 热启 | ~60s | bf16 | 31G | 2026-11-17 |
| 下载带宽(hf-mirror 单流) | hf-mirror 单流下载测速 | 154KB/s |  |  | 2026-11-17 |
| 下载带宽(ModelScope 魔搭) | ModelScope 镜像下载测速 | 12.5MB/s |  |  | 2026-11-17 |
| 下载带宽(hf-mirror 并行) | 多连接并行 range 聚合测速 | 2.5~10MB/s |  |  | 2026-11-30 |
| ggml(Gitee 镜像浅克隆) | ggml 源码浅克隆 | 5秒 |  |  | 2026-11-30 |
| 下载带宽(hf-mirror 单次测速) | 夜间单次测速 | 15.8MB/s |  |  | 2026-11-30 |
| 下载带宽(hf-mirror 单连接) | 夜间单连接劣化后 | 52~90KB/s |  |  | 2026-11-30 |

**怎么跑的(Qwen-Image-2.1 管线装载)**

- 31G bf16 权重的 diffusers 管线:冷启 238s,热启 ~60s;装载时间另计,不含在生成耗时里。

**怎么跑的(下载带宽,11-17)**

- hf-mirror 单流 154KB/s(并行分段也只有 688KB/s);切 ModelScope 镜像 12.5MB/s。

**怎么跑的(下载带宽,11-30)**

- 夜间波动极大:单次测速 15.8MB/s,几分钟后单连接掉到 52~90KB/s,整夜未恢复。
- 多连接并行 range 聚合 2.5~10MB/s;ggml 源码走 Gitee 镜像浅克隆 5秒。

## 厂商与他人硬件参考

以下数字来自厂商发布或他人在别的硬件上的读数,只当量级,勿当本机成绩。

| 模型 | 硬件 | 任务 | 耗时 |
|---|---|---|---|
| LTX-2.5 IC-LoRA | A100 单卡 | 960×544×97f 单跑 | ≈3min |
| LTX-2.5 IC-LoRA | A100 单卡 | 1920×1088 单跑 | ≈19.4min |
| LTX-2.5 IC-LoRA | A100 单卡 | 2× 超分 | 2.4min |
| LTX-2.5 IC-LoRA | A100 单卡 | 4× 二级 | 12.9min |
| Open-H3-Regenerate-2K | B200 | 整链 | 87.26s→22.45s(3.89×) |

## 估读规则(经验公式)

以下公式由实测点推导,结果一律是「估」,没有真跑过:

1. **装载冷启** ≈ 权重 GB ÷ 130MB/s(实测点:31G→238s;GB10 统一内存无显存拷贝)。
2. **图像生成** ≈ 2.1~2.3s/步 @1024²(两点:40 步 91.5s、6 步 12.6s)。
3. **下载** ≈ GB ÷ 12.5MB/s(ModelScope 口径;hf-mirror 慢 20×,双发件的权重直接走 ModelScope)。
4. **一次冒烟总账** ≈ 下载 + 冷启 + 3~5 跑生成;报「~N min」时把三段分开写。

示例:PAN2 int8 全链 38GB ⇒ 下载 ~50min + 冷启 ~5min + 冒烟 ≈ **40min(估,未测)**。

## 下载与装载的实话

下载是这台机器上最不可预期的一环。11-17 那天,hf-mirror 单流只有 154KB/s,切到 ModelScope 镜像后到 12.5MB/s,所以后来大权重优先走 ModelScope。11-30 夜里又上了一课:单次测速还有 15.8MB/s,几分钟后单连接掉到 52~90KB/s,整夜没恢复——单次测速完全不能当下载预期。应对办法是多连接并行 range 分块,聚合能到 2.5~10MB/s;小文件如 ggml 源码走 Gitee 镜像浅克隆,5秒拿完。分块下载还有个教训:有一次拼接出的文件字节数不对,推理直接报错,所以大文件下完必须核对字节数与 sha256。装载同理:31G 的 Qwen-Image-2.1 管线冷启 238s、热启 ~60s,冷热两段要分开报。

## 数据文件

`data/timing.csv` 为 UTF-8、逗号分隔,表头:`id,category,model,precision,size,framework,task,wall_time,kind,date`。

- `id`:`M` 开头为实测,`V` 开头为厂商参考,`E` 开头为估读,连续编号。
- `category`:图像生成 / 视频生成 / 语音与音频 / 视觉理解 / 3D生成 / 图像检测 / 下载与装载。
- `model`:模型名与版本;`precision`:精度(bf16 / fp8 / int8 / q8_0 等,原文没有则留空);`size`:权重大小(原文口径)。
- `framework`:运行框架(diffusers / ComfyUI / vLLM 0.34 / transformers+sdpa / llama.cpp 系 等,原文没有则留空)。
- `task`:任务描述(分辨率、帧数、步数、是否含加载)。
- `wall_time`:耗时,保留原始写法(如 `91.5s`、`34.8min`、`238s / ~60s`)。
- `kind`:measured / vendor / estimated;`date`:实测日 `YYYY-MM-DD`,厂商参考与估读留空。

## 贡献

欢迎提 issue 补充实测点:请按 `data/timing.csv` 的字段格式给出(模型、任务、耗时、精度、体量、框架、实测日),并注明是这台机器上真跑出来的实测,还是厂商/他人硬件数字。只收实测与厂商参考;估读请附推导式。

## 许可

本仓库以 MIT 许可发布(见 `LICENSE`)。本手册非 NVIDIA 官方文档;表中各模型的许可证以其官方说明为准。
