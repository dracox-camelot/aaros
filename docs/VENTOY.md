# DracoKN ISO — Ventoy 适配说明

产物：`dist/DracoKN.iso`

## 已做的适配

| 项 | 做法 | 原因 |
|---|---|---|
| BIOS 引导 | El Torito no-emulation，1.44MB 软盘镜像 | Ventoy 用 memdisk 方式加载时按软盘规格处理 |
| 引导模式切换 | 引导扇区先 `int 10h AH=03h` 切文本模式 | Ventoy 可能继承图形模式，否则字符画到 VGA 看不见 |
| 字符输出 | 直接写 `0xB800` 文本缓冲（不走 BIOS 打印） | 兼容 memdisk / 实模式 |
| 光盘卷标 | `-V "DRACOKN"` | Ventoy 菜单按卷标显示 |
| 文件系统 | Rock Ridge + Joliet + joliet-long | 各系统浏览器可读，路径不截断 |
| U 盘直写 | `-isohybrid-gpt-basdat` | 也可直接 dd 到 U 盘启动 |
| 引导记录 | `-boot-info-table` | Ventoy 识别标准 El Torito |

## 使用

```sh
cp dist/DracoKN.iso /run/media/$USER/VENTOY/
# Ventoy 菜单选 DracoKN.iso -> 正常模式
```

## 已知限制

- **UEFI 模式**：当前 ISO 只含 BIOS 引导项。Ventoy 选 UEFI 会提示无 UEFI 引导器。
  需要时用 `sh scripts/mkiso.sh --uefi`（需先准备 `dist/efi.img`）。
- 引导扇区目前只读内核首扇区到 `0x1000:0000` 后停机，尚未把控制权交给
  32 位 Multiboot 入口。跑完整内核仍用 `qemu -kernel dist/dracokn.bin`。

## 验证

```sh
xorriso -indev dist/DracoKN.iso -report_el_torito plain
qemu-system-x86_64 -cdrom dist/DracoKN.iso -boot d
```

QEMU 实测：引导扇区执行并在 VGA 输出 `DracoKN: boot sector ran OK`。
