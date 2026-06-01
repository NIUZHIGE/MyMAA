# MaaPracticeBoilerplate Code Wiki

## 1. 项目概述

**MaaPracticeBoilerplate** 是 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 的官方项目模板仓库。开发者可基于此模板快速创建自己的 MaaXXX 自动化测试项目。

MaaFramework 是基于图像识别技术、运用 MAA 开发经验完全重写的新一代自动化黑盒测试框架，低代码的同时仍拥有高扩展性，旨在助力开发者轻松编写更好的黑盒测试程序。

- **许可证**: MIT License (Copyright © 2024 MaaXYZ)
- **语言**: Python (脚本/工具链) + JSON (资源配置)
- **核心依赖**: MaaFramework (外部二进制包)

---

## 2. 项目架构

### 2.1 目录结构

```
MaaPracticeBoilerplate/
├── .github/                        # GitHub 配置
│   ├── ISSUE_TEMPLATE/             # Issue 模板 (中英文)
│   └── workflows/                  # CI/CD 工作流
│       ├── check.yml               # 资源校验工作流
│       └── install.yml             # 构建与发布工作流
├── .vscode/                        # VSCode 编辑器配置
│   ├── extensions.json             # 推荐插件
│   └── settings.json               # JSON Schema 与格式化设置
├── assets/                         # 项目资源 (核心目录)
│   ├── interface.json              # MaaPiCli 接口配置
│   └── resource/                   # 运行时资源
│       ├── image/                  # 图像识别模板
│       │   └── empty.png           # 占位图片
│       ├── model/                  # 模型文件目录
│       │   └── .gitignore          # 忽略 OCR 模型 (由 configure.py 生成)
│       └── pipeline/               # Pipeline 任务定义
│           └── my_task.json        # 示例任务管道
├── deps/                           # MaaFramework 依赖 (需手动下载)
│   └── .gitkeep
├── docs/                           # 文档
│   ├── .markdownlint.yaml          # Markdown 检查规则
│   └── zh_cn/                      # 中文文档
│       └── 个性化配置.md
├── configure.py                    # OCR 模型配置脚本
├── install.py                      # 项目安装/打包脚本
├── check_resource.py               # 资源校验脚本
├── package.json                    # Node.js 开发依赖 (Prettier 插件)
├── package-lock.json               # Node.js 依赖锁定
├── .pre-commit-config.yaml         # Pre-commit Hooks 配置
├── .prettierrc                     # Prettier 格式化规则
├── .gitmodules                     # Git 子模块定义
├── .gitignore
├── LICENSE                         # MIT 许可证
└── README.md                       # 项目说明
```

### 2.2 架构层次

```
┌─────────────────────────────────────────────────┐
│              MaaPiCli (CLI 运行器)               │
│          来自 MaaFramework deps/bin              │
├─────────────────────────────────────────────────┤
│            interface.json (接口层)               │
│     定义控制器、资源路径、任务入口与选项           │
├─────────────────────────────────────────────────┤
│         resource/pipeline/ (管道层)              │
│        定义自动化任务的具体执行流程                │
├─────────────────────────────────────────────────┤
│         resource/image/ (识别层)                 │
│       图像识别模板 (截图匹配)                     │
├─────────────────────────────────────────────────┤
│         resource/model/ (模型层)                 │
│       OCR 文字识别模型 (ppocr_v4/zh_cn)          │
├─────────────────────────────────────────────────┤
│       MaaFramework (核心引擎)                    │
│     图像识别 + 自动化控制 + 任务调度              │
└─────────────────────────────────────────────────┘
```

---

## 3. 主要模块职责

### 3.1 Python 脚本模块

| 脚本 | 职责 | 运行时机 |
|------|------|----------|
| `configure.py` | 配置 OCR 模型，从子模块 `MaaCommonAssets` 复制 PaddleOCR v4 中文模型到 `resource/model/ocr` | 开发初始化时 |
| `install.py` | 项目打包安装，将依赖、资源、配置文件组装到 `install/` 目录 | 发布构建时 |
| `check_resource.py` | 校验资源文件合法性，使用 MaaFramework 的 Resource API 验证 pipeline 配置 | CI 检查时 |

### 3.2 资源配置模块

#### 3.2.1 interface.json — 接口配置

`interface.json` 是 MaaPiCli 的核心配置文件，定义了项目的完整交互接口：

