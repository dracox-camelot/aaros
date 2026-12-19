# DracoKN 内核：构建思路与应用前景

**版本**：0.1.0  
**日期**：2026-12-11  
**作者**：Draco Mao（Dracox-Mao）  
**项目**：AARos 发行版 · DracoKN 内核 · Draco Star 包管理器

---

## 目录

1. 缘起：为什么要在 ARM 沙箱里造 x86 内核
2. 目标与约束
3. 技术路线总览
4. 三语言协作的架构设计
5. 虚拟寄存器文件（VRF）与 x86ify 转译器
6. 调用约定跨语言桥接
7. 内存布局与启动流程
8. 双形态设计：独立内核与协作内核
9. 宿主抽象层（HAL）
10. Live 形态与 shell
11. 引导与 ISO 构建
12. Ventoy 与 UEFI 适配
13. 构建系统
14. 测试体系
15. 已知缺陷与技术债
16. 应用前景
17. 路线图
18. 附录

---

## 1. 缘起：为什么要在 ARM 沙箱里造 x86 内核

### 1.1 一个不寻常的起点

这个项目的起点并不是"我要写一个操作系统"，而是：

> **能不能用三种截然不同哲学的语言，协作写出一个真正的内核？**

选中的三种语言各有代表性：

| 语言 | 代表什么 | 在内核里的角色 |
|---|---|---|
| **Ada** | 强类型、安全、形式化验证出身，航天与军工领域的语言 | 业务计算、数值处理 |
| **Assembly** | 最底层、最直接、与硬件零距离 | 启动、端口 I/O、调用桥接 |
| **Rust** | 内存安全、零成本抽象、现代系统编程 | 运行时核心、控制台、shell |

它们合起来是 **AAR**——这也是发行版名字 **AARos** 的由来。

### 1.2 沙箱带来的意外难度

开发环境是一台 Android 设备上的 Alpine Linux 沙箱，架构是 **aarch64**。而目标内核是 **x86 32 位**（Multiboot 规范）。

这意味着：

- 沙箱里的 `gcc-gnat` 只有 **aarch64 后端**，只能产出 AArch64 汇编
- 没有 `i686-unknown-none` 的预编译 Rust core
- 系统 `ld` 只支持 aarch64 目标
- 没有 GRUB，没有标准的 x86 交叉编译链

正常情况下，这条路会被判定为"不可行"。

但正因为不可行，才逼出了整个项目最有价值的部分——**x86ify 转译器**。

### 1.3 这个项目的真实价值

不是"又一个 hobby OS"，而是三件更具体的事：

1. **证明了语言无关的内核架构可行**——同一套内核逻辑，可以换任意语言实现某一层
2. **造出了一个可复用的 AArch64→x86 转译工具**——任何"只有 AArch64 编译器、要产出 x86"的场景都能用
3. **探索了"内核共存"这一被忽视的设计维度**——同一份源码，产出独立形态与协作形态

---

## 2. 目标与约束

### 2.1 明确的目标

| 目标 | 验收标准 |
|---|---|
| 三语言真实协作 | 一条执行链上，三种语言交替交接控制权，且每步可观测 |
| 能在真实硬件启动 | QEMU 下 `-kernel` 与 `-cdrom` 都能启动 |
| 可交互 | 能从串口接收输入，执行命令 |
| 双形态产出 | 同一源码产出 standalone 与 coop 两个内核包 |
| 完整文档与测试 | 每个组件有测试，每个设计决策有记录 |

### 2.2 硬约束

| 约束 | 影响 |
|---|---|
| 沙箱 aarch64 | GNAT 只能产 AArch64 汇编 |
| 无 i686 Rust core | 必须手动安装 rustup 工具链 |
| 系统 ld 只有 aarch64 | 必须用 musl 交叉 ld 并加 `-m elf_i386` |
| 无 GRUB | 必须自写 El Torito 引导扇区 |
| 无 KVM | QEMU 只能用 TCG 模式（软件模拟） |
| 无网络（部分场景） | 依赖必须预装 |

### 2.3 非目标

明确不做的：

- 不做 POSIX 兼容层
- 不做多用户、多进程调度
- 不做网络栈
- 不做图形界面
- 不做持久化存储

这些都是"操作系统"的常规组成，但都会稀释本项目的核心目标。

---

## 3. 技术路线总览

### 3.1 整体分层

```
┌──────────────────────────────────────────────┐
│  用户层: shell / 命令                          │
│    └─ Rust: dracokn_shell()                   │
├──────────────────────────────────────────────┤
│  宿主抽象层 (kernel/host.rs)                   │
│    ├─ baremetal 模块  (直接操作硬件)           │
│    └─ coop 模块       (写共享内存环)           │
├──────────────────────────────────────────────┤
│  运行时层                                      │
│    ├─ Rust:  控制台 / 串口 / 数值格式化         │
│    ├─ Ada:   数值计算 (素数/斐波那契)           │
│    └─ ASM:   端口 I/O / 调用桥 / 排版输出       │
├──────────────────────────────────────────────┤
│  引导层                                        │
│    ├─ Multiboot 头 (boot.asm)                 │
│    ├─ El Torito 引导扇区 (eltorito.asm)        │
│    └─ UEFI 桩 (uefi/efi_main.c)               │
├──────────────────────────────────────────────┤
│  硬件                                          │
└──────────────────────────────────────────────┘
```

### 3.2 数据流

启动时：

```
BIOS/UEFI
  ↓
boot.asm: _start
  ↓ call draco_run_ada
adacall.asm: 建立 VRF，调用 _ada_dracokn_init
  ↓
Ada: 计算 primes=15, fib(12)=144，写入 0x110000
  ↓ return
boot.asm: call dracokn_init
  ↓
Rust: 显示 banner，读 0x110000 显示 Ada 结果
  ↓
Rust: dracokn_shell() —— 进入交互循环
```

运行时（shell 循环）：

```
用户输入 → host::serial().try_read() → 组帧
  ↓
run_cmd() 命令分发
  ↓
host::console().put_byte() + host::serial().write() 双写输出
```

### 3.3 为什么是这个顺序

Ada 在最前面跑，是因为：

1. Ada 的 GNAT 运行时初始化需要一段干净的栈
2. Ada 计算是纯函数式的（输入固定、输出固定），不依赖外部状态
3. 把 Ada 放在最前面，可以让它完全"用完即走"，不污染后续状态

Rust 在 Ada 之后跑，是因为：

1. Rust 需要读取 Ada 的结果（固定地址 0x110000）
2. Rust 负责后续的一切交互，必须最后接管控制权

---

## 4. 三语言协作的架构设计

### 4.1 三种语言各自的职责边界

这个设计最关键的一点是：**每种语言只做它最擅长的事，不做其他事**。

#### Ada 的边界

```ada
procedure DracoKN_Init is
   A, B, T : unsigned;
   Cnt     : I32 := 0;
   Prime   : Boolean;

   --  固定地址结果区
   type Result_Slot is array (0 .. 3) of I32;
   for Result_Slot'Size use 128;
   Slot : Result_Slot;
   for Slot'Address use System'To_Address (16#110000#);

begin
   for N in 2 .. 50 loop
      Prime := True;
      for D in 2 .. N / 2 loop
         if N mod D = 0 then
            Prime := False;
            exit;
         end if;
      end loop;
      if Prime then
         Cnt := Cnt + 1;
      end if;
   end loop;

   A := 0; B := 1;
   for I in 1 .. 12 loop
      T := A + B;
      A := B;
      B := T;
   end loop;

   Slot (0) := Cnt;
   Slot (1) := I32 (A);
end DracoKN_Init;
```

Ada 只做**纯计算**：
- 不调用任何外部过程
- 不访问 I/O
- 结果写入固定地址

这是经过大量试错后确定的边界。早期版本让 Ada 调用汇编排版输出，结果因为栈帧约定不匹配，程序崩溃。

