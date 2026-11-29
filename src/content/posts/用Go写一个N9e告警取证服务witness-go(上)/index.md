---
title: 用Go写一个N9e告警取证服务witness-go(上)
published: 2026-11-29
pinned: false
description: 告警到达时，现场早已错过 17 秒？witness-go 上篇：旁路持续留痕 + 事件触发切窗 + 严格离线回放的告警取证服务设计——Target/RunID 身份分离、三类时间与四类缺口、跨层采样与 DeltaTracker 防负增量、前后窗 Task 与 Coordinator 去重、单 Owner 零锁并发壳。
tags: [Go, SRE, Nightingale, 监控]
category: 技术
licenseName: "CC BY 4.0"
author: imicola
draft: false
date: 2026-11-29
pubDate: 2026-11-29
image: "./cover.jpg"
aiLevel: 1
---

*witness-go* 是一个由 Go 语言编写的、旨在解决值班过程中「现场延迟」问题的持续性记录服务。本文基于我自己的这个项目，把开发过程中沉淀的项目笔记整理成上下两篇：这是上篇，讲清楚它是什么、解决什么问题，以及身份分离、三类时间、跨层采样、前后窗结构与单 Owner 并发这些设计内功；下篇到时候再投。

::github{repo="imicola/witness-go"}

## 我们在解决什么

在生产服务排障中，有一个经常存在的观察延迟问题：

1. `13:40:15` 容器 CPU 配额收紧，请求瞬间开始积压变慢
2. Blackbox Exporter 按周期探测、Prometheus 按 `scrape_interval` 抓取、Nightingale 按 `eval=10s` 与 `for=10s` 持续评估
3. `13:40:32` 告警 webhook 终于打到接收端——已经比真正出事晚了 17 秒

如果我们在收到告警的一刻才登录机器开始排查，那么我们就会丢掉出事前的「正常基线 → 出事一刻」的对照证据；又或者这是一场短尖峰事故，此时已经恢复而现场一片平静。

因此 *witness-go* 的核心思路是**旁路持续留痕 + 事件触发切窗 + 严格离线回放**：

- 平时只在极薄的旁路循环中持续采集样本，并将最近一段有限时间内的跨层样本滚存在内存环形缓冲（`Ring`）里
- 告警到达那一刻，立刻把环形缓冲里的**前窗历史**冻结拷贝出来，然后继续接收一段**后窗增量**，拼出完整的 `[ReceivedAt - Pre, ReceivedAt + Post]` 现场
- 窗口到期后，按严格身份与缺口规则结算并原子落盘为自描述 JSON 工件，供离线重读校验与跨层排障复用

## 架构全貌

```mermaid
flowchart TD
    subgraph Sources["外部异步输入（各自独立节奏）"]
        Linux["Linux 内核文件<br/>cpu.max / cpu.stat<br/>/proc/pressure/cpu"]
        N9E["Nightingale notify-receiver<br/>GET /events?since_seq=..."]
    end

    subgraph ReaderG["事件读取协程（唯一后台 goroutine）"]
        Notify["internal/notify<br/>ReceiverSource.Next<br/>TranslateRecord"]
    end

    subgraph OwnerG["单 Owner 协程（Runner.Run 主 select 循环，全程无锁）"]
        Sampler["internal/collector<br/>LinuxSampler + DeltaTracker"]
        Coord["internal/pipeline<br/>Coordinator<br/>(active + bounded FIFO seen)"]
        Ring["internal/pipeline<br/>Ring (有界环形缓冲)"]
        Task["internal/pipeline<br/>Task (前窗冻结 + 后窗增量)"]
        Window["internal/window<br/>Select (纯函数选窗与缺口计算)"]
    end

    subgraph Storage["持久化与离线核验"]
        Exp["internal/exporter<br/>FileExporter.Write (原子写)<br/>Read / Summarize (严格重读)"]
        Disk[("export.json<br/>(schema_version + provenance)")]
        Replay["internal/replay<br/>Judge (独立探测假恢复判定)"]
    end

    N9E -->|HTTP 增量轮询| Notify
    Notify -->|evCh 阻塞交接| Coord
    Linux -->|定时 Tick 触发读取| Sampler
    Sampler -->|OnSample| Coord
    Coord -->|Append 深拷贝| Ring
    Coord -->|OnEvent: Start 快照| Task
    Ring -.->|Snapshot 独立拷贝| Task
    Coord -->|OnSample: Offer 增量| Task
    Coord -->|Tick 到期: Finish| Task
    Task -->|委托纯规则| Window
    Coord -->|Write| Exp
    Exp -->|同目录 tmp + Close + Rename| Disk
    Disk -->|cmd/scene -mode replay| Exp
    Exp -.->|校验复算| Window
```

