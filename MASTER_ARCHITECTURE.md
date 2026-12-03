我会将目前讨论的内容整合成一份可长期保存的 DanmakuFactory 总体技术架构与开发实施规范（Master Architecture & Development Blueprint）。

这份文档不只是总结技术选型，还会包含项目目标、技术决策及理由、核心库边界、参数验证体系、跨平台架构、GUI 设计原则、许可证、构建发布、下载更新、测试标准、实施阶段、验收条件和未来决策规则。

我会特别区分三种信息：

- 已确定：已经达成一致的项目决策。
- 建议方案：未来实施时应采用的架构设计。
- 待验证：必须通过实际仓库审计、构建或测试才能最终确认的事项。

这样以后即使重新开启一个对话，也可以直接将这份文档作为项目的技术上下文，而不必重新讨论整个选型过程。

# DanmakuFactory

# 总体技术架构与开发实施规范

**Master Architecture & Development Blueprint**

| 文档属性      | 内容                                            |
| --------- | --------------------------------------------- |
| 项目名称      | DanmakuFactory                                |
| 文档版本      | 1.0                                           |
| 文档性质      | 总体架构设计、技术选型、开发路线及实施规范                         |
| 架构方向      | Desktop-first / Native-first / Multi-platform |
| 核心语言      | C17 + Rust                                    |
| 桌面 GUI    | Rust + Slint                                  |
| 移动端 GUI   | Flutter / Dart                                |
| Web GUI   | Flutter Web                                   |
| Web 核心    | C17 → WebAssembly                             |
| CLI       | Rust                                          |
| 项目许可证     | MIT OR Apache-2.0                             |
| 桌面目标平台    | Windows / Linux / macOS                       |
| 移动目标平台    | Android / iOS，HarmonyOS 作为独立适配目标              |
| Web 部署    | GitHub Pages                                  |
| 二进制发布     | GitHub Releases                               |
| CDN 预算    | 不依赖付费 CDN                                     |
| Windows 7 | 社区实验性支持，不作正式承诺                                |
| 当前状态      | 架构规划完成，待进行系统性仓库审计和分阶段实施                       |

---

# 第一章：项目定位与总体目标

## 1.1 项目定位

DanmakuFactory 的定位是：

**一款以专业桌面软件为核心，同时提供移动端辅助应用和轻量 Web 在线工具的跨平台弹幕处理软件。**

项目不以简单的跨平台 GUI 为目标，而是希望形成一个具有长期维护能力、模块化架构、统一业务规则和独立发布能力的专业软件产品。

主要产品形态：

1. Desktop：专业弹幕处理、转换和管理软件。
2. CLI：独立的命令行处理工具。
3. Mobile：面向轻量文件处理和项目管理的移动应用。
4. Web：不需要安装软件即可使用的在线弹幕转换工具。
5. Core Library：独立、可复用的弹幕处理引擎。

## 1.2 产品优先级

优先级如下：

| 优先级 | 产品           | 定位               |
| --- | ------------ | ---------------- |
| P0  | Desktop      | 核心产品             |
| P1  | Core Library | 全平台共用的核心         |
| P1  | CLI          | 自动化、脚本及批量处理      |
| P2  | Mobile       | 辅助产品             |
| P2  | Web          | 轻量在线转换           |
| P3  | 扩展能力         | 插件、云同步、复杂编辑等未来功能 |

Desktop 是主要开发方向。

不能因为移动端或 Web 的技术需求，反过来限制桌面端的专业体验。

## 1.3 核心设计原则

### 原则一：核心与 UI 分离

弹幕解析、参数验证、格式转换等业务规则不应依赖具体 GUI 框架。

### 原则二：一套业务规则

所有平台必须共享同一套核心参数定义、默认值、合法性验证和转换行为。

### 原则三：按平台选择 UI

桌面、移动端和 Web 不强求使用同一套 UI 技术。

### 原则四：桌面优先

优先满足专业桌面软件对交互、窗口管理、键盘快捷键、批量处理、性能和资源占用的要求。

### 原则五：模块化发布

UI、核心引擎和可选资源尽可能独立更新，避免小改动造成完整安装包重新下载。

### 原则六：离线优先

桌面版必须能够在没有网络连接的情况下完成核心弹幕处理。

Web 版尽可能在浏览器本地完成处理，不上传用户文件。

### 原则七：避免不必要的技术复杂度

不为了使用某个新框架而重写已有功能，也不为了统一语言而牺牲合适的产品技术。

---

# 第二章：最终技术选型

## 2.1 总体技术栈

| 技术层                 | 最终选择               | 主要职责                |
| ------------------- | ------------------ | ------------------- |
| Desktop GUI         | Slint              | 专业桌面 UI             |
| Desktop Application | Rust               | 应用业务、任务管理、系统集成      |
| CLI                 | Rust               | 命令行及自动化             |
| Core Engine         | C17                | 弹幕处理核心              |
| Native FFI          | C ABI              | 跨语言调用               |
| Rust 依赖管理           | Cargo              | Rust Workspace      |
| C 构建                | xmake              | C Core 与相关依赖        |
| Mobile GUI          | Flutter            | Android / iOS       |
| Mobile 语言           | Dart               | 移动端业务逻辑             |
| Mobile Native 调用    | Dart FFI           | 调用 C Core           |
| Web GUI             | Flutter Web        | 轻量在线转换界面            |
| Web Core            | C17 + WASM         | 浏览器本地弹幕处理           |
| Web 互操作             | JavaScript Interop | Dart 与 C WASM 之间的桥接 |
| Web 托管              | GitHub Pages       | 静态网页托管              |
| CI/CD               | GitHub Actions     | 自动构建、测试和发布          |
| 二进制发布               | GitHub Releases    | 安装包及组件发布            |

## 2.2 为什么选择 Rust + Slint？

项目已确认，在相同实验条件下，Slint 相较 Flutter：

- 首次启动时间更短。
- 内存占用更低。
- 最终安装包更小。

这使得 Slint 在 Desktop-first 的定位下具有实际优势。

Rust + Slint 适合承担：

- 专业桌面工作区。
- 文件管理和批量处理。
- 参数配置。
- 任务进度。
- 实时预览。
- 系统集成。
- 平台适配。

同时，Rust 也是项目的重要学习方向。

项目将通过实际开发学习 Rust 的：

