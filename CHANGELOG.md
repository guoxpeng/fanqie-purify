# 更新日志

所有重要变更记录于此。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [v1.9.53] - 2026-12-11

### 适配番茄畅听 6.8.4.32（versionCode 684）

实测设备 XT2611-1 升级到 6.8.4.32 后，42 处 hook 全部挂载、零失败。需要改的有四处，另有一次性
能事故（启动黑屏 4.6 秒）一并修掉。

- **★★★ 启动黑屏 4.6 秒 → 0.74 秒**（本次最大问题，用户实测「进去速度太慢，黑屏等半天」）
  - 对照测量：模块禁用 `Displayed +596ms`，模块启用 `Displayed +4s600ms`（Skipped 47 frames）。
  - 加计时后精确定位：同步 hook 6 组总耗时 3240ms，其中 **`hookListenTimeGate()` 独占 3236ms**，
    其余 5 组加起来只有 4ms。
  - 根因：`expandVariants()` 对每个 seed 都把**全部 18 万个类名**跑一遍正则。一次启动它被调用 5 次，
    `hookListenTimeGate` 里两组 seed 合计 8 个 → 144 万次正则匹配。
  - 修法两条：
    ① `expandVariants` 先用「纯字面量父包前缀」做 `startsWith` 预筛（遇到 `k\d+` 通配段即停），
       把 18 万条刷到几十条再跑正则 —— 语义等价（startsWith 是 matches 的必要条件），耗时 3236ms → 172ms；
    ② `dexClassNames()` 加 volatile 缓存（dex 类名在进程生命周期内不变），避免反复枚举。
  - 附带把 25 组 hook 拆成「同步 6 组（Activity/Dialog/广告位总闸/View/文本/畅听时长）+ 后台线程 21 组」，
    避免注册过程里的类加载阻塞首屏。

- **VIP 促销弹窗改成 Jetpack Compose 自绘**（首页冷启动「开会员无需看广告 / 1 个月会员卡 1 元」）
  - 新版弹窗类从 `i23.d0`（继承 `com.dragon.read.widget.dialog.i`）换成 **`bg4.b`（直接继承 `android.app.Dialog`）**，
    内容用 Compose 渲染（decorView 下是 `ComposeView`）。
  - **关键坑**：整个弹层里没有一个 `android.widget.TextView` 实例，所以原有的按文案扫描
    （`findBadDialogText` / `findPromoPopupText`）对它**永远返回 null**，文案特征表写得再全也没用。
  - 修法：`hookDialogBlocker` 改为 `show` 之前按类名短路（不再「先 show 再 dismiss」，Compose 弹窗会闪一帧），
    并把类名判据抽成 `isBlockedDialogClass()`。依据：全 dex 只有一处 `new-instance Lbg4/b;`（`kg4.n.p`），
    是该弹窗专用类，按类名拦不会误伤其它弹窗。

- **阅读页广告入口行工厂：`x32.q` → `m52.q`，且方法名整体平移 `a/b/c` → `b/c/d`**
  - 旧实现把方法名写死成 `{"a","b","c"}`，在新版会**漏掉 `d`**，而 `d` 正是
    `BuyVipEntranceLine`（章节末「买 VIP 入口行」）—— 等于这个广告位没净化。
  - 改为按**返回类型**（`com.dragon.read.ad.*Line`）动态收集方法名再逐个挂，方法名怎么平移都能覆盖。
    判据与 `isReaderAdLineFactory()` 同源，混淆改名也认得出。

- **全天畅听管理器混淆名平移：`wholeday.u0` → `wholeday.c1`（KMP `kmp.v2.g0` → `kmp.v2.w0`）**
  - 旧类名在新版 dex 里仍被别的类占用，`findAndHookMethod(cls,"C")` 抛 `NoSuchMethodError`，
    而且这三个方法原先串在一个 try 里 —— `C()` 挂掉会连带 `l()`/`N()` 都不挂。
  - 修法：显式补新版类名 + **每个方法独立 try** + 加结构校验（类里必须有返回
    `ListenTimeAdFreeInfo` 的方法才动手），避免 hook 到同名无关类、也不再刷错误日志。
  - `expandVariants` 顺带补了 `[a-z][0-9]` 形态的尾缀通配，下次这种平移可自动命中。

### 新增排查工具（`tools/`）

- `find_by_rettype.py` —— 按**方法返回类型/参数类型**反查类，用于混淆名整批重排后重新定位 hook 目标
  （模块运行时用返回类型做判据，这是它的离线版）。
- `find_new_instances.py` —— 扫出「谁 `new-instance` 了这个类」，定位弹窗/浮层的创建点，
  判断某个混淆类是不是「专用类」（决定能不能安全地按类名拦）。
- `audit_targets.py` —— 把 `MainHook.java` 里所有 hook 类名逐条拿到新 dex 里核对存在性。

> 方法论：本次没有靠反复试错，而是「加计时 → 定位到单个函数 → 静态核实每个 hook 目标的方法表 →
> 一次改完」。`hookAllMethods` 找不到方法时**不抛异常**，这类静默漏点必须靠离线核对 dex 方法表发现
> （本次核对了 `N(Z,ListenTimeAdFreeInfo,Z,J)V`、`strategy.h.Q()V`、`p1.f`、silk `e`、OneStop `a`）。

## [v1.9.30] - 2026-10-28

### 适配番茄畅听 6.7.6.32（versionCode 676）
实测设备升级到 6.7.6.32 后，模块其余 40+ 处 hook 全部照常挂载（广告位总闸 / OneStop 阅读页广告 /
Lynx 广告场景 / silk subwindow / 音乐贴片广告 / 全天畅听特权伪装 / 语音播报屏蔽 …），只有两处需要处理：

