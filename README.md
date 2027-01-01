<div align="center">
  <img src="images/logo.png" width="128" alt="To-Name Logo">
  <h1>To-Name</h1>
  <p><b>智能中文标签与批量文件命名工具</b></p>
  <p>通过自动生成中文标签，在保留原始文件名的同时，帮助您快速整理、检索和管理素材。</p>
  <p>
    <a href="https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Setup-1.0.0-x64.exe"><img src="https://img.shields.io/badge/Windows%2010%2F11%20x64-%E4%B8%8B%E8%BD%BD%E5%AE%89%E8%A3%85%E7%A8%8B%E5%BA%8F-2f6fed?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 下载安装程序"></a>
    <a href="https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-1.0.0-macOS-arm64.dmg"><img src="https://img.shields.io/badge/macOS%20Apple%20Silicon-%E4%B8%8B%E8%BD%BD%E6%B5%8B%E8%AF%95%E7%89%88-6d28d9?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 下载测试版"></a>
  </p>
  <p>
    <a href="#windows-download">Windows 下载</a> ｜
    <a href="#mac-download">Mac 下载</a> ｜
    <a href="#offline-bundle">离线翻译包</a> ｜
    <a href="docs/INSTALL.md">安装指南</a> ｜
    <a href="docs/USAGE.md">使用说明</a> ｜
    <a href="docs/FAQ.md">常见问题</a> ｜
    <a href="LICENSE.txt">软件使用许可</a> ｜
    <a href="THIRD_PARTY_NOTICES.md">第三方许可</a> ｜
    <a href="CHANGELOG.md">更新记录</a>
  </p>
</div>

## 快速下载

| 平台 | 软件安装包 | 离线翻译包 |
|---|---|---|
| Windows 64 位 | [**下载安装程序**](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Setup-1.0.0-x64.exe) | [**下载离线翻译包**](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Windows-Offline-Qwen2.5-3B.zip) |
| macOS Apple 芯片 | [**下载测试版**](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-1.0.0-macOS-arm64.dmg) | [**下载离线翻译包**](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-macOS-Offline-Qwen2.5-3B.zip) |

