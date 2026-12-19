# AAROS 开发文档

**AAROS**（**A**da × **A**ssembly × **R**ust OS）是 DracoKN 裸机内核之上的实验性发行版。
三语言不是拼盘：汇编起栈、Rust 进内核、Ada 跑计算，调用链层层咬合。

> 内核：**DracoKN**（`dkn`，32 位 i386 Multiboot ELF32，加载基址 `0x00100000`）

## 这份文档

| 文档 | 内容 |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | 构建思路：核心矛盾、三语言调用链、三条最难的路（VRF / i686 Rust / 链接） |
| [BUILD_AND_FUTURE.md](BUILD_AND_FUTURE.md) | 完整技术书：三语言职责边界、x86ify 转译器、调用约定桥接、内存布局、前景 |
| [DUAL_MODE.md](DUAL_MODE.md) | 双形态：standalone 与 coop 两种内核包 |
| [docs/VENTOY.md](docs/VENTOY.md) | 用 Ventoy 启动 ISO 的方法 |

## 一句话看懂

```
boot/boot.asm  →  kernel/dracokn.rs  →  boot/ada_trampoline  →  kernel/*.adb  →  汇编收尾
   Multiboot        VGA + 串口            VRF 跳板              Ada 计算         draco_ada_report
```

三语言调用方向：**汇编 → Rust → 汇编外壳 → Ada →（回调 Rust / 调汇编）→ 汇编收尾**。

## 快速验证

```sh
qemu-system-x86_64 -kernel dist/dracokn.bin -serial stdio
```

## 相关链接

- 内核仓库：[Dracox-Mao/DracoKN](https://github.com/Dracox-Mao/DracoKN)
- 包管理与命令集：Draco Star（`dra` / `Ruler` / `ru` / `ruto`，48 个 2 字母原生命令）
