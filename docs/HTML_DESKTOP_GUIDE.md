# 手把手：做一个标准的 AAROS HTML 桌面 · Hands-on: build a standard AAROS HTML desktop

> 所谓"标准"，指一份 HTML 同时被三种渲染器读：
>
> | 渲染器 Renderer | 读什么 | 怎么读 |
> |---|---|---|
> | **内核 `htmlctl.rs`**（64 位主线） | `\boot\aaros-control.html` | 只抽 `data-cmd` / `data-label`，画成控件行，逐字匹配命令 |
> | **UEFI KIOSK**（`KIOSK.EFI`） | `\boot\aaros.html` | 只取 `<pre id="kiosk">` 原文（没有就剥标签抽纯文本） |
> | **浏览器 / 用户态渲染器** | 同一份 `web/index.html` | 完整 CSS/JS：星空、玻璃卡片、可交互终端 |
>
> 所以：**一份文件、三层渲染、互不冲突**。下面按顺序做。
>
> ```
>   web/index.html ──┬─► 浏览器        完整 CSS/JS（星空、终端、主题）
>                    ├─► build_terminal.py ─► web/aaros-terminal.html ─► \boot\aaros.html ─► KIOSK.EFI
>                    └─► （<pre id="kiosk"> 原文，framebuffer 1280x800 文本骨架）
>
>   web/aaros-control.html ─► \boot\aaros-control.html ─► bootx64_64.c ─► BootInfo.html_base
>                                                                              │
>                                        kernel/htmlctl.rs  parse_controls() ◄┘
>                                            │ data-cmd → run_cmd()
>                                            └► GOP framebuffer 自绘桌面 + 串口 [HTMLCTL]
> ```

---

## 0. 先看成品长什么样 · What the finished thing looks like

```
web/
  index.html               ← ① 桌面主体（浏览器渲染 + KIOSK 的 <pre id="kiosk">）
  style.css                ← ② 主题变量表（三套主题）
  app.js                   ← ③ 交互（终端、主题、hwinfo…）
  fonts/UbuntuSansMono-Bold.ttf
  aaros-control.html       ← ④ 内核控制面（data-cmd 清单）
  aaros-terminal.html      ← ⑤ 由 ① ② ③ + 字体合成（= ISO 里的 \boot\aaros.html）
```

`scripts/build_terminal.py` 就是 ⑤ 的合成器。**你只需要写 ①②③④，然后跑一条命令。**

---

## 1. 先搞清楚"标准"要求什么 · The checklist

| # | 要求 Requirement | 谁在用 Who needs it |
|---|---|---|
| 1 | 整个页面 **能离线跑**（不要 CDN 字体 / 外链） | 三层都是 |
| 2 | 必须有一个 `<pre id="kiosk" style="display:none">…</pre>` | KIOSK.EFI |
| 3 | `<link rel="stylesheet" href="style.css">` **恰好一个** | build_terminal.py |
| 4 | `<script src="app.js?v=5"></script>` 形式的 script 标签（可带 `?v=`） | build_terminal.py |
| 5 | 字体用 `@font-face` 且路径 `fonts/UbuntuSansMono-Bold.ttf` | build_terminal.py |
| 6 | 控制面里控件是 `<a data-cmd="…" data-label="…">`，**cmd ≤ 15 字节、label ≤ 39 字节、最多 12 条** | htmlctl.rs |
| 7 | 控件 `data-cmd` 必须是内核认识的字面量 | htmlctl.rs |
| 8 | 只有纯 HTML/CSS/JS → 浏览器里也能打开（`minis://` 或本地 `file://`） | 用户 |

> 第 3/4/5 条不是"建议"——`build_terminal.py` 用正则按这三种写法替换，写歪了合成出来就是断链。

---

## 2. 第一步：写 `web/index.html` 的骨架 · Step 1: the skeleton

新建 `web/index.html`。下面是**最小可运行**的版本（可以直接 `cp` 当起点）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AAROS 桌面 · DracoKN 内核</title>
<link rel="stylesheet" href="style.css">
<style>
@font-face{
  font-family:"Ubuntu Sans Mono";
  src:url("fonts/UbuntuSansMono-Bold.ttf") format("truetype");
  font-weight:400 700;
  font-display:swap;
}
</style>
</head>
<body data-theme="ocean">