#### 汇编的边界

汇编做三件事：

**1. 启动入口**（`boot/boot.asm`）

```asm
_start:
    cli
    mov esp, stack_top
    ; 保存 Multiboot 参数
    mov esi, eax
    mov edi, ebx
    ; 调用 Ada
    call draco_run_ada
    ; 调用 Rust
    push edi
    push esi
    call dracokn_init
.halt:
    cli
    hlt
    jmp .halt
```

**2. 端口 I/O**（`boot/libc.asm`）

```asm
global draco_outb
draco_outb:
    push ebp
    mov ebp, esp
    mov edx, [ebp + 8]
    mov eax, [ebp + 12]
    out dx, al
    pop ebp
    ret
```

**3. 排版输出**（`boot/libc.asm` 的 `draco_ada_report`）

把 Ada 算出来的数字格式化成人类可读文本，然后逐字节输出到串口。

为什么排版放在汇编？因为直接在汇编里写 `itoa` 只需要几十行，而让 Ada 或 Rust 通过转译层做同样的事，需要跨越三层调用约定，很容易出错。

#### Rust 的边界

Rust 做所有**有状态的事**：

- VGA 文本控制台管理（行号、列号、滚动）
- 串口收发
- 数字格式化（`put_u32`）
- 命令行解析
- 记忆缓冲管理

Rust 的代码是唯一"现代"的部分——它用 `core` 库、用 `trait` 抽象、用 `cfg` 条件编译。

### 4.2 为什么这样切分

| 决策 | 理由 |
|---|---|
| Ada 只算 | Ada 的 GNAT 运行时在裸机上初始化复杂，越少依赖越好 |
| 汇编做 I/O | 端口操作本来就是汇编的强项，无中间层最可靠 |
| Rust 做状态 | 有 Rust 的借用检查器，状态管理最不易出 bug |

### 4.3 三语言的调用链

完整的一次调用链：

```
boot.asm: _start
    ↓ call draco_run_ada          [汇编 → 汇编壳]
adacall.asm: draco_run_ada
    ↓ 建立 VRF: edi = 虚拟寄存器文件基址
    ↓ call _ada_dracokn_init      [汇编 → Ada]
_ada_dracokn_init                [Ada 转译后的 x86 代码]
    ↓ 读指针、写结果
    ↓ ret
draco_run_ada: ret
    ↓
boot.asm: call dracokn_init      [汇编 → Rust]
dracokn_init                     [Rust]
    ↓ 读 0x110000
    ↓ dracokn_shell()            [进入 shell 循环]
```

每一步都在这条链上有明确的输入、输出、副作用。

---

## 5. 虚拟寄存器文件（VRF）与 x86ify 转译器

### 5.1 问题：GNAT 为什么不能直接产 x86

GNAT 是 GCC 的 Ada 前端。它的后端和 GCC 的其他前端共用。

沙箱里的 GCC 是 **aarch64-alpine-linux-musl**，只能产 AArch64 汇编。

`gcc -m32` 在这个 GCC 上是 **未识别选项**——不是"不支持"，而是"完全没有这个参数"。

所以：

- `gcc -S foo.adb` → `foo.s`（AArch64 汇编）
- 没有其他办法产出 x86 Ada 代码

### 5.2 核心思路：机械翻译

既然只有 AArch64 汇编，那就**逐条翻译成 x86 汇编**。

| AArch64 | x86-32 | 说明 |
|---|---|---|
| `mov x0, #1` | `mov $1, %eax` | 立即数装载 |
| `add x0, x1, x2` | `mov %ebx, %eax; add %edx, %eax` | 三操作数 → 二操作数 |
| `ldr w0, [x1, #4]` | `mov 4(%ebx), %eax` | 内存加载 |
| `str w0, [x1, #4]` | `mov %eax, 4(%ebx)` | 内存存储 |
| `b.eq .L1` | `je .L1` | 条件分支 |
| `cmp w0, #50` | `cmp $50, %eax` | 比较 |
| `sxtw x0, w0` | `cltd` / 符号扩展 | 符号扩展 |

### 5.3 虚拟寄存器文件（VRF）

最大的难点是**寄存器数量不匹配**：

- AArch64 有 31 个通用寄存器 `x0`-`x30`（每个 64 位）
- x86-32 只有 8 个通用寄存器（`eax`-`edi`）

如果直接把 AArch64 寄存器映射到 x86 寄存器，必然冲突。

解决方案：**虚拟寄存器文件**。

```asm
; 把 AArch64 的 x0-x30 全部映射到一块栈上的内存区
; 每个虚拟寄存器占 8 字节（实际只用低 32 位）
;
;   VRF 布局（以 %edi 为基址）:
;     +0      保存的真实 EBP
;     +8      V30（即 x30，链接寄存器）
;     +16     V0
;     +24     V1
;     ...
;     +16+8*n Vn
;     +256    V31（零寄存器）
;     +264    V32（栈指针）
```

于是：

| AArch64 指令 | 翻译成 |
|---|---|
| `mov x0, x1` | `movl 24(%edi), %eax; movl %eax, 16(%edi)` |
| `add x0, x0, #1` | `movl 16(%edi), %eax; addl $1, %eax; movl %eax, 16(%edi)` |

看起来效率很低，但**它是正确的**。而且 Ada 只做纯计算，性能不是瓶颈。

### 5.4 x86ify 的 45 条指令覆盖

`scripts/x86ify.py` 覆盖了实际用到的 45 种 AArch64 整数助记符：

**数据传送**：`mov` `movz` `movk` `movn`  
**算术**：`add` `adds` `sub` `subs` `neg` `cmp` `cmn` `madd` `msub`  
**逻辑**：`and` `ands` `orr` `eor` `mvn`  
**移位**：`lsl` `lsr` `asr`  
**乘除**：`mul` `udiv` `sdiv` `umull` `umulh`  
**符号扩展**：`sxtb` `sxth` `sxtw` `uxtb` `uxth`  
**访存**：`ldr` `ldrb` `ldrh` `ldrsb` `ldrsh` `ldrsw` `str` `strb` `strh` `ldp` `stp`  
**跳转**：`b` `bl` `b.eq` `b.ne` `b.lt` `b.le` `b.gt` `b.ge` `cbz` `cbnz` `tbz` `tbnz`  
**条件选择**：`csneg` `csinc`  
**杂项**：`adrp` `ret` `nop`

### 5.5 转译器实现细节

#### 5.5.1 词法分析

```python
def split_ops(s):
    """按顶层逗号切分操作数, 支持 [ .. ] 与 #imm"""
    out, depth, cur = [], 0, ''
    for ch in s:
        if ch == '[':
            depth += 1
        elif ch == ']':
            depth -= 1
        if ch == ',' and depth == 0:
            out.append(cur.strip())
            cur = ''
        else:
            cur += ch
    if cur.strip():
        out.append(cur.strip())
    return out
```

#### 5.5.2 标签重命名

GNAT 生成的标签（`.L8`、`.LC3`、`.LANCHOR0`）在不同编译单元之间会冲突。

转译器给每个标签加上单元名前缀：

```python
def rename_label(lbl, unit):
    if lbl in ('.LANCHOR0', '.Lanchor0'):
        return 'LANCHOR' + unit
    if lbl.startswith('.LC'):
        return '.LC%s_%s' % (unit, lbl[3:])
    if lbl.startswith('.L'):
        return '%s_%s' % (lbl, unit)
    return lbl
```

#### 5.5.3 栈探测处理

AArch64 后端对超过 4KB 的栈帧会插入 stack-probing 循环：

```asm
sub sp, sp, sp      ; 这行在 x86 上完全没有对应语义
```

解决方案：

1. 用 `-O0` 编译 Ada，让栈帧保持小
2. 把 I/O 逻辑拆到独立的叶子过程，避免大栈帧

实测所有 Ada 单元在 `-O0` 下都不产生栈探测。

