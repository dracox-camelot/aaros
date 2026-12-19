# DracoKN 双形态

同一份源码，两种内核包。

| | **standalone** | **coop** |
|---|---|---|
| 定位 | 独立内核 | 协作内核 |
| 硬件访问 | 直接读写端口 | 通过宿主共享环 |
| 内存 | 全部归我 | 宿主分配 |
| 启动方式 | BIOS / UEFI | 宿主调用 |
| 适用场景 | AARos 日常测试 | 与 Linux 等内核共存 |
| 产物 | `dracokn.bin` | `dracokn-coop.bin` |

## 差异只在三层

**1. `kernel/host.rs` 的模块选择**

```rust
pub fn console() -> &'static dyn Console {
    #[cfg(dracokn_coop)] { &coop::CONSOLE }        // 写共享环
    #[cfg(not(dracokn_coop))] { &baremetal::CONSOLE } // 直写 0xB8000
}
```

**2. 构建参数**

```sh
MODE=standalone sh scripts/build.sh   # 不加 --cfg
MODE=coop      sh scripts/build.sh   # 加 --cfg dracokn_coop
```

**3. 产物名**

```
dist/dracokn.bin        独立形态
dist/dracokn-coop.bin   协作形态
```

## 共享环协议（coop 特有）

宿主在启动时把一段内存的地址交给内核，布局：

```
偏移     内容            方向
0..4    写指针          内核写, 宿主读
4..8    读指针          宿主写, 内核读 (0xFFFFFFFF 表示空)
8..    数据区          内核追加字节
```

内核侧的实现（`kernel/host.rs` → `coop::write_byte`）：

```rust
let p = read_volatile(ring_write_ptr);
write_volatile((base + 8 + p) as *mut u8, b);
write_volatile(ring_write_ptr, p + 1);
```

语义上，协作形态的内核**不拥有任何硬件**，只是往一段内存里写字节。
宿主读到非空的写指针就处理，读指针回到空值后内核继续写。

## 当前状态

| 项 | standalone | coop |
|---|---|---|
| 编译 | ✅ | ✅ |
| 启动进入 shell | ✅（QEMU 实测） | ⚠️ 需要宿主加载器才能跑 |
| 硬件访问抽象 | ✅ 全部走 `host` 层 | ✅ 全部走 `host` 层 |
| 宿主加载器 | 不需要 | ❌ 未实现 |

**coop 形态还需要一个“宿主端加载器”**——把 `dracokn-coop.bin` 载入内存、
分配共享环、跳转到入口。这个加载器目前没写，所以 coop 版能编译、能产出，
但还没有可运行的闭环。
