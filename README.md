# FUJIFILM GFX100S · 机内三档数码裁切 & 人眼对焦增强（V1.9.4 + V1.8）

[![CI](https://github.com/joker08267/gfx100s-digital-crop-af/actions/workflows/ci.yml/badge.svg)](https://github.com/joker08267/gfx100s-digital-crop-af/actions/workflows/ci.yml)
[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](LICENSE)

适用于 **FUJIFILM GFX100S 原厂固件 2.13** 的非侵入式 **SD 卡软启动** 开源功能模块（基于 `v34` SD 启动框架），已在 GFX100S 实机验证通过，并已同步向上游提交 [xlxsui/gfx100s-firmware#5](https://github.com/xlxsui/gfx100s-firmware/pull/5)。

> **Non-invasive SD-boot extension for Fujifilm GFX100S (firmware 2.13)**: adds 3-step in-camera Still JPEG Digital Crop (**60MP / 40MP / 24MP**) with live EVF/LCD framing box, 1-click Fn cycler, and hardware **0.5s Postview crop** (preserving full 102MP `.RAF` RAW), plus **V1.8-SidePose** face HDR/side-face unlock and **R2 Lite V1.5** eye-AF rescue. Never flashes internal camera firmware; eject the SD card to boot stock 2.13.

<p align="center">
  <img src="docs/images/01-cover.jpg" width="32%" alt="GFX100S 数码裁切与人眼对焦封面" />
  <img src="docs/images/02-digital-crop.jpg" width="32%" alt="机内三档数码裁切功能详解" />
  <img src="docs/images/03-eye-af-credits.jpg" width="32%" alt="人像对焦升级与开源致谢" />
</p>

---

## 核心功能亮点

### 1. V1.9.4 机内三档数码裁切（一亿像素，一机四焦段）
- **三档 4:3 精确硬件居中裁切**（主图 JPG 硬件 RSZ 裁切，`.RAF` RAW 完整保留 102MP）：
  | 档位 | 等效倍率 | 主图 JPG 裁切像素 | 有效像素 | 复用的原厂框线档位 | `.RAF` RAW |
  |---|---:|---|---:|---|---|
  | 关闭 | `1.00×` | `11648 × 8736` | `101.8 MP` | `构图指南 = 关` | 完整 102MP |
  | **60MP** | `1.300×` | `8960 × 6720` | `60.21 MP` | `9 宫格` | 完整 102MP |
  | **40MP** | `1.596×` | `7296 × 5472` | `39.92 MP` | `24 宫格` | 完整 102MP |
  | **24MP** | `2.057×` | `5664 × 4248` | `24.06 MP` | `HD 取景框` | 完整 102MP |
- **EVF & LCD 实时居中裁切框线**（`src/digital_crop/crop_osd.c`）：替换 4 组 Group-A 构图指南绘制器，在 EVF 与 LCD 上按真实取景矩形同步绘制居中框线。
- **一键 Fn 四档秒切**（`src/digital_crop/crop_fn.S`）：复用菜单 **「景深预览」**（`UI_FUNC_SET_DOF`，ID `5`），每按一次循环切换 `关闭 102MP → 60MP → 40MP → 24MP → 关闭`，兼容 GF 自动镜头与无触点手动镜头。
- **0.5 秒 / 1.5 秒拍后回放硬件裁切**（`src/digital_crop/crop_postview.c`）：在拍后回放送显前（`0x022D0370`）以系统规范锁序调用富士原厂 **Display RSZ 2 号引擎（`0x022A0B1C`）** 居中裁切回写，拍后 0.5 秒回放直接与取景框线、成片 JPG 视野一致。
- **原厂模式安全隔离**：开启相机原厂 **35mm 格式模式** 或切换至 **视频模式** 时，裁切逻辑、框线、一键 Fn 与拍后回放钩子均自动旁路。

### 2. V1.8-SidePose 侧脸／抗大光比与 R2 Lite V1.5 眼部补搜
- **4 象限全天候人脸检测 Gamma LUT**：保留原厂 `tone=1/2` 暗部提亮曲线，针对高光溢出与逆光大光比重塑 `tone=3/4` 曲线并优化扫描优先级；
- **侧脸姿态解锁**：解锁 `sample_face` 采样限制与 4 条 ARM32 侧脸姿态角约束指令，改善转头与侧脸丢框；
- **R2 Lite V1.5 轻量级眼部补搜**（`src/eye_search/r2lite_v18/`）：约 `11.2 KiB` INT8 量化 CNN，在 X-Processor 4 上单次前向约 `12.5 ms`，支持全部 12 个滚转角与近距大脸，仅在原厂搜眼漏检时经原生 6px `verify()` 复核后补回眼点。

---

## 相机内一键设置方法

1. 使用 SD 卡扩展方式软启动相机（关机插卡 → **向内按下后拨轮 + 按住 AF-ON** → 拨动电源开关）。
2. 进入相机菜单：**设置 → 按键/拨盘设置 → 功能（Fn）设置**，将任意顺手的 Fn 键设为 **「景深预览」**。
3. 正常取景时按一下该 Fn 键，即可在 `关闭(102MP) → 60MP → 40MP → 24MP` 之间循环切换；建议同时在显示设置中开启 **图像显示 = 0.5 秒**，拍后即可直接看到裁切视野回放。

> 详细固件地址映射、代码洞预算、静态栈分析与验证记录请见：[docs/数码裁切与V1.8人眼优化.md](docs/数码裁切与V1.8人眼优化.md)

---

## 仓库目录结构

```text
├── src/
│   ├── digital_crop/           # V1.9.4 数码裁切核心 C / ARM32 源码
│   │   ├── crop_rsz.S          # 静态主图 JPG 硬件 RSZ 裁切钩子 (0x0229F8E8)
│   │   ├── crop_osd.c          # EVF / LCD 四组 OSD 居中裁切框线绘制器 (0x03EB8980)
│   │   ├── crop_fn.S           # 「景深预览」一键 Fn 循环切换器 (0x020DF2BC)
│   │   └── crop_postview.c     # Display RSZ #2 0.5s 拍后回放硬件裁切 (0x022D0370 -> 0x03EB8E00)
│   └── eye_search/r2lite_v18/  # V1.8 R2 Lite V1.5 轻量 INT8 眼部补搜源码与权重
├── scripts/digital_crop/
│   ├── patch_v194.py           # 可复现编译与补丁注入脚本（含白名单字节范围校验）
│   └── verify_v194.py          # Unicorn ARM32 指令级全量仿真验证套件
├── tests/
│   └── test_digital_crop.py    # 零依赖标准库单元测试（CI 默认运行）
└── docs/
    ├── 数码裁切与V1.8人眼优化.md  # 完整技术架构与操作说明
    └── images/                 # 图文海报展示
```

---

## 离线构建与验证

> **合规声明**：本仓库**仅包含开源代码、构建脚本与文档，不包含任何富士官方固件（`.DAT`）或已打包的二进制文件（`FFINIT.BIN` / `FFBOOT.BIN`）**。请用户自行从富士官网下载 GFX100S 2.13 原厂固件并结合上游打包工具复现。

```bash
# 1. 运行标准库单元测试（无需外部依赖）
python -m unittest discover -s tests -v

# 2. 编译并注入 V1.8 + V1.9.4 补丁至已解包的 GFX100S 2.13 RAM 映像
python scripts/digital_crop/patch_v194.py \
  --input-bin <decoded_2.13_v34.bin> \
  --output-bin <patched_v194.bin> \
  --clang <path/to/armv7-clang>

# 3. 运行 Unicorn ARM32 指令级验证（主图 RSZ / XP4 缩放核 / OSD / Fn / 0.5s 拍后回放）
python scripts/digital_crop/verify_v194.py --patched-bin <patched_v194.bin>
```

---

## 特别致谢 / Acknowledgements

本项目的全部工作均建立在开源社区先驱作者的卓越研究之上，特此致以最诚挚的感谢：

- 特别感谢 **[@xlxsui](https://github.com/xlxsui)**（[xlxsui/gfx100s-firmware](https://github.com/xlxsui/gfx100s-firmware)）：开创并开源了 GFX100S 2.13 非侵入式 SD 卡软启动框架、可复现打包验证链、`v34` 原生人眼补搜架构与诊断日志体系（本成果亦已提交 [PR #5](https://github.com/xlxsui/gfx100s-firmware/pull/5) 回馈上游）；
- 特别感谢 **[@YutingXu](https://github.com/YutingXu)**（[YutingXu/GFX100SFirmwarePatch](https://github.com/YutingXu/GFX100SFirmwarePatch)）：提供了宝贵的 GFX100S 固件逆向研究思路与 KCF2 追踪参数等重要参考；
- 同时感谢 [FujiMod](https://github.com/justjake/fujimod) 的 XP4 SD 快速启动载荷与 [moeKiwiSAMA](https://github.com/moeKiwiSAMA/gfx100s-emulator) 的仿真环境基础工作。

## 许可协议 / License

本项目采用与上游一致的 **GPL-2.0-only** 协议开源，详见 [LICENSE](LICENSE)。使用本软件的风险由使用者自行承担。