<!-- KIOSK 专属首屏: framebuffer 渲染器只读这段原文，浏览器不显示。
     第一行会被画成亮色标题；每行 ≤ 60 列；1280×800 屏幕下正文区约 27 行 x 22px（ty0=120, tmax=726）。 -->
<pre id="kiosk" style="display:none">AAROS DESKTOP  -  DracoKN kernel v0.1

  AAROS  =  Ada  x  Assembly  x  Rust  OS
  Kernel :  DracoKN v0.1   (x86_64 UEFI Long Mode)
  Shell  :  Draco Star 2.0.0   (dra / ru / ruto)

  [RUST] init OK : serial(COM1 38400) + VGA(80x25)
  [ADA]  Rust returned magic: 0xAA55AA55
  [ADA]  handing control to HTML panel.

  user@AAROS: /./ &</pre>

<!-- 装饰层（纯 CSS，可删） -->
<canvas id="stars"></canvas>
<div class="aurora"></div>

<!-- 顶栏 -->
<header class="panel">
  <div class="panel-left">
    <span class="panel-title">AAROS</span>
    <span class="panel-sub">DracoKN kernel v0.1</span>
  </div>
  <div class="panel-right">
    <span class="pill" id="pill-arch">x86_64 · UEFI</span>
    <span class="pill" id="pill-theme" title="点击切换主题">◐ 深海极光</span>
    <span class="pill" id="pill-ident">user</span>
    <span class="clock" id="clock">--:--</span>
  </div>
</header>

<!-- 窗口 -->
<div class="desk">
  <div class="frame">
    <div class="frame-head">
      <span class="lights" id="lights" data-state="idle"><i class="l1"></i><i class="l2"></i><i class="l3"></i></span>
      <span class="tab-title">draco-star — user@AAROS: /</span>
      <span class="badge" id="badge">Ada × Assembly × Rust</span>
    </div>
    <div class="frame-body">
      <div class="term" id="term" tabindex="0">
        <div class="term-out" id="out"></div>
        <div class="term-line" id="line">
          <span class="ps1" id="ps1"></span><span class="input" id="input"
            contenteditable="true" spellcheck="false" autocomplete="off"></span><span class="caret" id="caret"></span>
        </div>
      </div>
    </div>
    <div class="frame-foot"><span id="foot-state">就绪</span></div>
  </div>
  <aside class="side">
    <section class="card"><h3>系统</h3>
      <dl><dt>发行版</dt><dd>AAROS</dd><dt>内核</dt><dd>DracoKN v0.1</dd></dl>
    </section>
    <section class="card"><h3>快捷</h3><div class="quick" id="quick"></div></section>
  </aside>
</div>

<script src="app.js?v=5"></script>
</body>
</html>
```

### 这些 `id` 是 `app.js` 要的，别改 · IDs app.js expects

| id | 用途 |
|---|---|
| `out` | 终端输出容器 |
| `term` | 终端外框（聚焦、滚顶） |
| `input` | 输入行（contenteditable） |
| `ps1` | 提示符 |
| `badge` | 顶栏右侧身份徽章 |
| `foot-state` | 底栏状态字 |
| `lights` | 三颗状态灯（`data-state="idle|busy|err"`） |
| `pill-theme` | 主题胶囊，点击切换 |
| `pill-ident` | 身份胶囊 |
| `clock` | 时钟 |
| `stars` | 星空 canvas（可选，没有就跳过） |
| `quick` | 快捷命令按钮区 |

> 少一个不会崩——`app.js` 里每个 `$()` 之后都有 null 判。但缺 `out`/`input` 终端就没法用。
> 想自己写 `app.js` 从零开始？那就把这些 id 换成你自己的，别用 `build_terminal.py` 的默认 app.js。

---

## 3. 第二步：写 `web/style.css` 的三主题变量表 · Step 2: the theme variables

标准桌面的**主题是 CSS 变量 + `body[data-theme]`**，这样"三主题"只要一份 CSS：

```css
/* 默认：深海极光 */
:root{
  --bg:#04080f; --ink:#c8e8f4; --dim:#5d8199;
  --cyan:#54e3ff; --aqua:#39d3a0; --rose:#ff6f9c; --amber:#ffc861;
  --line:rgba(84,227,255,.16);
  --glass:rgba(8,17,29,.72);
  --page-bg1:#03070d; --page-bg2:#050b14; --page-bg3:#02050a;
}
/* 樱粉 */
body[data-theme="sakura"]{
  --bg:#1a0d14; --ink:#ffe3ee; --dim:#c98ba6;
  --cyan:#ff9ec4; --aqua:#ff6fa5; --rose:#ff5f8f; --amber:#ffc06b;
  --line:rgba(255,158,196,.20); --glass:rgba(44,21,34,.72);
  --page-bg1:#20101a; --page-bg2:#2c1522; --page-bg3:#160810;
}
/* 纯白 */
body[data-theme="white"]{
  --bg:#eef2f6; --ink:#1a2733; --dim:#6b7a8a;
  --cyan:#1f6feb; --aqua:#16855c; --rose:#d1416b; --amber:#c8801a;
  --line:rgba(31,111,235,.18); --glass:rgba(255,255,255,.82);
  --page-bg1:#f7f9fb; --page-bg2:#eef2f6; --page-bg3:#e2e8ef;
}