- Ownership。
- Borrowing。
- Lifetime。
- Error Handling。
- Trait。
- Generic。
- Async。
- FFI。
- 模块化设计。
- 跨平台编译。

## 2.3 为什么不把 GPUI 作为主框架？

GPUI 是值得关注的 Rust GUI 框架，特别适合研究现代 GPU UI、复杂交互和专业桌面工作区。

但目前不将其纳入正式生产主线。

原因：

1. 独立应用开发生态仍需评估。
2. API 稳定性需要持续观察。
3. 移动端不是其主要优势。
4. Web 不是其主要目标。
5. 项目已经有 Slint 实验实现。
6. 已有 Slint 的体积和资源占用实验结果。

GPUI 可以保留为技术研究对象。

如果未来 Slint 无法满足特定 UI 能力，可以重新评估。

## 2.4 其他 GUI 框架的定位

| 框架                   | 当前定位            |
| -------------------- | --------------- |
| Slint                | 正式 Desktop 主框架  |
| GPUI                 | 实验性研究           |
| Iced                 | 备选              |
| egui                 | 工具型 UI、调试和原型    |
| Tauri                | 不作为主 Desktop 框架 |
| Flutter Desktop      | 不作为正式主线         |
| Flutter Mobile / Web | 正式使用            |

不维护两套功能相同的正式桌面 GUI。

---

# 第三章：C17 Core 设计规范

## 3.1 核心定位

核心库正式定义为：

**Danmaku Core / libdanmaku**

C17 Core 是整个 DanmakuFactory 的统一业务规则来源。

它不仅负责文件读写和格式转换，还负责所有与弹幕领域有关的规则。

## 3.2 为什么选择 C17？

C17 是 C11 的修正版本，兼容性较为稳妥。

选择 C17 的原因：

1. 保留现有 C11 代码的迁移基础。
2. 现代 GCC、Clang 和 MSVC 工具链具有实际支持。
3. 不需要为了升级语言标准而进行大规模重写。
4. 适合 Native 和 WebAssembly 构建。
5. 与 Rust、Dart FFI 的交互成熟。

C23 作为未来评估方向。

不强制整个项目立即升级 C23。

如果某些 C23 特性能明确改善代码质量，可以先进行局部实验，但必须检查所有目标编译器的实际支持情况。

不应为了使用较新的语言特性而牺牲跨平台兼容性。

## 3.3 Core 的职责范围

| 模块       | 是否属于 C Core |
| -------- | ----------- |
| 弹幕数据模型   | 是           |
| 弹幕格式解析   | 是           |
| 弹幕格式序列化  | 是           |
| 格式转换     | 是           |
| 参数默认值    | 是           |
| 参数合法性验证  | 是           |
| 参数归一化    | 是           |
| 格式能力查询   | 是           |
| 格式兼容性判断  | 是           |
| 弹幕数据验证   | 是           |
| 统计信息     | 是           |
| 统一错误码    | 是           |
| 核心文件处理   | 是           |
| CLI 参数解析 | 否           |
| GUI 输入交互 | 否           |
| 任务调度     | 否           |
| UI 状态管理  | 否           |
| 窗口管理     | 否           |
| 自动更新     | 否           |
| 平台文件对话框  | 否           |

## 3.4 参数验证的统一原则

这是项目必须严格遵守的架构规则：

**所有业务参数的合法性判断，只允许由 C Core 提供权威实现。**

GUI、CLI、Mobile 和 Web 不得分别实现独立的业务验证规则。

但是，前端可以保留交互层验证。

### 三层验证体系

第一层：UI 输入验证。

例如：

- 输入框不能为空。
- 数字格式是否正确。
- 是否已经选择文件。
- 必填项是否填写。
- 输入过程中即时显示错误。

这一层仅用于用户体验。

第二层：CLI 参数解析。

由 Rust Clap 等工具处理：

- 命令名称。
- 参数名称。
- 参数类型。
- 必填参数。
- 命令行字符串解析。

CLI 参数解析不决定业务参数是否有效。

第三层：Core 业务验证。

由 C Core 统一完成：

- FPS 范围。
- 分辨率。
- 字体大小。
- 透明度。
- 时间范围。
- 输入输出格式组合。
- 参数之间的冲突。
- 默认值。
- 归一化。
- 转换能力判断。

GUI、CLI、Mobile、Web 都必须调用同一套验证函数。

## 3.5 参数处理流程

统一流程：

```
User Input
    |
    v
Frontend Parsing
    |
    v
C Core Validation
    |
    v
C Core Normalization
    |
    v
Normalized Options
    |
    v
C Core Conversion
    |
    v
Conversion Result
```

业务参数不能在多个前端分别归一化。

如果默认值发生变化，所有平台应立即采用新的核心规则。

## 3.6 建议的 C API

以下为设计示意，需要根据现有代码调整：

```
typedef struct df_options df_options;
typedef struct df_diagnostics df_diagnostics;
typedef struct df_result df_result;
typedef struct df_schema df_schema;

df_status df_get_version(df_version *version);

df_status df_get_supported_formats(
    df_format_list **formats
);

df_status df_get_option_schema(
    df_schema **schema
);

df_status df_validate_options(
    const df_options *options,
    df_diagnostics **diagnostics
);

df_status df_normalize_options(
    const df_options *input,
    df_options **output
);

df_status df_convert(
    const df_options *options,
    df_result **result
);

void df_free_options(df_options *options);

void df_free_result(df_result *result);

void df_free_diagnostics(
    df_diagnostics *diagnostics
);
```

正式实现时应采用：

- 不透明结构体。
- 固定宽度整数。
- 明确的 UTF-8 字符串约定。
- 明确的内存所有权。
- 对应的释放函数。
- API 版本。
- 统一错误码。
- 稳定的跨语言调用约定。

避免直接向 Dart 和 Rust 暴露复杂的 C 内部结构体布局。

## 3.7 JSON Schema 的作用

建议增加：

```
schemas/
├── options.schema.json
├── formats.schema.json
└── diagnostics.schema.json
```

JSON Schema 用于：

- 描述参数。
- 文档生成。
- 前端展示。
- 自动化测试。
- 接口兼容性检查。

但 JSON Schema 不是第二套业务验证实现。

复杂的跨字段约束仍由 C Core 判断。

## 3.8 错误处理

建议统一错误码，例如：

