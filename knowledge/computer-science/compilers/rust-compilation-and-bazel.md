# Rust 包管理、编译原理与 Bazel 构建优化

日期：2026-12-04。来源：主动学习讨论。本文采用 LLVM 视角划分前中后端；工程性能判断为待实测的假设，不包含公司内部信息。

## 1. Cargo 的组织层次

| 概念 | 职责 |
|---|---|
| Workspace | 多 package 协同、共享 lockfile 和默认 target 目录 |
| Package | Cargo.toml 定义的版本、依赖、发布单位 |
| Crate | rustc 编译单位，拥有根源文件及模块树 |
| Module | crate 内的命名空间、可见性与代码组织 |
| Item | 函数、结构体、trait 等定义 |

一个 manifest 最多定义一个 package；只有 workspace 而没有 package 的 manifest 是 virtual manifest。一个 package 最多一个 library target，可有多个 binary target。src/lib.rs、src/main.rs、src/bin 是默认发现约定，也可用 [lib]、[[bin]] 指定 path。目录不等于 crate。

示例根 Cargo.toml：

```toml
[workspace]
members = ["gateway", "worker", "common"]
resolver = "2"

[workspace.dependencies]
tokio = "1"
```

gateway/Cargo.toml：

```toml
[package]
name = "gateway"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { workspace = true, features = ["rt-multi-thread"] }
common = { path = "../common" }
```

成员按需继承依赖，不自动依赖其他成员，也不保证所有依赖只有一个版本。cargo publish 分发 package 源码（受 include/exclude 等规则控制），依赖者通常只构建库目标；cargo install 用于安装二进制。

## 2. 编译流程

```mermaid
flowchart TD
  S[Rust source] --> A[AST / macro expansion]
  A --> H[HIR / type checking]
  H --> M[MIR / borrow checking / MIR optimization]
  M --> R[rmeta: metadata and necessary MIR]
  M --> G[Monomorphization collection and LLVM IR lowering]
  G --> I[LLVM IR]
  I --> O[LLVM middle-end optimization]
  O --> C[LLVM backend machine code]
  I -. optional serialization .-> B[LLVM bitcode]
  O -. optional serialization .-> B
  C --> L[rlib archive]
  R --> L
  B -. optional .-> L
  L --> F[Final link / optional LTO]
  F --> E[Executable]
```

统一口径：Rust 源码到 LLVM IR 属于广义语言前端；LLVM IR 优化属于中端；指令选择、寄存器分配、机器码生成属于后端；链接另列。rustc 内部也有自己的中端和 codegen 术语，不要混用。实际 rustc 使用按需 query，图是逻辑流程而非严格串行时序。单态化收集与具体实例的 IR lowering 相互关联。

## 3. 文件格式和产物

| 产物 | 内容 | 格式 |
|---|---|---|
| MIR | Rust 中层 IR，保留语言相关语义 | 内存结构，可导出 .mir 文本 |
| .rmeta | 类型、签名、trait、下游需要的 MIR 等 | rustc 自定义二进制元数据 |
| .ll | LLVM IR 文本 | 可读文本 |
| .bc | LLVM IR 的序列化表示 | LLVM Bitcode 二进制 |
| .o | 目标代码、符号、重定位等 | Linux ELF / macOS Mach-O 等 |
| .rlib | Rust 库归档，含元数据和通常已生成的目标代码 | ar archive |

rlib 逻辑结构：
```text
libfoo.rlib
  Rust metadata (通常为 lib.rmeta 成员)
    types / signatures / traits / necessary MIR
  object files
    machine code (常规配置)
    optional embedded LLVM bitcode
```
具体布局不是稳定接口；linker-plugin LTO 等模式可以推迟机器码生成。独立 rmeta 与归档内元数据用途相近，但不应假设逐字节相同。二进制不等于机器码，也不等于 ELF。

例子：
```rust
pub fn add(a: i32, b: i32) -> i32 {
    a.wrapping_add(b)
}
```
简化 LLVM IR（省略真实符号修饰和属性）：
```llvm
define i32 @add(i32 %a, i32 %b) {
entry:
    %result = add i32 %a, %b
    ret i32 %result
}
```

查看与转换（LLVM 工具版本应匹配）：
```sh
rustc --crate-type lib --emit=mir,llvm-ir,llvm-bc,metadata,link foo.rs
llvm-as foo.ll -o foo.bc
llvm-dis foo.bc -o foo.ll
ar t libfoo.rlib
```
.ll 与 .bc 是同一层 IR 的两种表示，可保持语义互转，不保证文本逐字节一致。

## 4. 单态化与 LTO

A 定义泛型函数，B 使用 i32，C 使用 i64。下游 rustc 根据具体类型及上游元数据中的 MIR 生成需要的实例，再 lowering 到 LLVM IR。LLVM 不负责理解 Rust 泛型。上游 rlib 中的元数据可用于此过程，独立 rmeta 也能支持下游提前进行相应编译工作。并非每个实例必然重复生成，编译器可以复用部分实例。

LTO 使用 LLVM Bitcode 和链接信息跨模块优化，如内联、常量传播、消除无用代码。不是拿机器码重新做常规 LTO，也不是用 MIR。Bitcode 可以在 LLVM IR 生成时或优化后序列化；保存哪个阶段取决于配置。

