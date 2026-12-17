# 变脸变声 · face-swap-voice-changer

本地直播 **换脸 + 变声** 整合实时管线：Windows + NVIDIA GPU，一个 Web 控制台（`http://127.0.0.1:13008/`）一键操作。
换脸画面走 **OBS Virtual Camera**，变声声音走 **Voicemeeter** 虚拟麦克风（B1 母线），唇音对齐延迟 100–3000 ms 可调。

> ## 由两个核心包仓库有机合并而成
>
> | 部分 | 核心包仓库（各自可单独用） | 提供什么 |
> |---|---|---|
> | **脸** | [live-faceswap-core](https://github.com/xiayulei666/live-faceswap-core) | 实时换脸管线（YuNet 检测 → ArcFace → inswapper/hyperswap → GFPGAN 增强 → 贴回）· 虚拟摄像头推流/回路 · Web 控制台 · 模型清单 `requirement.md` |
> | **声** | [rvc-voice-changer](https://github.com/xiayulei666/rvc-voice-changer) | 本地 RVC v2 实时变声服务（HTTP API + Web 控制台，14101）· 命令行实时变声器 · 音色热切换 / 变调 / 前端降噪 / 文件变声 |
>
> **合并方式**（不是把两套工具并排摆着，而是接成同一条直播链路）：
>
> ```
> 摄像头/视频源 ─► 换脸管线 faceswap.py (MJPEG :13005) ─► vcam_pusher ─► OBS Virtual Camera ─► 直播/聊天软件【画面】
> 麦克风         ─► rvc-voice-changer 服务 (HTTP :14101) ─► Voicemeeter Input ─► Out B1 ─► 聊天软件的麦克风【声音】
>                         ▲                                              ▲
>                         └────── 统一 Web 控制台 :13008 一起启停/遥控 ──┘（选源脸 · 预览 · 音色/变调/降噪 · 噪声门 · 唇音对齐）
> ```
>
> - 本仓库的控制台（`scripts/webui.py`）第三栏通过 `scripts/voice_control.py` + `scripts/voice_rvc.py` 遥控变声服务：
>   启停、换音色、变调、索引比例、噪声门限、降噪档位、监听原声/变声后；
> - 唇音对齐：换脸管线延迟实测 47–151 ms（见下表），控制台里设 100–3000 ms 的
>   延迟补偿，让「脸」和「声」在直播里对得上；
> - 两边都能**独立运行**：只想要脸 → 用 [live-faceswap-core](https://github.com/xiayulei666/live-faceswap-core)；
>   只想要声 → 用 [rvc-voice-changer](https://github.com/xiayulei666/rvc-voice-changer)；
>   没装变声服务时第三栏状态显示「变声：未运行（变声服务没起来）」，换脸完全不受影响。
> - 本仓库 = 两者的**整合版**：同一个控制台、同一套启停/看门狗、同一份版本节奏（换脸 V1.x 的界面/参数 + 变声 V1.0 的服务对接）。

![控制台 - 深色主题](docs/screenshots/console_dark.png)

<details>
<summary>浅色主题（顶栏右侧按钮切换）</summary>

![控制台 - 浅色主题](docs/screenshots/console_light.png)

</details>

> 仓库里是**核心包**（代码 + 文档 + 合成素材 + 报告），**不含模型权重**（按 [requirement.md](requirement.md) 自己放）。
> 面向公开发布，仓库与 Release 中的包已剔除开发过程中的真人实拍画面与一次性开发脚本（见 [docs/介绍-核心包.md](docs/介绍-核心包.md)）。

---

## 这是什么

一条在本机跑的实时换脸管线，喂给摄像头/直播软件一个「换过脸」的摄像头设备：

```
摄像头 / 视频源（DShow / MSMF，MJPG）
        │
        ▼
换脸管线 scripts/faceswap.py
  ├─ 人脸检测 YuNet → ArcFace 对齐 → inswapper_128 换脸（或 hyperswap 整脸重绘）
  ├─ （可选）GFPGAN 1.4 人脸增强（可走 TensorRT）→ 人脸解析 region mask → 羽化贴回
  └─ MJPEG 出口  http://127.0.0.1:13005/stream
        │
        ▼
vcam_pusher.py → OBS Virtual Camera（QQ / 微信 / OBS / 直播软件里把它当摄像头选）
vcam_loopback.py ← 把虚拟摄像头读回来（控制台预览区「设备回路」）
```

Web 控制台 `scripts/webui.py`（默认 `http://127.0.0.1:13008/`）负责启停、选源脸、看预览、调参数。

### 功能一览

- **实时换脸**：YuNet 检测 + ArcFace 身份向量 + inswapper_128（默认）/ hyperswap_1a_256（整脸重绘，可选）；肤色对齐、源脸归一化、眼睛保护、贴回羽化
- **画质增强**：GFPGAN 1.4，可走 TensorRT EP（与 CUDA EP 输出一致）
- **虚拟摄像头**：`pyvirtualcam` 写 OBS Virtual Camera；也能直接用 OBS「浏览器源」连 MJPEG 流
- **Web 控制台**：三栏各自独立滚动 · 深 / 浅色主题切换 · 源脸选择 / 上传 / 删除 · 换脸 ↔ 直通 · 预览区（管线输出 / 设备回路，可拖拽缩放）· 翻转三档 · 采集分辨率档位（640×480 / 1280×720 / 1920×1080 / 2560×1440）· 唇音对齐延迟（100–3000 ms）· 运行日志
- **变声对接（可选）**：另一仓库 [rvc-voice-changer](https://github.com/xiayulei666/rvc-voice-changer)（本地 RVC v2 变声服务，HTTP 14101）+ Voicemeeter 的遥控界面（启停 / 音色 / 变调 / 相似度 / 噪声门限 / 监听原声与变声后）；**没装变声服务时换脸完全不受影响**
- **自检与验收脚本**：环境/模型自检、ArcFace 余弦身份迁移判定、产物级验收、延迟探针、帧率基准、A/B 对比

### 实测数据

本机：Windows 11 / i5-13600 / RTX 5070 Ti 16GB / Python 3.12。

| 项目 | 实测 | 条件 |
|---|---|---|
| 身份迁移（ArcFace 余弦） | 换脸后 vs 源身份 **0.855**，vs 原目标 0.131 | 静态图，inswapper |
| inswapper 单次前向 | 12–17 ms | 128×128，CUDA EP |
| 帧率（增强 + TensorRT，视频输入） | 640×480 **13.0** / 1280×720 **10.7** / 1920×1080 **8.1** / 2560×1440 **5.9** fps | `scripts/bench_resolution.py`，45 帧/档，人脸命中 1.0 |
| 帧率（无增强，1280×720） | 26.7 fps | 2026-12-13 实测，人脸 1077/1077 命中 |
| 帧率（摄像头原生 640×480，无增强） | 29.4 fps | 300 秒连续 8830 帧 |
| 画面端到端延迟 | 直通 0.8 ms / 换脸 47.4 ms / 换脸 + GFPGAN + TensorRT 150.7 ms | `scripts/measure_video_delay.py`；据此设唇音对齐（开增强选 90 ms、不增强选 190 ms） |

> 以上数字的条件（分辨率、是否增强、输入是视频还是摄像头）都在 [docs/开发记录.md](docs/开发记录.md) 里记了。
> 人脸没入镜时管线走快速路径，fps 会虚高——那不算数。

## 快速开始

**系统要求**：Windows 10 / 11 x64 · NVIDIA 显卡（显存 ≥ 8 GB，推荐 16 GB）· Python 3.12 x64 · 一个虚拟摄像头驱动（装 OBS Studio 即带 OBS Virtual Camera）· ffmpeg（可选，设备回路预览用）。

1. **取代码**：下载 Releases 里的 `face-swap-voice-changer_*.zip` 解压（路径别带中文和空格），或者直接 `git clone` 这个仓库（内容一致）。变声那一半另外从 [rvc-voice-changer](https://github.com/xiayulei666/rvc-voice-changer) 取（见下文「变声」节）。
2. **放模型**：核心包**不含模型**，按 [requirement.md](requirement.md) 下载 3 个必装模型（+ 2 个推荐）放进 `models\`。
3. **装依赖**（建 venv → CUDA 版 torch → 其余依赖 → 自检，一条命令）：

   ```powershell
   .\install_env.bat                          # 不走代理
   .\install_env.bat http://127.0.0.1:7897    # 需要代理时
   ```

   > `torch` 必须是 **cu128 GPU 版**：PyPI 默认给的是 `+cpu` 版，会让 onnxruntime-gpu **静默退回 CPU**（17 ms/帧 → 457 ms/帧）。`install_env.bat` 已用 `--force-reinstall --no-deps` 处理。
4. **自检**：

   ```powershell
   .\.venv\Scripts\python.exe scripts\selfcheck.py
   ```

   看到 `[PASS] CUDA EP 生效 — ['CUDAExecutionProvider', 'CPUExecutionProvider']` 和 `[PASS] 身份迁移成立` 才算过。
5. **启动**：双击 `start_webui.bat`（或 `.\.venv\Scripts\python.exe scripts\webui.py`）→ 浏览器打开 <http://127.0.0.1:13008/>。
   停止：`stop_webui.bat`。接到 OBS / 聊天软件：控制台里「开启虚拟摄像头」，相关软件的画面来源选 **OBS Virtual Camera**。

更细的安装与排错（`onnxruntime-gpu` 版本锁、CUDA DLL 顺序、pip 代理）看 [INSTALL.md](INSTALL.md)。

## 目录结构

```
├── README.md              本文件
├── requirement.md         ★ 核心包缺的模型：从哪下载、放哪、怎么校验
├── INSTALL.md             从零安装与常见问题
├── requirements.txt       Python 依赖（冻结版本；torch 单独按 GPU 版装）
├── install_env.bat        一键建环境并自检
├── start_webui.bat / stop_webui.bat    控制台启停
├── scripts/
│   ├── faceswap.py        主换脸管线（检测 / 换脸 / 增强 / 贴回 / MJPEG 出口）
│   ├── webui.py           Web 控制台（页面 + 控制 API + 看门狗，端口 13008）
│   ├── vcam_pusher.py     推 MJPEG 流进虚拟摄像头
│   ├── vcam_loopback.py   读回虚拟摄像头 → 页面「设备回路」预览
│   ├── mjpeg_sink.py      MJPEG HTTP 出口（端口 13005）
│   ├── runtime.py         CUDA DLL 引导（必须先于 import onnxruntime）
│   ├── selfcheck.py       环境 / 模型 / 身份迁移自检
│   ├── voice_*.py         变声遥控器 / 设备表 / 监听（对接外部变声服务）
│   └── test_*.py · bench_*.py · ab_*.py · diag_*.py   回归测试、基准、A/B、排查脚本
├── assets/                源脸素材（合成人像）、OBS 浏览器源页面、参考音频
├── outputs/               实验报告（JSON / TXT）与结论图
├── docs/                  需求说明书 / 开发记录 / 包说明 / README-换脸核心包.md（换脸核心包仓库首页源文）
└── models/                ← 不在仓库里（按 requirement.md 自己放）
```

## 文档索引

| 文档 | 讲什么 |
|---|---|
| [requirement.md](requirement.md) | **核心包缺的模型**：每个文件的官方下载地址（含国内镜像）、放置路径、SHA-256、`selfcheck` 判读、缺模型时各功能的降级表现 |
| [INSTALL.md](INSTALL.md) | 从零安装：系统要求、装依赖、模型速查、三个必踩的坑（`onnxruntime-gpu` 1.22、pip 代理、torch CPU 版）、接到 OBS / 微信 |
| [docs/需求说明书.md](docs/需求说明书.md) | 需求 → 实现逻辑 → 验证方式 |
| [docs/开发记录.md](docs/开发记录.md) | 开发记录（长）：跑法、踩坑表、输入契约、画质 A/B、帧率账目、每轮修复的证据与「还没验证的假设」 |
| [docs/介绍-核心包.md](docs/介绍-核心包.md) | 核心包内容清单、版本变更（V1.0 → V1.5）、还原方法 |
| [docs/介绍-全量包.md](docs/介绍-全量包.md) | 全量包（内含 4 GB 模型与录像产物）的说明 |
| [docs/README-换脸核心包.md](docs/README-换脸核心包.md) | 换脸核心包仓库 [live-faceswap-core](https://github.com/xiayulei666/live-faceswap-core) 的首页源文（正文相同，开头换成核心包定位、变声栏标为可选联动） |

## 变声（另一半：rvc-voice-changer）

变声本体在独立仓库 **[rvc-voice-changer](https://github.com/xiayulei666/rvc-voice-changer)**：本地 RVC v2 实时变声核心包
（HTTP API + Web 控制台 14101 + 命令行实时变声器；音色热切换 / 变调 / 前端降噪 / 文件变声，模型清单与一键安装脚本都在那个仓库里）。

本仓库的 `webui.py` 第三栏通过 `scripts/voice_control.py` + `scripts/voice_rvc.py` 遥控它：
启停服务、换音色、变调、索引比例、噪声门限、降噪档位、监听原声 / 变声后。
声音还要经过 **Voicemeeter**（虚拟声卡，B1 母线）送给聊天 / 直播软件——把它的**麦克风**选成 `Voicemeeter Out B1` 才听得到变声后的声音。

- **怎么接上**：按 rvc-voice-changer 的 [requirement.md](https://github.com/xiayulei666/rvc-voice-changer/blob/main/requirement.md) 放好模型、
  跑一次它的 `install_env.bat`，再双击它的 `启动变声服务.bat`（14101 起来后本控制台自动连上，状态灯变为可用）。
- **没装变声服务时**：第三栏状态显示「变声：未运行（变声服务没起来）」（点启动会提示找不到变声服务），换脸管线与控制台其它功能完全不受影响。
- **只想要脸**：直接用换脸核心包 [live-faceswap-core](https://github.com/xiayulei666/live-faceswap-core)（换脸部分与本仓库完全相同；变声栏在那边同样保留为可选联动）。

## 合规与授权（必读）

- 换脸模型权重（`ff_inswapper_128.onnx`、`buffalo_l/w600k_r50.onnx`、`hyperswap_1a_256.onnx`）来自 InsightFace / FaceFusion，为**仅非商用研究授权**。
  本项目当前是本地 POC / 内测，**商业直播带货不能直接使用这套权重**，需另行取得授权或换用可商用模型。
- `face_detection_yunet_2023mar.onnx`（Apache-2.0）、`gfpgan_1.4.onnx`（Apache-2.0）、`bisenet_resnet_34.onnx`（MIT）可商用。
- **模型权重不在本仓库内、也不随仓库再分发**，版权归各自发布者，使用前请阅读其原始授权。
- 使用换脸 / 变声请遵守当地法律法规：取得被替换人的肖像 / 声音授权；中国境内还须遵守《人工智能生成合成内容标识办法》（2025-09-01 施行）、《直播电商监督管理办法》等对 AI 生成内容标识的要求。
- 仓库中的示例素材（`assets/`）为**合成人像**，不涉及真人肖像权；README 截图里的预览画面为合成素材。

## 致谢

- [FaceFusion](https://github.com/facefusion/facefusion) —— 模型资产与换脸输入契约参考
- [InsightFace](https://github.com/deepinsight/insightface) —— inswapper / ArcFace 权重
- [OpenCV Zoo](https://github.com/opencv/opencv_zoo) —— YuNet 人脸检测
- [GFPGAN](https://github.com/TencentARC/GFPGAN) · [BiSeNet](https://github.com/CoinCheung/BiSeNet) —— 增强与人脸解析

## License

代码以 [MIT License](LICENSE) 开源；模型权重不在此许可范围内（见上「合规与授权」）。
