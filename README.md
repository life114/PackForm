# 百构 PackForm

> 任何文件 → 对的格式 → 双击就用的独立程序。
> 百种格式，一键构造成独立程序。

**Windows 10/11 · .NET Framework 4.x · C# · MIT**

PackForm 是一条完全本地离线的文件流水线：自动识别 **347 种格式**，按你要的「转化深度」选择路线——格式转换、封装成独立 EXE、或封包成免安装应用；全程不上传任何文件，产物不要求目标机安装任何东西。它还自带安卓模拟器、格式转换引擎、本地 AI 与智能体接口，解压即用，零安装。

**完整发行包包含全部引擎与软件组件：** csc 编译链、Electron 43、rcedit、Adobe Flash Player 34 projector、Unity WebPlayer 4.7.2 插件包、Ollama + qwen2.5:1.5b（含 CUDA / Vulkan / CPU 后端）、10 个格式转换引擎与 RIFE / Real-CUGAN / waifu2x / HDR 媒体强化引擎、Google Android Emulator + platform-tools + 4 个安卓系统镜像（API 28 / 30 / 31 / 35）、Filee 格式内核源码与全部第三方许可文件。

---

## 三种转化深度

| 标记       | 含义                    | 例子                             |
| -------- | --------------------- | ------------------------------ |
| 无标记      | 格式重新编码                | `HEIC转PNG`、`DOCX转PDF`          |
| **（嵌套）** | 载荷原样内嵌 + 自带运行时，一个字节不变 | `图片阅件（嵌套）`、`APK转EXE（嵌套·安卓运行时）` |
| **（源码）** | 逻辑重建为目标平台程序（规划中）      | `PY转EXE（源码）`                   |

组合路线可写成 `A转B → B转EXE（嵌套）`——先把冷门格式救成通用格式，再把通用格式原样封进独立程序。

## 十二个栏目

- **转换**：拖文件自动识别，347 种目标格式可选；选格式只转换，勾选「转换后封装成 EXE」再封装；目标实时校验
- **Flash游戏封包**：SWF → 内嵌 Flash 34 projector 的独立 EXE，自动搬家 SharedObject 存档
- **Unity3D游戏封包**：WebGL → Electron 应用；WebPlayer → 时光胶囊
- **HTML5游戏封包**：本机文件 / 本机服务两种加载方式，各自独立存档
- **PWA游戏封包**：manifest + Service Worker 双指纹识别，强制本机服务协议
- **APK安卓游戏封包**：APK → 双击即玩的 Windows EXE，4 个安卓镜像可选
- **文件属性编辑器**：就地改 exe / dll 的版本信息、图标与 PE 时间戳
- **SETUP 安装封包**：整个文件夹 → 带欢迎页、协议、卸载器的安装程序
- **日志**、**扩展引擎**、**AI 助手**、**设置**

## 游戏封包：严格分流

|          | HTML5                      | PWA                                  | Unity3D                                                 |
| -------- | -------------------------- | ------------------------------------ | ------------------------------------------------------- |
| 游戏逻辑     | 手写 JS/Canvas/DOM           | 手写 JS（同 HTML5）                       | C# → Mono→wasm                                          |
| HTML 的角色 | 游戏本体                       | 游戏本体                                 | 只是加载壳                                                   |
| 判定指纹     | index.html + 本地资源          | manifest + serviceWorker.register 双全 | `.unity3d` / `.unityweb` / wasm / `createUnityInstance` |
| 加载方式     | file:// 或 http://127.0.0.1 | 强制 http://127.0.0.1                  | 强制 http://127.0.0.1                                     |

投错门会自动识别并引导到正确分栏。

## 自带安卓运行时