- **阅读页广告入口行工厂混淆名又变了：`f32.q` → `x32.q`（classes15.dex）**
  - 反汇编确认三个工厂方法结构没变：`a→AddShortcutLine` / `b→ButtonLine`（「看小视频免30分钟广告」）/
    `c→BuyVipEntranceLine`；调用方由 `z33.d.a` 变成 `u83.d.a`，三处调用点仍然紧跟
    `move-result-object` + `if-nez`，所以「返回 null 让 App 跳过添加该行」照旧安全（实测日志
    `🚫 已从源头屏蔽阅读页广告入口行: x32.q.b() -> ButtonLine`）。
  - **顺手把这一处改成版本无关实现**：`READER_AD_LINE_FACTORY_CANDIDATES` 候选名列表
    （新版在前）+ `isReaderAdLineFactory()` 结构校验（有方法返回 `com.dragon.read.ad.*Line` 才算命中）
    + 候选全落空时 `scanReaderAdLineFactoryAsync()` 后台枚举 dex 类名兜底。
    以后再改混淆名不用动代码，直接看日志里命中的类名即可。
- **TTS 静音 hook 一直显示「挂载失败」**
  - 原因不是新版 App，而是系统侧：`speak(CharSequence,int,HashMap)` 在新 Android 上已被移除，
    而旧代码把它和真正生效的 `speak(CharSequence,int,Bundle,String)` 塞在同一个 try 里，
    `NoSuchMethodError` 直接打断整个挂载流程（连「✅ 已静音」都打不出来）。
  - 改为逐签名独立 try，并补上 `speak(String,int,HashMap)` 这个老签名。

### 工具
- 新增 `tools/dexq.py`：不依赖 jadx/baksmali 的 dex 查询器，支持
  `--returns`（按返回类型找工厂方法）/ `--class`（方法表）/ `--refs` / `--str` / `--find-class`，
  这次定位 `x32.q` 就是靠 `--returns Lcom/dragon/read/ad/AddShortcutLine;` 一条命令查出来的。
- 新增 `tools/check_targets.py`：把 MainHook.java 里出现的类名候选一次性拿去新 dex 里核对存在性，
  换版本先跑这个，能立刻看到哪些 hook 目标消失了。

## [v1.9.27] - 2026-10-22

### 修复（章节结束仍有「畅听时长不足」提示语音）
- **定位**：classes16.dex 的 `vc2.e` / `wc2.e`（实现提示 provider 接口）在 `a()` 里拼出
  `https://lf6-file.novelfmstatic.com/obj/novel-common/warningtone_pre_novelfm_listen_time_not_enough_*.aac`
  等一整套提示音 URL，日志 tag `AdUnlockTimeTipsIntercept`，然后 `new i.c(url, …)` 交给播放器。
  v1.9.26 的播放器 hook 没命中，是因为这条链路走的是 TTM 原生播放器（Java 层没有可 hook 的 setDataSource）。
- **处理**：新增 `hookUnlockTimeTipsProvider()`，把这两个 `a()` 直接返回 null —— URL 根本不生成，
  播放器拿不到地址。方法标了 @Nullable，调用方按空值处理，不会崩。
- 保留 v1.9.24~26 的 AudioAdManager / TTS / 播放器 URL 三层兜底。

## [v1.9.26] - 2026-10-22

### 修复（v1.9.25 的 Cronet 拦截未生效：章节结束仍有「领取金币」语音）
- **原因**：APK 的 dex 里根本没有 `org.chromium.net.CronetEngine`（Cronet 是运行时动态加载的），
  所以 v1.9.25 的 Cronet hook 挂载失败，语音照播。
- **改为播放器入口拦截**：新增 `hookPlayerUrlBlocker()`，同时 hook
  `com.ss.ttvideoengine.TTVideoEngine.setUrl/setDirectURL/setLocalURL`、
  `com.ss.ttm.player.MediaPlayer.setDataSource`、`android.media.MediaPlayer.setDataSource`，
  URL 命中 `warningtone` / `novel-tts` / `goldcoin_credited` 直接拒绝；
  其它 `.aac`/`tts` 数据源会打日志（`🎵 TTE 数据源:`）便于继续定位。

## [v1.9.25] - 2026-10-22

### 修复（用户反馈：章节结束还有「领取金币」和「畅听时长不足」语音）
- **在下载层掐断语音广告音频**：抓包定位到语音不是 TTS，而是**服务端下发的 .aac**：
  `https://lf9-file-sign.fqnovelstatic.com/novel-tts/warningtone_template_95_novelfm_goldcoin_credited_*.aac`
  这类音频统一走 Cronet 下载。新增 `isVoiceAdUrl()` + Cronet `newUrlRequestBuilder` 拦截，
  命中 `warningtone` / `/novel-tts/` / `goldcoin_credited` 时把 URL 改写为本地不可达地址，
  音频根本下载不下来，从源头消除播报。
- **听书页「天天赚金币」面板隐藏**：`isAdEntryText()` 增加「天天赚金币 / 时长赚金币 / 阅读赚金币」。
- 保留 v1.9.24 的 `AudioAdManager.interceptStartPlay()` 恒 false 与 TTS 静音作为第二道防线。

## [v1.9.24] - 2026-10-22

### 修复（用户反馈：还有浮窗跳出来的双十一广告）
- **首页「推荐悬浮窗 / 推荐插屏」源头拦截**：`hookMainRecommendFloat()` —— 逆向 `classes2.dex` 定位到
  `com.dragon.read.pages.main.p1`（MainDataHelper）的 `f(MainFragmentActivity, MessageType)`，
  它按 `TOAST_GOLD / TOAST_CASH / TOAST_OPERATION / BOOK_SNAPSHOT` 分发展示运营浮窗与推荐插屏，
  日志前缀就是 `推荐悬浮窗 --` / `推荐插屏 --`。这类浮窗的文案、落地页全部由服务端下发，
  本地没有固定关键词可抓，所以在方法入口对上述 4 类消息直接 `setResult(null)` 跳过。
