# To-Name 1.0.0

To-Name 是由午砚开发的免费非商业使用工具（非开源软件），帮助你把英文素材文件名批量整理成清晰的中文标签命名：先预览确认再改名，改错可一键撤销。

本页提供 **Windows 10/11 x64（1.0.0 正式版候选）** 与 **Mac Apple Silicon（测试版）** 安装包，以及配套的 **离线翻译包**。普通联网用户**只需下载对应平台的一份安装包**（EXE 或 DMG）即可；只有自动下载模型失败或需要离线使用时，才需要额外下载离线翻译包。

## 一、安装包与离线包下载（主文件共 4 个）

| 平台与用途 | 文件 | 大小 | SHA-256 | 下载 |
|---|---|---:|---|---|
| **Windows 10/11 x64 安装程序**（正式版候选，内置 llama.cpp） | `To-Name-Setup-1.0.0-x64.exe` | 52,025,714 B | `638f82c8756a218279d476d0aff4e1ec1d692b00d2644633d955418f9c74e1b1` | [下载安装程序](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Setup-1.0.0-x64.exe) |
| **Mac Apple Silicon 测试版安装包** | `To-Name-1.0.0-macOS-arm64.dmg` | 39,263,983 B | `21f0d1e60681ac95c061ec4c546afcd14a558622a7e367164dd6313fce67c4c1` | [下载测试版](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-1.0.0-macOS-arm64.dmg) |
| **Windows 离线翻译包**（含 3B 模型，配合内置 llama.cpp 使用） | `To-Name-Windows-Offline-Qwen2.5-3B.zip` | 2,104,954,175 B | `245c68449b2d96216b3716abe66945b2ad3820be33dc4feabfe602a32965d356` | [下载离线翻译包](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Windows-Offline-Qwen2.5-3B.zip) |
| **macOS 离线翻译包**（含 Ollama 引擎及 3B 模型） | `To-Name-macOS-Offline-Qwen2.5-3B.zip` | 2,125,277,541 B | `1d81efa468b2de772cc33ea179c79ca80d1519eb921c3696fd45359c048592bd` | [下载离线翻译包](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-macOS-Offline-Qwen2.5-3B.zip) |

- **Mac Intel（x86_64）暂不提供下载**；Windows 与 Mac 的离线翻译包内容不同，**不能交叉使用**。
- **本页共 9 个附件**：上述 4 个主文件 + `SHA256SUMS.txt`（统一列出这 4 个文件的 SHA-256）+ `release-manifest.json`（发布清单）+ 3 份许可材料（`LICENSE.txt`、`THIRD_PARTY_NOTICES.md`、`To-Name-Licenses-1.0.0.zip`）。
- **校验方法**：Windows 在命令提示符运行 `certutil -hashfile <文件名> SHA256`；Mac 在终端运行 `shasum -a 256 <文件名>`，或在下载目录运行 `shasum -a 256 -c SHA256SUMS.txt`（未下载某个大文件时报该文件缺失属正常现象，可只核对已下载的文件）。
- 页面底部 GitHub 自动生成的 `Source code (zip)` / `Source code (tar.gz)` 只是说明文档仓库的自动归档，**不是软件安装包**，也不包含软件自研源码。

## 二、安装与首次打开

### Windows 10 / 11 x64
- 双击 `To-Name-Setup-1.0.0-x64.exe` 安装，内置 llama.cpp 本地推理引擎，**无需预装 Python 或 Ollama**。
- 安装包未购买商业代码签名证书，若出现 Windows SmartScreen 提示，请在核对 SHA-256 后选择「更多信息 → 仍要运行」。
- 安装向导「准备本机智能翻译」页会优先复用本机已有可用模型（含本机其他回环端口上的 Ollama 模型）；无可用模型时默认推荐 Qwen2.5-3B（支持国内线路、断点续传与试译确认）。

### Mac Apple Silicon（测试版）
- 建议 macOS 14 或更高版本。打开 DMG 将 To-Name 拖入「应用程序」。
- 本测试版采用 **ad-hoc 临时签名**（未使用 Apple Developer 证书、未做 Apple 公证；已通过 `codesign --verify --deep --strict` 校验）。首次打开请在「应用程序」中右键（或按住 Control 点击）选择「打开」，或到「系统设置 → 隐私与安全性」允许打开。
- Mac 使用本机 Ollama 或软件专用 Ollama 运行时运行模型，与 Windows 内置 llama.cpp 引擎不同。

## 三、离线翻译包：放置位置、自动识别与重新检测

两份 ZIP 都**无需手动解压**。建议预留至少约 5 GB（Mac 约 5.2 GB）可用磁盘空间。

- **Windows**：
  1. 下载 `To-Name-Windows-Offline-Qwen2.5-3B.zip` 后放在系统 **「下载」** 文件夹，或放在 `To-Name-Setup-1.0.0-x64.exe` 同一文件夹（保持原文件名最省心）。
  2. **自动识别**：安装向导「准备本机智能翻译」页会自动扫描并显示 `本地离线包 · 已找到·待校验 · 无需下载`，选中后点 **「校验并试译」**；已安装软件则在「设置 → 本机翻译…」确认后点 **「一键准备（无需下载）」**。
  3. **重新检测**：如果 ZIP 是在打开页面后才下载完或移动进来的，点一次 **「重新检测」** 即可同时重探本机服务并重扫离线包，无需重启或重开窗口（安装向导页点击后下拉选中项会重置为首项，请重新确认选中离线包行；已安装软件窗口内会保留手选，并有「选择本地离线包」手动入口）。
  4. 导入落盘完成后，源 ZIP 或外置硬盘移走也不影响离线使用。
