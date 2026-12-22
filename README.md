# FUJIFILM GFX100S · 机内数码裁切 + 硬件黑柔/柔焦 + 人眼对焦增强（V1.9.7 + V1.8）

[![CI](https://github.com/joker08267/gfx100s-digital-crop-af/actions/workflows/ci.yml/badge.svg)](https://github.com/joker08267/gfx100s-digital-crop-af/actions/workflows/ci.yml)
[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](LICENSE)

适用于 **FUJIFILM GFX100S 原厂固件 2.13** 的非侵入式 **SD 卡软启动** 开源功能模块（基于 `v34` SD 启动框架），已在 GFX100S 实机验证通过，核心裁切与对焦成果亦已同步向上游提交 [xlxsui/gfx100s-firmware#5](https://github.com/xlxsui/gfx100s-firmware/pull/5)。

> **Non-invasive SD-boot extension for Fujifilm GFX100S (firmware 2.13)**: adds (1) 3-step in-camera Still JPEG Digital Crop (**60MP / 40MP / 24MP**) with live EVF/LCD framing box, 1-click Fn cycler, and hardware **0.5s Postview crop**; (2) **V1.9.7 102MP hardware Black Pro-Mist 1/2 (`Clarity -4`) & Classic Soft Focus (`Clarity -5`)** via X-Processor 4 Clarity Vector DSP LUT remapping; and (3) **V1.8-SidePose** face HDR/side-face unlock + **R2 Lite V1.5** eye-AF rescue (`scale >= 40px`). Preserves full 102MP `.RAF` RAW & all Film Simulations; never flashes internal camera firmware.

<p align="center">
  <img src="docs/images/04-softglow-compare.jpg" width="48%" alt="V1.9.7 机内 1 亿像素硬件黑柔与经典柔焦实拍" />
  <img src="docs/images/01-cover.jpg" width="48%" alt="GFX100S 数码裁切与人眼对焦封面" />
</p>
<p align="center">
  <img src="docs/images/02-digital-crop.jpg" width="48%" alt="机内三档数码裁切功能详解" />
  <img src="docs/images/03-eye-af-credits.jpg" width="48%" alt="人像对焦升级与开源致谢" />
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

### 2. V1.9.7 机内一亿像素硬件黑柔 1/2（`-4`）& 经典柔焦（`-5`）
- **为什么不用 `Adv. Filter` 柔焦？**：反汇编审计确认 GFX100S 2.13 内部 `Adv. Filter -> Soft Focus` 的底层像素核心（`0x022B5570` / `0x022B5638`）已被富士编译为空桩（`return 1;`），而 **清晰度（Clarity）引擎** 100% 完整，独占 `pool 0x53`（768 MB）102MP 多尺度模糊金字塔（最小层 `192×144` = `1/64` 尺度，天然匹配光学柔光镜光晕半径）与 X-Processor 4 向量 DSP（`0x011E2550`）。
- **单指令无损挂钩**（`src/soft_glow/clarity_softglow.c`，仅替换 `0x022A161C` 单条 `BL`）：在向量 DSP 执行前重塑 256 字节有符号亮度权重 LUT，自动继承真机 EEPROM 极性与基准缩放并安全限幅在 `[-124, +124]`：
  | 相机「清晰度」档位 | 改造后效果 | 特点与适用场景 |
  |---|---|---|
  | **`-3 ~ +5`** | 原厂清晰度（逐字节不变） | 日常使用完全不受影响 |
  | **`-4`** | **黑柔 1/2（Black Pro-Mist 1/2）** | 深暗部（`Y=0..24`）锁紧在 `0.00×..0.22×` 保持黑位通透不发灰；中灰放行光晕（`1.06×..1.94×`）；高光强化至 `2.81×` 电影感溢光 |
  | **`-5`** | **经典柔焦（Soft Focus）** | 全画面 `1.00×..2.00×` 奶油柔焦氛围 + 高光 `3.00×` 梦幻弥散，风格致敬富士柔焦滤镜 |
- **全管线无缝兼容**：位于 `RAW 保存 (0x17) → 胶片模拟 (0x10) → Clarity (0x59..0x66) → 数码裁切 (0x1a) → 0.5s 拍后回放 (0x24)` 黄金位置——**完整保留 1 亿像素 `.RAF` RAW、支持全部胶片模拟、兼容 60/40/24MP 数码裁切与机内 `RAW 转换`**！（注：与原厂清晰度一致，需处于单张拍摄 `S` 模式；可长按 `Q` 键把 `清晰度` 放入快捷菜单或绑定至 `C1～C6`）。

### 3. V1.8-SidePose 侧脸／抗大光比与 R2 Lite V1.5 眼部补搜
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
│   ├── soft_glow/              # V1.9.7 机内 1 亿像素硬件黑柔 1/2 (-4) & 经典柔焦 (-5)
│   │   └── clarity_softglow.c  # recfClarityStill 256B LUT 重塑钩子 (0x022A161C -> 0x03EB92E0)
│   └── eye_search/r2lite_v18/  # V1.8 R2 Lite V1.5 轻量 INT8 眼部补搜源码与权重 (scale >= 40px)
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