```
DF_OK
DF_INVALID_ARGUMENT
DF_INVALID_FORMAT
DF_INVALID_FPS
DF_UNSUPPORTED_CONVERSION
DF_INPUT_NOT_FOUND
DF_OUTPUT_ERROR
DF_PARSE_ERROR
DF_MEMORY_ERROR
DF_CANCELLED
DF_INTERNAL_ERROR
```

实际错误码应审计现有代码后确定。

诊断信息至少包括：

- 错误码。
- 字段名。
- 错误说明。
- 严重级别。
- 必要时包含输入文件位置。

错误码用于程序判断，错误消息用于用户显示。

不应依赖解析错误字符串来判断程序逻辑。

## 3.9 内存管理

C ABI 必须明确内存所有权。

建议：

- C Core 分配的复杂对象由 C Core 提供释放函数。
- 不允许 Rust 和 Dart 随意释放 C 内部内存。
- 不允许 C Core 释放调用方仍然拥有的缓冲区。
- 对字符串和字节数组明确长度。
- 处理大文件时尽量使用流式读取和分块处理。

## 3.10 线程安全与取消

C Core 应明确：

- 哪些 API 可以并发调用。
- 是否允许多个转换任务同时执行。
- 全局状态是否存在。
- 字体缓存是否线程安全。
- 回调函数的线程上下文。
- 取消操作的响应机制。

建议优先采用每个任务独立的上下文对象。

不要依赖一个全局可变的转换状态。

---

# 第四章：Rust Application Layer

## 4.1 定位

Rust 是 Desktop 和 CLI 的主业务协调语言。

Rust 不重复实现 C Core 的弹幕领域规则。

Rust 主要负责：

- 应用生命周期。
- 任务管理。
- 配置。
- 文件系统。
- UI 状态。
- 平台 API。
- C FFI 封装。
- 更新系统。

## 4.2 建议的 Rust Workspace

```
crates/
├── app-core/
├── domain/
├── engine-ffi/
├── job-manager/
├── config/
└── platform/
```

### app-core

负责：

- 应用业务协调。
- 命令分发。
- 服务组合。
- 应用状态。

### domain

负责 Rust 侧的应用模型和业务协调类型。

注意：不得重复定义与 C Core 冲突的弹幕验证规则。

### engine-ffi

负责：

- 调用 C ABI。
- Rust 类型封装。
- 安全边界。
- 内存释放。
- 错误码映射。
- 版本兼容。

### job-manager

负责：

- 批量任务。
- 任务队列。
- 任务状态。
- 进度。
- 取消。
- 错误记录。

### config

负责：

- 应用配置。
- 用户偏好。
- 窗口布局。
- 主题。
- 最近文件。

### platform

负责：

- 平台路径。
- 系统对话框。
- 剪贴板。
- 系统托盘。
- 文件关联。
- 平台相关 API。

## 4.3 Tokio 的使用原则

Tokio 可以用于需要异步调度的工作。

但不应该无条件引入整个异步运行时。

对于简单桌面程序，可以优先评估：

- 标准线程。
- 任务队列。
- Slint 事件循环。
- 必要时引入 Tokio。

如果 C Core 的转换函数是同步阻塞的，应放到后台工作线程，不能阻塞 Slint UI 线程。

## 4.4 GUI 与 CLI 共用 Rust 业务层

架构：

```
            app-core
                |
        +-------+-------+
        |               |
      Desktop          CLI
        |               |
      Slint           Clap
        |               |
        +-------+-------+
                |
             engine-ffi
                |
             C Core
```

CLI 不应该启动 GUI。

GUI 也不应该通过执行 CLI 命令来完成内部业务操作。

二者直接共享 Rust 应用服务和 C Core。

---

# 第五章：Desktop GUI 设计

## 5.1 技术选择

- Slint。
- Rust。
- C17 Core。
- 按需引入 GPU 扩展能力。

GPUI 不进入当前正式主线。

## 5.2 UI 设计方向

采用专业桌面工具的视觉风格。

参考产品方向：

- DaVinci Resolve。
- 专业音频工作站。
- 专业视频编辑器。
- 现代开发工具。
- 专业文件处理软件。

不应简单地把默认控件排列成窗口。

## 5.3 设计原则

- Dark Mode 默认。
- Light Mode 可选。
- 统一 Design Token。
- 高 DPI。
- 响应式布局。
- 面板可调整大小。
- 保存工作区布局。
- 完整键盘快捷键。
- 统一图标系统。
- 轻量动画。
- 清晰的信息层级。

## 5.4 建议的工作区

```
+--------------------------------------------------+
| DanmakuFactory                 Settings    Help  |
+-----------+--------------------------+-----------+
|           |                          |           |
| Convert   |       Workspace          | Options   |
|           |                          |           |
| Preview   |       File List           | Format    |
|           |                          |           |
| History   |       Processing          | Advanced  |
|           |                          |           |
+-----------+--------------------------+-----------+
| Jobs: 3 running     Completed: 12       Ready     |
+--------------------------------------------------+
```

主要面板：

1. Navigation。
2. Workspace。
3. File List。
4. Preview。
5. Properties Inspector。
6. Job Center。
7. History。
8. Settings。

## 5.5 Design System

建议建立：

```
ui/
├── components/
├── pages/
├── panels/
├── themes/
├── icons/
└── tokens/
```

设计 Token 至少包括：

- Colors。
- Typography。
- Spacing。
- Radius。
- Shadows。
- Borders。
- Animation。
- Icon Size。

## 5.6 弹幕渲染与预览

不能假设 Slint 普通 UI 控件可以承担全部复杂弹幕绘制任务。

建议独立设计：

```
Slint UI
    |
Preview Controller
    |
Render Backend
    |
Text Layout
    |
Glyph Cache
    |
GPU Rendering
```

需要时再评估 wgpu。

不要在第一阶段就为了 GPU 引入额外复杂度。

弹幕预览还应考虑：

- 时间同步。
- 字体测量。
- 字形缓存。
- 大量弹幕同时运动。
- 帧率。
- 内存占用。
- 字体回退。

字体库根据实际需求评估 FreeType、HarfBuzz 等。

---

# 第六章：Mobile 技术架构

## 6.1 技术选择

- Flutter。
- Dart。
- C17 Core。
- Dart FFI。

继续利用现有 hihkm/DanmakuFactory 的 Flutter 实现和相关跨平台工作。

不要求移动端改成 Slint。

## 6.2 架构

