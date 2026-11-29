# video-to-camera-mov

把**普通电脑视频**转成**相机能直接播放的 MOV**。

首个验证机型：**Nikon Z5II**（1080p59.94 / H.265 / PCM24）。
方法本身与机型相关，但思路可迁移到其它消费级相机。

---

## ⚠️ 先读这一段

- **性能问题很大**：i5-12450H 上，**4 分钟的 59.94 视频约需 16 分钟**（编码占 97%+）；
  30fps 源改用 `--fps source` 约减半；分段并行 `--jobs 0` 已默认开，再省 1.4 倍（59.94 四段）
  到 2 倍（29.97 六段）。
  再快只能靠"降 `--preset` + 关掉别的程序"。
- 本项目是 **vibe coding 的产物**。
- **本项目内容由 AI 编写。**
- **不要用 GPU / 硬件编码器**，视频编码交给 **x265**（原因见下）。

---

## 下载（测试版 v0.1.0-beta.4）

Windows 10/11 x64，**不需要装 Python 或 ffmpeg**（ffmpeg/x265 已打进包里）：

- [video-to-camera-mov-v0.1.0-beta.4-win64.zip](../../releases/download/v0.1.0-beta.4/video-to-camera-mov-v0.1.0-beta.4-win64.zip)
  —— **推荐**：解压得到「相机视频转换器」文件夹（约 400 MB），启动快、好排错
- [video-to-camera-mov-v0.1.0-beta.4-onefile.exe](../../releases/download/v0.1.0-beta.4/video-to-camera-mov-v0.1.0-beta.4-onefile.exe)
  —— 只有一个文件，第一次启动要解压临时目录，慢一些
- `template-59.94-DSC_8955.MOV` / `template-29.97-DSC_8960.MOV`
  —— 两个相机模板单独也放了附件（zip 里本来就有），自己打包时放进 `templates\`

发布页：<https://github.com/waiw18/video-to-camera-mov/releases/tag/v0.1.0-beta.4>
发布说明：[docs/发布说明-v0.1.0-beta.4.md](docs/发布说明-v0.1.0-beta.4.md)
测试指引：[docs/测试指引-v0.1.0-beta.4.md](docs/测试指引-v0.1.0-beta.4.md)（包内的 `测试指引.txt` 是同一份）

> **码率**：15 Mbps 是推荐值；**5 Mbps 也真机验证可播**（2026-10-07，`DSC_8965`，43/43）。
> 早先"8 Mbps 相机不认"的记录**已作废**——那次没留下产物或日志，原因未查清、后来也没复现过。

图形界面 v0.1.0-beta.3 起只有两块：**① 来源（选择视频 / 合并视频 + 批量列表）→ ② 画质
（小体积 5 Mbps / 推荐 15 Mbps / 高画质 40 Mbps + 「转换完自动校验」）**，底部一条进度与
「开始转换」，跑完才出现「打开文件夹 / 拷到相机卡」。没有高级模式：真机锁定的项本来也不能改，
模板 / 封面 / 分段折进「更多选项 ▾」，日志默认收起。一次可以排多个文件，逐个转换、逐个校验，
每行显示「排队 → 转换 45% → 完成 · 43/43」，底部总进度按完成数算，全程可取消。
「合并视频」页支持多选与「添加文件夹…」：配对**按实际流类型**判定（ffprobe 读一遍），不靠文件名猜后缀，
所以 `-30064/-30232`、`-30080/-30280` 以及别的站点命名都能配；只有视频、只有音频、同组多视频都会给出明确提示。
合并产物写在程序自己的临时目录（不污染源目录），转完立刻删除。
输出帧率不用选：源是 30fps/29.97 自动按 29.97 输出，其余 59.94。
请按测试指引走一遍，
回传结果的方式也写在里面。包内还有一个 `自检.cmd`：把一段短视频拖到它上面，
就会自动跑三步自检（界面 → 单文件 59.94 流程 → 两个文件的批量流程）并把结果写成报告
（不需要人盯着点界面）；报告里的 `实际参数` 一行是程序真正传给转换核心的命令行。

---

## 它能解决什么

相机不接受"随便一个合法的 H.265 MP4/MOV"。实测有**三层判据**，
任何一层不符就播不了，而且失败表现不同：

- 提示 **"无法显示此文件"** → 相机私有元数据层（`NCDT`）有问题
- 能识别、进列表，但播放**一直加载** → 容器层或码流层有问题

要区分后两者：把**相机原生码流**装进自建容器后试播。能播则容器层无问题。

三层的原理、字段对照、失败模式，见 **[docs/principles.md](docs/principles.md)**。
面向普通读者的版本见 **[docs/blog-post.md](docs/blog-post.md)**。

---

## 快速开始

### 依赖

- **Python 3**（仓库里的脚本）
- **Pillow**（重建缩略图用）
- **ffmpeg / ffprobe**（需含 `libx265`）
- 一段**相机自己录的同分辨率 MOV**当作模板

ffmpeg 的定位顺序：环境变量 `CAMMOV_FFMPEG` / `CAMMOV_FFPROBE` → `PATH` → 常见安装位置。
找不到时可直接指定：

```powershell
$env:CAMMOV_FFMPEG  = "D:\ffmpeg\bin\ffmpeg.exe"
$env:CAMMOV_FFPROBE = "D:\ffmpeg\bin\ffprobe.exe"
```

### 转换

```powershell
python tools/video-to-camera-mov.py 你的视频.mp4 `
    --out DSC_0001.MOV `
    --template D:\card\DCIM\100NZ5_2\DSC_0001.MOV `
    --preset fast --bitrate 15M
```

