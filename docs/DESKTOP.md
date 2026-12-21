# 桌面环境：特点与开发 · Desktop Environment: Features & Development

AAROS 的桌面不是一个固定的图形栈，而是**一份可替换的 HTML**：换桌面 = 换一个文件。
The AAROS desktop is not a fixed graphics stack but **a replaceable HTML document**: changing desktops = swapping one file.

> 📖 想直接动手写一份标准桌面？看 **[HTML_DESKTOP_GUIDE.md](HTML_DESKTOP_GUIDE.md)**（手把手教程）。
> Want to build one? See **[HTML_DESKTOP_GUIDE.md](HTML_DESKTOP_GUIDE.md)** (hands-on guide).

---

## 1. 特点 · Features

| 特点 Feature | 说明 Notes |
|---|---|
| **HTML 即桌面** HTML is the desktop | 桌面本体就是一个 `.html` 文件；没有 `.desktop` 条目、没有 XDG 桌面目录 |
| **可换可回滚** Swappable & rollback-able | `dra ins-desktop` 安装，`dra rollback-desktop` 回滚；旧桌面自动存 `.bak` |
| **认证即准入** Auth-gated | 声明 `desktop: open` + `load: y`，并通过驱动属主校验才能接管 |
| **驱动独立成包** Drivers are packages | 硬件驱动是单独的 `.tar.dra.co`（如 `vga-driver`），HTML 用 `link rel="dra-driver"` 引用 |
| **失败不阻塞** Fail-open to CLI | 图形起不来就回落纯 CLI，符合 AAROS 的 `.1` 版「实验 GUI 可回落」约定 |
| **轻量渲染** Lightweight render | 目标渲染器是 Dillo / litehtml 这类轻量引擎，而不是完整 WebKit |

## 2. 认证链 · Auth chain

```
dra ins-desktop f.html
 ① 文件存在                     不存在 → 66
 ② 解析 meta                    −
 ③ 必须含 desktop: open        缺失   → 65
 ④ 必须含 load: y              缺失   → 65
 ⑤ 每个 dra-driver 的包已安装   未装   → 68
 ⑥ 备份 current.html → .bak
 ⑦ 写入 current.html + filelist
```

任何一步失败，**原桌面保持不动**。需要 Ruler 权限（`ruto dra ins-desktop ...` 或 `ru`）。
Any step failing leaves the **current desktop untouched**. Requires Ruler (via `ruto dra ins-desktop ...` or `ru`).

## 3. HTML 声明格式 · Declaration format

```html
<head>
  <meta name="dra" content="desktop: open">
  <meta name="dra" content="load: y">
  <link rel="dra-driver" href="hw/vga.dra">
</head>
```

解析器不依赖 HTML parser，只做 `meta` / `link` 标签属性字符串匹配（大小写不敏感）。
The parser does not use an HTML parser; it matches `meta` / `link` attributes case-insensitively.

## 4. 落盘位置 · On-disk layout

```
<root>/usr/share/desktop/current.html       当前桌面 current desktop
<root>/usr/share/desktop/current.html.bak   上一个桌面 previous desktop
```

`filelist.db` 记一条 `desktop-html<TAB>/usr/share/desktop/current.html`。
`filelist.db` gains one row: `desktop-html<TAB>/usr/share/desktop/current.html`.

## 5. 开发步骤 · Development steps

1. **写桌面 Write a desktop** — 一个 HTML，头部写上面两条 `meta`。
2. **做驱动 Make a driver** — 把硬件驱动打成 `.tar.dra.co`：`.info` 写 `name/version/arch/description`，`files/hw/*.dra` 放驱动本体。
3. **装驱动 Install the driver** — `dra install vga-driver`（或 `install-local` 本地包）。
4. **装桌面 Install the desktop** — `dra ins-desktop home.html`。
5. **验证 Verify** — `dra files desktop-html`、`cat root/usr/share/desktop/current.html`。
6. **回滚 Roll back** — `dra rollback-desktop`。

## 6. 渲染后端 · Rendering backend

`ins-desktop` 只负责「装 / 认证 / 替换」的壳。把 HTML 画到屏幕上交给：

```sh
desktop-runner /usr/share/desktop/current.html
```

UEFI 侧对应的最小实现是 `boot/efi/kiosk.c`（`KIOSK.EFI`）：
读 `\boot\aaros.html` → Graphics Output Protocol 建 framebuffer → 用内置点阵字形渲染
HTML 的**纯文本骨架**。它不解析完整 CSS/JS，完整渲染留给用户态渲染器。

The minimal UEFI-side counterpart is `boot/efi/kiosk.c` (`KIOSK.EFI`): read
`\boot\aaros.html` → set up a framebuffer via GOP → render the **plain-text skeleton**
of the HTML with a built-in bitmap font. It does not parse full CSS/JS; full rendering
is left to a user-space renderer.

## 7. 与 AAROS 版本约定 · Version convention

| 补丁号 Patch | 定位 Scope |
|---|---|
| `x.y.0` | 纯 CLI：不打包 `KIOSK.EFI`、不打包 `/web` |
| `x.y.1` | 嵌套 GUI 实验：`KIOSK.EFI`、`desktop.c`、`web/aaros-*.html`、`aaros-desktop.sh` |

`.1` 版必须**干净回落 CLI**：图形失败不得阻塞启动。
The `.1` line must **fall back cleanly to the CLI**: graphics failure must not block boot.

## 8. 相关源码 · Related sources

- 规格 Spec：`docs/DESKTOP_HTML.md`（Draco Star）
- 命令 Command：`dra ins-desktop` / `dra rollback-desktop`（Draco Star 4.1.0+）
- UEFI kiosk：`boot/efi/kiosk.c`、`boot/efi/desktop.c`、`scripts/aaros-desktop.sh`
- 网页页面 Web pages：`web/aaros-terminal.html`、`web/aaros-dillo.html`、`web/index.html`

## 9. 已落地的驱动与渲染（2026-12-19）· Shipped drivers & renderer

- **网卡驱动** `kernel/drivers/nic.rs`：PCI 扫描（e1000 / RTL8139 / NE2000），e1000 读 BAR0 `0x5400/0x5404` 的 MAC
- **键盘驱动** `kernel/drivers/kbd.rs`：PS/2 8042 扫描码 Set 1，`Ctrl+Space` 中英切换，GBK 中文布局表
- **UEFI KIOSK** `boot/efi/kiosk.c`：读 `\boot\aaros.html` → 剥 HTML → GOP framebuffer 1280×800 文本骨架
- **引导链** `boot/efi/desktop.c`：读 `\EFI\AAROS\KIOSK.EFI` 字节 → `LoadImage(SourceBuffer)` → `StartImage`

**NIC driver** `kernel/drivers/nic.rs`: PCI scan (e1000 / RTL8139 / NE2000); e1000 reads MAC from BAR0 `0x5400/0x5404`.
**Keyboard driver** `kernel/drivers/kbd.rs`: PS/2 8042 scancode Set 1, `Ctrl+Space` CN/EN toggle, GBK CJK layout table.
**UEFI KIOSK** `boot/efi/kiosk.c`: reads `\boot\aaros.html`, strips HTML, draws a text skeleton into a 1280×800 GOP framebuffer.
**Boot chain** `boot/efi/desktop.c`: reads `\EFI\AAROS\KIOSK.EFI` bytes → `LoadImage(SourceBuffer)` → `StartImage`.