- **促销文案规则补齐电商大促词**：`PROMO_POPUP_PATTERNS` 增加「双11 / 双十一 / 11.11 / 狂欢 / 预售 /
  定金 / 尾款 / 满减 / 领券 / 百亿补贴 / 到手价 / 神券 / 限时抢 / 折上折 / 购物车 / 抢购」，
  覆盖服务端下发、没有固定类名的促销浮层。
- **章节结束语音广告拦截**：新增 `hookAudioAdManager()` —— 逆向确认听书贴片声广告由
  `com.dragon.read.reader.speech.ad.AudioAdManager`（含 `kmp.v2` 变体）调度，
  它在 `onPlayerStart` 里用 `interceptStartPlay()` 让正文“让路”后播广告音频。
  现在 `interceptStartPlay()` 恒返回 false（不再为广告暂停正文），并静音 TTS 播报、
  记录 MediaPlayer 的广告/短音频数据源，便于后续继续收紧。
- **关于页两个广告入口自动隐藏**：`isAdEntryText()` 增加「广告推送 / 个性化推荐 / 广告设置」，
  覆盖「我的 → 设置 → 关于」里「了解与管理广告推送」「了解与管理个性化推荐」两项
  （实测 6.7.4：这两项所在整张卡片会被自动隐藏，其它协议/隐私项不受影响）。
- **悬浮窗兜底改为多点补扫**：`hookFloatingPromoWindows()` 原来只在 `addView` 后 700ms 扫一次，
  Lynx 异步渲染的浮层经常还没出文案就被放过；改为 700 / 1600 / 3200ms 三次扫描，
  命中后仍用 `removeViewImmediate` 真正摘窗（避免透明壳继续吃触摸），并在日志里带上 View 类名便于下次定位。

### 说明
- 本次未改动其它已有拦截逻辑；`p1.f` 只短路上述 4 类文案性推广消息，其它 MessageType 原样放行。
- 构建：沿用「替换模板 APK 里的 classes.dex + 重新签名」的本地构建链路，产物 `fanqie-enhance-v1.9.24.apk`。

## [v1.9.52] - 2026-11-20

> 本版把 v1.9.31 → v1.9.52 的积累一次收口。**主功能仍是广告/营销净化**；
> v1.9.39 起新增的「灵动岛黑条」相关代码全部是排查副产物，**其中 SystemUI 侧钩子默认不激活**
> （需要手动给模块添加 `com.android.systemui` 作用域才会生效），见文末说明。
> v1.9.24 – v1.9.30 的变更见下方各自条目。

### 新增（v1.9.31 – v1.9.38）
- **赚金币浮层**：`hookCoinSheetPages()` —— 拦截 680 版从下往上占满屏的赚金币浮层 / 金币任务页（v1.9.38）
- **6.7.6.32（676）/ 6.8.0.32（680）适配**：新增被动展示位拦截；听书页「购物/金币球」按父链内容特征
  定位（不依赖几何坐标与资源 id）；听书页含「智能朗读 / 真人讲书」的顶栏整条一律不隐藏（v1.9.31 / v1.9.32 / v1.9.36 / v1.9.37）
- **资源 id 改为按名解析**：去掉硬编码 id 表，第一次拿到 View 上下文时按资源名解析（换包不再整表平移）

### 移除 / 回滚（重要，避免后人重踩）
- **v1.9.38 的「给播控通知注入 MediaStyle」已彻底移除**：注入会额外造出一个空壳媒体通知，
  反而多出一条黑条；v1.9.39 关闭、v1.9.40 试过「安全克隆再注入」也被实测证伪，代码里保留
  `false` 开关并注明「永不再开」。
- **v1.9.42 移除灵动岛 opt-out**：干净 A/B（模块 0 条 hook 日志）下黑条像素宽度与装模块时**完全相同**，
  证明黑条不是模块造出来的。

### 排查结论：番茄播放时顶部那条黑条是什么（v1.9.43 – v1.9.52）
结论先行：**它是 Motorola 系统 UI 的「媒体灵动岛」折叠态（`LiveContentPeek`）**，
不是模块画的，也不属于番茄。

| 观测 | 结果 |
|---|---|
| 像素测量 | 黑条 x65–1374 / y30–139，纯黑（RGB < 40），与 `LiveContentPeek` 窗口 frame `72,18–1368,142` 吻合 |
| SurfaceFlinger | `LiveContentPeek#4138 flags:0 a:1` —— alpha=1，**确实在渲染**；`dumpsys window` 里的 `isVisible=false` 是假象 |
| 归属验证 | 番茄进程在 → 有；`am force-stop com.xs.fm` → 立刻消失；YouTube 无媒体通知 → 从不出现 |
| 内容槽 | Peek 只读通知 extras 的 `motorola.livecontent.peekTitle / peekContent / peekIcon` |
| 第三方能否写 | **不能**。同一份通知里我们写的 `android.title / android.text` 完整到达系统，`motorola.*` 被框架整体丢弃（`motorola.notification.flags` 反而保留） |
| 空内容的后果 | 文字/图标全空 → 露出 `LiveContentContainerView` 的深色默认背景 `normalColorRes=0x01060B3D`（深色模式即纯黑） |

由此得出：**对第三方音频 App，这一层永远是「有壳无内容」= 黑条**，在应用侧补内容这条路是死路
（v1.9.43–v1.9.48 陆续试过 `notify` / `startForeground` / 标准字段 / 会话 token / flags bit0，全部无效；
其中会话 token 注入让**下拉通知栏的媒体卡片**恢复正常显示，这一项保留）。

### 实验性（默认不激活）：SystemUI 侧只拦番茄
- `hookSystemUiLiveContentForFanqie()` 挂两个点（v1.9.49 – v1.9.52）：
  1. `LiveContentInteractor.requestAttachMedia(Z)` —— 番茄正在播放时把 `true` 改 `false`，不挂载浮层；
  2. `LiveContentContainerView.getNeedBackground()` —— 番茄正在播放时返回 `false`，不铺深色底。
  两条都只在「活动媒体会话的包名 = `com.xs.fm` 且状态为 PLAYING」时动手，其他 App 一律放行。