### 源码模块与分工

| 模块 | 角色 | 职责 |
| --- | --- | --- |
| `internal/scene` | 定义 | 统一值语义契约：定义身份、样本、事件、窗口、缺口与导出工件，提供深拷贝边界 |
| `internal/collector` | 读取 | 跨层读取 Linux cgroup v2 与宿主 PSI，并在同 `RunID` 下安全求差、防下溢与重启重置 |
| `internal/notify` | 接收 n9e 通知 | 增量游标轮询 Nightingale `notify-receiver`，过滤恢复通知、绑定 `RunID`、生成周期去重键 |
| `internal/window` | 生成窗口 | 纯函数选窗裁决：点样本闭区间筛选、同身份过滤、重复时间戳拦截与四类缺口计算 |
| `internal/pipeline` | 状态机与并发壳 | 在线状态机与并发壳：有界暂存、前后窗任务隔离、同进程去重、单 owner 汇流与退出屏障 |
| `internal/exporter` | 落盘 | 同目录原子落盘（绝不留半成品）与严格离线重读（复算 `window.Select` 防手改与静默过滤） |
| `internal/replay` | 恢复判定 | 独立恢复判定面：核对 `up` 与 `probe_success` 的同目标同轮新鲜度，拦截停探测器假恢复 |
| `cmd/scene` | 入口 | 最薄装配入口：离线 `inspect`/`select`/`export`/`replay` 与在线 `run`（含 `observingExporter` 首导出停机钩子） |

## 身份分离：Target 与 RunID

在时序诊断系统里，最隐蔽的错误几乎都来自两个混淆：**把「服务名」当成「计数器实例」**，以及**把「告警到达时间」当成「故障开始时间」**。

在 `internal/scene/types.go` 中，所有的样本与事件都不是单个的字符串，而是一个包含 Target 与 RunID 的二元组：

```go
type Identity struct {
    Target string `json:"target"` // 逻辑监控目标，如 http://test-http:8080/healthz
    RunID  string `json:"run_id"`  // 具体运行实例身份证，如 f35df5680576:pid-113368
}
```

拆解成两个字段：

- `Target` 表达业务的身份：Blackbox 探测谁、n9e 规则警告谁，都是从 `Target` 出发
- `RunID` 表达内核计数器的单次生命周期，表示一个容器是否处于同一个生命周期中

关键的要点是 `RunID`：如果不区分 `RunID`、只看实例对象名称，就有可能掉进两个坑里：

- 其一是**窗口混算假连续**：`run-1` 在 0s 和 20s 上采样，中间 10s 重启了运行实例变成 `run-2`。如果只看 Target，这三份采样点都是合法的，但其不构成正确的运行逻辑，掩盖了真正的重采样断层
- 其二是**跨实例伪正增量**：设想一个场景，容器重启后需求激增，在下一个采样窗口到来之前，累计量就从 0 涨过了原来 `run-1` 的水平。此时分析得出的是一条「正常」的采样曲线，但它隐藏了容器重启与需求飙升的细节，是一个假正增量

## 三类时间

一条告警链路里至少存在三个语义不同的时刻，把它们混为一谈，就会得出错误的因果结论。

### 故障真正起点