```
Flutter UI
    |
Dart Application Layer
    |
Dart FFI
    |
C ABI
    |
C17 Core
```

## 6.3 移动端功能定位

移动端不需要完整复刻桌面工作区。

建议支持：

- 单文件转换。
- 批量文件导入。
- 常用格式预设。
- 参数配置。
- 转换进度。
- 结果分享。
- 文件管理。
- 轻量项目查看。

## 6.4 FFI 注意事项

Flutter Native 使用 dart。

应注意：

- 内存分配和释放。
- Dart/C 类型映射。
- UTF-8 字符串处理。
- 后台 Isolate。
- 耗时转换任务。
- iOS 静态链接。
- Android ABI。

不要在 Flutter UI 主线程执行大型 C 转换任务。

## 6.5 HarmonyOS

HarmonyOS 保留为独立适配目标。

现有 Flutter Fork 的相关实现可以作为参考，但需要确认：

- 当前 Flutter HarmonyOS 适配环境。
- C ABI 可用性。
- 编译工具链。
- 文件访问权限。
- FFI 支持情况。

不将 HarmonyOS 的可用性假定为标准 Flutter 官方平台能力。

---

# 第七章：Web 技术架构

## 7.1 产品定位

Web 是轻量在线弹幕转换工具。

不追求完整在线编辑器。

功能范围：

- 文件上传。
- 格式选择。
- 常用参数。
- 转换。
- 下载。
- 错误提示。

暂不实现：

- 用户账户。
- 云端存储。
- 云同步。
- 完整编辑器。
- 在线协作。
- 服务端转换。
- 云端任务队列。

## 7.2 技术栈

- Flutter Web。
- Dart。
- C17。
- Emscripten。
- WebAssembly。
- JavaScript Interop。
- GitHub Pages。

## 7.3 Web 架构

```
Flutter Web UI
      |
Dart Conversion Service
      |
JavaScript Interop
      |
Emscripten JS Module
      |
C17 WebAssembly
      |
Conversion Result
      |
Browser Download
```

重要：

Flutter Web 不支持普通 dart。

不能直接把 Native 动态库加载方式照搬到 Web。

Web 必须使用 JavaScript Interop 桥接 C WASM。

Flutter Wasm 构建和 C Core WASM 是两个不同的构建产物。

需要专门设计二者之间的 JS 桥接接口。

## 7.4 WASM 构建

优先复用现有 xmake 中的 WASM 构建目标。

检查现有：

- Emscripten。
- C Core。
- yyjson。
- PCRE2。
- FreeType。
- HarfBuzz。
- 字体相关代码。

不要未经验证就把 Native 依赖全部引入 Web 构建。

Fontconfig 等依赖操作系统环境的功能需要单独处理。

Web 端应优先使用浏览器环境和显式配置。

## 7.5 两种 Web 构建

建议保留：

```
web-wasm/
web-js/
```

其中：

- web-wasm：Flutter Wasm 构建。
- web-js：Flutter JavaScript 构建。

两种构建均使用 C Core WASM。

如果浏览器不支持 Flutter Wasm 所需能力，使用 JS 构建。

必须对目标浏览器进行真实测试。

## 7.6 本地文件处理

Web 应尽量不上传用户文件。

推荐流程：

```
Browser File
    |
Read Bytes
    |
WASM Memory
    |
C Core
    |
Output Bytes
    |
Browser Download
```

应考虑：

- 文件大小限制。
- WASM 内存限制。
- 大文件处理。
- 浏览器内存释放。
- 转换异常。
- 页面刷新中断。
- 下载文件名。
- 浏览器兼容性。

## 7.7 GitHub Pages

Web 静态文件由 GitHub Pages 托管。

建议使用 GitHub Actions：

```
Flutter Web
    |
flutter build web
    |
Build C Core WASM
    |
Generate JS Bindings
    |
Integration Tests
    |
Publish build/web
    |
GitHub Pages
```

必须注意 Flutter Web 的构建输出和 GitHub Pages 的子路径配置。

如果使用：