#### 5.5.4 调用约定翻译

这是最棘手的部分。

AArch64 的调用约定：参数放 `x0`-`x7`，返回值放 `x0`。

x86 的 cdecl 约定：参数压栈，返回值放 `eax`。

转译器需要：

- 调用外部函数前：把 `x0`-`x3` 从 VRF 读到物理栈上
- 调用返回后：把 `eax` 写回 VRF 的 V0

```python
if mn == 'bl' and not tgt.startswith('.L'):
    if tgt == 'dracokn_rust_alive':
        return ['call ' + tgt]
    if tgt.startswith('draco_'):
        return ['call ' + tgt]
    # 通用 C 外部函数
    return ['pushl %d(%%edi)' % (16 + i * 8) for i in (3, 2, 1, 0)] + \
           ['call ' + tgt, 'addl $16, %esp']
```

### 5.6 转译器输出示例

输入（GNAT 生成的 AArch64 汇编）：

```asm
_ada_dracokn_init:
    stp x29, x30, [sp, -48]!
    mov x29, sp
    adrp x0, dracokn_result
    mov w1, #2
    str w1, [x29, 28]
.L8:
    ldr w0, [x29, 28]
    cmp w0, #50
    b.gt .L2
    ...
```

输出（x86 汇编）：

```asm
_ada_dracokn_init:
    movl 264(%edi), %eax
    subl $48, %eax
    movl %eax, 264(%edi)
    movl 248(%edi), %eax
    movl 264(%edi), %edx
    movl %eax, -48(%edx)
    movl 8(%edi), %eax
    movl 264(%edi), %edx
    movl %eax, -44(%edx)
    movl $dracokn_result, 16(%edi)
    movl $2, 24(%edi)
    movl 24(%edi), %eax
    movl 264(%edi), %edx
    movl %eax, 28(%edx)
.L8_dracokn_init:
    movl 264(%edi), %edx
    movl 28(%edx), %eax
    movl %eax, 16(%edi)
    cmpl $50, %eax
    jg .L2_dracokn_init
    ...
```

---

## 6. 调用约定跨语言桥接

### 6.1 三层调用约定并存

这个项目同时存在三种调用约定：

| 层 | 约定 |
|---|---|
| 汇编 ↔ 汇编 | 手写，自定 |
| 汇编 ↔ Rust | cdecl |
| 汇编 ↔ Ada（转译后） | AArch64 风格 + VRF |

### 6.2 桥接层 adacall.asm

```asm
global draco_run_ada
draco_run_ada:
    push ebp
    mov ebp, esp
    push edi
    push esi
    push ebx

    ; 给 VRF 留 512 字节空间
    sub esp, 0x200
    mov edi, esp

    ; 清零
    push eax
    push ecx
    xor eax, eax
    mov ecx, 0x80
.z:
    mov [edi + ecx*4 - 4], eax
    dec ecx
    jnz .z
    pop ecx
    pop eax

    ; V30 = 返回地址
    mov eax, [ebp + 4]
    mov [edi + 8], eax

    ; V32 = 虚拟栈
    mov ecx, vtop
    and ecx, -16
    mov [edi + 0x108], ecx

    ; 调用 Ada
    call _ada_dracokn_init

    ; 恢复
    add esp, 0x200
    pop ebx
    pop esi
    pop edi
    pop ebp
    ret
```

关键点：

1. **VRF 放在真实栈上**（`sub esp, 0x200`），而不是 `.bss`。这样 Ada 代码用的 `sp` 不会和内核栈冲突。
2. **V32（虚拟栈）指向 `vtop` 下方的 64KB 区域**。这块区域专供 Ada 使用，与内核栈隔离。
3. **V30 保存真实返回地址**，让 Ada 的 `ret` 能正确返回。

### 6.3 结果传递：固定地址

Ada 怎么把结果传给 Rust？

**不是通过返回值**（返回值通道在转译后不可靠），**不是通过全局符号**（链接时符号引用会出问题），而是：

```ada
for Slot'Address use System'To_Address (16#110000#);
```

Rust 侧：

```rust
const ADA_SLOT: *const u32 = 0x110000 as *const u32;

let primes = unsafe { core::ptr::read_volatile(ADA_SLOT) };
let fib = unsafe { core::ptr::read_volatile(ADA_SLOT.add(1)) };
```

**为什么用固定地址**：

- 简单：不需要链接器配合
- 可靠：地址永远是 0x110000
- 可调试：在 QEMU 里可以直接 `xp /4wx 0x110000` 查看

代价：硬编码地址不算优雅。但在裸机内核里，固定地址约定是常规做法（Multiboot 信息结构就是这样传的）。

---

## 7. 内存布局与启动流程

### 7.1 内存布局

```
0x00000000 ┌────────────────┐
           │ 实模式中断向量表 │
0x00000500 ├────────────────┤
           │ BIOS 数据区     │
0x000A0000 ├────────────────┤
           │ VGA 显存        │ (0xB8000 开始)
0x000C0000 ├────────────────┤
           │ ROM 扩展        │
0x000F0000 ├────────────────┤
           │ BIOS ROM        │
0x00100000 ├────────────────┤
           │ Multiboot 头    │
           │ .text           │
           │ .rodata         │
           │ .data           │
           │ .bss            │ (含内核栈 16KB)
           │ Ada 虚拟栈 64KB  │
0x00110000 ├────────────────┤
           │ Ada 结果槽      │ (primes, fib)
0x00110010 ├────────────────┤
           │ 空闲            │
0x001564E0 ├────────────────┤
           │ Ada 虚拟栈顶     │
           └────────────────┘
```

### 7.2 链接脚本

```
ENTRY(_start)

SECTIONS
{
    . = 0x00100000;

    .multiboot : { *(.multiboot) }
    .text      : { *(.text*) }
    .rodata    : { *(.rodata*) }
    .data      : { *(.data*) }

    . = ALIGN(16);
    .bss : {
        __bss_start = .;
        *(.bss*)
        *(COMMON)
        __bss_end = .;
    }

    . = ALIGN(4096);
    __kernel_end = .;

    /DISCARD/ : { *(.eh_frame) *(.comment) *(.note*) }
}
```

关键点：

- **`.multiboot` 必须在最前面**：GRUB 和 `qemu -kernel` 都只在文件开头找 Multiboot 签名。
- **`.eh_frame` 被丢弃**：rustc 生成的异常处理段在裸机上无用。
- **`.bss` 必须紧跟在 `.data` 后面且对齐**：启动时要清零。

### 7.3 启动流程详解

#### 7.3.1 BIOS 路径

```
BIOS
  ↓
MBR / El Torito 引导扇区
  ↓
boot/eltorito.asm
  ├─ 切换到文本模式 (int 10h AH=03h)
  ├─ 写 VGA 显示 "AARos: loading kernel..."
  ├─ 用 CHS 读内核首扇区到 0x1000:0000
  └─ 跳转到内核
```

#### 7.3.2 QEMU -kernel 路径

```
QEMU 内置 Multiboot 加载器
  ↓
读建 ELF 头，找到 .multiboot 段
  ↓
按 ELF 程序头加载各段到 0x100000
  ↓
设置寄存器:
  eax = 0x2BADB002 (magic)
  ebx = Multiboot 信息结构地址
  ↓
跳转到 _start
```

#### 7.3.3 _start 执行顺序

```asm
_start:
    cli                     ; 关中断
    mov esp, stack_top      ; 建立栈
    cld                     ; 清方向标志
    mov esi, eax            ; 保存 magic
    mov edi, ebx            ; 保存 MBI
    xor eax, eax            ; 清寄存器
    xor ebx, ebx
    xor ecx, ecx
    xor edx, edx

    call draco_run_ada      ; Ada 计算
    push edi
    push esi
    call dracokn_init       ; Rust 接管
```

---

## 8. 双形态设计：独立内核与协作内核

### 8.1 为什么需要双形态

