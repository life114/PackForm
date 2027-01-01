百构 PackForm
任何文件 → 对的格式 → 双击就用的独立程序。

v0.1 · Windows 10/11 · .NET Framework 4.x · C# · MIT

PackForm 是一个完全本地离线的格式转换与封装工具：自动识别 347 种格式，把文件转成需要的格式，或封装成双击即用的独立 EXE / 免安装应用。全程不上传文件，产物不依赖目标机预装环境。安卓模拟器、格式转换引擎、本地 AI 与智能体接口全部随软件自带，解压即用。

核心亮点
三种转化深度：格式转换（重新编码）、嵌套封装（原文件 + 运行时原样封进 EXE）、源码重建（规划中）
覆盖全面：图片、文档、电子书、音视频、压缩包、网页、Unity、PWA、APK 都能处理
自带运行环境：10 个格式引擎、媒体强化、4 个安卓镜像、Flash Player 34、Electron 43、Ollama 本地 AI
AI 与自动化：内置 AI 助手、AI 翻译、--ai 单次接口与 --mcp 服务器
能做什么
格式转换：347 种目标格式可选，拖拽自动识别，目标实时校验能否转换
游戏封包：Flash / Unity3D / HTML5 / PWA / APK，一键生成独立游戏 EXE
安卓游戏：内置 Android 9 / 11 / 12 / 15 四个镜像，默认 API 30（支持 32 位 ARM）
桌面工具：文件属性编辑器、SETUP 安装封包、覆盖前自动 .bak 备份
格式引擎：LibreOffice、Pandoc、FFmpeg、Calibre、WeasyPrint、Ghostscript、Tesseract、ExifTool、upscayl-bin、Whisper
媒体强化：RIFE 视频补帧、Real-CUGAN / waifu2x 动漫超分、HDR 元数据
AI 与自动化
AI 助手：独立聊天页，Enter 发送、Shift+Enter 换行；对话仅本次运行保留
AI 接口：关闭 / 本地 AI（127.0.0.1:11435，qwen2.5:1.5b）/ Ollama（11434）/ OpenAI 兼容
AI 翻译：文本或文档翻译，支持 8 种目标语言
智能体接口：--ai 与 --mcp，8 个动作、8 个 MCP 工具
AI 助手只回答问题、给出建议，不直接执行转换或封装；自动化请使用 --ai / --mcp
下载与运行
完整发行包为 5 卷 7z，合计约 6.72 GiB
全部下载到同一目录，只解压 PackForm-Windows-Full.7z.001
解压后约 19.9 GB，运行 PackForm.exe 即可
分卷 SHA-256 与校验方法见仓库 README
运行环境
Windows 10 / 11（x64），自带 .NET Framework 4.x
主程序约 650 KB，零安装；安卓通道需要 CPU 虚拟化支持
完整运行目录约 20 GB
许可与声明
PackForm 自研部分：MIT License
第三方组件按各自许可：Filee（MIT）、Ollama（MIT）、llama.cpp / Qwen / Android Emulator（Apache-2.0）、Electron / Chromium（MIT）等
Adobe Flash Player 34 是 Adobe 专有软件，使用与再分发请遵守 Adobe 条款
完整第三方声明见 THIRD-PARTY-NOTICES.md
