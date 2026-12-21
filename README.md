# AAROS 开发文档 · AAROS Development Docs

**AAROS**（**A**da × **A**ssembly × **R**ust OS）是 DracoKN 裸机内核之上的实验性发行版。
三语言不是拼盘：汇编起栈、Rust 进内核、Ada 跑计算，调用链层层咬合。

> 内核：**DracoKN**（`dkn`，32 位 i386 Multiboot ELF32，加载基址 `0x00100000`）

**AAROS** is an experimental distribution built on the DracoKN bare-metal kernel.
The three languages are not a collage: assembly sets up the stack, Rust enters the kernel,
Ada does the computation — the call chain interlocks layer by layer.

> Kernel: **DracoKN** (`dkn`, 32-bit i386 Multiboot ELF32, load base `0x00100000`)

---

## 文档 / Documents

| 文档 Document | 内容 Content |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | 构建思路：核心矛盾、三语言调用链、三条最难的路（VRF / i686 Rust / 链接）<br>Build rationale: the core conflict, the three-language call chain, the three hardest paths |
| [BUILD_AND_FUTURE.md](BUILD_AND_FUTURE.md) | 完整技术书：三语言职责边界、x86ify 转译器、调用约定桥接、内存布局、前景<br>The full technical book: language boundaries, the x86ify translator, calling-convention bridging, memory layout, outlook |
| [DUAL_MODE.md](DUAL_MODE.md) | 双形态：standalone 与 coop 两种内核包<br>Dual mode: standalone and coop kernel builds |
| [docs/VENTOY.md](docs/VENTOY.md) | 用 Ventoy 启动 ISO 的方法<br>How to boot the ISO with Ventoy |
| [docs/OFFLINE_BUILD.md](docs/OFFLINE_BUILD.md) | 离线安装包构建：Live ISO、工具盘、源码包、UEFI 引导器、六平台包<br>Offline package build: Live ISO, tools disc, source bundles, UEFI loader, six-platform bundles |
| [docs/DESKTOP.md](docs/DESKTOP.md) | 桌面环境：特点、认证链、HTML 声明、开发步骤、渲染后端<br>Desktop environment: features, auth chain, HTML declarations, dev steps, rendering backend |
| [docs/HTML_DESKTOP_GUIDE.md](docs/HTML_DESKTOP_GUIDE.md) | **手把手：做一个标准的 AAROS HTML 桌面**（三层渲染、骨架、三主题、内核控制面、合成、ISO、验证、坑）<br>**Hands-on: build a standard AAROS HTML desktop** (three renderers, skeleton, themes, kernel control surface, build, ISO, verify, pitfalls) |

| 2026-12-19 | 网卡（e1000/RTL8139/NE2000）与键盘（PS/2，中文布局）驱动落地；KIOSK HTML 渲染器重写 |

---

## 一句话看懂 / In one picture

```
boot/boot.asm  →  kernel/dracokn.rs  →  boot/ada_trampoline  →  kernel/*.adb  →  汇编收尾
   Multiboot        VGA + 串口            VRF 跳板              Ada 计算         draco_ada_report
```

三语言调用方向：**汇编 → Rust → 汇编外壳 → Ada →（回调 Rust / 调汇编）→ 汇编收尾**。

Three-language call direction: **assembly → Rust → assembly shell → Ada → (callback into Rust / call assembly) → assembly epilogue**.

---

## 快速验证 / Quick test

```sh
qemu-system-x86_64 -kernel dist/dracokn.bin -serial stdio
```

---

## 相关链接 / Links

- 内核仓库 Kernel repo：[Dracox-Mao/DracoKN](https://github.com/Dracox-Mao/DracoKN)
- 包管理与命令集 Package manager & command set：Draco Star（`dra` / `Ruler` / `ru` / `ruto`，48 个 2 字母原生命令 / 48 native two-letter commands）