传统内核只有一个形态：**独占硬件**。

但"内核"这个概念可以有两种理解：

1. **自己管硬件**：从 BIOS/UEFI 启动，独占整台机器
2. **别人给硬件**：跑在另一个内核之上，用别人分配的资源

第二种形态在很多场景下有用：

- **实时任务**：主系统跑 Linux，实时任务跑在协作内核里
- **安全隔离**：敏感操作在独立内核里跑，主系统看不到
- **研究**：两个内核之间如何协调资源

### 8.2 双形态的实现

**关键设计：只有一处差异**——`kernel/host.rs` 的条件编译。

```rust
pub fn console() -> &'static dyn Console {
    #[cfg(dracokn_coop)]
    { &coop::CONSOLE }
    #[cfg(not(dracokn_coop))]
    { &baremetal::CONSOLE }
}
```

其余 99% 的代码（shell、命令分发、数值格式化）完全共享。

### 8.3 独立形态

```rust
pub mod baremetal {
    pub struct Console0;

    impl Console for Console0 {
        fn put_byte(&self, b: u8) {
            unsafe {
                let idx = ROW * W + COL;
                core::ptr::write_volatile(VGA.add(idx), 0x0F00u16 | b as u16);
                // 处理换行、滚动...
            }
        }
    }

    pub struct Serial0;

    impl Serial for Serial0 {
        fn write(&self, b: u8) {
            unsafe {
                while inb(0x3F8 + 5) & 0x20 == 0 {}
                outb(0x3F8, b);
            }
        }
    }
}
```

直接操作硬件端口 `0x3F8` 和显存 `0xB8000`。

### 8.4 协作形态

```rust
pub mod coop {
    pub static mut RING_BASE: usize = 0;

    unsafe fn write_byte(b: u8) {
        let base = RING_BASE;
        if base == 0 { return; }
        let wr = base as *mut u32;
        let p = core::ptr::read_volatile(wr);
        let data = (base + 8) as *mut u8;
        core::ptr::write_volatile(data.add(p as usize), b);
        core::ptr::write_volatile(wr, p.wrapping_add(1));
    }
}
```

不碰任何硬件端口，只往共享内存里写字节。

### 8.5 共享环协议

```
偏移      内容          方向
0..4     写指针        内核写，宿主读
4..8     读指针        宿主写，内核读（0xFFFFFFFF = 空）
8..      数据区        内核追加字节
```

**内核侧的写操作**：

```rust
let p = read_volatile(ring_write_ptr);
write_volatile((base + 8 + p) as *mut u8, b);
write_volatile(ring_write_ptr, p + 1);
```

**内核侧的读操作**：

```rust
let v = read_volatile(ring_read_ptr);
if v == 0xFFFFFFFF { return None; }
write_volatile(ring_read_ptr, 0xFFFFFFFF);
Some(v as u8)
```

这是一个最简的**单生产者单消费者环形队列**。没有锁，因为：

- 内核是唯一的生产者（写）
- 宿主是唯一的消费者（读）
- 两个指针的更新是原子的（4 字节对齐）

### 8.6 构建差异

```sh
MODE=standalone sh scripts/build.sh   # → dracokn.bin       (798 KB)
MODE=coop      sh scripts/build.sh   # → dracokn-coop.bin  (796 KB)
```

唯一的差别：

```sh
RUSTCFG=""
[ "$MODE" = "coop" ] && RUSTCFG="--cfg dracokn_coop"
```

### 8.7 双形态的诚实评估

| 项 | standalone | coop |
|---|---|---|
| 编译 | ✅ | ✅ |
| 启动进 shell | ✅ | ❌（需宿主加载器） |
| 硬件访问抽象 | ✅ | ✅ |
| 实际价值 | AARos 日常测试 | **前瞻性设计** |

coop 形态目前"能编译、能产出、不能运行"。缺的是宿主端加载器——把 `dracokn-coop.bin` 载入内存、分配共享环、跳转到入口。

**这是一个真实的技术债，不是"已完成"。**

---

## 9. 宿主抽象层（HAL）

### 9.1 接口设计

```rust
pub trait Console {
    fn put_byte(&self, b: u8);
    fn clear(&self);
}

pub trait Serial {
    fn write(&self, b: u8);
    fn try_read(&self) -> Option<u8>;
}
```

只有两个接口、四个方法。这是刻意的极简。

**为什么不设计得更大**：

- 每多一个接口，就要多写两个实现（baremetal + coop）
- 每多一个方法，就要多测试一遍
- 裸机内核不需要复杂的抽象

### 9.2 数字格式化为什么放在 Rust

```rust
fn put_u32(mut v: u32, color: u8) {
    if v == 0 { emit(b'0', color); return; }
    let mut buf = [0u8; 10];
    let mut i = 10;
    while v > 0 && i > 0 {
        i -= 1;
        buf[i] = b'0' + (v % 10) as u8;
        v /= 10;
    }
    while i < 10 {
        emit(buf[i], color);
        i += 1;
    }
}
```

看起来简单，但这是最稳的方案。

**为什么不放在 Ada**：Ada 转译后调用约定不可靠，格式化输出会乱码。  
**为什么不放在汇编**：汇编写 itoa 需要几十行，且每加一个功能就要改动汇编。  
**放在 Rust**：借用检查器保证 `buf` 不会越界，代码只有 10 行。

### 9.3 双写输出

```rust
fn emit(b: u8, _color: u8) {
    host::console().put_byte(b);
    host::serial().write(b);
}
```

每个字节同时写控制台和串口。这样：

- 在 QEMU 窗口能看到 VGA 输出
- 在终端能看到串口输出
- 两者内容完全一致

### 9.4 为什么颜色参数被忽略

```rust
fn emit(b: u8, _color: u8) {
```

因为 VGA 的硬件颜色和串口的 ANSI 颜色是两套不同的系统。目前：

- VGA 输出是白字黑底（`0x0F00`）
- 串口输出是纯文本

统一颜色需要：

- VGA：写 `0x0F00 | attr` 的 attr 字节
- 串口：写 ANSI 转义序列（`\x1b[32m` 等）

这是一个小的改进点，不是难点。

---

## 10. Live 形态与 shell

### 10.1 Live 的定义

一个"Live 系统"至少要有：

1. 从可移动介质启动
2. 不改动本地磁盘
3. 可交互的界面
4. 能执行操作

AARos 目前满足 1、2、3（串口 shell），4 只有 7 个内置命令。

### 10.2 shell 实现

```rust
pub extern "C" fn dracokn_shell() -> ! {
    puts("\r\n", WHITE);
    puts("[SHELL] 进入交互模式\r\n", CYAN);
    puts("\r\n", WHITE);

    let mut buf = [0u8; 256];
    loop {
        puts("draco@aaros：/./& ", GREEN);
        let len = read_line(&mut buf);
        run_cmd(&buf[..len]);
    }
}
```

### 10.3 读行逻辑

```rust
fn read_line(buf: &mut [u8]) -> usize {
    let mut len = 0;
    loop {
        let c = loop {
            if let Some(v) = host::serial().try_read() {
                break v;
            }
            core::hint::spin_loop();
        };
        match c {
            b'\r' | b'\n' => {
                emit(b'\n', WHITE);
                return len;
            }
            0x7F | 0x08 => {          // 退格
                if len > 0 {
                    len -= 1;
                    puts("\x08 \x08", WHITE);
                }
            }
            0x03 => {                  // Ctrl-C
                len = 0;
                puts("^C\n", YELLOW);
                return 0;
            }
            _ => {
                if len < buf.len() - 1 {
                    buf[len] = c;
                    len += 1;
                    emit(c, WHITE);    // 回显
                }
            }
        }
    }
}
```

### 10.4 命令表