- **默认不生效**：模块 `xposedscope` 仍只有 `com.xs.fm`。要让上述代码生效，需手动执行
  `su -c '/data/adb/lspd/cli scope add com.eta.fanqie.enhance com.android.systemui/0'` 再重启 SystemUI。
- ⚠️ **状态：未完成验证**。实测 `requestAttachMedia` 在番茄播放时并未被调到（另有挂载路径），
  `getNeedBackground` 抑制方案在收尾时被打断、未取得最终画面证据。因此**不推荐普通用户启用**。

### 验证过的替代方案（不动模块）
- 系统设置层全局关闭媒体胶囊：向 Motorola 私有设置库写
  `live_content_type_disabled=media`（需 root，`content insert --uri content://com.motorola.android.providers.settings/secure`），
  黑条立刻消失；代价是**所有 App 的媒体胶囊都不显示**，通知类灵动岛（计时器/导航/外卖）不受影响。可随时 `content delete` 回滚。

## [v1.9.23] - 2026-10-05

### 新增（用户反馈：听一段时间会冒出「XX金币已到账…」语音广告）
- **屏蔽「金币语音播报」**：`hookVoiceCastBlocker()` —— 逆向 `classes13.dex` 定位到字节 Polaris（增长/激励体系）的语音播报子系统，在**播放入口源码级短路**：
  - `com.bytedance.polaris.impl.voice.w.a(String,String)`（场景 `POLARIS_COIN_AUDIO_TIPS`，日志文案「开始播放语音播报」）
  - `com.bytedance.polaris.impl.voice.w.o(SentenceTemplate,Map,long,String)`（模板语音）
  - `com.bytedance.polaris.impl.audio.AudioHelper.s(String)/r(long)/j(String)`（真正下声的底层音频入口）
  - 只短路**返回 void** 的重载（辅助方法 `hookVoidMethods` 会先查返回类型，`boolean/String` 这类策略查询一律不碰，不会破坏调用方状态机）
  - 关键取证字符串：`开始播放语音播报` / `金币语音播报完成` / `已关闭金币播报` / `阅读%d分钟，奖励%s金币已到账，可到福利页面查看!` / `warningtone_template_1_default_1.aac`（⌨ 是**下载的 .aac**，不是 TTS）
  - 实测日志：`✅ 金币语音播报屏蔽已挂载` + `🔇 已拦截语音播报: com.bytedance.polaris.impl.audio.AudioHelper.j`
- **顺带补齐广告模块自己的弹窗**：Dialog 类名拦截加上 `admodule` / `unlocktime`（逆向得到 `com.dragon.read.admodule.adfm.unlocktime.ui.*` 共 8 个原生弹窗，都是广告解锁弹层）
- **修掉一个从 v1.9.7 起就静默失效的 hook（silk subwindow 拦截器）**：
  `com.bytedance.component.silk.road.subwindow.manager.c` 是**接口/抽象类**，它的 `e(y70.c)` 没有方法体，
  直接 `hookAllMethods` 会抛 `IllegalArgumentException: ... is abstract: it has no body to hook` ——
  于是这个「页面弹窗广告中央调度」拦截器**一直没挂上**（日志里每进程一行「失败」，很容易被别的噪声淹没）。
  逆向 `classes11.dex` 找到两个具体实现（`...subwindow.manager.f`、`z70.a`），改为 hook 具体实现；
  现在日志会打：`silk subwindow manager 拦截器已启用（成功挂载 2 个类）`

### 逆向工具（主动出击）
- **`tools/adscan.py`**：按关键词枚举 dex 里的真实定义类（广告 / 弹窗 / 会员促销 / hybrid bridge 四组），支持字符串池搜索。本次就是靠它一次拿到 5181 个广告相关类、28 个 hybrid bridge 模块、`com.dragon.read.widget.dialog.i` 的 85 个子类（全部原生弹窗族）
- **`tools/dexsig.py`**：打印类的方法签名清单（决定 hook 哪种重载签名用）

## [v1.9.22] - 2026-10-05

### 修复（用户反馈：屏幕上还有跳出来的广告）
- **听书页整块会员促销浮层漏网**（实测 uiautomator 拿到 `desc=[仅限当前设备开通7天会员，限时有效]`，位于 `AudioPlaySingleActivity` 上方的浮动窗口）。根因两条：
  1. 它是服务端下发的 **Lynx/自绘 Dialog，整层没有任何 `TextView`**，文案只挂在 **View 的 `content-desc`** 上；而旧的 `findBadText()` 只读 `TextView.getText()`，还在 `length <= 16` 上直接卡掉（该文案 17 个字）
  2. 该文案**不在 APK 里**（aapt 只能找到同义的 `string/ab0`、`string/cnx`），无法按类名 / 资源 id 定位
- 修复：`findPromoPopupText()` —— 扫整棵弹窗子树**所有 View 的 `content-desc` + `text`**；`PROMO_POPUP_PATTERNS`（仅限当前设备 / 限时有效 / 限时优惠 / 限时特惠 / 不自动续费 / 随机优惠 / 开通7天 / 7天会员 / 会员权益 / 首月 …，再加「开通/续费 + 会员」组合）；**护栏故意不做尺寸判定** —— 实测该弹层窗口 decor 是**整屏 1080x2400 的透明壳**（真内容只有中间 886x1410），按尺寸会把弹层当成整页而跳过；改靠**文案特异性**（用户主动打开的会员开通页是 Activity 不是 Dialog，本来就走不到这里）；`Dialog.show` 后 **0/300/800/1600/2800ms 多点扫描**（Lynx 异步渲染，单次扫描必漏）
- 新增**悬浮窗兜底网**：`hookFloatingPromoWindows()` hook `WindowManagerGlobal.addView`，只处理浮动类型窗口（`type=2` / panel / attachedDialog / overlay，**绝不碰 activity 自身窗口 type=1**），命中促销文案就 `removeViewImmediate` 整窗摘掉（**只设 GONE 不行**：透明模态窗口还在，会继续吃触摸，表现为界面「卡死」）
- 新增 **Dialog.show 类名观测日志**（去重）：`Dialog.show 观测到类: xxx` —— 以后再遇到漏网弹窗，日志里直接就有类名，不用再猜

