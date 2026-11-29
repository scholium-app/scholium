# 原生依赖登记

`AGENT.md` 硬性约束与阶段 0 出口条件要求：**C/C++/Zig 依赖必须显式声明 ABI、内存所有权、
线程约束和销毁顺序，并有构建记录；许可证必须落入允许清单**（另见 `docs/SECURITY.md` §6 供应链）。
本页是这些依赖的唯一登记处，新增即须补录。

阶段 0 的结论：**没有自研 C/C++/Zig 源码**；需要编译本地代码的依赖只有一个（`psm`），
另有若干**以独立子进程调用、不构成链接**的外部工具链。

## 1. 链接进产物的本地代码

| 依赖 | 版本 | 许可 | 用途 | 引入路径 |
|---|---|---|---|---|
| [libsqlite3-sys](https://github.com/rusqlite/rusqlite)（系统 libsqlite3） | 0.40.0 | MIT（捆绑的 sqlite3 为 Public Domain） | 会话持久化：scholium-storage 经 rusqlite 0.43 链接系统 libsqlite3（ADR 0028） | `scholium-storage` → `rusqlite` → `libsqlite3-sys`（非 bundled，pkg-config 链接系统库） |
| [psm](https://github.com/rust-lang/stacker/) | 0.1.32 | MIT OR Apache-2.0 | 可移植栈操作：为深递归提供独立栈（避免解析深文档时栈溢出） | `typst` → `typst-eval` → `stacker` 0.1.25 → `psm` |

**ABI**：`psm` 对外的 ABI 只有 Rust 侧的 `psm::on_stack` / `Stack`；其内部按平台编译一小段
架构相关汇编（构建期经 `cc` 编译，例如产出 `…-x86_64.o`）。**没有任何本项目类型跨过该边界**，
也没有 C 头文件暴露给本项目。

**内存所有权**：栈内存由 `psm` 自己分配与释放；不接收调用方的缓冲区，也不返回需调用方释放的指针。
跨栈传递的是 Rust 闭包的返回值，遵循正常的 Rust 所有权规则。

**线程约束**：提供的是线程局部的栈切换能力，不引入跨线程共享状态；本项目不跨线程复用其栈。

**销毁顺序**：没有全局析构或需要显式关闭的资源；栈不可用时返回 `None`，不做部分初始化。

**构建记录**：构建脚本在编译期调用 C 编译器；实测产物
`spikes/typst-mapping/target/release/build/psm-*/out/*-x86_64.o` 存在。
版本由各 spike 的 `Cargo.lock` 锁定（`psm 0.1.32`）。

**其它平台绑定**：`windows-sys`、`js-sys` 会出现在 `Cargo.lock` 里，但它们只用于非 Linux 目标，
在本项目当前平台上不编译、不链接。

### Linux X11 窗口的系统动态库

`eframe → winit → xkbcommon-dl` 在 X11 入口动态加载系统 `libxkbcommon.so.0` 与
`libxkbcommon-x11.so.0`；后者必须单独安装，Ubuntu 的 `libxkbcommon-dev` 不包含它。
这两库使用 MIT/X11 衍生宽松许可，由发行版提供，应用不静态打包。
本项目没有自写 C 源码；C ABI 的键盘 context/keymap/state 及 XCB 连接由 winit 的绑定
管理，不传递文档/Typst 类型。句柄遵循库的 ref/unref 所有权，由窗口事件线程创建和使用，
先释放键盘状态，再释放其依赖的 map/context 和连接；动态库句柄保持至调用结束。

窗口验证脚本经 Python ctypes 调用系统 `libX11.so.6`（MIT/X11）发送
WM_DELETE_WINDOW。ABI 使用 Xlib ClientMessage/Event 的 C 布局及窗口整数身份；
测试自行打开的 Display 独占使用，不共享应用连接。事件由脚本持有，XSendEvent 后
XFlush，再 XCloseDisplay；最后等待应用正常退出，不直接销毁应用 Drawable。
这些系统库不随测试脚本分发；开发入口的构建与加载证据见[报告 0054](spikes/SPK-0054-typst-main-app-candidate.md)。

## 2. 以独立子进程调用的外部工具链（不构成链接）

### Linux 编译会话的系统 ABI

原生 UI spike 直接使用已锁定的 `libc 0.2.189`（MIT OR Apache-2.0）调用 Linux
`prctl(PR_SET_PDEATHSIG)` 与 `getppid`，保证 UI 被终止时编译会话监督进程也被终止。
它是 Rust 系统绑定，无新增自研 C 源码；调用系统动态 libc，不静态打包 libc。
ABI 只传递整数，无指针或跨边界内存所有权。调用限定在 `Command::pre_exec` 的子进程，
不申请内存、不访问共享 Rust 状态；正常关闭先终止/回收监督进程，再删除会话临时目录。
该路径仅适用于当前 Linux spike。

按 `AGENT.md` 的许可证政策，"以独立子进程调用的外部工具链不构成链接，不改变本项目许可；
但若在安装包中分发其二进制，必须单独履行对应 GPL 义务并登记"。

| 工具 | 版本 | 许可 | 调用方式 | 分发义务 |
|---|---|---|---|---|
| TeX Live（`xelatex` / `pdflatex` / `lualatex` / `latexmk`） | 2026（`texlive-bin 2026.0-2`、`texlive-core 2026.1-1`） | GPL-2.0-or-later / GPL（latexmk 亦为 GPL 系） | **独立子进程**，本阶段用于 LaTeX 构建与验证 | 若随安装包分发二进制，须单独履行 GPL 义务并在此登记；当前仅依赖用户系统安装 |
| [bubblewrap](https://github.com/containers/bubblewrap)（`bwrap`） | 0.12.0-1 | LGPL-2.1-or-later | **独立子进程**，用于把不可信构建放进 OS 级沙箱 | 同上；动态链接由发行版提供 |

**安全边界（阶段 0 实测，见[报告 0011](spikes/SPK-0011-untrusted-input.md)）**：
TeX 自身的配置**挡不住**读取项目外文件（`\openin` 在默认配置下读到 `/etc/hostname`，
`openin_any=p` 无效），因此**不得**把 TeX 直接跑在用户会话里；必须放进 OS 级沙箱。
沙箱的可用配方尚未完成（完整只读根可编译但会暴露项目外文件；受限挂载集编译失败、缺失依赖未定位）。

## 3. 当前不存在的类别

- **自研 C/C++/Zig**：无。仓库内 `spikes/native-ui/.vendor/eui-neo` 曾有一份上游 C++ 克隆，
  已删除（该候选在[报告 0003](spikes/SPK-0003-native-ui-prescreen.md) 中预筛不投入）。
- **静态链接的 GPL/LGPL**：无（Slint 已因许可证被排除，见 [ADR 0006](adr/ADR-0006-native-ui-framework.md)）。
- **FFI 到项目自有类型**：无。

## 维护

- 新增任何需要编译本地代码的依赖时，必须在本页补一行，并填写四项（ABI / 所有权 / 线程 / 销毁）
  与构建记录；CI 的 `cargo deny` 只覆盖许可证，不覆盖这四项。
- 若将来分发 TeX 或 `bwrap` 二进制，必须在上表补"分发义务"栏的具体履行方式。

## libsqlite3-sys（系统库链接）

**ABI**：经 rusqlite 的 Rust 封装调用 sqlite3 C API（sqlite3_open/prepare/step/finalize 等）；
本项目没有自写 C 代码，也没有直接包含 sqlite3.h。

**内存所有权**：连接与语句句柄由 rusqlite 管理，RAII（Drop 时 finalize/close）；
跨边界的缓冲区（BLOB/TEXT）由 rusqlite 拷贝进 Rust 类型，无调用方释放义务。

**线程约束**：系统库以 SQLITE_THREADSAFE=1（serialized）构建；每条连接只在
`SessionStore` 内单线程使用，未跨线程共享连接。

**销毁顺序**：Connection Drop 即 sqlite3_close_v2；WAL 副文件由 SQLite 自身管理。
libsqlite3-sys 0.40.0 通过 pkg-config 查找 SQLite 3.45.3 或更高版本。
本次在 Arch Linux 上解析到系统 SQLite 3.54.1，`ldd target/debug/scholium-app` 确认链接系统 `libsqlite3.so.0`。

WASM 路线不链接本依赖；浏览器存储适配另行验证（ADR 0028 保留 redb 候选）。

候选本地格式 v1 的 snapshot CHECK 使用系统 SQLite `json_valid/json_extract`；宿主必须
具备 JSON 函数，否则创建/迁移返回错误，不以去掉约束退化。硬链接发布限定同一目录/文件
系统，关闭连接和语句后同步主文件及目录；不新增 C ABI 或跨线程所有权。

## Linux 产品构建沙箱（rtex profile）

`scholium-build` 经独立子进程调用系统 bubblewrap、systemd-run/systemctl、prlimit、ldd 与 LuaLaTeX/kpsewhich；
不链接或分发这些工具。systemd 工具由发行版提供（LGPL-2.1-or-later；独立进程），rtex 为 MIT，按
[PIN](../spikes/rtex-eval/PIN) 在仓库外构建；TeX/bubblewrap 的分发义务沿用上表。
`nix`/Tokio 使用既有系统 libc 的整数 PID/signal 接口，没有自研 C 源码或项目类型跨 ABI。
内存和管道由 Rust RAII 所有；actor 在 Tokio runtime 上持有进程，取消先杀 scope 全体及进程组、回收直接子进程，
再释放会话字体缓存；Drop 也发起整树清理。systemd 用户 cgroup 和 namespace 不可用时拒绝启动，见
[ADR 0050](adr/ADR-0050-linux-live-session-cgroups.md)。测试专用 shell 限制放大 helper 为 Rust 独立进程，不随应用分发。

LaTeX `FullCompilation` profile 另以独立进程调用 XeLaTeX/XeTeX、pdfLaTeX/pdfTeX 和 xdvipdfmx，
同样不链接/分发；xdvipdfmx 的 libpaper 配置只读挂载。图元与 PDF 路径新增的 hayro 0.8、skrifa 0.46、tiny-skia 0.12
均为 Rust 实现，不新增项目 C ABI、所有权或线程约束。PNG/PDF 缓冲由内核 RAII 所有，栅格工作在线程内完成后以不可变 RGBA 交给 UI。