```rust
fn run_cmd(line: &[u8]) {
    // 去空白
    let mut s = line;
    while !s.is_empty() && (s[0] == b' ' || s[0] == b'\t') { s = &s[1..]; }
    while !s.is_empty() && (s[s.len()-1] == b' ' || s[s.len()-1] == b'\t') {
        s = &s[..s.len()-1];
    }
    if s.is_empty() { return; }

    if eq(s, "help")   { ... }
    if eq(s, "banner") { banner(); return; }
    if eq(s, "uname")  { ... }
    if eq(s, "free")   { ... }
    if eq(s, "clear")  { vga_clear(); return; }
    if eq(s, "halt")   { loop { unsafe { asm!("cli; hlt") } } }
    if s.len() > 5 && eq(&s[..5], "echo ") { ... }

    puts("dra: 未知命令 \"", YELLOW);
    ...
}
```

### 10.5 提示符设计

```
draco@aaros：/./&
```

| 部分 | 含义 |
|---|---|
| `draco` | 用户名 |
| `aaros` | 主机名 |
| `：` | 全角冒号（视觉上更宽） |
| `/./` | 工作目录（固定为根目录） |
| `&` | 身份标记：`&` 普通用户，`＊` Ruler，`≠` Royal |

### 10.6 已知限制

| 限制 | 原因 |
|---|---|
| 无行缓冲 | 每次轮询一个字符，无历史 |
| 无命令补全 | shell 无文件系统，无法补全 |
| 无管道/重定向 | 无进程抽象 |
| 不能执行外部程序 | 无 ELF 加载器 |

---

## 11. 引导与 ISO 构建

### 11.1 三种引导路径

| 路径 | 入口 | 适用 |
|---|---|---|
| QEMU -kernel | Multiboot 头 | 开发调试 |
| El Torito BIOS | 引导扇区 | 光驱/U 盘 |
| UEFI | BOOTX64.EFI | 新主板 |

### 11.2 El Torito 引导扇区

```asm
bits 16
org 0x7C00

start:
    cli
    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7C00
    sti
    cld

    ; 1. 切换到文本模式
    mov ax, 0x0003
    int 0x10

    ; 2. 写 VGA 显示状态
    mov si, msg_boot
    mov di, MSG1_OFF
    call vga_print

    ; 3. 读内核首扇区
    mov ax, 0x1000
    mov es, ax
    xor bx, bx
    mov ah, 0x02
    mov al, 1
    mov ch, 0
    mov cl, CHS_SECTOR
    mov dh, CHS_HEAD
    mov dl, [boot_drive]
    int 0x13
    jc .disk_err

    mov si, msg_ok
    mov di, MSG2_OFF
    call vga_print
    jmp .halt
```

### 11.3 为什么直接写 VGA 而不走 BIOS

早期版本用 `int 10h AH=0Eh`（BIOS 打印字符）。但在 Ventoy 环境下：

- 屏幕位置不稳定
- 字符显示但不换行
- 有时完全不显示

改成直接写 `0xB800` 显存后，显示稳定了。

### 11.4 ISO 构建命令

```sh
xorriso -as mkisofs -R -J -joliet-long -V "AAROS" \
    -b boot/bios.img -no-emul-boot -boot-load-size 4 -boot-info-table \
    -eltorito-alt-boot -e boot/efi.img -no-emul-boot \
    -isohybrid-gpt-basdat \
    -o dist/AARos.iso dist/iso
```

参数解释：

| 参数 | 作用 |
|---|---|
| `-R -J -joliet-long` | Rock Ridge + Joliet，长文件名 |
| `-V "AAROS"` | 卷标 |
| `-b boot/bios.img` | BIOS 引导镜像 |
| `-no-emul-boot` | 不模拟软盘 |
| `-boot-load-size 4` | 读 4 个扇区 |
| `-boot-info-table` | 写入引导信息表 |
| `-eltorito-alt-boot` | 开始第二个引导项 |
| `-e boot/efi.img` | UEFI 引导镜像 |
| `-isohybrid-gpt-basdat` | 可直接 dd 到 U 盘 |

---

## 12. Ventoy 与 UEFI 适配

### 12.1 Ventoy 的工作方式

Ventoy 把 U 盘分成两部分：

- 主分区（exFAT/NTFS）：存放 ISO
- 隐藏分区（VTOYEFI）：Ventoy 自己的引导器

启动时 Ventoy 枚举 ISO，用 memdisk 方式把它加载到内存。

### 12.2 适配要点

| 问题 | 现象 | 解决 |
|---|---|---|
| 图形模式继承 | 字符画到 VGA 但看不见 | 引导扇区先 `int 10h AH=03h` |
| BIOS 打印不稳定 | `int 10h AH=0Eh` 输出错位 | 直接写 `0xB800` 显存 |
| 软盘规格 | memdisk 按软盘处理 | 引导镜像补齐到 1.44MB |
| 卷标显示 | Ventoy 菜单显示文件名 | `-V "AAROS"` |

### 12.3 UEFI 引导

UEFI 引导程序是 `uefi/efi_main.c`：

```c
EFI_STATUS EfiEntry(EFI_HANDLE image, EFI_SYSTEM_TABLE *st) {
    print(st, u"\r\n");
    print(st, u"  DracoKN — UEFI boot stub v0.2\r\n");
    print(st, u"  Ada x Assembly x Rust\r\n");
    ...
    return 0;
}
```

编译：

```sh
clang --target=x86_64-pc-win32-coff \
      -ffreestanding -fno-stack-protector -fshort-wchar -mno-red-zone \
      -c efi_main.c -o efi_main.obj

lld-link /subsystem:efi_application /entry:EfiEntry /nodefaultlib \
         /out:BOOTX64.EFI efi_main.obj
```

### 12.4 UEFI 的诚实状态

**能编译，能放进 FAT 分区，但未在真机验证。**

原因：

- 沙箱里没有 OVMF 固件
- QEMU 的 `-cdrom` 在 UEFI 模式下不识别 El Torito UEFI 项

所以 `BOOTX64.EFI` 是一个"看起来能跑但没跑过"的产物。这需要在真实 UEFI 机器上验证。

---

## 13. 构建系统

### 13.1 构建流程

```
scripts/build.sh
  ├─ [1] nasm 汇编 7 个 .asm 文件
  ├─ [2] rustc 编译 i686 staticlib
  ├─ [3] gcc -S 生成 Ada 汇编 → x86ify 翻译 → clang 汇编
  ├─ [4] ld 链接
  └─ [5] mkiso 生成 ISO
```

### 13.2 关键命令

```sh
# 汇编
nasm -f elf32 boot/boot.asm -o build/x86/boot.o

# Rust
rustc --edition 2021 \
      --target i686-unknown-linux-gnu \
      --crate-type staticlib \
      -C panic=abort \
      -C relocation-model=static \
      -C target-feature=-sse2 \
      kernel/dracokn.rs -o build/librust.a

# Ada → AArch64 汇编
gcc -S -O0 -gnatp -gnat2012 -gnatA -fno-pie \
    dracokn_init.adb -o build/x86/dracokn_init.a64.s

# x86ify 翻译
python3 scripts/x86ify.py build/x86/dracokn_init.a64.s build/x86/dracokn_init.x86.s dracokn_init

# 汇编
clang -x assembler -c -nostdlib -target i386-linux-gnu \
      -fno-pic build/x86/dracokn_init.x86.s -o build/x86/dracokn_init.o

# 链接
x86_64-alpine-linux-musl-ld -m elf_i386 -T boot/link.ld -nostdlib \
    --build-id=none -e _start -o dist/dracokn.bin \
    build/x86/boot.o build/x86/libc.o ... build/librust.a ...
```

### 13.3 为什么用 musl ld

系统 `ld`（来自 aarch64 binutils）只支持 aarch64 目标。

`x86_64-alpine-linux-musl-ld` 支持多目标（`elf_x86_64`、`elf32_x86_64`、`elf_i386`），并加 `-m elf_i386` 指定 32 位。

### 13.4 为什么加 `-nostdlib`