- 无直接字段（需从前窗样本反推）：服务开始受限或延迟开始抬升的物理时刻
- 通知载荷里**不可能**精确告诉你故障起点，只能靠提前足够长的前窗把第一跳录下来

### 告警来源时间

- `Event.SourceTime` → 来自 payload 的 `trigger_time`：告警引擎判定规则触发的秒级时间戳
- 经过了探测周期 + 抓取周期 + `for=10s` 持续期，它不是故障起点，只作为溯源参考保留

### 通知到达时间

- `Event.ReceivedAt` →（优先 `received_at_utc`，回退 `received_at_ms` / 注入时钟）：本机接收端实际收到告警的时刻（如 `13:40:32.075`）
- **窗口锚点**：`Coordinator.OnEvent` 明确以 `[ReceivedAt - Pre, ReceivedAt + Post]` 切窗，因为只有到达时刻是本机可控的因果分界点

## 四类缺口语义

在 `internal/window/select.go` 中，记录的是点样本闭区间 `[Start, End]`；为了不将「没采集到数据」当作「无事发生」，需要诚实记录四类缺口并显式输出 `Gaps`：

| 缺口 | 判定与典型成因 |
| --- | --- |
| `no_samples` | 窗口内没有任何匹配 `(Target, RunID)` 的样本 |
| `leading` | `Requested.Start < First`——例如进程启动不久就收到告警，前窗开头还缺几秒 |
| `trailing` | `Last < Requested.End`——例如按 1 秒采样，`End` 落在两拍之间，或后窗期间容器重启导致新样本被 `RunID` 过滤 |
| `internal` | 相邻两拍间隔严格大于 `MaxGap`（`curr.Sub(prev) > requested.MaxGap`）——说明中间采集中断或混入了已过滤的其他 `RunID` 样本 |

## 跨层采样：最小证据三角

在 Linux 容器延迟排障中，容器限流、宿主核争用和下游慢，在业务侧看起来都是「接口 P99 飙升」，所以 `internal/collector/linux_cpu.go` 每次 *Sample* 同时读取三份文件，尽可能全面地构成一个最小跨层证据三角：

| 内核文件 | 作用域 | 解析字段 | 回答什么问题 |
| --- | --- | --- | --- |
| `<cgroup>/cpu.max` | 单容器 | `quota_us`、`period_us`、`quota_unlimited` | 容器被设了多少 CPU 上限？例如 `10000 100000` = 0.1 核，`max 100000` = 不限配额 |
| `<cgroup>/cpu.stat` | 单容器 | `usage_usec`、`nr_throttled`、`throttled_usec`（均是启动以来的单调累计值） | 过去一拍内，容器实际烧了多少 CPU？被 CFS 配额掐断了几次、所有线程累计干等了多少微秒？ |
| `/proc/pressure/cpu` | 宿主机根层 | `some avg10/60/300 total`、`full avg10/60/300 total` | 整个宿主机视角下，有多少比例的时间存在任务就绪却拿不到 CPU（`some`）或所有非空闲任务都在等 CPU（`full`）？ |

解析这些文件有一个共同的铁律：**不能静默补零**。

- 在 *PhaseCPUMax* 中，拒绝非正周期、0 配额、多余字段
- 在 *PhaseCPUStat* 中，用 *seen map* 校验必须的键是否都出现过，同时拒绝重复键
- 在 *PhaseCPUPSI* 中，拒绝 `NaN`/`Inf`/负数/缺 `some` 行

## DeltaTracker 四态状态机

`cpu.stat` 给的是累计值，能反映当前 1 秒状态的是一拍与上一拍的差值。但 Go 中 `UsageUS` 是 `uint64`，一旦容器重启或内核时钟异常导致新值小于旧值，直接相减就会发生无符号整数下溢；可如果直接写 `if cur < prev { delta = 0 }`，又违反了「不擅自造 0」的铁律。

因此 `DeltaTracker.Observe` 把每一拍严格归入四个互斥分支，并用 `DeltaValid` + `DeltaReason` 显式标注：

