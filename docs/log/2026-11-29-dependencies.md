# 工作区依赖与 rtex 更新

从 `2ed2ddc` 更新了 Tokio 1.54.1、rusqlite 0.43.0、nix 0.31.4、uuid 1.29.3、serde_json 1.0.154、thiserror 2.0.21 和 brotli-decompressor 6.4.0。锁文件同时将 url 升至 2.5.9、rustix 升至 1.1.6，并替换了三个已撤回的版本。两个直接引用工作区 crate 的独立实验同步了锁文件。

Linux 应用仍动态链接系统 SQLite。本机用 SQLite 3.54.1 完成存储测试。使用同一份 RustSec 公告库审计前后两份锁文件，漏洞由 4 条降至 2 条。剩余 RUSTSEC-2026-0194 和 RUSTSEC-2026-0195 都涉及 quick-xml 0.38.4。Typst 的文献依赖 citationberg 0.7.0 要求 quick-xml 0.38.x，修复版从 0.41.0 开始。未添加审计豁免。

在 Rust 1.99.0 上先构建工作区 binaries，再执行 `cargo test --locked --workspace`，808 项通过、21 项忽略。fmt、Clippy 全目标、rustdoc 和 cargo-deny 的 licenses/bans/sources 通过。固定 Typst fork 和独立 stock 0.15.1 对照在系统字体与打包字体下各 37/37 逐像素相等。

## rtex

从 `531e2c6` 更新到上游 main 的 `ac672184eb3b90d13576bdea3df5912c4fe4a480`，对应 `v0.0.8-11-gac67218`。其中包含上游对子文件未保存编辑进入整编、实时双栏排版和引擎进程清理的修复。

首次 E2 的文件读取用例没有发现泄漏，但当时宿主监听器记录了两次来源未明的连接，按原判据失败。复核时增加可选的 `--private-loopback`，让宿主正对照与监听器共享独立网络命名空间，文档仍由原沙箱启动。完整 E2 重跑通过。E1 许可和来源通过，E8 的六个故障场景、后台 kill 与 timeout 及真实 CLI 校验通过。上游另有五条内部 wildcard path 依赖和 chrono、ttf-parser 两条停止维护公告，按 ADR 0043 单列。[PIN 评审记录](evidence/dependencies/pin/run.json)

重建命令为 `python3 scripts/bundle-rtex.py`。本机包包含 286 个文件。E3 中 ctex 字形 174/174、luatexja 字形 188/188，两份 capture PDF 均与 clean 编译一致。E5 两组夹具共 288 次点击、光标定位全部精确命中。

E6 在 10 页、100 页两份文档上分别运行连续与突发输入，每组 120 次，共 480 次编辑均走实时路径且收到成功的段落更新。最终二进制在私有 Xvfb 的中英文窗口各通过 17/17 项。按键到重绘 p95 在中文窗口为 154/193 ms（10/100 页），英文为 137/221 ms。阶段 2 的百页 100 ms 目标仍未达成。

原生资源链接回归先因试图从宿主目录读取私有快照而失败。改为在实际 rtex 会话中验证两个链接目标、读取资源及禁止回写，再经有界输出接口读取整编日志后，暴露了第二个问题：取消会话会尝试把含链接的快照复制到宿主，从而报告 `non-regular build output`。修复后，常驻会话取消或重启时检查配额并丢弃临时卷；单次整编继续执行原有的有界输出复制。原生回归验证了成功取消、宿主未收到快照、项目资源字节保持一致。