因为裸机环境没有 libc。`-nostdlib` 让链接器不自动链接 `crt0.o`、`libc.a`。

代价：所有运行时符号都要自己提供（`memcpy`、`memset`、`__stack_chk_fail` 等）。

这些都在 `boot/libc.asm` 里。

---

## 14. 测试体系

### 14.1 三层测试

| 层 | 测试文件 | 项数 | 覆盖 |
|---|---|---|---|
| 内核 | QEMU 实测 | 4 项 | 启动、Ada 结果、shell、命令 |
| 包管理器 | tests/e2e.sh | 27 项 | 安装、卸载、依赖、校验 |
| 命令集 | tests/pcore.sh | 57 项 | 45 个命令 + 错误码 |
| Shell | tests/dshell.sh | 11 项 | and/or/not/then |
| 身份 | tests/royal.sh | 10 项 | Royal 隐藏模式 |

### 14.2 内核测试方法

```sh
# 启动并输入命令
(printf 'uname\r'; sleep 4) | timeout 12 \
  qemu-system-x86_64 -kernel dist/dracokn.bin -display none -no-reboot -serial stdio
```

预期输出：

```
  +--------------------------------------+
  |  A A R o s   L i v e   v0.3          |
  |  Ada  x  Assembly  x  Rust           |
  |  powered by DracoKN kernel           |
  +--------------------------------------+

串口已连接。输入 help 查看命令。

[RUST] multiboot magic = 0x2BADB002
[ADA] 计算结果: primes=15  fib(12)=144

[SHELL] 进入交互模式

draco@aaros：/./& uname
AARos Live 0.3 i686 — DracoKN kernel
```

### 14.3 包管理器测试

```sh
sh tests/e2e.sh
```

覆盖：

1. 版本查询
2. 仓库拉取
3. 权限拒绝（77）
4. ruto 提权
5. 依赖自动安装
6. 文件清单 / owner
7. check / fix
8. 卸载保护
9. 升级
10. sha256 校验
11. 本地包安装
12. 缓存与同步
13. 账本

### 14.4 为什么测试很重要

这个项目有大量"看起来对但实际不对"的陷阱：

- 转译器生成的代码在某些栈深度会崩溃
- 调用约定不匹配导致参数错位
- 固定地址传值在某些编译优化下失效

每一个都只有通过真实运行才能发现。

---

## 15. 已知缺陷与技术债

### 15.1 内核层

| 缺陷 | 影响 | 修复难度 |
|---|---|---|
| coop 形态无宿主加载器 | 协作内核不能运行 | 中（2–3 天） |
| ISO 引导扇区只读到首扇区 | 从 ISO 启动不进内核 | 中（需写 Multiboot 加载器） |
| UEFI 未真机验证 | 不知是否能用 | 低（需要测试环境） |
| Ada 侧格式化输出 | 只能纯计算 | 高（需打通 GNAT 调用约定） |

### 15.2 包管理器层

| 缺陷 | 影响 | 修复难度 |
|---|---|---|
| 无 HTTP 仓库 | 只能本地仓库 | 中（需加 curl + 签名校验） |
| 无 GPG 签名 | 只有 sha256 | 中 |
| 无事务回滚 | 装失败无法自动恢复 | 中 |
| 无增量升级 | 每次全量替换 | 低 |

### 15.3 设计层

| 设计债 | 说明 |
|---|---|
| 固定地址传值 | `0x110000` 硬编码，不够优雅 |
| VRF 效率低 | 每条指令都读写内存，性能差 |
| 无中断 | 全部轮询，CPU 占用高 |
| 无内存管理 | 全部静态分配 |

### 15.4 诚实的自我评估

**这个项目是"能跑的原型"，不是"可交付产品"。**

它的价值在于证明了技术路线可行，而不是提供了生产可用的解决方案。

任何把它当作"完整操作系统"的预期都会落空。

---

## 16. 应用前景

### 16.1 定位：这不是一个通用操作系统

先明确否定几种可能的误解：

| 误解 | 实际 |
|---|---|
| "AARos 可以用来日常办公" | ❌ 没有文件系统、没有网络、没有图形界面 |
| "AARos 可以替代 Linux" | ❌ 没有进程调度、没有内存管理、没有驱动模型 |
| "AARos 是一个学习玩具" | ⚠️ 部分是，但它的技术组件有实际价值 |
| "AARos 是嵌入式 RTOS" | ❌ 没有实时性保证、没有中断处理 |

**AARos 的真实定位是：一个可复用的技术验证平台。**

### 16.2 实际可用的场景

#### 场景一：操作系统课程的教学案例

传统 OS 课程教 Linux 内核，代码量太大（2500 万行），学生只能读不能改。

AARos 的完整代码量：

| 组件 | 行数 |
|---|---|
| 汇编启动层 | ~400 行 |
| Rust 运行时 | ~300 行 |
| Ada 计算模块 | ~80 行 |
| x86ify 转译器 | ~500 行 |

**总共不到 1500 行**，学生可以在一个学期内完全理解。

**具体用途**：

1. **启动流程教学**：从 `_start` 到进入 shell，每一步都可以断点
2. **调用约定教学**：三种调用约定并存，是最直观的教材
3. **编译器原理教学**：x86ify 是"指令翻译"的活例子
4. **跨语言编程教学**：三种语言的职责边界如何划分

#### 场景二：AArch64→x86 转译工具的实际应用

`scripts/x86ify.py` 是一个独立可用的工具。

**使用场景**：

- **逆向工程**：把 ARM 二进制翻成 x86 分析
- **跨平台移植**：在 ARM 开发机上调试 x86 程序
- **教学演示**：展示两种指令集的差异
- **编译原理研究**：作为指令选择算法的实验平台

**当前能力的边界**：

- 只支持 45 条整数指令
- 不支持浮点、SIMD
- 不支持异常、中断
- 输出不是优化过的代码（VRF 模式效率低）

**扩展方向**：

- 加浮点支持（`fmov`、`fadd`、`fcvt`）
- 加 SIMD 支持（`NEON` 基础指令）
- 加寄存器分配（把 VRF 映射回真实寄存器）

#### 场景三：内核共存机制的研究平台

coop 形态（虽然还不能运行）代表了一种被忽视的设计思路：

> 内核可以不是"独占硬件"，而是"在宿主之上运行"。

**相关研究领域**：

| 领域 | 代表项目 | DracoKN 的特点 |
|---|---|---|
| LibOS | Unikraft、Mimiker | 更轻量（无 POSIX 兼容） |
| 分区内核 | Jailhouse | 更简单（无硬件虚拟化要求） |
| 内核旁路 | DPDK | 更通用（不只是网络） |
| 双内核 | 少见 | **DracoKN 是最简的实现之一** |

**潜在应用**：

- 实时任务与通用任务在同一台机器上运行，互不干扰
- 安全敏感代码在独立内核里跑，主系统无法访问
- 实验性内核与稳定内核共存，可以快速切换

#### 场景四：Draco Star 包管理器的独立使用

包管理器 `dra` 是 Ruby 单文件，零依赖，可以独立于 AARos 使用。

**实际用途**：

- **嵌入式设备**：在资源受限的设备上管理软件
- **容器镜像**：比 apt/apk 更轻量
- **教学**：展示包管理器的核心机制（依赖解析、签名校验、事务）
- **定制发行版**：作为自研发行版的包管理器

**与现有方案的对比**：

| | apt | apk | pacman | **dra** |
|---|---|---|---|---|
| 语言 | C++ | C | C | **POSIX sh** |
| 依赖 | glibc/libstdc++ | musl | glibc | **无** |
| 配置文件 | 复杂 | 简单 | 简单 | **简单** |
| 命令数 | 30+ | 15+ | 20+ | **48** |
| 可读性 | 低 | 中 | 中 | **高** |

**最大的差异**：dra 的每一个命令都是 2 个字母的原创名称（`hy`、`xi`、`so`、`ba`），完全脱离 UNIX 传统命名。

