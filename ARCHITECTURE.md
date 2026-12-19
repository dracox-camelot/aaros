# DracoKN — 构建思路

## 一、要解决的核心矛盾

| 约束 | 冲突点 |
|---|---|
| 目标平台是 **x86 / i386**（Multiboot） | 沙箱是 **aarch64 Alpine** |
| Ada 必须参与内核 | 沙箱里的 `gcc-gnat` **只有 aarch64 后端** |
| Rust 必须参与内核 | 没有 `i686-unknown-none` 的预编译 core |
| 要能用 QEMU 验证 | 没有 GRUB，系统 `ld` 只支持 aarch64 |

结论：**不能"正常编译"，只能造桥。**

## 二、总体结构

```
┌────────────────────────────────────────────────────┐
│ boot/boot.asm         Multiboot 头 + 32 位入口      │  nasm
│   ↓ call dracokn_init()                             │
│ kernel/dracokn.rs     VGA + 串口 + 数值演示         │  rustc(i686)
│   ↓ call dracokn_boot()                             │
│ boot/ada_trampoline  建虚拟寄存器文件(VRF)，切栈     │  nasm
│   ↓ call dracokn_boot_ada()                         │
│ kernel/dracokn_init   Ada: 素数/斐波那契 + 跨语言     │  GNAT→x86ify
│   ├→ draco_mul32        汇编：硬件乘法              │
│   ├→ dracokn_rust_alive Rust：回调                  │
│   └→ draco_ada_report   汇编：排版输出              │
└────────────────────────────────────────────────────┘
```

三语言**不是拼盘**，而是有明确的调用方向：
`汇编 → Rust → 汇编外壳 → Ada → (回调 Rust / 调汇编) → 汇编收尾`。

## 三、三条最难的路

### 1. Ada 的 x86 转译（`scripts/x86ify.py`）

GNAT 在 aarch64 沙箱里只产出 **AArch64 汇编**。做法：

- 让 GNAT 生成 `.s`（`gcc -S -O0`）
- `x86ify.py` 逐条翻译成 x86-32：
  - 建立**虚拟寄存器文件 VRF**：`x0..x30` → 内存槽位，`%edi` 作基址
  - 覆盖 45+ 条整数助记符（`mov/add/sub/cmp/b.cond/ldr/str/stp/ldp/csel/sdiv/umull/…`）
  - 条件跳转 `b.eq` → `je`、`csneg` → 条件翻转等
- 汇编：`clang -target i386-linux-gnu`（系统 `as` 不支持 `--32`）

**已知限制**：Ada 侧格式化输出（Put_Int）在函数调用约定上仍有偏差，
当前把排版交给汇编层 `draco_ada_report`，Ada 只做纯计算。

### 2. Rust 的 i686 裸机库

- `rustup target add i686-unknown-linux-gnu`（工具链 1.83.0 装在 `/root/.rustup`）
- 编译静态库后与汇编/Ada 一起链接（`-C relocation-model=static -C target-feature=-sse2`）

### 3. 链接与启动

- 系统 `ld` 只有 aarch64 目标 → 用 `x86_64-alpine-linux-musl-ld -m elf_i386`
- 自写 `boot/link.ld`：`.multiboot → .text → .data → .bss`，固定加载到 `0x100000`
- 用 `qemu-system-x86_64 -kernel dist/dracokn.bin -serial stdio` 验证

## 四、Ventoy / UEFI 适配

| 项 | 做法 |
|---|---|
| BIOS 引导 | El Torito no-emulation，1.44MB 软盘镜像 |
| **先切文本模式** | 引导扇区先 `int 10h AH=03h`（Ventoy 会继承图形模式） |
| **星点输出** | 直接写 `0xB800` 显存，不走 BIOS 打印 |
| 光盘卷标 | `-V "DRACOKN"` |
| 文件系统 | Rock Ridge + Joliet + joliet-long |
| U 盘直写 | `-isohybrid-gpt-basdat` |
| UEFI | `uefi/efi_main.c` → `clang --target=x86_64-pc-win32-coff` + `lld-link /subsystem:efi_application` → `BOOTX64.EFI` → 32MB FAT `efi.img` |

## 五、构建命令

```sh
sh scripts/build.sh                        # 内核
sh scripts/mkiso.sh                        # BIOS ISO
sh uefi/build.sh && sh scripts/mkiso.sh --uefi   # BIOS+UEFI ISO
sh scripts/package-source.sh --publish <dir>     # 源码包
```

## 六、实测结果

```
[RUST] init OK : serial(COM1 38400) + VGA(80x25)
[RUST] multiboot magic = 0x2BADB002  (expect 0x2BADB002)
[RUST] fibonacci: 0 1 1 2 3 5 8 13 21 34
[RUST] control -> Ada (asm trampoline)
[RUST] ~ called from Ada: rust still alive ~
[ADA]  primes below 50  = 15
[ADA]  ASM 123 * 456     = 56088
[ADA]  fibonacci(12)     = 144
```

四条数字全对，说明三语言调用链完整可用。