- **controller**: 控制器配置，定义如何连接被测目标
  - `Adb`: 安卓端 ADB 连接
  - `Win32`: 桌面端窗口连接 (通过 class_regex / window_regex 匹配)
- **resource**: 资源路径配置，支持多服资源叠加
  - 官服: `{PROJECT_DIR}/resource`
  - B 服: 官服资源 + `{PROJECT_DIR}/resource_bilibili`
- **task**: 任务定义，每个任务对应一个 pipeline 入口
  - 普通任务: 仅指定 entry
  - 选项任务: entry + option (用户可选的分支)
  - 参数任务: entry + option + pipeline_override (动态参数覆盖)
- **option**: 选项定义，每个选项包含多个 case
  - 每个 case 通过 `pipeline_override` 动态修改 pipeline 参数

#### 3.2.2 resource/pipeline/ — Pipeline 任务定义

Pipeline 是 MaaFramework 的核心概念，以 JSON 格式定义自动化任务的执行流程。每个 JSON 文件中的顶层 key 即为任务名。

示例 `my_task.json`:
```json
{
    "MyTask1": {},
    "MyTask2": {},
    "MyTask3": {}
}
```

这些任务名与 `interface.json` 中的 `task[].entry` 对应。

#### 3.2.3 resource/image/ — 图像识别模板

存放用于图像识别匹配的截图模板。MaaFramework 通过截图与模板的比对来定位界面元素。

#### 3.2.4 resource/model/ — OCR 模型

存放 PaddleOCR 文字识别模型。由 `configure.py` 从 `MaaCommonAssets` 子模块复制而来，默认使用 `ppocr_v4/zh_cn` (中文识别模型)。

### 3.3 CI/CD 模块

| 工作流 | 触发条件 | 功能 |
|--------|----------|------|
| `check.yml` | push/PR 到任意分支 (路径: `.github/workflows/check.yml`, `assets/**`, `**.py`) | 安装 maafw Python 包，运行 `check_resource.py` 校验资源 |
| `install.yml` | push tag `v*` / push/PR (同上路径) / 手动触发 | 多平台构建 (Windows/Linux/macOS/Android × aarch64/x86_64)，下载 MaaFramework，运行 `install.py` 打包，发布 Release |

---

## 4. 关键类与函数说明

### 4.1 configure.py

#### `configure_ocr_model()`

```python
def configure_ocr_model() -> None
```

**功能**: 配置 OCR 模型文件

**逻辑**:
1. 检查 `assets/MaaCommonAssets/OCR` 目录是否存在，不存在则提示用户完整克隆仓库后退出
2. 检查 `assets/resource/model/ocr` 目录是否存在
   - 不存在: 从 `MaaCommonAssets/OCR/ppocr_v4/zh_cn` 复制 OCR 模型
   - 已存在: 跳过复制，打印提示信息

**依赖**: `pathlib.Path`, `shutil`

### 4.2 install.py

#### 模块级变量

| 变量 | 类型 | 说明 |
|------|------|------|
| `working_dir` | `Path` | 项目根目录 (`__file__` 的父目录) |
| `install_path` | `Path` | 安装目标路径 `install/` |
| `version` | `str` | 版本号，取自命令行参数或默认 `v0.0.1` |

#### `install_deps()`

```python
def install_deps() -> None
```

**功能**: 安装 MaaFramework 依赖到 `install/` 目录

**逻辑**:
1. 检查 `deps/bin` 是否存在，不存在则提示下载 MaaFramework 后退出
2. 复制 `deps/bin` 到 `install/`，排除以下不需要的组件:
   - `*MaaDbgControlUnit*` (调试控制单元)
   - `*MaaThriftControlUnit*` (Thrift 控制单元)
   - `*MaaRpc*` (RPC 组件)
   - `*MaaHttp*` (HTTP 组件)
3. 复制 `deps/share/MaaAgentBinary` 到 `install/MaaAgentBinary`

#### `install_resource()`

```python
def install_resource() -> None
```

**功能**: 安装资源文件到 `install/` 目录

**逻辑**:
1. 调用 `configure_ocr_model()` 确保 OCR 模型已配置
2. 复制 `assets/resource` 到 `install/resource`
3. 复制 `assets/interface.json` 到 `install/`
4. 读取 `install/interface.json`，写入版本号，保存

#### `install_chores()`

```python
def install_chores() -> None
```

**功能**: 复制附加文件 (README.md, LICENSE) 到 `install/` 目录

### 4.3 check_resource.py

#### `check(dirs: List[Path]) -> bool`