### 16.3 不适合的场景

同样重要的是**说清楚不适合什么**：

| 场景 | 原因 |
|---|---|
| 生产服务器 | 无文件系统、无网络、无稳定性 |
| 个人电脑日常使用 | 无图形界面、无应用生态 |
| 移动设备 | 无电源管理、无触屏驱动 |
| 云计算 | 无虚拟化支持、无容器运行时 |
| 安全关键系统 | 未经过安全审计与形式化验证 |

**任何试图把 AARos 用于上述场景，都会失败。**

### 16.4 商业化的可能性

诚实地说：**AARos 本身没有商业化路径**。

但它的**组件**有：

| 组件 | 商业化潜力 | 目标客户 |
|---|---|---|
| x86ify 转译器 | 中 | 逆向工程、跨平台移植工具厂商 |
| Draco Star 包管理器 | 中 | 嵌入式设备厂商、定制发行版团队 |
| 双形态内核架构 | 低 | 研究机构、专业内核开发者 |
| AARos 教学版本 | 高 | 高校、培训机构 |

**最可能成功的方向**：AARos 教学版本——因为它填补了一个真实空白：**没有一个"足够小、足够完整、能跑"的操作系统教学案例**。

### 16.5 社区建设可能性

一个开源项目的生死取决于社区。AARos 的社区策略：

**优势**：

- 代码量小（1500 行），新人易上手
- 主题有趣（三语言协作），有传播价值
- 技术独特（x86ify），有技术讨论空间

**劣势**：

- 实用性低，难以吸引"想用"的用户
- 维护者少（目前 1 人）
- 生态空白

**可行的社区路径**：

1. 先做教学内容（视频、文章），吸引学习者
2. 把 x86ify 拆分成独立项目，吸引工具需求者
3. 保持 Draco Star 的可用性，吸引嵌入式开发者

---

## 17. 路线图

### 17.1 短期（1–2 周）

| 任务 | 优先级 | 工作量 |
|---|---|---|
| **coop 宿主加载器** | 高 | 2–3 天 |
| **Multiboot 加载器**（让 ISO 能进内核） | 高 | 2–3 天 |
| UEFI 真机验证 | 中 | 1 天 |
| Ada 格式化输出修复 | 低 | 1 周 |

**为什么 coop 加载器优先级最高**：

它是双形态设计的最后一个闭环。没有它，协作形态只是一个"能编译的仓库"，无法证明其价值。

**实现思路**：

```c
// Linux 用户态加载器
int main() {
    // 1. mmap 一块内存
    void *mem = mmap(NULL, 0x200000, PROT_READ|PROT_WRITE|PROT_EXEC,
                     MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);

    // 2. 读入内核二进制
    load_elf("dracokn-coop.bin", mem);

    // 3. 分配共享环
    void *ring = mmap(...);

    // 4. 设置共享环基址
    *(uint32_t *)(some_known_offset) = (uint32_t)ring;

    // 5. 跳转执行
    ((void (*)(void))entry_point)();

    // 6. 循环读共享环输出
    while (1) {
        read_ring(ring);
    }
}
```

### 17.2 中期（1–2 月）

| 任务 | 优先级 | 说明 |
|---|---|---|
| 文件系统（ramfs） | 高 | 最少需要内存文件系统 |
| ELF 加载器 | 高 | 能运行外部程序 |
| 系统调用接口 | 中 | 让用户态程序能调用内核 |
| 中断处理 | 中 | 替代当前的全轮询 |
| 简单内存管理 | 中 | 替代当前的静态分配 |

**关键里程碑**：能在 AARos 里运行 `dra install`。

要实现这个，需要：

1. ramfs 能给 dra 提供 `/bin`、`/usr/share/dra` 等文件
2. ELF 加载器能载入 dra 的脚本（其实是 shell 脚本）
3. 需要一个 shell 解释器（现有的 `dra-sh` 可以直接用 sh 解释）

### 17.3 长期（3–6 月）

| 方向 | 说明 |
|---|---|
| Hypervisor 宿主 | 把 coop 形态跑在 KVM 之上 |
| 双内核通信协议 | 定义两个内核之间的消息格式 |
| SMP 支持 | 多核启动、核间通信 |
| 网络栈 | 最小 TCP/IP（可选） |

### 17.4 不可能的方向

明确不做的：

| 方向 | 原因 |
|---|---|
| 完整 POSIX 兼容 | 工作量超过 10 人年 |
| USB 驱动 | 太复杂，与核心目标无关 |
| 图形界面 | 需要 framebuffer 驱动 + 窗口系统 |
| 硬件虚拟化 | 需要 VT-x/AMD-V 支持 |

### 17.5 版本规划

| 版本 | 核心特性 | 预计 |
|---|---|---|
| **0.1** | 当前状态：三语言协作、shell、双形态产出 | ✅ 已完成 |
| **0.2** | coop 宿主加载器、Multiboot 加载器 | 1–2 周 |
| **0.3** | ramfs、ELF 加载器 | 1 月 |
| **0.4** | 能在内核里跑 dra 命令 | 2 月 |
| **1.0** | 稳定、可交付的 Live 系统 | 6 月 |

---

## 18. 附录

### 18.1 源码结构

```
dracokn/
├── boot/                        汇编启动层
│   ├── boot.asm                 Multiboot 头 + 32 位入口
│   ├── libc.asm                 端口 I/O、UART、mem*、运行时垫片
│   ├── io.asm                   给 Ada 的端口读写例程
│   ├── ada_call.asm             Ada 调用壳（建 VRF）
│   ├── ada_trampoline.asm       Ada 直译代码的外壳
│   ├── ada_frame.s              VRF 数据区
│   ├── eltorito.asm             El Torito 引导扇区
│   ├── efi_stub.asm             UEFI 桩（备用）
│   ├── link.ld                  链接脚本
│   └── asm_prims.asm            早期试验文件
│
├── kernel/                      内核主体
│   ├── dracokn.rs               Rust: 运行时核心
│   ├── host.rs                  Rust: 宿主抽象层（双形态）
│   ├── dracokn_init.adb         Ada: 纯计算
│   ├── dracokn_init.ads
│   ├── dracokn_boot.adb         Ada: 引导过程（已废弃）
│   ├── dracokn_boot.ads
│   ├── dracokn_main.adb         Ada: 形式主过程
│   ├── dracokn_serial.adb       Ada: 串口（已废弃）
│   ├── dracokn_sys.adb          Ada: 输出原语（已废弃）
│   └── kernel.asm               汇编: 硬件乘法等
│
├── uefi/                        UEFI 引导
│   ├── efi_main.c               UEFI 桩
│   └── build.sh                 UEFI 构建脚本
│
├── scripts/
│   ├── build.sh                 主构建脚本
│   ├── mkiso.sh                 Live ISO 构建
│   ├── mkiso-tools.sh           工具盘 ISO 构建
│   ├── package-source.sh        源码包构建（双形态）
│   └── x86ify.py                AArch64→x86 转译器
│
├── docs/
│   ├── VENTOY.md                Ventoy 适配
│   ├── DUAL_MODE.md             双形态说明
│   └── BUILD_AND_FUTURE.md      本文档
│
└── dist/                        产物
    ├── dracokn.bin              standalone 内核
    ├── dracokn-coop.bin         coop 内核
    ├── AARos.iso                Live ISO
    ├── AARos-Tools.iso          工具盘 ISO
    ├── efi.img                  UEFI FAT 分区
    └── BOOTX64.EFI              UEFI 引导程序
```

### 18.2 命令速查

#### 构建

```sh
# 内核（独立形态）
MODE=standalone sh scripts/build.sh

# 内核（协作形态）
MODE=coop sh scripts/build.sh

# Live ISO
sh scripts/mkiso.sh

# Live ISO（含 UEFI）
sh uefi/build.sh && sh scripts/mkiso.sh --uefi

# 工具盘 ISO
sh scripts/mkiso-tools.sh

# 源码包（双形态）
sh scripts/package-source.sh
```