**默认值就是真机验证通过的配方，不要额外加参数。** 尤其：

| 不要加 | 原因 |
|---|---|
| `--fps source` **配错模板** | 29.97 输出必须配 29.97 模板（`DSC_8960.MOV`），配 59.94 模板会播不了 |
| 没做 GOP 对齐的**老式分段并行**（v1）| 那时相机播到 20~35 秒会跳出；`--jobs 0`（v2）已修好 |
| `--duration`（截短）| 短文件快进越界时**有时**不夹紧（`DSC_9710` 只有 5 秒也能夹紧，现象不稳定，原因未查清）|

### 校验（强烈建议，必须 43/43）

```powershell
python tools/verify-output.py DSC_0001.MOV --template D:\card\DCIM\100NZ5_2\DSC_0001.MOV
```

校验项覆盖：容器布局、轨道结构、**时长自洽**、**分块尺寸（视频/音频都必须 0.5 秒）**、
`NCDT` 帧数与时间、缩略图（含**解码验证**）、**参数集与切片头逐字段**、整体解码。

> 参数集检查会 **trace 到 P 帧**。只检查首帧（IDR）会漏掉大部分差异——
> 本项目就因此放行过一个相机不认的文件。

### 拷卡

```powershell
python tools/copy-to-card.py DSC_0001.MOV      # 自动 SHA256 校验、编号冲突检测
python tools/copy-to-card.py --list
```

---

## ★ 三条硬约束（每条都有真机反例）

这三条是踩坑最多的地方，**改动前务必读完**：

| 项 | 必须 | 违反后的现象 |
|---|---|---|
| **`tkhd.duration`** | **保持模板原值**（示例模板是 `228228` / `228220`），**绝对不要改成"正确值"** | 快进超过文件末尾时相机**不夹紧 → 卡死** |
| **PTL tier** | **59.94 → `0`（Main）** | 改成 `1` → 相机直接判无效 |
| **分块** | 每 **0.5 秒**一块（59.94 = 30 帧；音频 24,024 样本）| 按"每 30 帧"算 → 29.97 全错，播到一半跳出 |

**关于 `tkhd.duration`**：它看起来"过期"（和真实时长不符），但相机把它当**可播放长度**
来夹紧快进目标。决定性证据：一个能播的文件与一个改过该字段的文件**全文件只差 6 个字节**
（两条轨道的 `tkhd.duration`），行为随之翻转。`verify-output.py` 已把它列为门禁项。

**关于分块**：相机的规律是**每 0.5 秒**，不是"每 30 帧"。
59.94 恰好 30 帧 = 0.5 秒，所以这个坑藏了很久；30fps 该是 15 帧一块。

---

## 常用参数

- `--template`：相机原片模板，**必填**
- `--preset fast`：x265 预设。`fast` 比 `medium` 约快 2.6 倍
- `--bitrate 15M`：码率。源是 720p 上采样时 15M 就够；**5M 也验证过可播**
  （体积约四成、画面偏软），更低的档位没有实测数据
- `--time now`：拍摄时间。默认当前时间；
  也可给 `"YYYY:MM:DD HH:MM:SS"`（本地时间）或 `keep`
- `--duration 30` / `--start 10`：只取一段（注意上面的短文件限制）
- `--no-thumbs`：不重建缩略图
- `--thumb-at 12.5`：缩略图取第 12.5 秒的画面（默认 `0` = 首帧；
  有 `--start` 时是相对截取起点的偏移）