传统链接做符号解析、重定位及输出布局；LTO 把部分优化和代码生成放到链接阶段，因此 Link Action 耗时可能包含大量编译工作。若仅生成 bitcode，前期可能缩短，但整体不保证更快。

ThinLTO：汇总各模块摘要，进行全局分析，再并行执行各模块的导入、优化和代码生成。相比 Full LTO，通常更易扩展，并支持缓存复用，但缓存效果取决于实现和输入变化。Clang 可用 -flto=thin；Cargo release profile 可配置 lto = "thin"。Go 官方编译器有跨包内联等优化但不是 LLVM ThinLTO；TS bundler 的 tree shaking 属于不同层次的优化。

## 5. 库类型与跨语言链接

- rlib：Rust 原生静态链接常用中间库。
- staticlib：面向外部链接器的静态库，如 .a。
- dylib：Rust 动态库，Rust ABI 不承诺跨版本稳定。
- cdylib：面向其他语言的动态库，如 .so、.dylib、.dll，通常通过 C ABI 暴露接口。

Rust 可通过 FFI 链接 C/C++ 库；C++ 通常需要 C ABI wrapper 或专门绑定工具。动态链接不自动消除编译依赖，不应仅为了缓存而改变部署模型。

## 6. Bazel：Target 不等于 Action

Action 才是缓存的基本单位，输入、命令、工具链、环境等共同影响 action key。细粒度 target 不一定带来细粒度 action；也不是拆得越细越好。

| 语言 | 常见构建粒度 | 主要收益与风险 |
|---|---|---|
| C++ | 每个 translation unit 一个编译 action | 公共头文件扇出、远程缓存；CMake/Ninja/ccache 也能优化 |
| Rust | 每个 crate 的 rustc action | 跨机器复用昂贵编译；大 crate 修改可能整 action 失效，Cargo 本地增量可能更好 |
| Go | package | 原生已有包级缓存和并行；Bazel 主要提供远程共享及统一治理 |
| TS | ts_project 等项目边界 | 类型检查、转译、bundle 分离；大 action 失效范围大 |
| Java | library / compilation target | interface JAR 可减少下游重编；Gradle 也有增量与缓存 |
| Python | 环境、测试、打包目标 | 依赖隔离、可复现环境与测试缓存 |

Rust 例子：协议、存储、沙箱、会话、调度五个模块若在同一 crate，修改调度可能触发整 crate 重编。拆成独立 library crates 后，假设耗时分别为 5/10/20/15/10 秒，调度修改可能只重编调度及必要下游；数字仅为示意。协议修改可能使大量下游失效。若兼容 Cargo，多个 library crates 通常需要多个 package manifests；仅用 Bazel 可以在同目录定义多个 rust_library。

不要为缓存机械拆库：同时评估编译成本、改动频率、依赖扇出、并行度、维护成本和最终链接成本。

## 7. 依赖解耦与接口

Go interface 隐式实现，通常由消费者定义。Rust trait 显式实现；可由消费者定义 trait，由上层 adapter 包装底层类型并实现该 trait，遵守 orphan rules。另一种做法是拆稳定 API 与易变实现，由上层注入实现。这样可能减少依赖失效传播，但增加代码间接性、适配层与维护成本。静态泛型注入可能仍引入具体实现的编译依赖，dyn Trait 可以提供动态分发边界；具体缓存效果取决于 action inputs，而不是接口名字。

## 8. rmeta / rlib / Bitcode 在 Bazel 中的关系

常规逻辑：A 的 rustc action 产出 A.rlib，依赖 A 的 B action 编译并在需要时链接。支持 pipelined compilation 的规则可让下游依赖上游 metadata 先行执行，最终链接仍需完整库。具体 metadata action、输入集合和依赖边界需用 aquery 检查 rules_rust 版本，不能假设一定拆成前端与后端两个 action，也不能假设前端工作完全不重复。

Bitcode 通常是库 action 的内部产物或成员，不自然形成独立 Bazel 缓存项。C++ 的 Bazel ThinLTO 工具链可以将索引与后端工作拆成 action；Rust 的 LTO 常由 rustc 驱动，是否具备等价拆分和远程缓存能力需验证。ThinLTO 内部缓存与 Bazel remote action cache 不等价。

## 9. 工程验证计划

建议分别测冷构建、无修改热构建、叶子实现修改、公共接口修改、跨机器远程命中；对比 Cargo incremental 与 Bazel，并区分开发/CI/release 配置。记录 wall time、关键路径、action cache 命中率、实际执行时间、远程传输开销、链接时间与产物运行性能。使用 bazel aquery 和 profile 确认真实 action 图。日常开发可先以不开跨 crate LTO 为基线，release 再对比 ThinLTO；不要把优化运行时性能的开关直接当成构建加速开关。

## 参考入口（后续核验）

- https://doc.rust-lang.org/cargo/reference/workspaces.html
- https://doc.rust-lang.org/cargo/reference/cargo-targets.html
- https://rustc-dev-guide.rust-lang.org/
- https://doc.rust-lang.org/rustc/codegen-options/index.html
- https://llvm.org/docs/BitCodeFormat.html
- https://clang.llvm.org/docs/ThinLTO.html
- https://bazel.build/remote/caching
- https://bazel.build/query/aquery
- https://bazelbuild.github.io/rules_rust/

以上是学习整理，尚未针对特定工具链版本运行实验或逐条核验文档。
