# v1.9.53 — 适配番茄畅听 6.8.4.32

> 实测设备：Motorola XT2611-1（Android 14，KernelSU + Vector）
> 目标应用：番茄畅听 `6.8.4.32`（versionCode `684`）

## 本版修了什么

### 1. 启动黑屏 4.6 秒 → 0.55 秒（重点）

对照测量：模块禁用 `Displayed +497ms`，模块启用 `+4600ms`（Skipped 47 frames）。

计时插桩定位到单个函数：

```
activity=1  dialog=0  adGate=1  views=2  text=0  listen=3236  合计=3240
```

`expandVariants()` 把**全部 18 万个类名**跑正则，一次启动调用 5 次 → 144 万次匹配。

修法：
- 先用纯字面量父包前缀做 `startsWith` 预筛（遇 `k\d+` 通配段即停），18 万条刷到几十条再跑正则 —— 3236ms → 172ms
- `dexClassNames()` 加缓存（dex 类名在进程生命周期内不变）
- 25 组 hook 拆成「同步 5 组 + 后台线程 22 组」，同步批只剩 **4ms**
- 首屏扫描让开渲染窗口（首轮 150ms → 1500ms，watchdog 2s → 3s）

### 2. 内容页整页空白（严重）

`AdConfigManager.checkAdAvailable` 的拦截名单里，有四个「广告位」在 6.8.x 同时承担**内容流可用性判断** —— 返回 false 等于告诉 App「这个流不可用」，整页不渲染：

| 广告位 | 症状 |
|---|---|
| `audio_patch_pre_ad` | 首页 + 听歌页空白（本版元凶） |
| `music_feed_ad` / `music_immersive_ad` | 听歌页空白 |
| `book_mall_feed_ad` | 更早版本已因此移除 |

这四个位已从总闸摘除，贴片广告改由 View 层按资源名隐藏。

### 3. 混淆名适配（6.8.4.32）

| 变化点 | 旧 → 新 | 处理 |
|---|---|---|
| 阅读页广告行工厂 | `x32.q` → `m52.q`，方法名 `a/b/c` → `b/c/d` | 改为按返回类型 `com.dragon.read.ad.*Line` 动态挂（旧代码写死会漏 `d` = 买 VIP 入口行） |
| VIP 促销弹窗 | `i23.d0` → `bg4.b`，改成 **Jetpack Compose 自绘** | 弹层里没有任何 `TextView`，文案扫描永远失效 → 改为 `show` 之前按类名短路 |
| 全天畅听管理器 | `wholeday.u0` → `c1`（KMP `g0` → `w0`） | 补新类名 + 三方法独立 try + 结构校验 |

## 新增排查工具

- `tools/find_by_rettype.py` — 按方法返回类型反查类，混淆名整批重排后重新定位 hook 目标
- `tools/find_new_instances.py` — 扫出「谁 new 了这个类」，判断混淆类能否安全按类名拦
- `tools/audit_targets.py` — hook 类名体检

## 排查开关（新）

模块支持免编译二分：`/data/data/com.xs.fm/files/fq_skip.txt` 每行一个 hook 方法名，命中即跳过该组。

```bash
adb shell "su -c 'echo hookAdConfigGate > /data/data/com.xs.fm/files/fq_skip.txt'"
```

改完重启 App 即生效 —— 本次「内容页空白」就是这么定位的（跳过同步 5 组 → 4→47 个文本；只跳 adGate → 4→46，锁定）。

## 已知问题（非本模块）

- **顶部黑条**：Motorola 媒体灵动岛（LiveContentPeek）的预留黑底，第三方无法填充内容。干净 A/B 实测：模块日志 0 条时黑条像素 1310，与装模块完全相同。
- **广告拦截模块（如 AD_Killer）会误伤番茄**：`i.snssdk.com`、`polaris5-normal-lf.zijieapi.com`、`mssdk5-normal-lf.zijieapi.com`、`gecko5-lf.zijieapi.com` 是内容加载必需域名，被域名规则 BLOCK 后同样表现为黑屏/白屏。**应用白名单对域名规则不生效**（实测 `whitelist_hits=0`），需要加域名级白名单。

## 校验

```
sha256 见同名 .sha256 文件
```