- `--thumb-image 封面.jpg`：直接拿一张图片当缩略图（会按 3 种尺寸缩放后编成相机规格 JPEG）
- `--size 1920x1080` / `--fps 60000/1001`（默认）
- `--fps source`：**30fps / 29.97 源保持原速**（归一成相机的 `30000/1001` 时基），
  编码时间与体积都约减半；**必须同时把 `--template` 换成 29.97 的相机原片**
- `--jobs 0`：分段并行自动段数（GOP 对齐 v2；59.94→4 段、29.97→6 段，时长 <25 s 退单进程）
- `--pools N`：分段并行时每段的 x265 线程池（默认按段数均分；调大会欠码）

---

## 图形界面与打包

- `app/main.py` —— tkinter 图形界面（v0.1.0-beta.3 重做）：两张卡 + 一条状态栏，
  **没有高级模式**。① 来源 = 「选择视频 / 合并视频」页签 + 批量任务列表（输出名自动接
  `DSC_####` 最大编号）；② 画质 = 三行列表（5M / 15M / 40M）+「转换完自动校验（43 项门禁）」；
  底部进度条 + 状态行 + 开始/取消，跑完才出现「打开文件夹 / 拷到相机卡」。
  队列逐个执行，每行显示「排队 → 转换 N% → 完成 · 43/43」；输出帧率按源自动判定
  （30fps/29.97 → `--fps source` + 29.97 模板，其余 59.94），并行段数走 `--jobs 0`。
  「更多选项 ▾」里是模板 / 封面（默认自动：首帧纯色时退到第一个有内容的帧）/ 分段。
  另外带两个不需要人盯的自检入口（`--windowed` 打包后没有控制台，结果写进报告文件）：
  - `--selftest --report <文件>`：只把界面起起来，写一份控件自检报告后退出
  - `--auto <源视频> --outdir <目录> --outname DSC_0001.MOV --report <文件>
    [--auto2 <第二个源>] [--quality 0|1|2]`：整套转换 + 门禁跑一遍（`--auto2` 顺便冒烟队列）
