<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qilang-project/qi/main/assets/brand/qi-lockup-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/qilang-project/qi/main/assets/brand/qi-lockup-light.svg">
    <img src="https://raw.githubusercontent.com/qilang-project/qi/main/assets/brand/qi-lockup-light.svg" alt="Qi 奇语" height="68">
  </picture>
</p>

<p align="center">
  <strong>用中文写代码，直接编译成本地程序。</strong>
</p>

<p align="center">
  <a href="https://qilang.org/">官网 qilang.org</a> ·
  <a href="https://play.qilang.org/">在线体验</a> ·
  <a href="https://qilang.superleo.cn/">国内镜像</a> ·
  <a href="https://qilang.org/docs/">语言文档</a> ·
  <a href="https://github.com/qilang-project/qi/releases/latest">最新下载</a> ·
  macOS / Linux / Windows / WebAssembly
</p>

奇语（Qi）是一门全中文关键字的编译型编程语言，基于 **LLVM 23** 生成原生可执行文件，自带协程并发、自动内存管理、纯中文输入法全标点支持与 39 个标准库模块。

```qi
包 主程序

函数 入口() {
    变量 名字 = "世界"
    打印行("你好，${名字}！")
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

核心工具链统一维护在主仓 `qi`；上层 Web、CLI、Agent、gRPC、存储、测试与包管理全部用奇语编写，各自独立发布。

| 仓库 | 做什么 |
| --- | --- |
| [qi](https://github.com/qilang-project/qi) | **统一工具链主仓**：LLVM 23 编译器、独立运行时（39 模块，原生/GUI/Wasm）、`qi-gui` 桌面图形库、`qi-lsp`、`qi-tools`、`qi-vscode` 插件、安装器与 AI 编程技能 |
| [qi-web](https://github.com/qilang-project/qi-web) | Web 应用框架：路由、中间件、SSE、WebSocket 与 LiveView 实时页面 |
| [qi-cli](https://github.com/qilang-project/qi-cli) | 命令行应用框架：命令树、持久参数、钩子与自动帮助 |
| [qi-harness](https://github.com/qilang-project/qi-harness) | LLM Agent 工程框架：工具调用、持久化图工作流、MCP、追踪与评估 |
| [qi-grpc](https://github.com/qilang-project/qi-grpc) | gRPC 服务端与客户端：一元/流式调用、TLS 与服务反射，与 Go/Java 互通 |
| [qi-kv](https://github.com/qilang-project/qi-kv) | 基于 Bitcask 模型的单文件嵌入式键值存储引擎（附 CLI 与 HTTP 服务） |
| [qi-graph](https://github.com/qilang-project/qi-graph) | 单文件嵌入式属性图、类 Cypher 图查询、图特征算法与 RDFS 本体推理库 |
| [qi-test](https://github.com/qilang-project/qi-test) | 单元测试框架与进程内 HTTP/LLM Mock 服务（配合原生 `qi test`） |
| [qi-pkg](https://github.com/qilang-project/qi-pkg) | 奇语包管理客户端 `qipkg`（对接 `pkg.qilang.org`） |

## 品牌与吉祥物

标识融合中文代码块括号 `【】` 与字母 `Q`，吉祥物为小麒麟 **小奇（Xiao Qi）**。完整矢量资产见 [qi/assets/brand](https://github.com/qilang-project/qi/tree/main/assets/brand)。

<p align="center">
  <img src="https://raw.githubusercontent.com/qilang-project/qi/main/assets/brand/xiao-qi.jpg" alt="奇语吉祥物：小奇" width="200">
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/qilang-project/qi/main/assets/brand/brandkit.jpg" alt="奇语 Qi 品牌规范" width="420">
</p>

MITNC-1.0 (MIT + NO CLAUDE License) · 欢迎提交 Issue 与 PR
