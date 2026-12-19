# 离线安装包构建 · Offline Package Build

本文记录如何把 DracoKN / AAROS 和 Draco Star 工具链打成**不依赖网络**的离线分发物。
This page records how to pack DracoKN / AAROS and the Draco Star toolchain into **network-free** offline artifacts.

---

## 产物一览 · Artifacts at a glance

| 产物 Artifact | 构建脚本 Script | 说明 Notes |
|---|---|---|
| `dist/AARos.iso` | `scripts/mkiso.sh [--uefi]` | Live 镜像：BIOS（El Torito）+ 可选 UEFI；Ventoy 兼容 |
| `dist/AARos-Tools.iso` | `scripts/mkiso-tools.sh` | 离线工具盘：Draco Star 全套 + DracoKN 内核 + 引导镜像 |
| `dist/dracokn-<ver>-src.tar.gz` | `scripts/package-source.sh` | 内核源码包（含 `prebuilt/` 预编译 bin/iso） |
| `dist/dracokn.bin` / `dracokn-coop.bin` | `scripts/build.sh` | standalone / coop 两种内核形态 |
| `dist/BOOTX64.EFI`、`efi.img` | `uefi/build.sh` | UEFI 引导存根 + 32 MB FAT16 EFI 分区 |
| `dracostar-<ver>-<target>.{tar.gz,zip}` | `DracoStar/scripts/package.sh` | Draco Star 六平台分发包（linux/macos/windows/wsl/android/posix） |

所有产物都附带 `*.sha256` 或 `SHA256SUMS-<ver>` 校验文件。
Every artifact ships with a `*.sha256` / `SHA256SUMS-<ver>` checksum file.

---

## 1. 内核二进制 · Kernel binary

```sh
sh scripts/build.sh            # 三语言全量构建 → dist/dracokn.bin
MODE=coop sh scripts/build.sh  # 协作形态 → dist/dracokn-coop.bin
```

依赖（Alpine aarch64 沙箱）：
`gcc-gnat`、`nasm`、`binutils-x86_64`、`clang`、`rustup` 1.83.0 + `i686-unknown-linux-gnu` 目标。

Dependencies (Alpine aarch64 sandbox):
`gcc-gnat`, `nasm`, `binutils-x86_64`, `clang`, `rustup` 1.83.0 + the `i686-unknown-linux-gnu` target.

## 2. Live ISO · Live ISO

```sh
sh scripts/mkiso.sh            # BIOS-only
sh scripts/mkiso.sh --uefi     # BIOS + UEFI (需要 dist/efi.img)
```

生成的 ISO 带 El Torito 引导扇区（`boot/bios.img`，1.44 MB 软盘镜像）和可选的
`boot/efi.img`；`isohybrid-gpt-basdat` 让它可以 dd 到 U 盘，也能被 Ventoy 直接挂载。
The ISO carries an El Torito boot sector (`boot/bios.img`, 1.44 MB floppy image) and an
optional `boot/efi.img`; `isohybrid-gpt-basdat` makes it dd-able to a USB stick and
mountable directly by Ventoy.

## 3. 离线工具盘 · Offline tools ISO

```sh
DRACOSTAR_ROOT=/path/to/DracoStar sh scripts/mkiso-tools.sh [输出目录]
```

盘内结构：

```
AARos-Tools.iso
├── dracostar/      Draco Star 全套（bin/ lib/ etc/ repo/ docs/ tests/ + boot.sh）
├── boot/aaros.bin  AAROS 内核
├── boot/bios.img   BIOS 引导扇区
├── boot/efi.img    UEFI 引导分区
└── README.TXT      盘内使用说明
```

ISO 内结构：

```
AARos-Tools.iso
├── dracostar/      full Draco Star (bin/ lib/ etc/ repo/ docs/ tests/ + boot.sh)
├── boot/aaros.bin  AAROS kernel
├── boot/bios.img   BIOS boot sector
├── boot/efi.img    UEFI boot partition
└── README.TXT      on-disc usage notes
```

