# To-Name 第三方组件声明

To-Name 由午砚开发。下列第三方组件的权利归各自权利人所有，按其各自许可证执行；本软件的自定义许可不改变第三方许可证授予的权利。各许可证全文随附于安装目录 `licenses/` 文件夹。

## 一、随安装包分发的组件

| 组件 | 版本 | 许可证 | 许可文本、版权与对应源码 |
|---|---|---|---|
| Python 运行时（含 `python313.dll`） | 3.13.14 | PSF License Version 2（及历史附随条款） | 全文：`licenses/PSF-Python-LICENSE.txt`。版权：Copyright (c) 2001-2024 Python Software Foundation（详见文本内版权行）。[官方许可](https://docs.python.org/3/license.html) · [官方源码](https://www.python.org/downloads/release/python-31314/) |
| Qt 6 框架（Qt6Core、Qt6Gui、Qt6Widgets、Qt6Network、Qt6Svg 等动态库及 Qt 翻译资源） | 6.12.1 | LGPL-3.0（动态链接，含 Qt 特定附加条款） | 全文：`licenses/LGPL-3.0.txt`（及 `licenses/GPL-3.0.txt`）。版权：The Qt Company Ltd. [官方源码包](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/qt-everywhere-src-6.12.1.tar.xz) · [qtbase 子模块源码](https://download.qt.io/official_releases/qt/6.12/6.12.1/submodules/qtbase-everywhere-src-6.12.1.tar.xz) |
| PySide6-Essentials 与 Shiboken6 | 6.12.1 / 6.12.1 | LGPL-3.0（动态链接使用） | 全文：`licenses/LGPL-3.0.txt`。版权：The Qt Company Ltd. [对应版本源码包](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/pyside-setup-everywhere-src-6.12.1.tar.xz) |
| PyInstaller 引导与打包组件 | 6.22.3 | GPL-2.0-or-later（附 bootloader 例外条款） | 全文（含例外条款）：`licenses/PyInstaller-COPYING.txt`。[官方源码](https://github.com/pyinstaller/pyinstaller/tree/v6.22.3) |
| 安装程序（Inno Setup 6 编译） | 6 | Inno Setup License（仅安装/卸载引导） | 全文：`licenses/InnoSetup-LICENSE.txt`（含 Jordan Russell / Martijn Laan 版权声明）。版权：Jordan Russell、Martijn Laan。[官方许可说明](https://jrsoftware.org/islicense.php) |
| 内置推理引擎 llama.cpp（llama-server 及 CPU 动态库） | b13709 | MIT（另含 LLVM libomp：Apache-2.0 WITH LLVM-exception） | 全文：`licenses/llama.cpp-LICENSE.txt` 与 `licenses/llama.cpp-LLVM-OpenMP-LICENSE.txt`。版权：The ggml authors。Windows 版随包内置；[官方源码](https://github.com/ggml-org/llama.cpp/tree/b13709) |
| OpenSSL 加密库（`libcrypto-3-x64.dll`、`libssl-3-x64.dll`，由 Python SSL 模块使用） | 3.5.7（按随包 PE 版本实测） | Apache-2.0 | 全文与版权：`licenses/OpenSSL-LICENSE.txt`。版权：Copyright (c) 1998-2026 The OpenSSL Authors。[官方源码](https://github.com/openssl/openssl/tree/openssl-3.5.7) |
| Microsoft Visual C++ 运行时（`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll`、`MSVCP140*.dll`） | 14.44（随包 PE 版本实测） | Microsoft Visual Studio Distributable Code 许可条款 | 官方条款与再分发说明：`licenses/MSVC-Redist-NOTICE.txt`（含官方链接，未逐字内嵌专有 EULA 全文）。版权：© Microsoft Corporation。[官方许可条款](https://visualstudio.microsoft.com/license-terms/) · [微软再分发说明](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files) |
| libffi（`libffi-8.dll`，Python ctypes 依赖） | 未随 PE 标注补丁版本（libffi-8 ABI） | MIT 类许可（libffi license） | 全文：`licenses/libffi-LICENSE.txt`（上游固定许可文本）。版权：Anthony Green, Red Hat, Inc. and others。[官方源码](https://github.com/libffi/libffi) |
| SQLite（`sqlite3.dll`） | 3.53.1（运行时实测） | Public Domain（公有领域） | SQLite 为公有领域软件，无版权限制；说明见 [官方版权页](https://www.sqlite.org/copyright.html)。 |
| bzip2 压缩库（`_bz2.pyd` 内嵌） | 1.0.8（CPython 3.13 Windows 构建对应版本） | bzip2 BSD 类许可（4 条款） | 全文与版权：`licenses/bzip2-LICENSE.txt`。版权：(C) 1996-2019 Julian R Seward。[官方源码包](https://sourceware.org/pub/bzip2/bzip2-1.0.8.tar.gz) |
| xz / liblzma（`_lzma.pyd` 内嵌） | 随 Python 3.13 内嵌版本 | 0BSD（Zero-Clause BSD） | 上游许可说明与 0BSD 全文：`licenses/liblzma-COPYING.txt`。[官方源码](https://github.com/tukaani-project/xz) |
| Mesa llvmpipe 软件 OpenGL（`opengl32sw.dll`，Qt 随附渲染回退库） | 随 Qt 6.12.1 提供 | 核心为 MIT，部分子组件含 SGI FreeB 等不同版权许可（见补充说明） | Mesa 上游版权与许可说明合集：`licenses/Mesa-LICENSE.txt`（含默认 MIT 全文）。[Mesa 官方许可页](https://docs.mesa3d.org/license.html) |

## 二、按需下载、不随安装包分发的组件

| 组件 | 许可证 | 获取与说明 |
|---|---|---|
| Qwen2.5 3B Instruct GGUF | Qwen Research | 研究与评估用途。商业用途需另获授权。详见[上游许可](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/blob/main/LICENSE)。 |
| Qwen2.5 GGUF 本地翻译模型（`qwen2.5:1.5b`、`qwen2.5:7b`） | Apache-2.0 | Windows 一键准备经用户确认后从魔搭 ModelScope 官方 Qwen 仓库下载（国内源，免 VPN）并校验 SHA-256；[模型页](https://modelscope.cn/models/Qwen/Qwen2.5-1.5B-Instruct-GGUF)。用户自选其他模型按其上游条款执行。 |
| Ollama 引擎（0.40.25，仅复用或 macOS 路径） | MIT | 仅在复用用户本机 Ollama 或非内置引擎路径时涉及；[官方许可](https://github.com/ollama/ollama/blob/v0.40.25/LICENSE)。 |

## 三、Qt / PySide6 许可声明（LGPL-3.0）

1. **动态链接与未修改**：本软件通过 PySide6 以动态链接方式使用 Qt 6 与 Shiboken6，未修改其源代码；相关动态库与扩展模块作为独立文件位于安装目录 `_internal` 下。
2. **许可全文与源码获取**：LGPL-3.0 及 GPL-3.0 全文见 `licenses/LGPL-3.0.txt`、`licenses/GPL-3.0.txt`；对应版本源码包可通过上表「官方源码包 / 对应版本源码包」链接获取（也可访问 Qt 官方发布目录 https://download.qt.io/official_releases/ ）。
3. **替换、重链接与调试权利**：使用者可按 LGPL-3.0 替换或重新链接 `_internal` 下 ABI 兼容的 Qt / PySide6 库文件；本软件的自定义许可不限制为调试此类修改所必需的逆向工程权利。

## 四、随包运行库补充说明与核验边界

1. **To-Name 产品性质**：To-Name 是由午砚开发的免费非商业使用工具，采用自研非商业许可，不是开源软件。本自定义许可不覆盖也不削弱上述任何第三方组件许可授予用户的权利（尤其是 LGPL-3.0 下替换、修改、重新链接与调试的权利）。
2. **MSVC 运行时专有许可**：`VCRUNTIME140*.dll` 与 `MSVCP140*.dll` 为微软专有运行库，其完整 EULA 全文未逐字内嵌，已在 `licenses/MSVC-Redist-NOTICE.txt` 与上表中给出微软官方许可条款、再分发说明及官方安装包链接；文件均保持微软原始未修改状态。
3. **Mesa 多组件许可**：`opengl32sw.dll` 由 Qt 随附，包含 Mesa 多个子模块；核心采用 MIT 许可，个别组件（如部分 GLX 相关代码）历史上使用 SGI Free Software License B，未逐编译单元核对二进制内全部源文件，相关说明见 `licenses/Mesa-LICENSE.txt`。
4. **libffi 版本标注**：`libffi-8.dll` 的 PE 文件未内嵌精确补丁版本号字符串，上表许可全文取自 libffi 官方仓库固定许可文本（该许可文本长期不变），如需精确上游提交号可联系开发者提供构建链信息。

## 五、其他

本软件的图标、内置语言资料与对照示例由午砚创作，随本软件按自定义非商业使用许可发布。本机模型与云端模型的第三方许可详情另见其各自官方发布页。

## 离线资源包额外组件许可（随离线 ZIP 分发时适用）

- **Qwen2.5-3B-Instruct 模型权重**：采用 Qwen RESEARCH LICENSE AGREEMENT（非 Apache-2.0），全文见 [`licenses/Qwen-RESEARCH-LICENSE.txt`](https://github.com/zero-sara/To-Name/blob/main/licenses/Qwen-RESEARCH-LICENSE.txt)。离线包随附协议全文与含第 3(c) 条指定归属原句的 `Notice.txt`，模型权重字节未修改。该许可非商业范围限于研究或评估用途，商业或超出范围用途请另行取得模型权利方授权。
- **Windows 离线包**：仅含模型 GGUF（上游原文件名 `qwen2.5-3b-instruct-q4_k_m.gguf`，包内文件名为 `To-Name-Model-Qwen2.5-3B.gguf`）与文档/许可文件，**不含 Ollama 运行时**；实际推理引擎为安装包内置的 llama.cpp（MIT，见 `licenses/llama.cpp-LICENSE.txt`）。
- **macOS 离线包**：内含 Ollama 运行时（`engine/ollama-darwin.tgz`，版本 0.40.25）与 Ollama 格式模型库；Ollama 引擎代码采用 MIT License，全文见 [`licenses/Ollama-MIT-LICENSE.txt`](https://github.com/zero-sara/To-Name/blob/main/licenses/Ollama-MIT-LICENSE.txt)。MIT 许可仅覆盖引擎代码，不改变模型权重自身的许可约束。