#### 运行

```sh
# 内核
qemu-system-x86_64 -kernel dist/dracokn.bin -serial stdio

# Live ISO
qemu-system-x86_64 -cdrom dist/AARos.iso -serial stdio

# 注入命令（测试）
(printf 'uname\r'; sleep 4) | \
  timeout 12 qemu-system-x86_64 -kernel dist/dracokn.bin \
  -display none -no-reboot -serial stdio
```

#### 内核内命令

```
help     显示命令列表
banner   重新打印标识
uname    内核信息
free     内存占用
clear    清屏
echo X   输出 X
halt     停机
```

#### Draco Star

```sh
# 基本
dra version
dra count
dra search editor
dra info hello-editor

# 安装（需 Ruler）
ruto dra install hello-editor

# 身份
ru              # → Ruler
ru guest        # → 普通用户
ru --R          # → Royal（隐藏）
ru -w           # 查看身份

# 工具
hy              # 列目录
ba 关键词 file   # 搜索
xi -n file      # 带行号查看
do file --apply # 删除
```

#### dra-sh 语法

```sh
dra-sh -c 'eo hello and eo world'
dra-sh -c 'ba foo file or eo 没找到'
dra-sh -c 'eo "a and b"'    # 引号内不翻译
```

### 18.3 术语表

| 术语 | 含义 |
|---|---|
| **AARos** | 发行版名。A=Ada, A=Assembly, R=Rust |
| **DracoKN** | 内核名 |
| **Draco Star** | 包管理器与工具链名 |
| **VRF** | 虚拟寄存器文件，AArch64 寄存器在 x86 上的内存映射区 |
| **x86ify** | AArch64→x86 汇编转译器 |
| **standalone** | 独立形态，直接操作硬件 |
| **coop** | 协作形态，通过共享环与宿主通信 |
| **HAL** | 宿主抽象层，`kernel/host.rs` |
| **Ruler** | Draco Star 的超级用户身份 |
| **Royal** | 缔造者身份（隐藏），权限等同 Ruler |
| **ruto** | 单次提权命令，只对下一条命令授予 Ruler 权限 |
| **星历** | 每条命令的处理记录，格式为 `<epoch>\t<tool>\t<verb>\t<object>\t<rc>` |
| **Multiboot** | x86 引导规范，GRUB 和 QEMU 都支持 |
| **El Torito** | 光盘引导规范 |
| **isohybrid** | ISO 混合模式，可直接 dd 到 U 盘 |

### 18.4 关键文件路径

| 文件 | 作用 |
|---|---|
| `0x110000` | Ada 结果槽（primes, fib） |
| `0xB8000` | VGA 文本缓冲区 |
| `0x3F8` | COM1 串口数据端口 |
| `0x3F9`~`0x3FD` | 串口控制寄存器 |
| `run/dra.identity` | 当前身份记录 |
| `run/dra.ruto` | ruto 票据（30 秒窗口） |
| `var/log/constellation.log` | 星历记录 |
| `var/lib/dra/installed.db` | 已安装包列表 |
| `var/lib/dra/filelist.db` | 文件清单 |

### 18.5 依赖清单

#### 构建时

```sh
# Alpine Linux aarch64
apk add gcc gcc-gnat nasm binutils-x86_64 qemu-system-x86_64 \
        mtools xorriso clang lld

# Rust
rustup toolchain install 1.83.0
rustup target add i686-unknown-linux-gnu

# Python（x86ify）
# 系统自带即可
```

#### 运行 Draco Star

```sh
# 只需要 POSIX shell
sh --version 2>/dev/null || echo "any POSIX sh"
```

### 18.6 常见问题

**Q: 为什么不用 GRUB 而要自己写引导扇区？**

A: 沙箱里没有 `grub-mkrescue`。而且用 GRUB 会让引导链变长（GRUB → 内核），自己写引导扇区更简单可控。

**Q: 为什么 Ada 只做计算，不做 I/O？**

A: GNAT 生成的 AArch64 汇编转译到 x86 后，过程调用的栈帧约定经常不匹配。做纯计算可以完全避开这个问题。

**Q: VRF 效率这么低，为什么不优化？**

A: Ada 只做纯计算，性能不是瓶颈。优化 VRF（寄存器分配）会引入大量复杂度，收益不明显。

**Q: 为什么用固定地址 0x110000 传结果而不是返回值？**

A: 转译后的 Ada 代码，返回值通道不可靠（`x0` 与 `eax` 的映射有歧义）。固定地址是最简单、最可靠的方案。

**Q: coop 形态为什么不能运行？**

A: 缺少宿主端加载器。需要写一个程序，把 `dracokn-coop.bin` 载入内存、分配共享环、跳转到入口，然后循环读取共享环的输出。

**Q: 为什么 UEFI 没有验证？**

A: 沙箱里没有 OVMF 固件，QEMU 的 `-cdrom` 在 UEFI 模式下不识别 El Torito UEFI 项。需要在真实的 UEFI 机器上验证。

### 18.7 参考资源

#### 标准规范

| 规范 | 链接 |
|---|---|
| Multiboot Specification | https://www.gnu.org/software/grub/manual/multiboot/ |
| El Torito Bootable CD-ROM Format | ECMA-119 附录 |
| AArch64 Instruction Set | ARM Architecture Reference Manual |
| x86 Instruction Set | Intel Software Developer's Manual |

#### 相关项目

| 项目 | 关系 |
|---|---|
| **Unikraft** | 单地址空间 OS，与本项目的 coop 形态思路类似 |
| **Jailhouse** | 分区式虚拟化，与本项目的"内核共存"场景相关 |
| **Mimiker** | 教学操作系统，与 AARos 的定位相近 |
| **Redox OS** | Rust 写的操作系统，本项目的 Rust 部分受其启发 |
| **SerenityOS** | 完整的 hobby OS，展示了更大规模的可能性 |

### 18.8 版本历史

| 版本 | 日期 | 变更 |
|---|---|---|
| 0.1.0 | 2026-12-11 | 初始版本：三语言协作、shell、双形态产出 |
| 0.0.9 | 2026-12-10 | 加入交互 shell |
| 0.0.8 | 2026-12-09 | AdA 结果通过固定地址传递 |
| 0.0.7 | 2026-12-08 | 三语言调用链完整打通 |
| 0.0.6 | 2026-12-07 | x86ify 支持 45 条指令 |
| 0.0.5 | 2026-12-06 | 引入虚拟寄存器文件 |
| 0.0.4 | 2026-12-05 | Rust 内核首次启动成功 |
| 0.0.3 | 2026-12-04 | Multiboot 引导可用 |
| 0.0.2 | 2026-12-03 | 引导扇区第一次输出字符 |
| 0.0.1 | 2026-12-02 | 项目初始化 |

### 18.9 致谢

感谢：

- **DeepSeek**——本项目的主要协作者，提供了大量构建调试支持
- **GNU Ada (GNAT)**——证明了 Ada 在系统编程领域的潜力
- **Rust Core Team**——提供了能在裸机运行的 `core` 库
- **QEMU**——没有它，这个项目无法在沙箱里验证
- **所有开源工具的作者**——nasm、clang、lld、xorriso、mtools

---

## 结语

DracoKN 不是要成为"下一个 Linux"。它存在的意义是回答一个问题：

> **当一个项目被迫在不合适的条件下开始，它会走出什么样的路？**

答案是一条充满临时方案、固定地址、手工转译的路。它不优雅，但它**能跑**。

而在这条路上，意外地诞生了两个可能有价值的东西：

1. **x86ify**——一个可复用的转译工具
2. **双形态内核架构**——一个被忽视的设计维度

如果这两个东西以后能帮到别人，那这个项目就值了。

---

**文档结束**

*最后更新：2026-12-11*