用法（无需网络）：

```sh
mkdir -p /mnt/aaros && mount -o loop AARos-Tools.iso /mnt/aaros
/mnt/aaros/dracostar/boot.sh version
export DRACO_ROOT=/mnt/aaros/dracostar PATH=/mnt/aaros/dracostar/bin:$PATH
dra-sh -c 'eo 你好 and hy'
qemu-system-x86_64 -kernel /mnt/aaros/boot/aaros.bin -serial stdio
```

Usage (no network needed):

```sh
mkdir -p /mnt/aaros && mount -o loop AARos-Tools.iso /mnt/aaros
/mnt/aaros/dracostar/boot.sh version
export DRACO_ROOT=/mnt/aaros/dracostar PATH=/mnt/aaros/dracostar/bin:$PATH
dra-sh -c 'eo 你好 and hy'
qemu-system-x86_64 -kernel /mnt/aaros/boot/aaros.bin -serial stdio
```

## 4. 源码包 · Source bundles

```sh
sh scripts/package-source.sh --out dist/
```

打包 `boot/ kernel/ scripts/ docs/ uefi/ README.md Makefile` 与 `prebuilt/`
（预编译的 `dracokn.bin`、`DracoKN.iso`），并生成 `MANIFEST.txt` 与 `.sha256`。
Packs `boot/ kernel/ scripts/ docs/ uefi/ README.md Makefile` together with `prebuilt/`
(prebuilt `dracokn.bin`, `DracoKN.iso`), and emits `MANIFEST.txt` plus a `.sha256`.

## 5. UEFI 引导器 · UEFI loader

```sh
sh uefi/build.sh [输出目录]
```

`clang --target=x86_64-pc-win32-coff` 编译 `efi_main.c` → `lld-link` 链接为
`BOOTX64.EFI` → `mkfs.vfat` 造 32 MB FAT16 `efi.img` 并 `mcopy` 进
`::EFI/BOOT/BOOTX64.EFI`（需要 `dosfstools`、`mtools`）。
`clang --target=x86_64-pc-win32-coff` compiles `efi_main.c` → `lld-link` links it into
`BOOTX64.EFI` → `mkfs.vfat` builds a 32 MB FAT16 `efi.img` and `mcopy` drops
`BOOTX64.EFI` into `::EFI/BOOT/BOOTX64.EFI` (needs `dosfstools`, `mtools`).

## 6. Draco Star 六平台包 · Six-platform Draco Star bundles

```sh
sh DracoStar/scripts/package.sh --target all --sign --clean
```

输出 `dracostar-<ver>-{linux,macos,windows,wsl,android,posix}.{tar.gz,zip}` 与 `SHA256SUMS-<ver>`。
Outputs `dracostar-<ver>-{linux,macos,windows,wsl,android,posix}.{tar.gz,zip}` plus `SHA256SUMS-<ver>`.

## 7. 校验与验证 · Checksums & verification

```sh
sha256sum -c SHA256SUMS-4.1.0
qemu-system-x86_64 -kernel dist/dracokn.bin -serial stdio -no-reboot
```

---

## 离线镜像打包速查 · Offline-image cheat sheet

| 想要 Want | 命令 Command |
|---|---|
| 一张能启动的 Live 盘 A bootable Live disc | `sh scripts/mkiso.sh` |
| 带工具链的离线盘 An offline disc with the toolchain | `sh scripts/mkiso-tools.sh` |
| 只带源码的包 A source-only bundle | `sh scripts/package-source.sh` |
| 内核直接跑 QEMU Run the kernel in QEMU | `qemu-system-x86_64 -kernel dist/dracokn.bin -serial stdio` |
| 挂到 U 盘或 Ventoy Mount on USB / Ventoy | 直接拷 ISO，Ventoy 菜单自动识别 · copy the ISO, Ventoy picks it up |