```mermaid
stateDiagram-v2
    [*] --> Initial: Target 首次出现<br/>DeltaValid=false<br/>reason="initial"
    Initial --> Valid: 同 RunID 且时间不倒退<br/>且三项计数均 >= 上一拍<br/>DeltaValid=true
    Valid --> Valid: 正常单调非减求差<br/>更新基线
    Valid --> RunChanged: prev.runID != id.RunID<br/>绝不跨 RunID 相减!<br/>重设基线, DeltaValid=false<br/>reason="run_changed"
    Valid --> CounterReset: 同 RunID 但 at < prev.at<br/>或任一计数 < 上一拍<br/>防下溢/防伪造零!<br/>重设基线, DeltaValid=false<br/>reason="counter_reset"
    RunChanged --> Valid: 下一拍起按新基线恢复求差
    CounterReset --> Valid: 下一拍起按新基线恢复求差
```

> [!WARNING]
> 注意两个要点：
> - `RunChanged` **必须先于**单调性比较判断：新容器的累计值完全可能碰巧比旧容器还大，如果不先比 `RunID`，就会算出「看似正数实则跨实例」的假增量
> - 只要三项累计计数（`UsageUS`、`ThrottledUS`、`NrThrottled`）中有**任意一项**回退，或时间戳 `at.Before(prev.at)` 倒退，整拍增量都不可信，必须整体标记 `DeltaValid = false` 并以当前拍重建基线

## 前后窗结构：Task 的独立副本

当告警到达的时候，我们不是直接把 `Ring` 中的引用交给事件任务，而是启动一个 *Task*，包含一个前导窗口 + 后续窗口。因此在 `internal/pipeline` 中，「滚动缓存」和「单次取证任务」的所有权被彻底剥离：

- **`Ring`** 只管滚存最近 N 拍：`Append` 写入时调用 `s.Clone()` 断开外部指针；`Snapshot` 按逻辑写入顺序返回全新深拷贝切片，不暴露内部 `slots` 数组
- **`Task`** 的三个逻辑链条由三个函数构成：
  - `Start(buf, event, requested, maxSamples)`——在告警到达瞬间执行：调用 `buf.Snapshot()` 取出历史，通过 `window.Select` 过滤出已落窗的前窗样本并**留在 `Task.samples` 中冻结**
  - `Offer(s scene.Sample)`——此后每来一拍新样本，外部同时送给 `Ring.Append` 和 `Task.Offer`；`Task.Offer` 只增量接收属于同一身份且落在 `[Start, End]` 的样本，超过 `maxSamples` 则进入永久失败态 `ErrCapacity`
  - `Finish(now time.Time)`——到达截止时间后，先投递 `End` 时刻的样本，再调用 `Finish(now)`；`Task.Finish` 再次调用 `window.Select`，产出最终带完整缺口语义的 `Selection`

再加上**失败态粘滞、未到期可重试**的语义：*Task* 一旦因非法样本或超容量写入 `t.failure`，后续所有 `Offer`/`Finish` 都原样返回同一个错误实例 `t.failure`；但若只是 `now < End`，`Finish` 返回 `ErrNotReady` 且不置失败，允许后续继续收样并再次 `Finish`。

## Coordinator 的去重

告警网关 *n9e* 对同一个故障会周期性重发提醒（`notify_cur_number = 1, 2, 3...`），同时网络抖动也可能导致重复投递，所以 `Coordinator` 需要在 `OnEvent` / `OnSample` / `Tick` 三条入口上维护清晰的生命周期状态机。

**两层去重拦截**：

- 第一层：正在收集后窗的活动任务 `c.active != nil && c.active.event.Key == event.Key` → 返回 `DecisionDuplicate`
- 第二层：同进程有界 FIFO 表 `c.HasSeen(event.Key)`（满 `MaxSeenKeys` 淘汰最老键，防内存无限增长）→ 返回 `DecisionDuplicate`

