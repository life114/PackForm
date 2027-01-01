# 百构 PackForm

> 任何文件 → 对的格式 → 双击就用的独立程序。
> 百种格式，一键构造成独立程序。

[![GitHub](https://img.shields.io/badge/GitHub-life114%2FPackForm-181717?logo=github)](https://github.com/life114/PackForm)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows)](#系统要求与注意事项)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](#许可与第三方组件)

百构 PackForm 是一个完全本地离线的格式转换与封装工具：自动识别 **347 种格式**，把文件转成需要的格式，或者封装成双击即用的独立 EXE / 免安装应用。全程不上传文件，产物不依赖目标机预装环境。安卓模拟器、格式转换引擎、本地 AI 与智能体接口全部随软件自带，解压即用。

**347 种格式 · 三种转化深度 · 完整发行包自带全部引擎与组件 · AI 助手 / AI 接口 / MCP 智能体接口**

Windows 10 / 11 · .NET Framework 4.x · C# · MIT

---

## 下载即用：完整自包含发行版

从 [Releases](https://github.com/life114/PackForm/releases) 下载完整包，解压后即可使用，不需要再装 .NET、Python、Java、Node、LibreOffice、FFmpeg、Electron、Android SDK 或 AI 模型。

完整发行包以 7z 分卷发布，**必须把 5 个分卷全部下载到同一个目录**，然后只解压 `.7z.001`：

| 文件                             | 大小                         | SHA-256                                                            |
| ------------------------------ | --------------------------:| ------------------------------------------------------------------ |
| `PackForm-Windows-Full.7z.001` | 1,572,864,000 字节（1500 MiB） | `1278CAA8011653E7719CD9EE25D14CA3B4F0BB6F3C70B1B4FEEE0D00535BA213` |
| `PackForm-Windows-Full.7z.002` | 1,572,864,000 字节（1500 MiB） | `C67630A1AB2610380997B9BBD1E9CC920CD0966B3CE3D69A6C79CDD50E32A7F6` |
| `PackForm-Windows-Full.7z.003` | 1,572,864,000 字节（1500 MiB） | `2613A98BBBFFE97C16054A8912AF3DB210010602C66D6CE4A3A9BFE414078D3E` |
| `PackForm-Windows-Full.7z.004` | 1,572,864,000 字节（1500 MiB） | `FC9831BFD77B81CF120EC332FEDA837C4B7E9B914D620AED2D7BECFB84F5BD49` |
| `PackForm-Windows-Full.7z.005` | 924,048,145 字节（881.24 MiB） | `891FD8579B50BF4535B4EDCF154485BBE8F3B26976E0EBC32F2F9031C456D4A4` |

- 5 卷合计约 **6.72 GiB**，解压后约 **19.9 GB**（19,563 个文件）
- 用 7-Zip、WinRAR 或 Bandizip 解压 **`PackForm-Windows-Full.7z.001`**；`.002`–`.005` 会自动接上
- **不要单独解压 `.002`–`.005`，也不要给分卷改名**；缺少任意一卷都会解压失败
- 校验：`Get-FileHash .\PackForm-Windows-Full.7z.001 -Algorithm SHA256`，与上表比对

完整发行包包含全部引擎与软件组件：

- 主程序 `PackForm.exe`，全部 12 个栏目可用
- **csc 编译链**、**Electron 43**、**rcedit**
- **Adobe Flash Player 34 projector**、**Unity WebPlayer 4.7.2 插件包**
- **Ollama + `qwen2.5:1.5b`** 本地 AI 运行时（CUDA / Vulkan / CPU 后端）
- **10 个格式转换引擎** + RIFE / Real-CUGAN / waifu2x / HDR 媒体强化
- **Google Android Emulator** + platform-tools + **4 个安卓镜像**（API 28 / 30 / 31 / 35）
- `third_party\Filee` 格式内核源码与全部第三方许可文件

源码仓库只托管源码与文档（`runtime\`、`engines\`、`engine\` 等大体积运行时不进 Git）。

---

## 三种转化深度

| 标记       | 含义             | 内容变吗   | 例子                             |
| -------- | -------------- | ------ | ------------------------------ |
| 无标记      | 格式转换（内容重新编码）   | 重新编码   | `HEIC转PNG`、`DOCX转PDF`          |
| **（嵌套）** | 载荷原样内嵌 + 自带运行时 | 一个字节不变 | `图片阅件（嵌套）`、`APK转EXE（嵌套·安卓运行时）` |
| **（源码）** | 逻辑重建为目标平台程序    | 重新表达   | `PY转EXE（源码）`（规划中）              |

组合路线写作 `A转B → B转EXE（嵌套）`：先把冷门格式转成通用格式，再把通用格式原样封进独立程序。**格式会过时，平台会锁死；转换救内容，封装救运行**——PackForm 把两步接成一条流水线。

## 十二个栏目

| 栏目              | 做什么                                                                       |
| --------------- | ------------------------------------------------------------------------- |
| **转换**          | 拖文件自动识别 347 种格式；选目标格式 = 只转换，勾选「转换后封装成 EXE」再封装，「exe·嵌套」= 不转换直接封 EXE；目标实时校验 |
| **Flash游戏封包**   | SWF → 内嵌 Flash Player 34 projector 的独立 EXE，自动搬家 SharedObject 存档           |
| **Unity3D游戏封包** | WebGL → Electron 应用；WebPlayer → 时光胶囊（原文件 + 4.7.2 插件包）                     |
| **HTML5游戏封包**   | 本机文件 `file://` / 本机服务 `http://127.0.0.1` 二选一，存档互不干扰                       |
| **PWA游戏封包**     | manifest + Service Worker 双指纹识别，强制 `http://127.0.0.1`                     |
| **APK安卓游戏封包**   | APK → 双击即玩的 Windows EXE；4 个安卓镜像可选，可随行复制引擎                                 |
| **文件属性编辑器**     | 就地修改 exe / dll / scr / ocx 的版本信息、图标与 PE 时间戳（自动备份 `.bak`）                  |
| **SETUP 安装封包**  | 整个文件夹 → 带欢迎页、许可协议、快捷方式、文件关联、独立卸载器的安装程序                                    |
| **日志**          | 所有生成任务的完整过程；点「生成 / 封包」自动跳转                                                |
| **扩展引擎**        | 自检封装组件、安卓镜像、格式转换引擎与媒体强化引擎是否就位                                             |
| **AI 助手**       | 与「设置 → AI 接口」配置的模型对话；仅问答，不直接执行转换或封装                                       |
| **设置**          | 外观（12 强调色 + 浅 / 深，热切换）、预设、语言、AI 接口、使用说明、关于                                |

### 游戏封包通道

|          | HTML5                      | PWA                                  | Unity3D                                                 |
| -------- | -------------------------- | ------------------------------------ | ------------------------------------------------------- |
| 游戏逻辑     | 手写 JS/Canvas/DOM           | 手写 JS（同 HTML5）                       | C# → Mono→wasm                                          |
| HTML 的作用 | 游戏本体                       | 游戏本体                                 | 只是加载壳                                                   |
| 判定指纹     | index.html + 本地资源          | manifest + serviceWorker.register 双全 | `.unity3d` / `.unityweb` / wasm / `createUnityInstance` |
| 加载方式     | file:// 或 http://127.0.0.1 | 强制 http://127.0.0.1                  | 强制 http://127.0.0.1                                     |

投错门会自动识别并引导到正确分栏。

## 自带安卓运行时

`engine\` 内含 Google Android Emulator、platform-tools 与 4 个系统镜像：

| 镜像         | Android 版本 | API | ABI                                                        |
| ---------- | ---------- | --- | ---------------------------------------------------------- |
| Android 9  | API 28     | 28  | x86_64 / x86                                               |
| Android 11 | API 30（默认） | 30  | x86_64 / x86 / ARM64 / **32 位 ARM**（armeabi-v7a / armeabi） |
| Android 12 | API 31     | 31  | x86_64 / ARM64                                             |
| Android 15 | API 35     | 35  | x86_64 / ARM64                                             |

- APK 页的镜像下拉框默认 **Android 11（API 30）**，目前唯一支持 32 位 ARM 老游戏的镜像
- 命令行：`--image 30` 指定镜像，`--image auto` 按 APK 的 ABI 自动选择；启动器会校验镜像 ABI
- 每个 API 使用独立 AVD；自动创建横屏 1280×720 的 AVD、启动、安装、拉起、点掉旧版应用 / 全屏弹窗、12 秒确认进程存活、关窗即停 VM；二次启动复用已运行的实例
- 「engine 随行」/ `--with-engine` 只复制所选 API 的镜像（约 2.6–4.2 GB），目标机免装模拟器
- 实测：《要塞围城 / FORTRESS》（32 位 ARM）在 Android 11 安装并启动到主菜单
- 安卓通道需要 CPU 虚拟化支持（BIOS 开启 VT-x / AMD-V 等）

## 自带格式引擎与媒体强化

- **格式转换引擎 10 个**（全部随包就绪）：LibreOffice、Pandoc、FFmpeg、Calibre、WeasyPrint、Ghostscript、Tesseract、ExifTool、upscayl-bin、Whisper
- **媒体强化**：RIFE 视频补帧、Real-CUGAN / waifu2x 动漫超分、dovi_tool / hdr10plus HDR 元数据
- **硬件加速**：视频转码探测 NVENC / QSV / AMF；Ollama 自带 CUDA / Vulkan 后端；安卓模拟用 host GPU

---

## AI 助手与 AI 接口

### 界面内 AI 助手

左侧导航的「AI 助手」页提供欢迎页、示例问题、模型状态、消息气泡与输入区：

- Enter 发送，Shift + Enter 换行；可新建对话
- 对话只保留在当前页面，切换页面或重启后清空
- 回答由第三方模型生成，请自行判断
- 目前只回答问题和给建议，**不能直接执行转换或封装**；自动化请用 `--ai` / `--mcp`

### AI 接口（设置 → AI 接口）

| 提供方           | 说明                                                             |
| ------------- | -------------------------------------------------------------- |
| 关闭 AI         | 不联网                                                            |
| **本地 AI**（默认） | 软件自带 Ollama：`127.0.0.1:11435` + `qwen2.5:1.5b`，首次使用自动拉起，模型随包分发 |
| Ollama        | 连接自装实例（默认 `127.0.0.1:11434`），不可用时回退到自带实例                       |
| OpenAI 兼容     | 自定义 Base URL、API Key、模型（如 `https://api.deepseek.com/v1`）       |

- 可设置 Base URL、API Key、模型、超时（默认 60 秒）、测试连接
- **权限与开关**：允许写文件（默认开）、允许执行命令（默认关）、请求 / 返回日志（`%APPDATA%\PackForm\ai-log.txt`，API Key 打码）、离线模式（仅本机地址）
- 设置保存在 `%APPDATA%\PackForm\settings.cfg`
- 模型目录隔在软件内，不读写用户的 `%USERPROFILE%\.ollama`

### AI 翻译

`--ai` / `--mcp` 的 `translate` 可翻译文本和文档：非文本先经格式内核转 txt，再交给 Ollama 或 OpenAI 兼容接口；支持 `zh` / `en` / `ja` / `ko` / `fr` / `de` / `ru` / `es`。

---

## AI Agent / MCP 接口

```text
PackForm.exe --ai "{\"action\":\"detect\",\"input\":\"E:\\相册\\a.heic\"}"
PackForm.exe --ai --ai-file req.json
PackForm.exe --ai
PackForm.exe --mcp
```

- 单次调用输出一行 JSON；`--mcp` 是 stdio JSON-RPC 2.0 服务器
- 动作 8 个：`info` / `detect` / `convert` / `translate` / `pack` / `interpolate`（视频补帧）/ `upscale`（动漫超分）/ `engines`
- MCP 工具 8 个：`packform_info`、`packform_detect`、`packform_convert`、`packform_pack`、`packform_engines`、`packform_translate`、`packform_interpolate`、`packform_upscale`
- 可直接让 AI 检测格式、转换文件、封装 EXE、翻译文档、补帧、超分，并查询引擎状态

## 命令行

```text
PackForm.exe --cli <文件或目录> [输出目录] [--name n] [--icon f.ico]
             [--mode M] [--chromium] [--saveback] [--with-engine] [--image 30|auto]
```

- `--mode`：`auto` `image` `convert-image` `text` `markdown` `folder` `system` `arch` `apk` `apkrun` `swf` `electron` `doc-txt` `doc-pdf` `vfi` `cugan` `waifu2x`
- `--with-engine`：APK 产物随行复制所选安卓镜像
- `--image 30|auto`：指定安卓 API 镜像
- 退出码 0 = 成功，输出 `OK <产物路径>`

## 备份与覆盖

- 覆盖已有文件 / 旧产物前自动备份为 `<完整文件名>.bak`：`a.tar.gz` → `a.tar.gz.bak`
- 转换页有「备份原文件」按钮，可手动备份当前选中的单个文件
- 文件属性编辑器修改前自动备份 `.bak`

---

## 系统要求与注意事项

- Windows 10 / 11（x64）；自带 .NET Framework 4.x
- 347 种格式是识别注册表的数量，并非任意格式都能互转；以 `detect` / 目标框实时校验为准
- 不同 APK 的 JNI 兼容性不同，32 位 ARM 游戏优先 API 30
- Unity WebPlayer（`.unity3d`）通道是时光胶囊，不生成可直接运行的程序
- `PY转EXE（源码）` 规划中；现有 Python 通道为嵌套
- 旧版 Windows 10 的 WebP 图片解码可能需要「WebP 图像扩展」
- 修改已签名 exe / dll 会使签名失效，修改前默认备份 `.bak`

## 适合谁

- 想把 HTML / PWA / Unity / APK 游戏做成双击即用桌面程序的人
- 需要批量转换图片、文档、电子书、音视频、压缩包的人
- 想用本地 AI 翻译、AI 助手或 MCP 接入自动化流程的人
- 想给软件做带许可协议、快捷方式、文件关联和卸载器的安装包的人

## 项目链接

- GitHub 仓库：<https://github.com/life114/PackForm>
- Releases：<https://github.com/life114/PackForm/releases>

## 许可与第三方组件

- PackForm 自研部分：**MIT License**
- **Filee**（格式转换内核）：MIT，完整源码留档于 `third_party\Filee`
- **Ollama**：MIT；**llama.cpp**：Apache-2.0；**Qwen2.5-1.5B-Instruct**：Apache-2.0
- **Android Emulator / platform-tools**：Apache-2.0
- **Electron / Chromium**：MIT
- **LibreOffice** MPL-2.0；**FFmpeg** LGPL / GPL；**Pandoc** / **Calibre** GPL；**Ghostscript** / **Tesseract** / **ExifTool** 等按各自许可
- **Adobe Flash Player 34 projector**：Adobe 停更前最后版本，使用与再分发请遵守 Adobe 条款
- 完整第三方声明见 `THIRD-PARTY-NOTICES.md`