- **版本与芯片说明**：Windows 安装包适用于 Windows 10/11 64 位（1.0.0 正式版候选，约 49.62 MiB）；Mac 安装包为 **Apple Silicon（M1/M2/M3/M4 等 M 系列芯片）测试版**（约 37.44 MiB），**Intel 芯片 Mac 暂不提供下载**。全部附件与校验文件也可在 [Releases 发布页](https://github.com/zero-sara/To-Name/releases/tag/v1.0.0) 查看。
- **普通联网用户只需下载软件安装包**：联网情况下优先只下载对应平台的安装程序（EXE 或 DMG），无需下载离线翻译包。安装或首次使用时软件会优先复用本机已有可用模型，无可用模型时默认推荐下载 Qwen2.5-3B。只有**自动下载失败或需要离线使用**时，再下载对应平台的离线翻译包。
- **两份离线包内容不同，不可混用**：**Windows 离线包包含 3B 模型（GGUF 格式），配合软件内置 llama.cpp 引擎使用**（无需另装 Ollama）；**Mac 离线包包含 Ollama 引擎（Universal 2 运行时）及 3B 模型（`qwen2.5:3b` 模型库）**。
- **离线模型许可范围**：离线包内的 Qwen2.5-3B 模型适用 Qwen Research License，**仅限非商业研究与评估用途**（完整说明见下方「离线翻译包使用与许可」）。

---

## 01 软件介绍

To-Name 是一款智能中文标签与批量文件命名工具，由 **午砚** 开发，面向音效与素材整理、日常文件归类等场景。

通过自动生成中文标签，在保留原始文件名的同时，帮助您快速整理、检索和管理素材。您把文件或文件夹拖进来，软件先在列表里给出「中文标签」和「新文件名」预览，**只有您确认点击「一键重命名」后才会真正修改磁盘文件名**；改完后如果想还原，还可以一键撤销。

- 默认推荐 **Qwen2.5 3B** 本机智能模型：装好并准备完成后，日常生成标签和改名**无需联网**，也不需要自己安装 Python 或额外运行环境。
- 结合内置语言资料（常见音效与材质术语对照）与本机模型，对纯中文、纯编号等无需翻译的名称自动保留原名。

<a id="windows-download"></a>
<a id="mac-download"></a>
## 02 下载文件明细与系统要求

| 文件 | 用途 | 大小 | SHA-256 | 下载 |
|---|---|---:|---|---|
| `To-Name-Setup-1.0.0-x64.exe` | Windows 10/11 x64 安装程序（内置 llama.cpp） | 52,025,714 B（约 49.62 MiB） | `638f82c8756a218279d476d0aff4e1ec1d692b00d2644633d955418f9c74e1b1` | [下载安装程序](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Setup-1.0.0-x64.exe) |
| `To-Name-1.0.0-macOS-arm64.dmg` | macOS Apple Silicon 测试版安装包 | 39,263,983 B（约 37.44 MiB） | `21f0d1e60681ac95c061ec4c546afcd14a558622a7e367164dd6313fce67c4c1` | [下载测试版](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-1.0.0-macOS-arm64.dmg) |
| `To-Name-Windows-Offline-Qwen2.5-3B.zip` | Windows 离线翻译包（可选，含 3B 模型） | 2,104,954,175 B（约 1.96 GiB） | `245c68449b2d96216b3716abe66945b2ad3820be33dc4feabfe602a32965d356` | [下载离线翻译包](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Windows-Offline-Qwen2.5-3B.zip) |
| `To-Name-macOS-Offline-Qwen2.5-3B.zip` | macOS 离线翻译包（可选，含 Ollama 引擎及 3B 模型） | 2,125,277,541 B（约 1.98 GiB） | `1d81efa468b2de772cc33ea179c79ca80d1519eb921c3696fd45359c048592bd` | [下载离线翻译包](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-macOS-Offline-Qwen2.5-3B.zip) |

- **校验清单**：发布页提供统一的 [`SHA256SUMS.txt`](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/SHA256SUMS.txt)（包含上述 4 个主文件）与 `release-manifest.json`。
- **校验命令**：Windows 在命令提示符或 PowerShell 运行 `certutil -hashfile <文件名> SHA256`；Mac 在终端运行 `shasum -a 256 <文件名>`（或在存放文件的目录运行 `shasum -a 256 -c SHA256SUMS.txt`）。哈希字母不区分大小写。
- **无需下载的文件**：发布页底部的 `Source code (zip)` / `Source code (tar.gz)` 只是文档仓库自动归档，**不是软件安装包**，也不包含软件自研源码，普通用户请勿下载。
- **系统要求与验收状态**：
  - **Windows x64（正式版候选）**：Windows 10 / 11 64 位，建议内存 8 GB 及以上，模型与离线包导入建议预留至少 5 GB 可用磁盘空间。已完成离线 ZIP 免解压导入与真实 3B 试译、源介质移走后离线复用、多端口同名模型复用与配置保护、卸载数据保留/清理边界、更新检查机制等专项验收。
  - **Mac Apple Silicon（测试版）**：建议 macOS 14 或更高版本。云端构建（macOS-15 arm64）、398 项单元测试（源码与冻结程序两轮均通过）、HTTPS 严格证书网络下载自检与真实 Qwen2.5:3B 试译均已通过；**完整 2.1 GB 官方离线 ZIP 的断网整包安装待真机确认**。DMG 采用 ad-hoc 临时签名（未使用 Apple Developer 证书、未做 Apple 公证，已通过 `codesign --verify --deep --strict` 完整性校验），首次打开请在「应用程序」中右键选择「打开」，或在「系统设置 → 隐私与安全性」允许打开。
  - **Mac Intel（x86_64）**：暂不提供下载。

## 03 离线翻译包使用与许可

<a id="offline-bundle"></a>

离线翻译包用于网络下载模型失败、网速很慢或完全没有网络的场景。**普通联网用户不需要下载它。** 两个平台的 ZIP 都**不需要手动解压**，也不要把未下载完的 `.crdownload` / `.part` 文件改名成 ZIP。

### Windows：下载位置、自动识别与重新检测

1. **下载与放置位置**：点击上方 [下载离线翻译包](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-Windows-Offline-Qwen2.5-3B.zip)，保持官方文件名 `To-Name-Windows-Offline-Qwen2.5-3B.zip` 不变，默认会下载到系统 **「下载」** 文件夹——放在这里即可被自动识别；也可以放到 `To-Name-Setup-1.0.0-x64.exe` 安装程序的同一文件夹。
2. **安装时自动识别**：双击运行 EXE，进入安装向导 **「准备本机智能翻译」** 页面，后台会自动扫描「下载」文件夹、安装包所在目录等位置。下拉列表出现 **`qwen2.5:3b（本地离线包 · 已找到·待校验 · 无需下载）`** 时选中它（如本机已有其他可用模型排在首位，请手动切换选中此行），点击 **「校验并试译」** 即可自动核对整包固定 SHA-256 与包内成员哈希、导入模型并用内置 llama.cpp 完成试译。
3. **已安装软件后补导入**：打开软件主界面 → **「设置」→「本机翻译…」**，确认离线包显示已找到且「本次预计下载：0 MB」，点击 **「一键准备（无需下载）」**。若 ZIP 放在其他磁盘或自定义文件夹，可点击窗口内 **「选择本地离线包」** 文字链接手动指定 ZIP。
4. **「重新检测」的作用**：如果 ZIP 是在打开安装页或设置窗口**之后**才下载完成、或刚从别处移动到「下载」文件夹，点击一次 **「重新检测」** 即可同时重探本机翻译引擎/服务并重新扫描离线翻译包、GGUF 与缓存，**无需关闭窗口、重启软件或手动解压**。
   - 注意：安装向导页点击「重新检测」后下拉列表选中项会重置为首项，请重新确认选中离线包行再点主按钮，且安装向导页没有「选择本地离线包」文字链接。
   - 软件内「设置 → 本机翻译…」窗口点击「重新检测」会保留您已手动选定的模型，并额外提供「选择本地离线包」手动入口。
5. **导入后独立使用**：模型落盘到软件专用目录并通过校验后，源 ZIP（或存放 ZIP 的 U 盘/移动硬盘）即使移走，后续离线生成标签仍可正常使用。

### macOS Apple Silicon：导入与识别

1. **下载位置**：点击上方 [下载离线翻译包](https://github.com/zero-sara/To-Name/releases/download/v1.0.0/To-Name-macOS-Offline-Qwen2.5-3B.zip)，下载得到 `To-Name-macOS-Offline-Qwen2.5-3B.zip`（通常位于「下载」文件夹），**无需解压**。
2. **导入方式**：在首启引导的模型准备步骤或软件 **「设置 → 本机翻译…」** 窗口中，点击底部常驻的 **「导入离线包」** 按钮，在文件选择框中直接选中该 ZIP。软件会自动核对整包 SHA-256、包内清单与成员哈希、Ollama 引擎架构与模型文件，并导入到软件专用运行时与模型库（不覆盖外部 Ollama 或 `~/.ollama` 共享模型），随后进行试译。
3. **自动发现与重新检测**：Mac 客户端也会自动扫描「下载」等限定目录中的匹配离线包；若刚下载完未显示，点击窗口内 **「重新检测」** 刷新本机引擎与离线包状态即可。导入需要模型与引擎目录预留约 5.2 GB 可用空间。

> **软件内链接提示**：当前 1.0.0 版本软件内点击「下载离线翻译包」文字链接会显示离线包放置位置与许可说明，不会自动打开浏览器下载；请直接通过本页上方表格或 [Releases 页面](https://github.com/zero-sara/To-Name/releases/tag/v1.0.0) 下载 ZIP 文件，下载后的自动识别与导入功能完全正常。

### 模型与软件许可范围

- **软件本体许可（免费非商业使用、非开源）**：详见 [`LICENSE.txt`](LICENSE.txt)。软件自研源代码不公开，允许个人与组织为非商业目的免费安装、运行和备份，不得未经书面许可用于商业项目、接单、转售或商业捆绑分发。
- **第三方引擎与组件许可**：与软件自身许可分开适用，详见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 与 [`licenses/`](licenses/) 目录。Windows 内置 llama.cpp（MIT）；Mac 离线包内 Ollama 引擎为 MIT。引擎的开源许可不改变模型权重自身的许可。
- **Qwen2.5-3B 模型许可（Qwen Research License）**：离线包内的模型权重仅限**非商业的研究或评估用途**，商业使用须另行向模型权利方取得授权。两份离线 ZIP 内均已附带：
  - 完整协议全文 `licenses/Qwen-RESEARCH-LICENSE.txt`（亦可在仓库查阅：[Qwen-RESEARCH-LICENSE.txt](licenses/Qwen-RESEARCH-LICENSE.txt)）；
  - 归属声明 `Notice.txt`（含协议要求的逐字版权归属句与模型权重未修改声明）。
  - 日常长期使用是否落入「研究或评估」范围，模型权利方未作明确扩大解释；超出范围的用途请自行确认授权，或在软件中选用许可相符的其他模型（如软件内列出的 Qwen2.5-1.5B / 7B 等 Apache-2.0 模型，请以对应模型页条款为准）。

<details>
<summary>其他上游官方下载方式（一般无需使用）</summary>

1. [Ollama 官方下载](https://ollama.com/download)（仅在您希望自行搭建外部 Ollama 服务时需要；Windows 内置引擎不需要 Ollama）
2. [Qwen2.5-3B 官方 GGUF 文件](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/blob/main/qwen2.5-3b-instruct-q4_k_m.gguf)（仅适用于 Windows 内置 llama.cpp；与 Windows ZIP 内模型权重字节相同，保留原名放在安装包旁也可被识别。单独 GGUF 不能交给 Mac 的「导入离线包」使用）

</details>

## 04 软件预览

以下均为真实软件界面截图（示例素材文件名均为虚构测试名称）：

**主界面导入预览（预览阶段不改动磁盘）**

![主界面与导入预览](images/screenshot-main.png)

**一键生成中文标签效果**

![生成中文标签效果](images/screenshot-labels.png)

**勾选部分项目与新文件名预览**

![批量勾选与新文件名预览](images/screenshot-preview.png)

**Windows 安装向导「准备本机智能翻译」**

![安装时准备本机智能翻译](images/screenshot-install-model.png)

<details>
<summary>Mac Apple Silicon 测试版界面（预览）</summary>

**Mac 首次启动引导（欢迎与许可确认页）**

![macOS 首启引导](images/screenshot-mac-onboarding.png)

</details>

## 05 使用方法

1. **导入素材**：把文件或文件夹拖入主界面拖放区，或点击「添加文件」「添加文件夹」。
2. **生成中文标签**：点击「生成中文标签」，等待进度完成（可随时取消，已完成的不丢失）。
3. **核对与微调**：查看「新文件名」预览；双击「中文标签」列可直接改字，也可勾选最右侧「批量」列只处理部分项目。
4. **确认改名**：点击「一键重命名」并确认，软件才会真正在磁盘执行改名。
5. **需要还原**：点击「撤销刚刚」，按提示恢复上一批改名的文件名。

更多技巧见：[详细使用指南](docs/USAGE.md)。

## 06 功能特点

- **先预览、后动手**：导入、生成标签、清理括号都不会改动原文件，确认后才改名。
- **原名信息保护**：完整中文、纯编号、单字母等缺乏英文语义的名称保留原名，不硬凑标签、不重复加前缀。
- **可撤销保护**：本机保存改名事务记录，支持一键撤销与防重复撤销保护。
- **本机离线可用**：模型准备完成后，推理在本机 `127.0.0.1` 运行，不上传素材文件内容，日常改名无需联网。
- **右键菜单直达（Windows）**：支持资源管理器右键菜单将选中素材交给 To-Name。
- **安全更新提醒**：固定检查官方发布仓库 `zero-sara/To-Name` 的正式稳定版（排除预发布版本），提供「前往下载 / 稍后提醒 / 跳过此版本」；软件不会自动下载或替换安装包，只引导您前往官方发布页手动下载。

## 07 安装、卸载与版本更新

- **Windows 安装**：双击 `To-Name-Setup-1.0.0-x64.exe`（未购买商业代码签名证书，若出现 Windows SmartScreen 提示，请核对 SHA-256 后点「更多信息 → 仍要运行」）。详细步骤见 [安装指南](docs/INSTALL.md)。
- **Mac 安装**：打开 `To-Name-1.0.0-macOS-arm64.dmg` 将应用拖入「应用程序」，首次启动在「应用程序」中右键（或按住 Control 点击）选择「打开」，或在「系统设置 → 隐私与安全性」允许打开（ad-hoc 签名、未公证）。
- **覆盖安装与卸载**：
  - Windows 覆盖安装保留模型、设置、撤销记录、已记忆的本机复用端口与更新检查状态；标准卸载提示是否删除用户数据时默认选「否」即可保留。在软件「设置 → 卸载软件…」中，只有您明确勾选「个人设置、翻译示例与撤销记录」时才会一并清理本地端口记录与更新检查状态文件。
  - Mac 在软件内卸载会将应用本体移到废纸篓（可恢复），默认保留模型与历史记录，外部 Ollama 程序及其中所有外部模型一律保留不删除。
- **版本更新机制**：软件固定检查 `zero-sara/To-Name` 的正式稳定版（Windows 匹配 `To-Name-Setup-版本号-x64.exe`，Mac 匹配对应芯片架构的 DMG）。自动检查在取得有效结果后按 24 小时间隔执行；断网、超时、TLS 异常等临时失败记录独立退避并在 30 分钟后允许自动重试，失败静默不弹窗。遇到服务器限流（HTTP 429 或配额耗尽/带有效 `Retry-After` 的 403）时，自动与手动均遵守 `Retry-After` 与 `X-RateLimit-Reset`；限流冷却内手动点击只提示预计恢复时间、不重复发送请求。手动检查（「设置 → 许可声明」→「检查更新」）可绕过 24 小时与普通断网退避，但同一时刻只允许一个检查请求在途，关闭窗口时安全取消。关闭「启动时检查更新」后不会产生任何自动请求。软件**绝不自动下载或运行安装程序**。

## 08 常见问题

- **Q：生成的标签直接改名吗？改错了怎么办？**
  A：不会直接改名，先看预览。执行后可用「撤销刚刚」还原。
- **Q：断网后还能用吗？**
  A：只要模型已经下载或离线导入完成，断网也能正常生成中文标签、改名和撤销。
- **Q：Windows 下载的 ZIP 离线包需要先解压或手动导入吗？**
  A：不需要解压。放到「下载」文件夹或安装包 EXE 旁边即可自动识别；晚下载完时点一次「重新检测」即可找到，按提示点击「校验并试译」或「一键准备（无需下载）」。也可在软件内点「选择本地离线包」手动指定。
- **Q：重装或卸载会删掉我的模型和记录吗？**
  A：覆盖安装保留；卸载时默认保留，只有您明确勾选清理个人设置与数据时才删除对应本地数据。模型文件与外部 Ollama 不会被误删。
- **更多问答**：见 [常见问题 FAQ](docs/FAQ.md)、[离线使用说明](docs/OFFLINE.md)。

## 09 问题反馈

欢迎前往本仓库 [Issues](https://github.com/zero-sara/To-Name/issues) 提交问题或建议（点击 [New issue](https://github.com/zero-sara/To-Name/issues/new/choose) 选择对应模板）：

- 请写明操作系统版本（Windows / macOS 与芯片类型）、操作步骤、期望结果与实际现象，尽量用虚构文件名举例。
- **请勿上传**密码、API Key、Token、完整配置文件、含您个人姓名的未脱敏路径或桌面无关窗口截图。

## 10 作者、版权及第三方许可

- **软件名称**：To-Name ｜ **开发者**：午砚 ｜ **主页**：https://github.com/zero-sara
- **软件使用许可**：免费非商业使用许可（非开源软件，自研源代码不公开）。完整条款：[LICENSE.txt](LICENSE.txt)。
- **第三方组件与模型**：第三方授权独立于软件自身许可适用，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)、[licenses/](licenses/) 目录与 [离线使用说明](docs/OFFLINE.md)。
- **隐私与更新**：隐私说明 [PRIVACY.md](PRIVACY.md) ｜ 更新日志 [CHANGELOG.md](CHANGELOG.md) ｜ 发布说明 [docs/RELEASE_NOTES-1.0.0.md](docs/RELEASE_NOTES-1.0.0.md)。

---

<p align="center">Copyright © 2026 午砚. All rights reserved. · To-Name 免费非商业使用（非开源软件）</p>
