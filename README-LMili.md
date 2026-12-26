# NoteBlockAPI — LMili 适配版

上游：koca2000/NoteBlockAPI（commit 75b19d0，2026-03-25），LGPL-3.0，
LICENSE 与署名保留原样。本目录是 LMili 适配副本，未推送。

## 改了什么

- 新增调度适配层 `com.xxmicloxx.NoteBlockAPI.lmili.scheduler`
  （源自 LMili-Plugin-Template universal 抽象，另加 `runAsyncRepeating`）：
  运行时探测 LMili → Folia → Paper → Bukkit；LMili 上全部走统一调度
  `Mili.scheduler()`，禁止自建线程；Folia 走区域调度器，Bukkit/Paper 走
  BukkitScheduler。入口 `NoteBlockAPI.scheduler()`。
- 全部 BukkitScheduler 调用改走适配层：
  - 启动后 1 tick 的监听器统计：global 延迟。
  - 每日更新检查（网络请求）：async 周期，onDisable 取消。
  - 公开 API `doSync/doAsync` 签名不变，内部改为 global / async；
    SongPlayer 的播放循环（async）与事件派发、逐 tick 播音（doSync）
    因此自动走统一调度。废弃的 `NoteBlockPlayerMain.doSync/doAsync`
    改为委托主类。
  - onDisable 删除 BukkitScheduler `cancelTasks` 与 worker 线程 interrupt
    （Folia/LMili 无此概念）；播放循环本来就轮询 `isDisabling()` 自行退出。
- `src/main/resources/lmili.json`：id `xxmicloxx.noteblockapi`、
  type `plugin`、trust `LOCAL`、mainClass
  `com.xxmicloxx.NoteBlockAPI.NoteBlockAPI`（通用插件声明主类供 LMili 检查）。
- `plugin.yml` 加 `folia-supported: true` 与 `mili-supported: true`。
- `pom.xml`：Java 8 → 17（适配层需要 switch 表达式，LMili/Folia 本来
  就要求现代 JDK）；加 provided 依赖 paper-api 1.20.4（Folia 调度类型）
  与 lmili-api 26.2-R0.3。

## 已知限制

- `doSync` 是 global 语义：一首歌同时给多个玩家播音并派发事件，无法
  拆到单个 entity/region。LMili 上它跑在统一调度（非区域 tick 线程），
  监听 doSync 事件的插件不能假设自己在区域线程上；`playTick` 里对
  玩家的播音调用沿用上游做法，未做 per-player entity 调度拆分。
- 播放循环是 async 任务里 `Thread.sleep` 的长循环（上游设计），在 LMili
  上会长期占一个统一调度 worker；每首正在播放的歌一个。
- bStats（Metrics）内部自带线程/定时器，属第三方库行为，未改。

## 构建

JDK 25 + Maven：`mvn -DskipTests package`（或 `./mvnw`）。
验证记录（2026-12-26）：本机 Maven 经代理拉 Central 挂死，改用 javac
整树验证：63 个源文件对 paper-api 1.20.4 + lmili-api 26.2-R0.3 +
bstats 3.0.0 `--release 17` 编译通过（仅上游原有 deprecation 警告）。