- `app/build-exe.ps1` —— 用 PyInstaller 打包成 `dist\相机视频转换器\`（onedir）与单文件 exe
- 打包需要：装了 **PyInstaller + Pillow** 的 Python（可用 `CAMMOV_PYTHON` 指定）、
  `ffmpeg`/`ffprobe`、以及**你自己相机录的同规格模板**：`templates\DSC_8955.MOV`（59.94）
  与 `templates\DSC_8960.MOV`（29.97）（媒体文件不进仓库，必须自备）
- `design/前端设计稿-v1.html` —— 界面设计稿（双击可看，带三种状态的静态预览）
- `design/界面原型-v3-*.png` —— v0.1.0-beta.3 界面的三张截图（批量列表 / 合并视频 / 转换中）

---

## 工具清单

主链：

- `tools/video-to-camera-mov.py` —— 端到端转换
- `tools/verify-output.py` —— 校验门禁（43 项）
- `tools/make-camera-mov.py` —— 只做打包（码流 + PCM → MOV）
- `tools/hevc-ps.py` —— 位级改写 HEVC 参数集
- `tools/camera-jpeg.py` —— 相机风格 JPEG 编码
- `tools/boxio.py` —— MOV 盒子解析
- `tools/binpath.py` —— ffmpeg / ffprobe 定位

无损编辑与诊断：

- `tools/cut-mov.py` —— **无损截取**（码流原样搬运，只重建容器）
- `tools/camera-concat.py` —— 拼接相机原片（不重编码）
- `tools/copy-to-card.py` / `tools/clear-card.py` —— 拷卡 / 清卡
- `tools/make-variants.py` —— 批量生成参数集对齐程度不同的候选
- `tools/psdiff.py` —— 逐字段对比两个 MOV（含 P 帧切片头）
- `tools/ncdt-diff.py` / `tools/parse-nctg.py` —— `NCDT` 解析与对比
- `tools/byte-dump.py` / `tools/make-byte-doc.py` —— **逐字节展开成 Markdown**
- `tools/make-ref-doc.py` —— 从基准文件生成参数档案
- `tools/timecmp.py` / `tools/tail-diff.py` / `tools/chunk-tile.py` / `tools/sampletable.py`
- `tools/seek-test.py` / `tools/es-analyze.py` / `tools/patch-tkhd.py` / `tools/box-types.py`
- `tools/camera-gop-census.py` / `tools/frame-types.py` / `tools/gop-structure.py`
- `tools/camera-files-info.py` —— 一次列出多个相机文件的概要
- `tools/box-tree.py` / `tools/container-compare.py` / `tools/boxdiff.py`
- `tools/sample-diff.py` / `tools/sample-anatomy.py` / `tools/chunk-order.py`
- `tools/hvcc-diff.py` / `tools/trace-diff.py` / `tools/sps-prefix.py` / `tools/sps-sweep.py`
- `tools/check-candidates.py`

---

## 文档

- **[docs/principles.md](docs/principles.md)** —— 原理详解（三层判据、字段对照、失败模式）
- **[docs/blog-post.md](docs/blog-post.md)** —— 面向普通读者的专栏版
- **[docs/MOV转换指南.md](docs/MOV转换指南.md)** —— 使用指南
- **[docs/生成DSC_4521的参数.md](docs/生成DSC_4521的参数.md)** —— 基准文件完整参数档案
- **[docs/可用文件逐字节展开.md](docs/可用文件逐字节展开.md)** —— 可用文件逐字节展开
- **[docs/码流字段对齐-实测.md](docs/码流字段对齐-实测.md)** —— 参数集字段实测
- **[docs/相机GOP结构-实测更正.md](docs/相机GOP结构-实测更正.md)** —— GOP 结构实测
- **[docs/MOV与MP4结构差异.md](docs/MOV与MP4结构差异.md)** —— 容器格式差异
- **[docs/工作记录-2026-10-07-GUI30fps.md](docs/工作记录-2026-10-07-GUI30fps.md)** —— 30fps 进图形界面这轮的工作记录
- **[docs/工作记录-2026-10-07-彻夜之歌6部转卡.md](docs/工作记录-2026-10-07-彻夜之歌6部转卡.md)** —— 23.976 源批量转卡、长片容器修复与「不夹紧」现象记录
- **[docs/发布说明-v0.1.0-beta.4.md](docs/发布说明-v0.1.0-beta.4.md)** / **[docs/测试指引-v0.1.0-beta.4.md](docs/测试指引-v0.1.0-beta.4.md)** —— 这一版（修好「合并视频」的配对）的说明与一页纸测试指引
- **[docs/发布说明-v0.1.0-beta.3.md](docs/发布说明-v0.1.0-beta.3.md)** —— 上一版（界面重做 + 29.97 长片音频分块修复）
- **[docs/交接文档.md](docs/交接文档.md)** —— 相机硬约束、非显然取舍、门禁与常见坑（接手先读这份）
- **[docs/尼康ISO-BMFF子集-参考.md](docs/尼康ISO-BMFF子集-参考.md)** —— 从 Nikon 固件模拟器项目吸收的容器子集约束与证据纪律
- **[docs/相机固件-调研与取舍.md](docs/相机固件-调研与取舍.md)** —— 相机固件逆向项目调研、哪些用得上、哪些不走

---

## 已知局限

1. **必须重编码**，无法无损转封装（参数集须与相机一致）
2. **无法使用硬件编码器**：实测 NVENC 与相机差 16 个字段，
   其中 14 个改不了（CTU、最小编码块、TU 深度、SAO、AMP、PPS 开关、HRD）
3. **依赖相机原片作为模板**
4. **1080p59.94 与 1080p29.97 两档均已真机验证**（29.97 于 2026-10-07 打通：
   `--fps source` + 29.97 模板 `DSC_8960.MOV`，`DSC_9700` 相机播放正常）；4K 未实测
5. ~~**29.97（1080p30）暂未打通**~~ —— **2026-10-07 已打通并真机播放通过**（见上）
6. **短文件快进越界时是否夹紧不稳定**：`DSC_9710`（5 秒）能夹紧，更早的短片段不能，
   原因未查清；正式使用请传全长文件
7. **存在若干未对齐项**（显式量化表、SPS 内参考图像集、一个 PPS 开关），
   经验证不影响播放，属已知差异而非已解决
8. **结论为逆向推导**，非厂商文档，**固件更新后可能失效**
9. **码率**：15 Mbps 是推荐值，**5 Mbps 也真机验证可播**（`DSC_8965`）；
   早先"8 Mbps 相机不认"的记录**已作废**（没留产物、未复现），不是"低于 15M 就播不了"
10. **长片的缩略图 + 样本表会把 moov 撑出模板的固定偏移**：现在按相机自己的 128 KiB
    对齐规则把 `mdat` 抬高、并整体平移两个轨的 `co64` 表（`DSC_9710` 已验证能播、
    快进能夹紧）；"几十万样本 + 大缩略图"的极长片还没实测

---

## 许可

代码采用 **MIT**。见 [LICENSE](LICENSE)。

**依赖说明**：运行时用到的 **x265 是 GPL-2.0**。
仅通过子进程调用时不影响本项目许可；但若以打包形式**内置并分发** x265，
该分发物需按 GPL-2.0 处理。