## [v1.9.21] - 2026-10-04

### 适配
- **番茄畅听 `6.7.2.32`（versionCode `672`）实测通过**
  - 资源 id **没有平移**（`aapt d resources` 逐项对比，模块用到的 13 个资源名 `old == new`），但**含义变了**：`6.7.1.32` 的 `br7`/`ej2`/`ce4` 在 `6.7.2.32` 的「我的」页里一个都不存在，`e4q` 也从「我的资产板块」变成了「快捷入口栏」
  - 混淆类名变动：阅读页广告入口行工厂 `f22.q` → **`f32.q`**；VIP 促销弹层 `a13.d0` → **`i23.d0`**
  - 其余 hook 目标（`AdConfigManager.checkAdAvailable`、`AdLynxHelper`、`MusicPatchAdContainer`、OneStop 两个策略类、`com.dragon.read.widget.dialog.i`、`AcctManager`/`AcctUserModel` 字段等）全部存在且签名未变

### 修复
- **「我的」页只剩空白、区块清不掉**（用户反馈）——三个层次的原因，逐个修掉：
  1. **外层空壳没折叠**：只 `GONE` 最里面那层，外面 `cfe`/`cfd` 两层包装仍占着 `1008x238` 的布局高度，屏幕上就是一块空白。新增 `collapseEmptyAncestors()`：**从被隐藏的节点往上走，只要父容器已经没有可见且占位的内容就一起 GONE**，遇到页面外壳（头像行 / 标签栏）立刻停手
  2. **`OnGlobalLayout` 监听只挂了一次**：以前用 `hasListenerAttached` 布尔量「只挂一次」，结果挂在开屏页 `SplashActivity` 的 decor 上，开屏页一 finish 就永远不会再被布局事件驱动；而底部四个 Tab 是同一个 Activity 里的兄弟容器，**切 Tab 不触发 `onResume`**，也没有重新 post 那次 150ms 的 `hideAll` —— 「我的」页就是这样整个漏掉的。改为按 decor 逐个挂（`WeakHashMap` 去重）+ 新增兜底看门狗（每次 `onResume` 后跑约 40 秒、每 2 秒扫一次，自动停）
  3. **完全依赖资源 id 定位**：换一版就失效一次。见下「版本无关化」

### 新增（版本无关化）
- **「我的」页顶部区块（v1.9.21）**：不再认资源 id，改为「**头像行所在容器里，除头像行以外的子块全部收掉**」——拿住「个人主页」爬到整宽很扁的头像行，再取它的父容器（`6.7.2.32` 实测 `c1 > e63`），把其余子块（VIP 促销卡 / 快捷入口栏 / 我的资产 / 邀请好友 / 福利签到 / 直播商城…）整块 GONE。App 以后再往这里塞新广告位也会自动收掉，标签栏 `cxr`、头像行、底部导航用文案组合判定保留
- **「我的」页闸门也改成文案**：`looksLikeMinePage()` 用「我的资产」判定（兜底「个人主页 + 金币余额」），不再用 `e4q`/`e4r` 这类资源 id
- **设置页零散条目**：`hideExtraRows()` 按文案隐藏「设置 → 支付管理 / 免流量服务」整行（先找文案，再向上取「宽≥75% 屏宽、高≤12% 屏高」的整行容器），整行 GONE 后列表自然上移、不留空白
- **桌面图标长按广告（用户反馈：今天最多可以赚3688金币 / 深度卸载 / 手机内存不足卡顿）**：这三个入口**不在 APK 里**（`resources.arsc` 与 15 个 dex 全 grep 不到），是服务端下发后由 `ShortcutManager` 动态发布的（id 为 `totalCoinId` / `uninstallId` / `storageId`）。**根因是类名写错了**：`ShortcutManager` 在 `android.content.pm` 包下，代码却写成 `android.app.ShortcutManager` —— 那个类根本不存在，于是每次启动都打「`ShortcutManager 不可用`」，发布环节一条都没拦住。修正后同时挂 `android.content.pm.ShortcutManager` 与 `androidx.core.content.pm.ShortcutManagerCompat` 的 `addDynamicShortcuts`/`setDynamicShortcuts`/`updateShortcuts`/`pushDynamicShortcut`，并在 `onResume` 用同一套规则清理已发布的
- **更长/更短的广告文案**：`isLongAdText()` 的调用点以前被「长度 > 14」的门卡挡住，导致 4 个字的「深度卸载」永远走不到关键词规则。改为**先按关键词判定、只有长文案才需要 14 字护栏**；关键词补上 `深度清理 / 一键加速 / 立即加速 / 手机加速 / 手机降温 / 清理大师 / 手机耗电`（刻意不写 `手机内存 / 运行内存` 这种可能撞上书名的泛词）

### 新增（工具）
- **`tools/adapt_new_version.sh` —— 一键适配新版本**：拉包（自动从手机拷 `base.apk`）→ 资源 id 比对（模块用到的资源名在新旧版是否 `SAME`/`CHANGED`，资源名清单直接自动抽取自 `MainHook.java`）→ hook 目标存在性比对（含混淆类名，会自动把点分转成 dex 描述符）→ 结论 → 可选 `--build`（自动按 `major*100000+minor*10000+patch*100` bump 版本号、构建、安装）；`--arm-dump` / `--pull-tree` 负责新版页面的 View 树取证
- **View 树转储改成运行时开关**：不再需要为了诊断重新编译。`adb shell su -c 'touch /data/data/com.xs.fm/cache/dump_mine'` 即开，转储写到 `tree_<Activity>.txt`（每 3 秒刷新、分 Activity 限频），发版时保持关闭（开销只是一次 `File.exists()`）。同时不再往 LSPosed 日志逐行打六七百行转储

