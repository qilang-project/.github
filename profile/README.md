# 奇语 · Qi

**用中文写代码，直接编译成本地程序。**

奇语（Qi）是一门全中文关键字的编译型编程语言，基于 **LLVM 23** 生成原生可执行文件——不需要虚拟机，也不依赖解释器，自带协程并发、自动内存管理和 39 个标准库模块。

[官网 qilang.org](https://qilang.org/) · [国内镜像](https://qilang.superleo.cn/) · [语言文档](https://qilang.org/docs/) · [最新下载](https://github.com/qilang-project/qi/releases/latest) · macOS / Linux / Windows / WebAssembly

```qi
包 主程序;

函数 入口() {
    变量 名字 = "世界";
    打印行("你好，${名字}！");
}
```

```bash
# 安装（macOS）
brew install qilang-project/qi/qi

# 或一键脚本（macOS / Linux）
curl -fsSL https://raw.githubusercontent.com/qilang-project/qi/main/scripts/install.sh | bash

# 运行
qi run 你好.qi
```

## 核心项目

编译器、运行时、语言服务器和图形库用 Rust 编写；Web、CLI、Agent、gRPC、存储、测试等全部用奇语自己编写。

| 仓库 | 做什么 |
| --- | --- |
| [qi](https://github.com/qilang-project/qi) | 编译器核心：LLVM 23 后端、协程并发、自动内存管理、跨平台与 WebAssembly 编译 |
| [qi-runtime](https://github.com/qilang-project/qi-runtime) | 运行时与 39 个标准库模块（HTTP、JSON、数据库、Redis、加密、大模型、MCP 等） |
| [qi-gui](https://github.com/qilang-project/qi-gui) | 跨平台桌面图形库：窗口、egui 控件、2D 画布与音视频 |
| [qi-web](https://github.com/qilang-project/qi-web) | Web 框架：路由、中间件、模板与 LiveView 实时页面 |
| [qi-cli](https://github.com/qilang-project/qi-cli) | 命令行应用框架：子命令与参数解析 |
| [qi-harness](https://github.com/qilang-project/qi-harness) | LLM Agent 框架：流式对话、并行工具调用、重试与可观测 |
| [qi-grpc](https://github.com/qilang-project/qi-grpc) | gRPC 框架：一元/流式调用、TLS 与服务反射，与 Go/Java 互通 |
| [qi-kv](https://github.com/qilang-project/qi-kv) · [qi-graph](https://github.com/qilang-project/qi-graph) | 纯奇语嵌入式键值存储与属性图/RDFS 推理库 |
| [qi-lsp](https://github.com/qilang-project/qi-lsp) · [qi-vscode](https://github.com/qilang-project/qi-vscode) | 语言服务器与 VS Code 插件 |
| [qi-tools](https://github.com/qilang-project/qi-tools) · [qi-test](https://github.com/qilang-project/qi-test) | 代码格式化（`qifmt`）与单元测试框架 |
| [qi-pkg](https://github.com/qilang-project/qi-pkg) · [qi-installer](https://github.com/qilang-project/qi-installer) | 包管理客户端与跨平台安装器 |
| [qi-lang](https://github.com/qilang-project/qi-lang) | 给 Claude Code / Codex 等 AI 助手用的奇语编程技能 |

MIT License · 欢迎提交 Issue 与 PR