```python
def check(dirs: List[Path]) -> bool
```

**功能**: 校验指定目录下的资源文件是否合法

**逻辑**:
1. 创建 `Resource` 实例 (来自 `maa.resource` 包)
2. 遍历每个目录，调用 `resource.post_path(dir).wait().status()` 进行校验
3. 任一目录校验失败则返回 `False`，全部通过返回 `True`

**依赖**: `maa.resource.Resource`, `maa.tasker.Tasker`, `maa.tasker.LoggingLevelEnum`

#### `main()`

```python
def main() -> None
```

**功能**: 入口函数，设置日志级别并执行校验

**逻辑**:
1. 检查命令行参数，无参数则打印用法并退出
2. 设置 Tasker 日志级别为 `All`
3. 将命令行参数转为 Path 列表，调用 `check()` 校验

---

## 5. 依赖关系

### 5.1 外部依赖

| 依赖 | 类型 | 用途 | 获取方式 |
|------|------|------|----------|
| MaaFramework | 二进制包 | 核心自动化引擎 | [GitHub Release](https://github.com/MaaXYZ/MaaFramework/releases) 下载到 `deps/` |
| MaaCommonAssets | Git 子模块 | OCR 模型等公共资源 | `git clone --recursive` 自动获取 |
| maafw | Python 包 | MaaFramework Python 绑定 (用于 `check_resource.py`) | `pip install maafw --pre` |

### 5.2 内部依赖关系

```
install.py ─────import────→ configure.py
                              │
                              └── 读取 assets/MaaCommonAssets/OCR/

check_resource.py ──import──→ maa.resource (maafw 包)
                  ──import──→ maa.tasker  (maafw 包)

configure.py ──读取──→ assets/MaaCommonAssets/OCR/ppocr_v4/zh_cn
              ──写入──→ assets/resource/model/ocr/

install.py ──读取──→ deps/bin/               (MaaFramework 二进制)
             ──读取──→ deps/share/MaaAgentBinary/
             ──读取──→ assets/resource/
             ──读取──→ assets/interface.json
             ──写入──→ install/               (打包输出目录)
```

### 5.3 开发依赖 (Node.js)

| 包名 | 版本 | 用途 |
|------|------|------|
| `prettier-plugin-multiline-arrays` | ^3.0.6 | Prettier 多行数组格式化插件 |

### 5.4 Pre-commit Hooks

| Hook | 版本 | 作用范围 |
|------|------|----------|
| oxipng | v9.1.2 | PNG 图片无损压缩 |
| prettier | v4.0.0-alpha.8 | YAML/JSON 格式化 |
| markdownlint-cli2 | v0.13.0 | Markdown 语法检查 (`docs/` 和 `README.md`) |

---

## 6. 项目运行方式

### 6.1 环境准备

1. **克隆仓库** (必须使用 `--recursive` 以获取 OCR 模型子模块):
   ```bash
   git clone --recursive https://github.com/MaaXYZ/MaaPracticeBoilerplate.git
   ```

2. **下载 MaaFramework**:
   - 从 [MaaFramework Release](https://github.com/MaaXYZ/MaaFramework/releases) 下载对应平台包
   - 解压到项目根目录的 `deps/` 文件夹中

3. **配置 OCR 模型**:
   ```bash
   python ./configure.py
   ```
   此命令将 PaddleOCR v4 中文模型复制到 `assets/resource/model/ocr/`

### 6.2 开发调试

#### 方式一: 使用 MaaDebugger

使用 [MaaDebugger](https://github.com/MaaXYZ/MaaDebugger) 进行可视化调试，支持截图、ROI 获取、取色等功能。

#### 方式二: 本地安装运行

1. **执行安装脚本**:
   ```bash
   python ./install.py [版本号]
   ```
   版本号默认为 `v0.0.1`，也可通过命令行参数指定。

2. **运行 MaaPiCli**:
   - **Windows**: 运行 `install/MaaPiCli.exe`
   - **Linux/macOS**: 
     ```bash
     chmod a+x install/MaaPiCli
     ./install/MaaPiCli
     ```

### 6.3 资源校验

```bash
pip install maafw --pre
python ./check_resource.py ./assets/resource/
```

使用 MaaFramework 的 Python 绑定校验 pipeline 资源文件的合法性。

### 6.4 CI/CD 流程

#### 资源校验 (check.yml)

- **触发**: push/PR 到任意分支 (仅 `.github/workflows/check.yml`, `assets/**`, `**.py` 变更时)
- **环境**: windows-latest
- **步骤**: 安装 maafw → 运行 `check_resource.py`

#### 构建与发布 (install.yml)

- **触发**: push tag `v*` / push/PR / 手动触发
- **平台矩阵**:

| 平台 | 运行环境 | 架构 |
|------|----------|------|
| Windows | windows-latest | aarch64, x86_64 |
| Linux | ubuntu-latest | aarch64, x86_64 |
| macOS | macos-latest | aarch64, x86_64 |
| Android | macos-latest | aarch64, x86_64 |

- **步骤**: 下载 MaaFramework → 运行 `install.py` → 上传 Artifact → (仅 tag 触发) 创建 GitHub Release

#### 版本号生成规则

- **Tag 触发 (正式发布)**: 使用 tag 名作为版本号 (如 `v1.0.0`)
- **非 Tag 触发 (CI 构建)**: 格式为 `{最新tag}-ci.{日期}-{commit_hash}`

### 6.5 发布版本

1. 确保仓库 Settings → Actions → General → Read and write permissions 已开启
2. 创建并推送 tag:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. CI 自动构建并发布到 GitHub Release

---

## 7. 配置文件详解

### 7.1 interface.json 结构

```json
{
    "controller": [
        {
            "name": "显示名称",
            "type": "Adb | Win32",
            "win32": {                    // 仅 Win32 类型
                "class_regex": ".*",      // 窗口类名正则
                "window_regex": "Visual Studio"  // 窗口标题正则
            }
        }
    ],
    "resource": [
        {
            "name": "显示名称",
            "path": ["{PROJECT_DIR}/resource"]  // 资源路径列表，支持叠加
        }
    ],
    "task": [
        {
            "name": "显示名称",
            "entry": "PipelineEntryName",       // 对应 pipeline JSON 中的 key
            "option": ["选项名"],                // 可选
            "pipeline_override": {}              // 可选，动态参数覆盖
        }
    ],
    "option": {
        "选项名": {
            "cases": [
                {
                    "name": "选项显示名",
                    "pipeline_override": {       // 选中此 case 时覆盖的 pipeline 参数
                        "TaskName": { "key": "value" }
                    }
                }
            ]
        }
    }
}
```

### 7.2 Pipeline JSON 结构

Pipeline 文件位于 `assets/resource/pipeline/` 下，每个 JSON 文件定义一组任务。顶层 key 为任务名，value 为任务配置 (识别方式、执行动作、下一步等)。具体字段请参考 [MaaFramework 文档](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.1-%E4%BB%BB%E5%8A%A1%E7%AE%A1%E9%81%93%E6%B3%A8%E5%86%8C%E5%8D%8F%E8%AE%AE.md)。

### 7.3 VSCode 配置

项目推荐安装以下 VSCode 插件:

| 插件 | 用途 |
|------|------|
| `ms-python.black-formatter` | Python 代码格式化 |
| `nekosu.maa-support` | MaaFramework 开发支持 (调试、截图、ROI、取色) |
| `davidanson.vscode-markdownlint` | Markdown 语法检查 |

VSCode 的 `settings.json` 配置了 JSON Schema 验证:
- `assets/resource/**/*.json` → `deps/tools/pipeline.schema.json`
- `assets/interface.json` → `deps/tools/interface.schema.json`
- `install/config/maa_pi_config.json` → `deps/tools/interface_config.schema.json`

---

## 8. Git 子模块

| 子模块 | 路径 | 来源 |
|--------|------|------|
| MaaCommonAssets | `assets/MaaCommonAssets` | https://github.com/MaaXYZ/MaaCommonAssets |

此子模块提供 OCR 模型等公共资源，`configure.py` 从中提取 PaddleOCR v4 中文模型到项目资源目录。

---

## 9. 开发工作流总结

```
1. git clone --recursive        → 获取项目与子模块
2. 下载 MaaFramework → deps/    → 获取核心引擎
3. python configure.py          → 配置 OCR 模型
4. 编辑 assets/ 资源文件        → 开发自动化任务
   ├── interface.json           → 定义接口
   ├── resource/pipeline/*.json → 定义任务流程
   ├── resource/image/          → 添加识别模板
   └── resource/model/          → (可选) 自定义 OCR 模型
5. python install.py            → 本地打包测试
6. 运行 MaaPiCli                → 执行自动化任务
7. git tag v1.0.0 && push       → CI 自动构建发布
```