- `engine\` 内含 Google Android Emulator、platform-tools 与 **4 个系统镜像**：Android 9 / 11 / 12 / 15（API 28 / 30 / 31 / 35）
- APK 页镜像下拉框默认 **Android 11（API 30）**，它是目前唯一支持 32 位 ARM（armeabi / armeabi-v7a）的镜像；另有 x86、ARM64 镜像
- 启动器按 APK 的 ABI 校验镜像、自动创建 AVD、安装并拉起、自动点掉旧版应用/全屏弹窗、12 秒确认进程存活、关窗即停 VM
- 每个 API 使用独立 AVD，二次启动复用已运行的实例
- 「engine 随行」只复制所选镜像（约 2.6–4.2 GB），目标机完全免装模拟器
- 实测：《要塞围城 / FORTRESS》（32 位 ARM）在 Android 11 上安装并启动到主菜单

## 自带格式引擎与媒体强化

- **格式转换引擎 10 个**（全部随包就绪）：LibreOffice、Pandoc、FFmpeg、Calibre、WeasyPrint、Ghostscript、Tesseract、ExifTool、upscayl-bin、Whisper
- **媒体强化**：RIFE 视频补帧、Real-CUGAN / waifu2x 动漫超分、dovi_tool / hdr10plus HDR 元数据
- **硬件加速**：视频转码自动探测 NVENC / QSV / AMF；Ollama 自带 CUDA / Vulkan 后端；安卓模拟用 host GPU

## AI 助手与 AI 接口

- 左侧「AI 助手」页：欢迎页、示例问题、模型状态、消息气泡；Enter 发送、Shift+Enter 换行；仅保留本次运行
- 设置 → AI 接口提供四种模式：
  - **关闭 AI**
  - **本地 AI（默认）**：自带 Ollama，`127.0.0.1:11435` + `qwen2.5:1.5b`，首次使用自动拉起，模型随包分发
  - **Ollama**：连接自装实例 11434，不可用时回退自带
  - **OpenAI 兼容**：自定义 Base URL、API Key、模型
- 可设超时（默认 60 秒）、测试连接、允许写文件（默认开）、允许执行命令（默认关）、请求日志、离线模式（仅本机地址）
- 设置保存在 `%APPDATA%\PackForm\settings.cfg`，日志在 `%APPDATA%\PackForm\ai-log.txt`（API Key 打码）
- AI 助手只回答问题和给建议，**不能直接执行转换或封装**；自动化用下面的 `--ai` / `--mcp`

### AI 翻译

`--ai` / `--mcp` 的 `translate` 可以翻译文本和文档：非文本先经格式内核转 txt，再交给 Ollama / OpenAI 兼容接口；支持 `zh/en/ja/ko/fr/de/ru/es`。

## 智能体接口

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

`--mode`：`auto` `image` `convert-image` `text` `markdown` `folder` `system` `arch` `apk` `apkrun` `swf` `electron` `doc-txt` `doc-pdf` `vfi` `cugan` `waifu2x`。

## 备份与覆盖

- 覆盖已有文件 / 旧产物前自动备份为 `<完整文件名>.bak`：`a.tar.gz` → `a.tar.gz.bak`
- 转换页有「备份原文件」按钮，可手动备份当前选中的单个文件
- 文件属性编辑器修改前自动备份 `.bak`

## 个性化

- 12 种强调色 + 浅色 / 深色主题，热切换
- 中 / 英文界面与文档
- 平滑滚动、空列表操作提示、输入框示例提示

## 运行环境

- Windows 10 / 11（x64），自带 .NET Framework 4.x
- 完整运行目录约 20 GB（不含 `out\`）：4 个安卓镜像约 13.5 GB、格式引擎约 3.3 GB、AI 运行时约 2.5 GB
- 主程序 `PackForm.exe` 约 650 KB，零安装；整个目录拷走即用
- 安卓通道需要 CPU 虚拟化支持

## 已知事项

- 347 种格式是识别注册表的数量，并非任意格式都能互转；以 `detect` / 目标框实时校验为准
- 不同 APK 的 JNI 兼容性不同，32 位 ARM 游戏优先 API 30
- Unity WebPlayer（`.unity3d`）通道是时光胶囊，不生成可直接运行的程序
- `PY转EXE（源码）` 目前规划中；现有 Python 通道为嵌套
- 旧版 Windows 10 的 WebP 图片解码可能需要「WebP 图像扩展」
- 修改已签名 exe / dll 会使签名失效，修改前默认备份 `.bak`

## 许可与第三方组件

- 本项目自研部分：**MIT License**
- **Filee** 格式转换内核：MIT，完整源码留档于 `third_party\Filee\`
- **Ollama**：MIT；**llama.cpp**：Apache-2.0；**Qwen2.5-1.5B-Instruct**：Apache-2.0
- **Android Emulator / platform-tools**：Apache-2.0
- **Electron / Chromium**：MIT
- **LibreOffice** MPL-2.0、**FFmpeg** LGPL/GPL、**Pandoc** GPL、**Calibre** GPL、**Ghostscript** / **Tesseract** / **ExifTool** 等按各自许可
- **Adobe Flash Player 34 projector**：Adobe 停更前最后版本，仅用于老游戏保存；使用与再分发请遵守 Adobe 条款
- 完整第三方声明见 `THIRD-PARTY-NOTICES.md`