[https://username.github.io/DanmakuFactory/](https://username.github.io/DanmakuFactory/)

必须正确配置 base href 和静态资源路径。

不能假设所有静态资源都部署在域名根目录。

---

# 第八章：Windows 7 兼容策略

## 8.1 正式支持平台

- Windows 10。
- Windows 11。
- Linux。
- macOS。

## 8.2 Windows 7

Windows 7 只作为社区实验性目标。

不承诺：

- 所有版本可用。
- 所有功能正常。
- 自动更新可用。
- 持续兼容未来依赖。
- 正式安全支持。

## 8.3 实验内容

需要检查：

- Windows API。
- Renderer。
- GPU 能力。
- DLL 依赖。
- C Runtime。
- 编译器。
- 文件对话框。
- 字体加载。
- TLS。
- 安装程序。

如果 Slint 当前版本不支持 Windows 7，不应为了 Windows 7 锁定整个主线依赖。

必要时建立独立兼容分支。

正式主线不受 Windows 7 影响。

---

# 第九章：CLI 设计

## 9.1 技术选择

Rust + Clap。

## 9.2 CLI 职责

- 命令行参数解析。
- 输入输出路径。
- 批量任务。
- 配置读取。
- 输出格式。
- 任务执行。
- 错误报告。
- 脚本自动化。

## 9.3 CLI 不负责

- 重新实现弹幕转换算法。
- 自己维护参数默认值。
- 自己维护业务参数验证规则。
- 自己判断格式能力。

这些全部来自 C Core。

## 9.4 统一业务流程

```
CLI Arguments
    |
Clap Parsing
    |
Rust Application
    |
C Core Validation
    |
C Core Normalization
    |
C Core Conversion
    |
CLI Output
```

## 9.5 输出模式

建议提供：

- Human-readable。
- JSON。
- Quiet。
- Verbose。

统一退出码。

CLI 应能够独立安装、运行和更新。

---

# 第十章：构建系统与项目目录

## 10.1 构建工具

| 工具             | 职责             |
| -------------- | -------------- |
| Cargo          | Rust Workspace |
| xmake          | C17 Core       |
| Flutter        | Mobile / Web   |
| Emscripten     | WASM           |
| GitHub Actions | CI/CD          |

现阶段不要求立即引入 CMake。

只有在确实需要对外提供标准 C/C++ 构建入口时才考虑。

避免多套构建系统重复维护同一目标。

## 10.2 目标目录结构

```
DanmakuFactory/
│
├── apps/
│   ├── desktop/
│   │   ├── src/
│   │   │   ├── main.rs
│   │   │   ├── app.rs
│   │   │   ├── commands/
│   │   │   ├── services/
│   │   │   └── platform/
│   │   ├── ui/
│   │   │   ├── app-window.slint
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── panels/
│   │   │   └── themes/
│   │   └── Cargo.toml
│   │
│   ├── cli/
│   │   └── Cargo.toml
│   │
│   ├── mobile/
│   │   ├── lib/
│   │   └── pubspec.yaml
│   │
│   └── web/
│       ├── lib/
│       └── pubspec.yaml
│
├── crates/
│   ├── app-core/
│   ├── domain/
│   ├── engine-ffi/
│   ├── job-manager/
│   ├── config/
│   └── platform/
│
├── lib/
│   ├── include/
│   ├── src/
│   └── tests/
│
├── bindings/
│   ├── rust/
│   ├── dart/
│   └── wasm/
│
├── schemas/
│   ├── options.schema.json
│   ├── formats.schema.json
│   └── diagnostics.schema.json
│
├── tests/
│   ├── validation/
│   ├── conversion/
│   ├── regression/
│   └── compatibility/
│
├── LICENSE-MIT
├── LICENSE-APACHE
├── NOTICE
├── Cargo.toml
├── xmake.lua
│
└── .github/
    └── workflows/
```

此结构是长期目标，不是立即重构要求。

现有目录应先审计，再逐步迁移。

---

# 第十一章：许可证与版权规范

## 11.1 项目许可证

正式采用：

MIT OR Apache-2.0。

建议根目录：

```
LICENSE-MIT
LICENSE-APACHE
NOTICE
THIRD-PARTY-LICENSES/
```

README 声明：

```
Licensed under either of:

- MIT license
- Apache License, Version 2.0

at your option.
```

这表示使用者可以选择其中一种许可证使用项目代码。

## 11.2 Slint

Desktop 使用 Slint Royalty-free License。

要求：

- 正确遵守 Royalty-free 许可。
- 在 About 页面展示 Slint 署名。
- 不将 Slint 框架单独作为产品分发。
- 不将其 API 单独暴露为产品。
- 发布前复核当时有效的官方许可条款。

## 11.3 第三方许可证

需要逐项检查：

- Slint。
- Rust crates。
- FreeType。
- HarfBuzz。
- PCRE2。
- yyjson。
- Flutter 依赖。
- 图标资源。
- 字体文件。

不能因为项目采用 MIT / Apache-2.0，就认为所有第三方依赖都自动采用相同许可证。

## 11.4 上游代码和 Fork 贡献

必须确认：

- 原始 DanmakuFactory 许可证。
- 实验 Fork 的许可证。
- Flutter Fork 的许可证。
- 各贡献者的版权声明。
- 移植代码的许可证兼容性。

不得将其他贡献者的代码直接视为自己拥有。

---

# 第十二章：下载、发布与更新

## 12.1 总体目标

不依赖付费 CDN。

不增加专门服务器。

优先使用 GitHub 免费生态。

## 12.2 发布来源

| 服务                | 用途          |
| ----------------- | ----------- |
| GitHub Repository | 源代码         |
| GitHub Releases   | 安装包、CLI、组件包 |
| GitHub Pages      | Web、文档、下载入口 |
| GitHub Actions    | 自动构建和发布     |

GitHub 在中国大陆的访问速度可能存在波动。

本项目不承诺解决网络线路问题，而是尽可能降低首次下载和更新的文件体积。

## 12.3 安装包类型

| 平台      | 发行形式                      |
| ------- | ------------------------- |
| Windows | MSI / MSIX / ZIP，按实际工具链选择 |
| Linux   | AppImage / DEB            |
| macOS   | DMG                       |
| Android | APK / AAB                 |
| iOS     | IPA / App Store           |
| CLI     | 独立二进制                     |
| Web     | GitHub Pages 静态文件         |

## 12.4 下载包优化

主要策略：

- Release 构建。
- 移除调试符号。
- Strip。
- LTO。
- 控制依赖。
- 控制 Feature。
- 压缩资源。
- 系统字体优先。
- 非必要资源按需下载。
- 区分 Native 和 WASM 功能。

不要把未使用的字体、模板、示例和开发资源全部塞进首次安装包。

## 12.5 组件化更新

建议 Desktop 包含：

```
DanmakuFactory/
├── app/
├── engine/
├── resources/
└── metadata/
```

分别对应：

- UI。
- Core Engine。
- 可选资源。
- 版本信息。

例如：

```
{
  "version": "1.0.0",
  "platform": "windows-x64",
  "components": {
    "desktop": "1.0.0",
    "engine": "1.0.0",
    "resources": "1.0.0"
  }
}
```

正式 Manifest 还应包含：

- 组件 URL。
- 文件大小。
- SHA-256。
- 数字签名。
- 兼容版本。
- 依赖关系。
- 回滚信息。

## 12.6 更新流程

```
Application Startup
      |
Check Update Manifest
      |
Compare Local Versions
      |
Download Changed Components
      |
Verify Digital Signature
      |
Verify SHA-256
      |
Extract to Temporary Directory
      |
Validate New Components
      |
Switch to New Version
      |
Success / Rollback
```

SHA-256 只能验证文件完整性，不能单独证明发布者身份。

必须使用可信公钥验证数字签名。

## 12.7 第一阶段不做二进制差分

先实现：

1. 组件级更新。
2. 压缩。
3. 断点续传。
4. SHA-256。
5. 数字签名。
6. 回滚。

之后再研究二进制差分更新。

差分更新可能减少流量，但会增加补丁兼容性、文件损坏和回滚复杂度。

## 12.8 不立即开发独立 Launcher

Slint 主程序先负责：

- 更新检查。
- 更新提示。
- 更新下载。
- 更新状态。

当组件数量和更新复杂度真正增加时，再考虑独立 Rust Launcher。

---

# 第十三章：CI/CD 和测试规范

## 13.1 CI 平台

使用 GitHub Actions。

构建平台：

- Windows Runner。
- Ubuntu Runner。
- macOS Runner。

移动端及 Web 使用对应 SDK 和工具链。

## 13.2 测试体系

| 模块      | 测试                               |
| ------- | -------------------------------- |
| C Core  | C 单元测试                           |
| C ABI   | FFI 集成测试                         |
| Rust    | Unit / Integration               |
| CLI     | 命令行测试                            |
| Slint   | UI 集成测试                          |
| Flutter | Dart Unit / Widget / Integration |
| WASM    | 浏览器测试                            |
| 转换结果    | Golden / Regression              |
| 内存      | ASan / UBSan 等                   |
| 发布      | 安装、启动、升级、回滚                      |

## 13.3 统一测试数据

建议：

```
tests/
└── conformance/
    ├── valid/
    ├── invalid/
    ├── boundary/
    ├── defaults/
    ├── formats/
    └── expected/
```

同一组样本必须在：

- C Core。
- Rust CLI。
- Slint Desktop。
- Flutter Mobile。
- Flutter Web / WASM。

中执行。

## 13.4 跨平台回归

每次核心修改必须验证：

- 相同输入。
- 相同参数。
- 相同核心版本。
- 相同转换结果。
- 相同错误码。

如果某个平台无法支持某项功能，必须明确标记能力差异。

不能静默产生不同结果。

---

# 第十四章：性能和资源占用目标

以下为未来的工程目标，不是已经实现的保证值。

## 14.1 Desktop

重点观察：

- 冷启动时间。
- 空闲内存。
- 工作状态内存。
- CPU 占用。
- GPU 占用。
- 大量弹幕转换速度。
- 文件打开速度。
- UI 响应性。

## 14.2 安装包

建议将以下作为初步预算：

| 指标              | 目标             |
| --------------- | -------------- |
| Windows Minimal | 尽量控制在 15 MB 以内 |
| 常规组件更新          | 尽量控制在 5 MB 以内  |
| Core 更新         | 只下载 Engine 组件  |
| 字体              | 优先系统字体         |
| 模板              | 按需下载           |

15 MB 和 5 MB 是待验证的工程预算，不是 Slint 或 Rust 已保证的性能。

需要使用真实 Release 包测量。

如果目标无法在不损害软件功能和稳定性的前提下达到，应重新调整预算，而不是为了数字牺牲质量。

## 14.3 Web

重点观察：

- 首次加载大小。
- WASM 文件大小。
- WASM 初始化时间。
- 大文件内存。
- 转换耗时。
- 浏览器兼容性。
- 页面响应性。

## 14.4 性能测试原则

所有框架比较必须使用：

- 相同功能。
- 相同机器。
- 相同编译配置。
- 相同依赖。
- 相同资源。
- 相同测试场景。

不能直接用 Debug 构建与 Release 构建比较。

---

# 第十五章：开发实施路线

采用里程碑驱动开发，不提前承诺未经验证的工期。

## Phase 0：架构审计

优先级：P0。

目标：

理解实验 Fork 的真实结构，确定可复用代码。

检查：

1. README。
2. xmake.lua。
3. C Core。
4. Rust CLI。
5. Slint GUI。
6. WASM 构建。
7. 第三方依赖。
8. 许可证。
9. Flutter Fork 的功能差异。
10. 当前构建状态。

产出：

- 现有架构图。
- 目录说明。
- 模块依赖图。
- 已有 API 清单。
- 构建目标清单。
- 技术债务清单。
- 迁移建议。

验收：

所有主要模块都有明确职责和依赖关系。

不得在审计完成前贸然重写核心。

## Phase 1：C17 Core API 标准化

优先级：P0。

任务：

1. 检查现有参数结构。
2. 统一默认值。
3. 统一验证函数。
4. 统一归一化。
5. 统一错误码。
6. 统一格式能力查询。
7. 设计稳定 C ABI。
8. 明确内存所有权。
9. 建立测试样本。
10. 验证 Native / WASM。

产出：

- Core API 文档。
- C ABI。
- 错误码规范。
- 参数 Schema。
- 测试样本。

验收：

GUI、CLI、Mobile、Web 可以通过同一套规则完成参数验证。

## Phase 2：Rust Application Layer

优先级：P1。

任务：

1. 建立 Cargo Workspace。
2. 建立 engine-ffi。
3. 建立 app-core。
4. 建立 job-manager。
5. 建立 config。
6. 整理 platform。
7. 将 CLI 接入统一业务层。

验收：

CLI 能独立运行，且不重复实现核心业务规则。

## Phase 3：Slint Desktop

优先级：P1。

任务：

1. Design System。
2. 主窗口。
3. Navigation。
4. Workspace。
5. File List。
6. Properties Inspector。
7. Batch Processing。
8. Job Center。
9. History。
10. Settings。
11. Keyboard Shortcuts。
12. 布局持久化。

验收：

主要弹幕处理工作流可以通过桌面 UI 完整完成。

## Phase 4：Native Cross-platform

优先级：P1。

目标：

- Windows。
- Linux。
- macOS。

任务：

1. 文件系统适配。
2. 字体适配。
3. 系统对话框。
4. DPI。
5. 安装包。
6. 平台差异。
7. CI。
8. 运行测试。

验收：

三个主平台可以独立构建、安装和执行核心功能。

## Phase 5：Flutter Mobile

优先级：P2。

任务：

1. C17 Native Library。
2. Dart FFI。
3. Android 构建。
4. iOS 构建。
5. 文件访问。
6. 后台转换。
7. 结果分享。
8. 移动端 UI 适配。

验收：

移动端使用统一 Core API 完成转换。

## Phase 6：Flutter Web + WASM

优先级：P2。

任务：

1. Emscripten。
2. C Core WASM。
3. JS Interop。
4. Flutter Web UI。
5. 文件输入。
6. 转换。
7. 文件下载。
8. 浏览器兼容。
9. GitHub Pages。

验收：

不需要服务器端处理，用户文件在浏览器本地完成转换。

## Phase 7：发布和更新

优先级：P2。

任务：

1. GitHub Actions。
2. 多平台构建。
3. Release 自动发布。
4. 安装包优化。
5. Manifest。
6. 组件更新。
7. 签名。
8. 回滚。
9. 文档和下载页面。

验收：

可以独立更新 Desktop UI、Core Engine 和可选资源。

---

# 第十六章：项目管理和长期维护

## 16.1 建议的 Git 分支

```
main
    |
    +-- develop
    |
    +-- feature/core-api
    |
    +-- feature/rust-app
    |
    +-- feature/slint-ui
    |
    +-- feature/flutter-mobile
    |
    +-- feature/flutter-web
    |
    +-- release/*
    |
    +-- experimental/windows7
```

分支名称可根据团队实际情况调整。

## 16.2 版本管理

建议采用语义化版本：

MAJOR.MINOR.PATCH。

例如：

- MAJOR：不兼容的核心 API 变化。
- MINOR：新增兼容功能。
- PATCH：修复和兼容性改进。

C ABI 版本与应用版本应分开管理。

例如：

```
Application Version: 2.1.0
Core Version: 1.4.2
Core ABI Version: 1
```

桌面、移动端和 Web 可以使用不同 UI 版本，但必须声明兼容的 Core ABI 版本。

## 16.3 架构决策记录 ADR

重大技术决策必须记录。

建议：

```
docs/
└── adr/
    ├── 0001-c17-core.md
    ├── 0002-rust-application.md
    ├── 0003-slint-desktop.md
    ├── 0004-flutter-mobile-web.md
    ├── 0005-c-abi.md
    ├── 0006-component-updater.md
    └── 0007-github-pages.md
```

每份 ADR 包含：

- 背景。
- 问题。
- 候选方案。
- 最终决定。
- 选择理由。
- 缺点。
- 未来重新评估的条件。

避免以后反复讨论已经做出的决定。

---

# 第十七章：已确定决策与待验证事项

## 17.1 已确定的技术决策

| 决策          | 结果                 |
| ----------- | ------------------ |
| 产品定位        | Desktop-first      |
| 核心语言        | C17                |
| Desktop GUI | Rust + Slint       |
| Desktop 业务层 | Rust               |
| CLI         | Rust               |
| Mobile      | Flutter            |
| Web         | Flutter Web        |
| Web Core    | C17 WASM           |
| 参数验证        | C Core 唯一权威        |
| C ABI       | 跨语言接口              |
| 项目许可        | MIT OR Apache-2.0  |
| Slint 许可    | Royalty-free，发布前复核 |
| Web 托管      | GitHub Pages       |
| 二进制发布       | GitHub Releases    |
| CDN         | 不依赖付费 CDN          |
| 更新          | 组件级更新              |
| Windows 7   | 实验性，不承诺            |
| GPUI        | 实验研究，不进入主线         |
| Tauri       | 不作为主 GUI           |
| C23         | 暂不强制               |

## 17.2 待验证事项

这些事项不能因为架构已经确定，就视为已经实现。

### 仓库审计

- 当前 C Core 的完整 API。
- 当前 C Core 的实际验证能力。
- Rust CLI 与 C Core 的调用关系。
- Slint GUI 的现有完成度。
- WASM 是否能独立完成实际转换。
- 当前依赖和编译选项。
- 两个 Fork 的代码差异。
- Flutter 实现与实验 Fork 的功能差异。

### C Core

- 是否存在重复参数验证。
- 是否存在全局状态。
- 是否支持并发。
- 是否支持任务取消。
- 是否存在内存所有权不明确的问题。
- 是否能稳定编译为 WASM。
- C17 是否被全部目标编译器支持。

### Slint

- 当前版本的目标平台支持。
- Renderer 的性能表现。
- 字体和文本排版。
- 桌面窗口功能。
- Royalty-free 许可证适用性。
- AboutSlint 署名方式。
- 目标安装包实际体积。

### Flutter

- 现有 Flutter 实现的可复用程度。
- Android/iOS FFI。
- HarmonyOS 适配。
- Flutter Web Wasm 与 C WASM 桥接。
- JS 构建回退。
- 浏览器内存管理。

### 发布

- GitHub Releases 下载体验。
- GitHub Pages 实际带宽。
- 断点续传。
- 数字签名。
- 更新回滚。
- 组件兼容性。
- Windows 7 实验性运行。

---

# 第十八章：未来重新评估技术选型的条件

架构不应该成为不可改变的教条。

但是更换技术必须有明确的证据。

## 18.1 什么时候重新评估 Slint？

出现以下情况时重新评估：

- 无法实现必要的桌面交互。
- 关键平台支持不足。
- Renderer 性能无法满足需求。
- 维护风险显著增加。
- UI 开发成本远高于预期。
- 许可证发生不利变化。

候选方案：

- GPUI。
- Iced。
- egui。
- 其他 Rust GUI 框架。

## 18.2 什么时候重新评估 Flutter？

出现以下情况时：

- 移动端维护成本过高。
- Web 端加载体积过大。
- Dart FFI 兼容性存在重大障碍。
- 现有 Flutter Fork 无法持续维护。

## 18.3 什么时候考虑 C23？

只有在：

- 所有目标编译器支持足够成熟。
- 相关特性能改善代码。
- Native / WASM 兼容性已验证。
- 不会增加不必要的维护成本。

时才考虑全面升级。

## 18.4 什么时候考虑独立 Launcher？

只有当：

- UI 与 Engine 更新已经形成较复杂依赖。
- 应用需要在主程序之外执行更新。
- 组件切换和回滚需要独立进程。
- 多个桌面组件需要统一管理。

时再开发独立 Rust Launcher。

---

# 第十九章：项目启动时的工作顺序

重新开始开发时，必须遵循：

1. 读取本架构文档。
2. 检查 Git 当前分支及提交状态。
3. 审计实验 Fork。
4. 不修改任何代码，先输出架构审计报告。
5. 核对当前构建目标。
6. 核对 Core API。
7. 核对 CLI。
8. 核对 Slint GUI。
9. 核对 WASM。
10. 核对许可证。
11. 形成迁移计划。
12. 用户确认后再开始修改。
13. 每个阶段完成后构建、测试和记录。
14. 不在未经验证的情况下进行大规模目录搬迁。

尤其要避免：

- 为了追求 Rust 而重写所有 C 代码。
- 为了统一 UI 而重写 Flutter Mobile。
- 为了目录整洁而一次性重构全部项目。
- 未检查现有 API 就设计新 API。
- 未确认第三方许可就发布二进制。
- 未测量就宣称安装包达到目标大小。

---

# 第二十章：项目总体结论

DanmakuFactory 的长期技术路线正式确定为：

**Rust + Slint + C17 负责桌面与 CLI，Flutter 负责移动端与 Web，所有平台共享 C17 Core。**

这一方案的核心价值在于：

1. 桌面端采用资源占用和启动表现更符合当前实验目标的 Slint。
2. Rust 成为桌面业务和 CLI 的主要开发语言。
3. C17 继续承担成熟的弹幕处理能力，避免无意义的算法重写。
4. C Core 成为唯一的业务参数验证和规则实现来源。
5. Flutter 继续发挥移动端和 Web 的跨平台优势。
6. WASM 使 Web 可以在浏览器本地处理文件。
7. GitHub Pages 和 GitHub Releases 提供无需购买 CDN 的基础发布体系。
8. 组件级更新减少网络条件不佳时的重复下载。
9. Windows 7 保留社区实验空间，但不限制主线发展。
10. MIT / Apache-2.0 保持项目宽松的开源许可方向。

最重要的架构思想：

**一份核心算法，一套业务规则，一个稳定的 C ABI，多套平台 UI，独立的构建和发布体系。**

这份架构的目的不是追求技术栈数量，而是确保未来更换 GUI、增加平台、调整发布方式时，不需要重写弹幕核心。

---

# 附录 A：主要参考仓库与官方文档

## 项目仓库

- 实验 Fork：[https://github.com/lengyanyu258/DanmakuFactory](https://github.com/lengyanyu258/DanmakuFactory)
- Flutter 实现：[https://github.com/hihkm/DanmakuFactory](https://github.com/hihkm/DanmakuFactory)
- Flutter 实现 PR #143：[https://github.com/hihkm/DanmakuFactory/pull/143](https://github.com/hihkm/DanmakuFactory/pull/143)

## Rust

- [https://www.rust-lang.org/](https://www.rust-lang.org/)
- [https://doc.rust-lang.org/](https://doc.rust-lang.org/)
- [https://docs.rs/clap/latest/clap/](https://docs.rs/clap/latest/clap/)

## Slint

- [https://slint.dev/](https://slint.dev/)
- [https://docs.slint.dev/latest/](https://docs.slint.dev/latest/)
- [https://github.com/slint-ui/slint](https://github.com/slint-ui/slint)
- [https://github.com/slint-ui/slint/blob/master/FAQ.md](https://github.com/slint-ui/slint/blob/master/FAQ.md)

## GPUI

- [https://github.com/zed-industries/zed/tree/main/crates/gpui](https://github.com/zed-industries/zed/tree/main/crates/gpui)

## Flutter

- [https://flutter.dev/](https://flutter.dev/)
- [https://docs.flutter.dev/](https://docs.flutter.dev/)
- [https://docs.flutter.dev/platform-integration/web/wasm](https://docs.flutter.dev/platform-integration/web/wasm)
- [https://docs.flutter.dev/platform-integration/abi](https://docs.flutter.dev/platform-integration/abi)

## WebAssembly

- [https://emscripten.org/](https://emscripten.org/)
- [https://emscripten.org/docs/](https://emscripten.org/docs/)
- [https://webassembly.org/](https://webassembly.org/)

## GitHub 发布

- [https://docs.github.com/en/actions](https://docs.github.com/en/actions)
- [https://docs.github.com/en/repositories/releasing-projects-on-github](https://docs.github.com/en/repositories/releasing-projects-on-github)
- [https://docs.github.com/en/pages](https://docs.github.com/en/pages)

## C 语言标准

- [https://gcc.gnu.org/projects/c-status.html](https://gcc.gnu.org/projects/c-status.html)
- [https://clang.llvm.org/c_status.html](https://clang.llvm.org/c_status.html)
- [https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance)

---

# 附录 B：新对话恢复项目上下文的标准提示词

当未来重新开启 ChatGPT 对话时，可以将本文件和下面的提示词一起提供。

**提示词：**

请将我提供的《DanmakuFactory 总体技术架构与开发实施规范》作为当前项目的架构基线。

我们正在开发 DanmakuFactory，最终技术路线如下：

- Desktop：Rust + Slint。
- CLI：Rust。
- Core：C17。
- Mobile：Flutter。
- Web：Flutter Web + C17 WASM。
- Native FFI：稳定 C ABI。
- Web FFI：JavaScript Interop。
- 项目许可证：MIT OR Apache-2.0。
- Slint：Royalty-free License，按官方要求署名。
- Web 部署：GitHub Pages。
- 二进制发布：GitHub Releases。
- 不依赖付费 CDN。
- Windows 7 仅实验性支持。

请遵守以下工作原则：

1. 不要重新讨论已经确定的技术选型，除非发现实际技术障碍或新的可靠证据。
2. 不要在未审计仓库之前直接重写代码。
3. 首先检查当前 Git 状态、目录结构、构建配置和现有实现。
4. 优先保留现有 C Core、Rust CLI、Slint GUI 和 Flutter 实现中的可复用代码。
5. 所有弹幕领域参数验证、默认值、归一化和格式能力必须由 C Core 统一提供。
6. Rust 和 Dart 负责应用层，不得复制业务验证规则。
7. Native 和 WASM 必须使用相同的核心算法与一致性测试。
8. 所有重大改动都应先明确范围、依赖和验收条件。
9. 每个阶段完成后必须进行构建、测试和结果检查。
10. 对尚未验证的功能、性能、许可证和平台兼容性必须明确标注，不得假定已经完成。

当前首先应该进行 Phase 0：实验 Fork 的系统性架构审计。

审计结束后，先提交：

- 当前架构图。
- 目录与模块职责。
- C API 清单。
- Rust CLI 与 Slint GUI 的依赖关系。
- WASM 构建情况。
- 第三方依赖与许可证清单。
- 现有功能与目标架构的差距。
- 推荐的最小迁移计划。

在我确认审计报告之前，不要执行大规模重构。

**本文件是长期架构参考，实际实现以当前仓库代码、最新构建结果和经确认的架构决策为准。**

## 文档使用建议

这份文档建议作为项目的长期主文档，保存在 Git 仓库中，例如：

`docs/MASTER_ARCHITECTURE.md`

后续还可以从它拆分出四份独立文档：

1. `CORE_API_SPEC.md`：C17 Core 与 C ABI 规范。
2. `DESKTOP_UI_SPEC.md`：Slint 桌面 UI 与 Design System 规范。
3. `BUILD_AND_RELEASE.md`：构建、打包、更新和发布规范。
4. `DEVELOPMENT_ROADMAP.md`：开发任务、里程碑与验收条件。

最重要的下一步：以这份文档为基线，对 `lengyanyu258/DanmakuFactory` 实验 Fork 做一次只读、逐模块的架构审计。 在审计结果出来之前，暂时不迁移目录、不替换框架、不重写核心代码。