*{box-sizing:border-box}
body{margin:0;background:linear-gradient(160deg,var(--page-bg1),var(--page-bg2) 45%,var(--page-bg3));
  color:var(--ink);font-family:"Ubuntu Sans Mono",ui-monospace,monospace;font-size:14.5px;line-height:1.62}
.panel{display:flex;justify-content:space-between;align-items:center;padding:8px 16px;
  background:var(--glass);border-bottom:1px solid var(--line)}
.pill{padding:2px 10px;border-radius:999px;border:1px solid var(--line);color:var(--cyan);cursor:pointer}
.term-out{white-space:pre-wrap}
```

**规则**：
- 变量名随意，但 `body[data-theme="…"]` 这个**选择器形状**要被 `app.js` 的 `applyTheme()` 设置——
  即 `document.body.setAttribute("data-theme", id)`，所以 CSS 里必须匹配 `body[data-theme=…]`。
- 别用 CSS `@import` 或外部字体 URL：合成器只内联 `style.css` 这一个文件。

---

## 4. 第三步：写 `web/app.js` 的交互 -- 主题 / 状态灯 / 终端 · Step 3: interaction

`app.js` 是纯前端（**不访问网络**），核心约定两条：

**① 主题切换**——主题清单 + `applyTheme()`：

```js
const S = { theme: 0 };                       // 0 ocean / 1 sakura / 2 white
const THEMES = [
  { id: "ocean",  name: "深海极光" },
  { id: "sakura", name: "樱 粉" },
  { id: "white",  name: "纯 白" }
];
function applyTheme() {
  const t = THEMES[S.theme];
  document.body.setAttribute("data-theme", t.id);
  const pill = document.querySelector("#pill-theme");
  if (pill) pill.textContent = "◐ " + t.name;
}
function cycleTheme() { S.theme = (S.theme + 1) % 3; applyTheme(); }
```

**② 状态灯**——三颗灯 = 就绪/执行中/出错，靠 `data-state` 切换：

```js
function setLights(state) {
  const lights = document.querySelector("#lights");
  if (lights) lights.setAttribute("data-state", state);   // idle | busy | err
}
```

CSS 对应（放进 `style.css`）：

```css
.lights i{width:11px;height:11px;border-radius:50%;display:inline-block;background:#2a3742;opacity:.45}
.lights[data-state="idle"] .l3{background:#39d3a0;opacity:1}
.lights[data-state="busy"] .l2{background:#ffc861;opacity:1;animation:led-blink .6s infinite}
.lights[data-state="err"]  .l1{background:#ff5f7a;opacity:1}
@keyframes led-blink{0%,100%{opacity:1}50%{opacity:.35}}
```

**③ 命令执行时点亮状态灯**：

```js
async function submit() {
  const cmd = document.querySelector("#input").textContent.trim();
  if (!cmd) return;
  setLights("busy");
  const rc = run(cmd);                       // 你的命令分发，返回退出码
  await new Promise(r => setTimeout(r, 320)); // 让黄灯看得见
  setLights(rc !== 0 ? "err" : "idle");
}
```

**④ 两个命令必须实现**（和内核命令集对齐，方便用户切换后不疑惑）：

```js
CMD.theme = args => {                   // theme / theme sakura / theme white
  const a = (args[0] || "").toLowerCase();
  if (a === "sakura" || a === "粉") S.theme = 1;
  else if (a === "white" || a === "纯白") S.theme = 2;
  else if (a === "ocean") S.theme = 0;
  else S.theme = (S.theme + 1) % 3;
  applyTheme(); return 0;
};
CMD.hwinfo = () => { /* 打印硬件摘要；内核侧 hwinfo 会打串口 [HWINFO] */ return 0; };
```

> 想用完整版 `app.js`（终端模拟器、48 条命令、星座）？直接拿仓库里的 `web/app.js`，
> **别改它的 DOM id**；你要改的只是 `THEMES` 数组（加第四主题 → 顺便 `% 4`）。

---

## 5. 第四步：写内核控制面 `web/aaros-control.html` · Step 4: the control surface

这份文件**不给人看**，是给内核解析的。它决定内核桌面上画哪几行按钮。

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>AAROS Control Surface</title></head>
<body>
<nav id="controls">
  <a data-cmd="version" data-label="Kernel Version">1. Kernel Version</a>
  <a data-cmd="hwinfo"  data-label="Hardware Report">2. Hardware Report</a>
  <a data-cmd="nic"     data-label="Scan NIC / MAC">3. Scan NIC / MAC</a>
  <a data-cmd="time"    data-label="Read CMOS Clock">4. Read CMOS Clock</a>
  <a data-cmd="theme"   data-label="Next Theme">5. Next Theme</a>
  <a data-cmd="mem"     data-label="Framebuffer / Memory">6. Framebuffer / Memory</a>
  <a data-cmd="thanks"  data-label="Show AAROS Credits">7. Show AAROS Credits</a>
  <a data-cmd="help"    data-label="List Commands">8. List Commands</a>
</nav>
</body>
</html>
```

### 解析规则（`kernel/htmlctl.rs`，原样硬编码）

| 规则 Rule | 细节 Detail |
|---|---|
| 找 `data-cmd="` （**大小写不敏感**） | 后面的值就是命令字面量 |
| 命令最长 **15 字节** | 超过截断 |
| `data-label` 取"该 cmd 之后最近的一个" | 不是同一个标签里也行，但**最好写在同一 `<a>` 里** |
| label 最长 **39 字节** | 没有 label 就用 cmd 当标签 |
| 最多 **12 条** | 第 13 条起丢弃 |
| 只认 `"` 引号 | 单引号 `data-cmd='x'` **解析不到** |

### 内核认识的内建命令（写了才有反应）

| `data-cmd` | 内核做什么 | 结果行 `set_result` |
|---|---|---|
| `version` | 打印内核版本 | `DracoKN v0.1 / x86-64 Long Mode / OK` |
| `nic` | 初始化网卡，读 MAC | `NIC: e1000 found, MAC read OK` |
| `calc` | `12345 × 6789` | `CALC: 12345 x 6789 = 83810205` |
| `time` | 读 CMOS RTC | `RTC: CMOS clock read OK` |
| `kbd` | 查键盘状态 | `KBD: PS/2 controller ready` |
| `mem` | 打印 GOP framebuffer 信息 | `MEM: GOP framebuffer mapped` |
| `cpu` / `cpuid` | 打印 CPUID 识别 | `CPU: identification printed` |
| `hwinfo` | 串口打整套 `[HWINFO]` 报告 | `HWINFO: hardware report printed` |
| `theme` | 内核调色板循环 深海→樱粉→纯白 | `THEME: … applied` |
| `clear` | 重涂 framebuffer | `CLEAR: framebuffer repainted` |
| `thanks` | 重打致谢 | `THANKS: AAROS credits printed` |
| `help` | 打印命令清单 | `HELP: 12 kernel commands available` |
| `halt` | `cli; hlt` | `HALT: core halted` |

> **自定义命令？** 要改 `kernel/htmlctl.rs` 的 `run_cmd()`（加一个 `else if cmd == b"mycmd" { … }`），
> 重新编内核。`data-cmd` 里的字符串**必须**和 Rust 里 `b"…"` 逐字节相同——没有模糊匹配。

---

## 6. 第五步：合成单文件 `aaros-terminal.html` · Step 5: build the single file

```sh
python3 scripts/build_terminal.py web
# → built /…/web/aaros-terminal.html (347512 bytes)
```

它做的事（就 4 步，全部是字符串替换）：

1. 删掉 `<link rel="stylesheet" href="style.css">`
2. 删掉 `<style>@font-face{…}</style>`（那是本地字体路径）
3. 把 `<script src="app.js…"></script>` 换成一个内联 `<script>…</script>`
4. 在 `</head>` 前塞进：base64 字体 `@font-face` + 整个 `style.css` 的 `<style>` 块

**所以**只要第 2 步的骨架是按"一个 link / 一个 script / 一个 @font-face"写的，合成必然成功。
合成产物 = `\boot\aaros.html`（KIOSK 读它），也 = 32 位 ISO 的 `web/aaros-terminal.html`。

---

## 7. 第六步：放进 ISO · Step 6: put it in the ISO

两个位置，**两个不同的文件名**，别搞混：

| 文件 File | 在 ISO 里 | 谁读它 |
|---|---|---|
| `web/aaros-terminal.html` | `\boot\aaros.html`（ESP FAT 分区） | `KIOSK.EFI` 的 `read_aaros_html()` |
| `web/aaros-control.html` | `\boot\aaros-control.html`（ESP FAT 分区） | `bootx64_64.c` → `BootInfo.html_base` → 内核 `htmlctl` |

- **32 位 ISO**（`scripts/mkiso.sh`）：从 `web/` 拷整个目录进 `/web`，
  并把 `aaros-terminal.html` 以 `::/boot/aaros.html` 放进 ESP。
- **64 位 ISO**（`x64/mkiso64.sh`）：只把 `web/aaros-control.html` 放进 ESP
  （64 位内核自绘桌面，不用 KIOSK）。

改了 `web/` 之后重打 ISO：

```sh
sh scripts/mkiso.sh        # 32 位：DracoKN.iso
sh x64/build64.sh && sh x64/mkiso64.sh   # 64 位：DracoKN64.iso
```

---

## 8. 第七步：验证 · Step 7: verify

**浏览器层**（最快）：直接开 `minis://…/web/index.html` 或 `file://`。
要看到：星空背景、顶栏胶囊、三颗灯（`data-state="idle"` 亮绿）、终端能输入。

**KIOSK 层**（QEMU + OVMF，32 位 ISO）：

```sh
qemu-system-x86_64 -machine q35 -m 256 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/qemu/edk2-x86_64-code.fd \
  -drive if=pflash,format=raw,file=/tmp/vars.fd \
  -cdrom dist/DracoKN.iso -display none -no-reboot -net none -serial stdio
```

看到 `[kiosk] framebuffer ready` 就对了（它正把 `<pre id="kiosk">` 画进 1280×800 framebuffer）。

**内核控制面层**（64 位 ISO）：

```sh
… -cdrom dist/DracoKN64.iso -serial stdio
```

串口必须出现：

```
[HTMLCTL] parsed 8 data-cmd controls from aaros-control.html
 1.version
 2.hwinfo
 …
[KBD] scanset=1
[MOUSE] init=1
```

然后注入数字键（例如 `printf '2'`）应看到 `[HTMLCTL] exec: [hwinfo]` + `[HWINFO] === AAROS Hardware Enumeration ===`。

**golden 回归**（32 位内核串口）：

```sh
sh scripts/check-serial.sh tests/golden/serial-native.txt 15
# OK: 串口输出与 golden 完全一致 (58 行)
```

> ⚠️ 改了 `dracokn.rs` 里的任何打印文本（比如 `[LICENSE]` 行），**golden 也要跟着改**，
> 不然 `check-serial.sh` 会 diff 失败。

---

## 9. 常见坑 · Common pitfalls

| 现象 | 原因 | 修法 |
|---|---|---|
| 第 1 条控件显示成 `....`、`parsed N` 比预期多 1 | **注释里有 `data-cmd="..."` 字面量**——`parse_controls()` 不跳过 `<!-- -->` | 注释里别写完整属性；现有 `aaros-control.html` 就有这行（`Each <a data-cmd="..." ...>`），所以 QEMU 里第 1 条是 `....` |
| `[HTMLCTL] parsed 0 data-cmd controls` | 控件用了单引号，或写成了 `data-cmd = "…"`（带空格） | 必须字面 `data-cmd="…"`，全小写最稳 |
| 控件行画出来了，按了没反应 | `data-cmd` 不是内核认识的字面量 | 对照第 5 节的表；自定义要改 `run_cmd()` 重编 |
| 数码键在实机没反应、QEMU 正常 | 键盘在 Set 2 | 已在 v1.4.3 修：`draco_kbd_init()` 会探测并强制 Set1 |
| KIOSK 画出一堆无意义的文字 | 没有 `<pre id="kiosk">`，走了"剥标签压缩纯文本"分支 | 加上 `<pre id="kiosk" style="display:none">` |
| KIOSK 首屏被截断 | 首屏行数 / 列数超了（1280×800 下约 27 行 × 60 列，行高 22px） | 精简 `<pre>` 内容 |
| `build_terminal.py` 后样式丢了 | `<link>` 不是 `rel="stylesheet"` 在第一个，或用了 `@import` | 按第 2 节骨架写 |
| 主题切换没变化 | CSS 选择器写成 `[data-theme="sakura"]`（漏了 `body`） | 用 `body[data-theme="sakura"]` |
| 鼠标点了控件没执行 | 需要 `kernel/drivers/mouse.rs`（v1.4.3 起） | 64 位 ISO 已内置；鼠标点击命中区 = 控件行 |

---

## 10. 三套主题对照表 · Theme palette

| 变量 | ocean（默认） | sakura | white |
|---|---|---|---|
| `--bg` | `#04080f` | `#1a0d14` | `#eef2f6` |
| `--ink` | `#c8e8f4` | `#ffe3ee` | `#1a2733` |
| `--cyan` | `#54e3ff` | `#ff9ec4` | `#1f6feb` |
| `--aqua` | `#39d3a0` | `#ff6fa5` | `#16855c` |
| `--rose` | `#ff6f9c` | `#ff5f8f` | `#d1416b` |
| 灯 idle | `.l3` 绿 `#39d3a0` | 同 | 同 |
| 灯 busy | `.l2` 黄 `#ffc861` 闪 | 同 | 同 |
| 灯 err | `.l1` 红 `#ff5f7a` | 同 | 同 |

内核侧的调色板在 `kernel/htmlctl.rs` 的 `P_OCEAN / P_SAKURA / P_WHITE`——
**加第四主题要两边一起改**：`Palette` 常量 + `THEME % 3` → `% 4` + `theme_name()` + web 的 `THEMES` 数组。

---

## 11. 一页速查 · One-page cheat sheet

```
写 4 个文件
  web/index.html        ← <pre id="kiosk"> + 一个 stylesheet link + 一个 app.js script + 一堆 id
  web/style.css         ← :root 变量 + body[data-theme="…"] 覆盖
  web/app.js            ← applyTheme() / setLights() / CMD.theme / CMD.hwinfo
  web/aaros-control.html← <a data-cmd="…" data-label="…">，≤12 条，cmd ≤15B，label ≤39B

合成
  python3 scripts/build_terminal.py web        → web/aaros-terminal.html

打 ISO
  sh scripts/mkiso.sh                          → 32 位（KIOSK 读 \boot\aaros.html）
  sh x64/build64.sh && sh x64/mkiso64.sh       → 64 位（内核读 \boot\aaros-control.html）

验证
  qemu… -cdrom DracoKN.iso   → [kiosk] framebuffer ready
  qemu… -cdrom DracoKN64.iso → [HTMLCTL] parsed N data-cmd controls
  sh scripts/check-serial.sh → OK 58 行
```

---

## 12. 参考实现 · Reference

| 文件 | 作用 |
|---|---|
| `web/index.html` | 标准桌面（三层渲染都在这一份里） |
| `web/style.css` | 三主题变量表（346 行） |
| `web/app.js` | 终端 + 主题 + hwinfo（38,802 B） |
| `web/aaros-control.html` | 10 条 `data-cmd` 控件（含 `theme` / `hwinfo`） |
| `web/aaros-terminal.html` | 合成产物（`scripts/build_terminal.py`，347,512 B） |
| `kernel/htmlctl.rs` | `parse_controls()` / `run_cmd()` / `Palette` |
| `boot/efi/kiosk.c` | `extract_kiosk_pre()` / `html_to_lines()` |
| `x64/bootx64_64.c` | 读 `\boot\aaros-control.html` → `BootInfo.html_base` |