- **macOS**：在首启引导模型准备步或「设置 → 本机翻译…」窗口点击常驻 **「导入离线包」** 按钮，直接选中完整 `To-Name-macOS-Offline-Qwen2.5-3B.zip` 导入；也可用「重新检测」刷新自动发现状态。导入只写入软件专用运行时与模型库，不覆盖外部 Ollama。
- 当前 1.0.0 软件内点击「下载离线翻译包」文字链接显示的是放置位置与许可说明（不自动打开浏览器），请通过上方表格或本页附件直接下载 ZIP，识别与导入不受影响。

## 四、平台验收状态（如实说明）

- **Windows x64（正式版候选）**：内置 llama.cpp；已完成真实离线 ZIP 免解压导入与 3B 试译、源介质移走后独立离线运行、多端口同名模型精准路由与失败配置保护、卸载数据保留/清理边界及更新检查机制专项验收。
- **Mac Apple Silicon（测试版）**：
  - **已通过**：Apple Silicon（arm64）云端构建；398 项单元测试（源码与冻结程序两轮均通过）；冻结程序 HTTPS 严格证书网络下载自检（GitHub API TLS 200、Ollama 官方引擎资产 HTTPS Range 206）；真实 Qwen2.5:3B 试译输出正常；轻量引擎离线导入分项验证与卸载界面检查。
  - **待真机确认**：完整 2.1 GB 官方离线 ZIP 的断网整包安装待 Mac 真机确认。

## 五、模型选择优先级与更新机制

- **模型选择顺序**：本次主动手选且有效 > 此前保存且仍可用模型与服务 > 本机已有兼容可直接使用模型 > 匹配的本地离线翻译包 > 在线推荐下载 Qwen2.5-3B > 其他可选。3B 是唯一默认推荐下载项；试译失败不覆盖原有有效配置。
- **更新检查**：固定检查 `zero-sara/To-Name` 的正式稳定版（排除预发布版本）。取得有效 HTTP 结果后进入 24 小时周期；断网/超时/TLS 失败独立记录并在 30 分钟后允许静默重试；自动与手动均遵守 `Retry-After` 与 `X-RateLimit-Reset`（限流冷却内手动点击只提示预计恢复时间、不重复发包）；手动检查可绕过 24 小时与普通断网退避，全程单请求保护，关窗安全取消；关闭自动更新后零自动请求。软件只引导前往 Release 页手动下载，**绝不自动下载或运行安装程序**。

## 六、许可与适用范围

1. **软件使用许可（免费非商业使用、非开源）**：自研源码不公开。允许个人与组织出于非商业目的免费安装、运行和备份本软件；未经书面许可不得用于商业项目、接单服务、转售或商业捆绑分发。完整条款见附件 `LICENSE.txt` 或仓库 [`LICENSE.txt`](https://github.com/zero-sara/To-Name/blob/main/LICENSE.txt)。
2. **第三方组件许可**：独立于软件许可适用，汇总见附件 `THIRD_PARTY_NOTICES.md`、完整文本包 `To-Name-Licenses-1.0.0.zip` 及仓库 [`THIRD_PARTY_NOTICES.md`](https://github.com/zero-sara/To-Name/blob/main/THIRD_PARTY_NOTICES.md) 与 `licenses/` 目录。Windows 内置 llama.cpp（MIT 等）；macOS 离线包内 Ollama 引擎为 MIT。引擎开源许可不改变模型权重的许可。
3. **模型许可（Qwen Research License）**：两份离线翻译包内 Qwen2.5-3B-Instruct 模型权重适用 **Qwen RESEARCH LICENSE AGREEMENT**，**仅限非商业的研究或评估用途**，商业使用须另行向阿里云申请授权。两份 ZIP 内均已附带协议全文（`licenses/Qwen-RESEARCH-LICENSE.txt`）、规定版权归属文字的 `Notice.txt` 以及模型权重未修改声明；完整许可文本副本同时收录在附件 `To-Name-Licenses-1.0.0.zip` 与仓库 [`licenses/Qwen-RESEARCH-LICENSE.txt`](https://github.com/zero-sara/To-Name/blob/main/licenses/Qwen-RESEARCH-LICENSE.txt)。超出研究/评估范围的用途请自行取得授权或在软件中选用许可相符的其他模型。
4. **隐私**：默认本地推理，文件名主干仅发送至本机回环服务（`127.0.0.1`），不上传素材内容。详见 [`PRIVACY.md`](https://github.com/zero-sara/To-Name/blob/main/PRIVACY.md)。

---
作者：**午砚** ｜ https://github.com/zero-sara ｜ Copyright © 2026 午砚. All rights reserved.