这个去重的核心机制是 `markSeen`：它维护一个「已经成功落盘导出过」的 map，KV 是 `Event.Key` 和一份记录。

> [!IMPORTANT]
> 为什么不能在失败的时候调用 `markSeen`？`markSeen` 本身是正常逻辑下处理去重的函数，如果在失败的时候调用，这次失败就会被当成「已处理」剔除，导致遗漏失败的取证。

于是生命周期收敛为三条规则：

- `Start` 失败：`c.active` 保持 `nil`，不 `markSeen`
- `Offer` 失败：立刻将 `c.active = nil` 清场，防止永久卡死在 `DecisionBusy`，且绝不 `markSeen`
- 只有 `Write` 返回 `nil` 时才调用 `c.markSeen(ev.Key)`

## !?零锁?!

在 *witness-go* 中，`DeltaTracker`、`Ring`、`Task`、`Coordinator` 全都保存着可变内存状态（map、slice、指针），但翻遍它们的源码，找不到一把 `sync.Mutex`。

原因在于对 `internal/pipeline/runner.go` 施加的架构约束——**单 Owner 串行汇流**：

```mermaid
sequenceDiagram
    participant ES as EventSource (HTTP 轮询)
    participant RG as 事件读取协程 (唯一后台 goroutine)
    participant OW as Owner 协程 (Runner.Run 主 select)
    participant SP as LinuxSampler (DeltaTracker)
    participant CD as Coordinator (Ring + Task + Exp)

    par 后台阻塞拉取告警
        loop 直到 EOF / 致命错 / runCtx 取消
            RG->>ES: Next(runCtx)
            ES-->>RG: scene.Event
            RG->>OW: select { evCh <- ev | <-runCtx.Done() }
        end
    and 主循环单协程串行驱动（全程无锁）
        alt 收到告警事件
            OW->>CD: OnEvent(runCtx, ev)
        else 定时 Tick 到达
            OW->>SP: Sample(runCtx)
            alt 采样成功
                OW->>CD: OnSample(runCtx, sample)
                OW->>CD: Tick(runCtx, sample.At)
            else 采样失败 (瞬时错误)
                OW->>CD: Tick(runCtx, tickNow)
            end
        else ctx 取消或 evErrCh 收到致命错
            OW->>RG: defer cancel()
            RG-->>OW: close(evCh) & close(readerDone)
            Note over OW: <-readerDone 退出屏障通过后 Run 才返回
        end
    end
```

只有 `Runner.Run` 所在的 **Owner 协程**有权触碰 `Sampler` 和 `Coordinator`；唯一需要阻塞等待外部 HTTP 响应的 `EventSource.Next` 被隔离到后台读取协程，通过无缓冲通道 `evCh` 把只读值 `scene.Event` 移交给 Owner 协程。

## 代价

这套写法的优点在于核心部件不用引入复杂的锁与同步机制，非常直观，但与此同时在性能与瓶颈上也有代价：

- **瓶颈在哪里？** `Coordinator.Tick` 内部是同步调用 `Exporter.Write` 的。如果线上磁盘 I/O 卡顿（比如落盘花了 3 秒），整个 Owner 协程就会被卡住 3 秒——既无法按时 `Sample`（制造新的 `internal` 缺口），也无法及时从 `evCh` 接收新告警，甚至延迟对 `ctx.Done()` 的响应。所以这套流程在不处于高压环境与多实例高吞吐的环境下有优势
- **如何演进？** 当前单机单实例 1 秒 1 拍、写盘几十 KB 属于毫秒级开销，单 Owner 最简单可靠；若后续面临慢存储或多实例高吞吐，应把 `Selection`（已经是不可变深拷贝值）投递到有界异步导出队列，由独立 writer 协程写盘，并通过结果通道把「写盘成功/失败」回调给 Owner 协程，从而保持 `markSeen` 仍只在成功落盘后生效

---

witness-go 的设计内功就写到这里，下篇到时候再投。