### 优化
- 日志去噪：广告 View「构造即 GONE」、快捷方式过滤、顶栏跳过，都改成每类/每段文案只打一次（这几个以前会一次启动刷上千行，把 LSPosed 日志区淹掉）
- `registerForceHideIds` 改为「合并」而不是「覆盖」`cachedHideIds`，避免把文案路径登记下来的 id 冲掉
- 修掉 `build_local.sh` 的 `versionCode` 补丁：原来靠「扫 180000~210000 的唯一整数、取离 versionName 最近者」猜，会猜错到 194560 而 `versionCode` 纹丝不动；改为解析二进制 `AndroidManifest.xml` 按属性名精确定位（含本仓库 UTF-16 字符串池的 **u16 长度前缀**兼容）

## [CI] 自动打包 / 自动发布 - 2026-09-21

### 新增
- `.github/workflows/build.yml`：push 到 `main` 即自动构建模块 APK → 上传 workflow artifact → 维护 `{versionCode}-{versionName}` Release（不存在则建、存在则覆盖资产）→ 同步 [Xposed-Modules-Repo/com.eta.fanqie.enhance](https://github.com/Xposed-Modules-Repo/com.eta.fanqie.enhance) 发布仓库
- 仓库 secrets：`MODULE_KEYSTORE_BASE64`（官方签名密钥，产物可直接覆盖安装）、`RELEASE_REPO_TOKEN`（发布仓库写入）

### 修复
- **工作流此前每次都卡在「准备 android.jar」**：runner 从 `dl.google.com` 拿到的是非 zip 的错误页，`unzip` 直接失败、后面步骤全部跳过 —— 这就是 Release 一直停在旧版本的原因之一。改为优先用 runner 预装的 `android-34` SDK（零下载），下载兜底路径加 `unzip -t` 校验
- **没有签名密钥导致永远不发布**：`MODULE_KEYSTORE_BASE64` 未配置时工作流只能用临时密钥签名并跳过 Release。现已配置，`gh release create` 在 tag 已存在时会退回 `--verify-tag` 重试

## [v1.9.11 ~ v1.9.20] - 2026-09-21

### 适配
- **番茄畅听 `6.7.1.32`（versionCode `671`）实测通过**（上一适配版本 `6.7.1.16`）
  - 两版 `versionCode` 相同 ⇒ 混淆「名字表」未变（`gxi`/`bwf`/`gtr`/`f22.q` 等名字依然存在），但**资源 id 数值整体平移**：`PRE_HIDE_RES_IDS` 已按新包重新提取（`gxi`→`0x7f102989`、`a3c`→`0x7f1004c5`、`fp_`→`0x7f1022e9` 等）
  - 「我的」页换成了一组新 id：`bpz`→`br7`（VIP 促销卡）、`e33`→`e4q`（我的资产板块）、`ccv`→`ce3`/`ce4`（快捷入口栏 / 头部入口卡片）
  - 结论写进 README：**不能因为 versionCode 没变就认为不用适配**
- 新增 `module/build_local.sh`：**宿主机本地构建**（JDK + Gradle 缓存里的 `android.jar`/`apksig`/`bouncycastle` + `r8.jar`），替换 `classes.dex` 后用同一 keystore 重签 v1+v2，**不再依赖手机 root 与 Termux 工具链**

### 新增（拦截）
- **阅读页正文流「一站式购物卡」（v1.9.14）**：如「XX家具超市 + 反馈」，是字节 OneStop（Lynx）自绘，整棵子树无 resource-id、也不经过 `AdConfigManager` / `AdLynxHelper`，旧规则全部漏过。改为短路 `ReadFlowOneStopAdDisplayStrategy.a()` 与 `ReadFlowOneStopAdRequestStrategy.a()` → 广告在**请求之前**就被否掉，阅读器不再给广告行留占位（**连空白一起消失**）
- **章节末「看小视频免30分钟广告」入口行（v1.9.18）**：文案来自布局字符串资源、阅读器每次翻页都会重建，靠「文末 GONE 一下」拦不住。逆向定位到工厂 `f22.q.a()`/`b()`/`c()`（`AddShortcutLine` / `ButtonLine` / `BuyVipEntranceLine`），三者只被阅读页广告行 provider `r23.d.a` 调用且调用点均判空 → 让工厂返回 `null`，App 自行跳过「添加该行」，不报错也不留空白
- **首页「VIP 促销全屏浮层」（v1.9.19）**：H5/Lynx 经 JSBridge 调 `com.dragon.read.hybrid.bridge.modules.vip.a.showVipPromotionPopup()` 弹出整屏促销层，其 Dialog 类名 `a13.d0` 是纯混淆名、命中不了原有类名白名单 → 短路该 bridge 方法 + 对促销 Dialog `show()` 兜底
- **广告位总闸（v1.9.11）**：hook `AdConfigManager.checkAdAvailable(广告位, 类型)`，被动展示型广告位直接返回 false；并 hook `AdLynxHelper.checkIfRitAvailable` 覆盖 Lynx 场景键（含 `reader_lynx_video_ad`）
- **「我的」页四类入口（v1.9.20）**：我的消息 / 游戏中心（快捷入口栏 `ce3` 内的 `u2` 入口卡）、我的资产板块（`e4q`，含提现 / 金币余额 / 现金余额 / 剩余时长）、活动横幅（`ej2`，实测「中秋好礼限时购 · 一件立减15%>」）

### 修复
- **「我的」页头部入口「文本命中却不隐藏」**：这些入口都在页头 AppBar 内，`hideChain()` 开头的 `isAppBarLike` 整链放弃保护会直接 return（日志：`跳过隐藏(位于顶栏内): '游戏中心'`）。新增 `hideMineHeaderEntry()`：绕过顶栏保护，但只就近隐藏「可点击入口卡」，并加 25% 屏高护栏
- **避免「整块页头消失」回归**：「我的资产」不再走文本兜底（那条路会一路爬到页头包装容器 `e2n`，把头像 / 昵称 / 个人主页一起吞掉，页面顶部留大片空白），改为按精确资源 id `e4q` 隐藏
- **只藏子项会留下空槽**：`ce3`（入口栏）+ `ej2`（横幅）都藏掉后，`ce4` 卡片背景仍占 1008×156 → 改为整张 `ce4` GONE，高度随之收起
- **横幅是纯图片、文本规则抓不到**：`ej2` 内的「中秋好礼限时购」是画进图片里的字，节点上既无 text 也无 content-desc，只能按容器 id 屏蔽
- `XC_MethodHook.MethodHookParam` 补上 `method` 字段（Xposed stub 缺失，导致诊断代码无法编译）

### 文档
- README：适配版本表 / 历史表更新到 `6.7.1.32`；新增「🛠 构建」章节；功能列表与工作原理表补齐 v1.9.11~v1.9.20 的拦截项
- 新增 `RELEASE_NOTES_v1.9.20.md`


## [v1.9.5] - 2026-08-28

### 新增
- 屏蔽「借钱」「我的公益」入口（shouldHide 文本规则）
- 听歌页广告拦截增强：按资源 ID `a3c`/`fp_` 精确隐藏 MusicAdUnlockTimeView 和广告卡片
- **DialogFragment 广告弹窗拦截（重点）**：APK 逆向定位章节末「看小视频免30分钟广告」= `ReaderInspireDialogFragment`（DialogFragment，不走 `Dialog.show()`）；hook `androidx.fragment.app.DialogFragment.show()` + 4 个广告 Fragment `onCreateView` 返回 null
- **广告文本实时过滤**：hook `TextView.setText()`/`setContentDescription`，广告文本设置瞬间隐藏（覆盖模式切换重建，零扫描）
- **`View.setVisibility` 拦截**：已知广告 View 设 VISIBLE 时强制 GONE（防重建闪现）

### 改进（性能）
- **移除粗暴扫描**：删除全树 View 遍历探测（scanUnknownClickables/forceScanAdText），改为源码级 hook
- `hideAll()`/`OnGlobalLayout` 限频 1.2s，避免卡顿
- **短类名匹配误伤修复**：`"h"` 误伤阅读器渲染器 `com.dragon.reader.lib.drawlevel.view.h`（阅读页文字被隐藏），改全限定类名匹配

### 适配
- 番茄畅听 6.6.7.32 (versionCode 667)
- 版本号语义化 1.9.5 (versionCode 19500)

## [v1.9.10] - 2026-09-11

### 适配
- **番茄畅听 `6.7.1.16`（versionCode `671`）实测通过**：逐一核对模块用到的 16 个混淆类名 / 资源 id，全部仍存在于 6.7.1.16（含 `h80` / `bpz` / `e33` / `ccv` / `c1` / `e10` 等）
- 模块版本号 `1.9.10`（versionCode `191000`）
- 文档补充**适配版本历史**：`6.7.1.16 (671)` / `6.6.7.32 (667)` / `6.6.4.32 (664)` 三版适配记录，明确后两版为「此前已验证、当前不再维护」

### 修复
- **未登录时「我的」页头部整块消失**（下拉才短暂出现，上滑到「全部」一行就没了）
  - 根因：未登录头部文案命中 `shouldHide()` 中过宽的 `t.contains("领取") && t.length() <= 6` 规则，随后 `hideEntry → hideChain` 向上连藏 3 层父容器，把 `#h4z`（头像 + 昵称 + 登录按钮）和 `#e10`（整个头部 `LinearLayout`）一并 GONE
  - `#e10` 的类名是普通 `android.widget.LinearLayout`、不含 AppBar，`isProtectedContainer()` 的类名白名单拦不住它；真正受保护的 `#c1`（`CommonCustomAppBarLayout`）在更外层，等循环走到它时头部内容早已被隐藏
  - 修复：`hideChain()` 开头新增「整链放弃」判定 —— 用新增的 `isAppBarLike()` 沿 `start` 父链一路向上找 `AppBar`/`Toolbar`/`ActionBar`/`TabLayout`，只要命中就整条链放弃，一帧都不动

### 免登录（重要）
- **确认：去广告与入口隐藏完全不依赖登录账号**
  - 在完全未登录（清空 `prefix_private_acct_user_info_cache` MMKV）状态下实测：日志正常输出 `已patch userModel: isVip=true freeAd=true leftTime=999999999`；首页 / 我的页 / 听歌页的广告位、金币球、福利入口均正常隐藏
  - 说明：VIP 状态**可以**在未登录（游客态）下写入，但实际能否试听 VIP 内容仍由番茄**服务端**校验决定，模块不绕过服务端
  - README 新增「免登录说明」独立章节

### 文档
- README / SUMMARY / CHANGELOG 全面更新，突出**适配版本号 `6.7.1.16`（`671`）**
- 修正安装步骤：删除「必须先登录」的过时要求（顺序放宽为 装模块 → 启用作用域 → 强停重启）
- 修正生效验证方式：模块日志**不在 logcat**，改指 `/data/adb/lspd/log/verbose_*.log`（tag `VectorLegacyBridge`）

### ⚠️ 走过的弯路（记录备查，勿重犯）
- 第一版修复用的是「文案含『登录』就放过」的粗粒度白名单。结果「登录领取」既是「我的」页头部的账号入口、又是首页 / 我的页右侧那个浮动红包广告的文案，白名单把广告一起放过了（用户当场反馈「首页的登录领取广告又回来了」）。**结论：必须用结构判定（在不在顶栏里），不能用文案判定。**
- `isAppBarLike()` 故意**不复用** `isProtectedContainer()`：后者把 `"TopView"` 也算受保护，而 `BookMallTopView`（首页搜索栏那一行）类名里含 `TopView`、首页广告位就装在它里面，复用会把首页广告一起放过。

## [v1.9.6 ~ v1.9.9] - 2026-09-10

### 新增
- **贴片广告视觉拦截（v1.9.9）**：听歌页随机出现的「贴片广告」由字节 Lynx（`com.ss.android.mannor`）模板渲染，装在 `MusicPatchAdContainer` 内、无固定资源 id。改为视觉层面拦截：hook 容器构造 + `View.setVisibility`，只置 `GONE`、绝不 `removeView`（`ViewStub` 只能 inflate 一次，remove 会抛异常）
- 源码级拦截解锁时长倒计时：`AdUnlockTimeDialogManager.realShowDialog` 等弹窗入口直接短路；`MusicAdUnlockTimeView`/`AdUnlockTimeFloatingView` 构造即 GONE（听歌页倒计时条 / 悬浮条）
- 右上角金币/领取/免费入口（阅读页「200金币」等）：`hideTopRightWidget` 向上找到含底色的 widget 容器整体 GONE；`scanTopRight` 放宽 TextView 候选
- BLOCKED 新增 `EcCenterActivity`、`adfm.unlocktime.` 前缀；Dialog 文本规则增加「广告」「跳过」
- `hookShortcutCleaner`/`removeAdShortcuts` 桌面快捷方式清理（自 v19 保留）
- **`View.setVisibility` 拦截**：已知广告 View 设 VISIBLE 时强制 GONE（防重建闪现）

### 修复
- **顶部菜单标签误伤（v19 老问题）**：`hideAdCard` 曾把 AppBarLayout（含标签栏）整体 INVISIBLE。v21 加 `isProtectedContainer`（AppBar/TopView/TabLayout/主导航/RadioButton≥2）；v23 升级 `protectedWithin`（候选 3 层内含受保护容器也拒绝）；v24 广告卡候选必须 widget 级（宽度<60%屏宽）——「全天畅听」banner 只藏 142x113 药丸，顶栏无损
- 隐藏动作加 visibility 去重，消除同目标每 300ms 重复日志（1040→1 条）
- 本地构建链修复：stub 补 `XposedBridge.hookAllMethods`/`hookAllConstructors`；`assets/xposed_init` 打包位置修正

### 已知问题
- 设备 PMIC 看门狗脏重启后 PM 状态可能损坏：第三方 App 解析失效/无法启动，需 `install -r` base.apk 重建 resolver；此时 Vector 守护进程可能整个开机周期不注入模块，需 PM 恢复后强停重启目标 App
- 首页搜索栏右侧「全天畅听」胶囊在冷启动首帧仍可能出现极短闪现（构造期已 GONE，疑为 Lynx 广告层叠加渲染，持续跟进）

## [v19.2] - 2026-08-24

### 新增
- 隐藏阅读页右上角「700金币」自绘小面板：该入口为 polaris 阅读器框架自绘（无 text/desc），按 viewId `h80` + 位置校验（顶部18% + 右半屏）精确隐藏，翻页重建自动压住

### 修复
- 「金币」规则不再排除带数字文本（命中「2500金币待领取」等真实文案）

## [v19.1] - 2026-08-24

### 新增
- 章节页「看小视频免30分钟广告」提示链接隐藏（含"广告"+"免/看"规则）
- 浅隐藏策略 `hideShallow()`：金币/免广告入口只藏自身+小父容器，父容器过宽（≥60%屏宽）时只藏自身，防止误伤顶栏

## [v19.0] - 2026-08-22

### 性能
- 悬浮金币球隐藏速度从 ~60s 提升到 ~1s：
  - 首轮扫描 200→120ms
  - 自续轮询：前30s每300ms，之后降频1.5s（WeakReference+isFinishing 自动停止）
  - OnGlobalLayout 限频 300→120ms
  - 扫描深度 28→40 层
- 新增 `scanAllWindows()`：反射 WindowManagerGlobal.mViews 遍历进程内所有窗口根 View，覆盖独立悬浮窗

## [v18.x] - 2026-08-21~24

### v18.2
- 修复触底隐藏误伤底部导航栏：新增 `isNavBar()` 文本级保护（容器同时含≥2个底部tab文本则绝不隐藏）；商城/领现金 tab 一律只藏自身

### v18.1
- 日志去噪：只在真正隐藏时打印
- 直播 tab 只藏单个 TabView 不伤整栏

### v18.0
- OnGlobalLayoutListener 持续压制：下拉刷新/切页重新渲染的面板一出现即再隐藏
- 福利/立即领取触底3层隐藏（整块面板消失不留空壳）

## [v17] - 2026-08-21

### 修复
- **重大**：修复 v16 中 `onCreate()` 无参签名错误导致 hookActivityBlocker 整段注册失败（NoSuchMethodError 被吞、全部功能失效），改为正确的 `onCreate(Bundle)`

## [v16] - 2026-08-21

### 性能
- patchVip 提前至 Activity.onCreate 即试；重试节奏 400ms×10

## [v15] - 2026-08-20

### 新增
- 弹窗内容匹配：签到弹窗 / 听歌领金币 / 领取+金币 类弹窗自动 dismiss（不依赖类名）

## [v14 及更早]

- 会员破解（AcctManager.INSTANCE 反射链，getDeclaredField+setAccessible 解决 INSTANCE 非 public 问题）
- 底部导航 商城/领现金 tab 隐藏
- 我的页入口批量隐藏（资产/金币余额/现金余额/福利/购物车/优惠券/商城）
- 广告页面拦截（BLOCKED 前缀表 finish()）
- luckycat/更新/广告类弹窗拦截
