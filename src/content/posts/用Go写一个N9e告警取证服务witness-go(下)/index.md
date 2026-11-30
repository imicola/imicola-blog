---
title: 用Go写一个N9e告警取证服务witness-go(下)
published: 2026-11-30
pinned: false
description: 证据链的最后一公里。witness-go 下篇：notify.TranslateRecord 过滤恢复通知、绑定 Target+RunID 与 hash:first_trigger_time 去重键；FileExporter 同目录 CreateTemp→Close→Rename 原子落盘绝不留半成品；exporter.Read 复算 window.Select 拦截篡改工件；replay.Judge 用 up+probe 双样本新鲜度拦截停探测器假恢复；外加宿主 PSI 汇总子容器限流的实验发现与一套面试表达。
tags: [Go, SRE, Nightingale, 监控]
category: 技术
licenseName: "CC BY 4.0"
author: imicola
draft: false
date: 2026-11-30
pubDate: 2026-11-30
image: "./cover.jpg"
aiLevel: 1
---

这是 [用Go写一个N9e告警取证服务witness-go(上)](https://blog.imicola.com/posts/用Go写一个N9e告警取证服务witness-go(上)/) 的下篇。上篇讲完了这套服务的设计内功：Target/RunID 身份分离、三类时间与四类缺口、跨层采样与 DeltaTracker 防负增量、前后窗 Task 与 Coordinator 去重、单 Owner 零锁并发壳；本篇收尾剩下的工程外功——`notify` 如何从 Webhook 噪声里翻译出干净事件、`exporter` 如何原子落盘并严格重读、`replay` 如何拦截假恢复，最后聊聊实验里的一个意外发现，以及怎么把这个项目讲给面试官听。

::github{repo="imicola/witness-go"}

## notify.TranslateRecord：从 Webhook 噪声里翻译事件

`internal/notify` 的 `TranslateRecord` 负责把一条来自 Nightingale `notify-receiver` 的原始告警记录，翻译成 *witness-go* 内部的 `scene.Event`。真实的监控系统里 Webhook 充满噪声，所以翻译这一步同时承担了过滤、绑定与去重键生成三件事。

### 过滤恢复通知

`is_recovered == true` 时返回 `(zero, false, nil)` 静默跳过——恢复通知不是新故障，绝不能触发一次新的现场抓取。

### 逻辑目标绑定运行身份

`ExtractLogicalTarget` 优先读 `tags_map["instance"]`，为空才回退 `target_ident`；拿到逻辑目标后再交给 `resolve(ctx, logicalTarget)` 映射成当下的 `scene.Identity{Target, RunID}`：

- 非本机监控的目标返回 `matched=false` 跳过
- 命中本机却解析出空身份则直接报错，拒绝放行半残身份

### 去重键：hash + first_trigger_time

对单次故障周期，去重键这样生成：

```go
episodeTS := rec.Payload.FirstTriggerTime
if episodeTS <= 0 {
    episodeTS = rec.Payload.TriggerTime
}
key := fmt.Sprintf("%s:%d", hash, episodeTS)
```

这个复合键的两半都不可省略：

- **为什么不用 `seq`（接收序号）？** 同一次故障每隔 1 分钟重发提醒时，`seq` 与 `notify_cur_number` 都会变，拿它做键会导致同一次故障被反复重复导出
- **为什么不能只用裸 `hash`（规则 + 标签指纹）？** 同一条规则 10 分钟后再次触发新一轮故障时，`hash` 完全相同，只用裸 `hash` 会让新一轮真实故障被 `Coordinator.seen` 当成重复通知直接吞掉

> [!WARNING]
> 容器重启边界：如果告警到达前后容器重启、换了新 `RunID`，`Event.Identity` 绑定的是告警到达那一刻解析出的 `RunID`。`window.Select` 只保留该 `RunID` 的样本，新旧实例的另一半样本会被过滤，导出文件里会诚实地表现为 `leading` 或 `trailing` 缺口——绝不会把两个容器混在一起。

## FileExporter.Write：绝不留半成品

取证工件是拿来当证据用的。如果直接往目标路径 `e.Path` 写 JSON，那么写到一半进程被 `SIGKILL`、磁盘写满或 `ctx` 被取消，目标文件里就会留下一份半截损坏的 JSON——甚至把原本完好的旧文件也一起覆盖毁掉。损坏的证据比没有证据更糟：它会把错误的结论带进离线回放。

所以 `internal/exporter/export.go` 实现了标准的 POSIX 原子替换链条：

```go
dir := filepath.Dir(e.Path)
tmp, err := os.CreateTemp(dir, "export-*.json") // 1. 必须在目标同目录（同一文件系统），保证 Rename 是原子元数据操作而非跨盘拷贝
...
keep := false
defer func() {
    if !keep {
        tmp.Close()
        os.Remove(tmpPath)                      // 2. 任何中途失败自动清理临时文件，目标文件毫发无损
    }
}()
if err := enc.Encode(...); err != nil { return err }
if err := tmp.Close(); err != nil { return err } // 3. 必须显式检查 Close 错误（底层内核缓冲刷出失败常在 Close 时才暴露）
if err := os.Rename(tmpPath, e.Path); err != nil { return err } // 4. 原子替换目标目录项
keep = true
```

| 环节 | 为什么非这样不可 |
| --- | --- |
| 同目录 `CreateTemp` | `os.Rename` 只在同一文件系统内才是原子的目录项替换；跨盘会退化成「拷贝 + 删除」，中途死掉照样留半成品 |
| `defer` + `keep` 标志 | 编码、关临时文件的任何一步失败都自动清理临时文件，目标路径毫发无损 |
| 显式检查 `Close` 错误 | 内核缓冲刷盘失败常在 `Close` 时才暴露，漏检等于漏掉一半的写入错误 |
| 最后一步才 `Rename` | 目录项替换是原子的：读者要么看到完整的旧文件，要么看到完整的新文件 |

于是哪怕进程在 `tmp.Close()` 之后、`os.Rename` 之前遭到 `SIGKILL`（`defer` 来不及跑），磁盘上最多残留一个 `export-*.json` 临时文件，而目标路径 `e.Path` 要么还是完整的旧文件，要么不存在——**任何时刻磁盘上都不会出现半成品**。

## exporter.Read：不信任任何来路不明的工件

落盘只是闭环的一半。导出的 JSON 文件离线后可能会被手工查看、加工甚至损坏，所以 `exporter.Read` 需要防范「把一份被人改错或损坏的导出文件当成真实证据」——四道关卡，一道比一道狠：

1. `dec.DisallowUnknownFields()`：字段拼错或混入未知结构，立即报错
2. 二次 `dec.Decode(&extra) != io.EOF`：拒绝文件末尾拼接多份 JSON 文档
3. **调用 `window.Select` 之前先验 `isSorted`**（严格递增 `samples[i].At.After(samples[i-1].At)`）：因为 `window.Select` 内部会自动排序，不先查 `isSorted`，一份样本乱序的损坏文件就会被静默排好序蒙混过关
4. **以 `window.Select` 的规范输出为真值**，逐项比对 `sameSampleSeq`、`sameTime(First/Last)`、`sameGaps`

第四关是精髓：复算一次选窗、拿复算结果对账，一步同时拦截两类致命篡改：

- **混入错误 `RunID` 或窗外样本**：`window.Select` 会静默过滤它们，于是复算出的 `want.Samples` 比文件里声明的短，立刻被 `sameSampleSeq` 抓现行
- **样本没动但手工删改了 `Gaps`**：比如把 `internal` 缺口谎报成无缺口或 `leading`，复算出的缺口序列与文件记载对不上，`sameGaps` 当场揭穿

## replay.Judge：恢复为什么分真假

上篇的模块分工表里还留着一个独立模块 `internal/replay`，它回答一个容易被忽略的问题：**通知说「已恢复」，就真的恢复了吗？**

考虑这样一场假恢复：

1. 业务本来挂了（`probe_success = 0`），告警正在触发
2. 这时 **Blackbox 探测器自己**停机了（`up = 0` 或无新样本），查询结果变空
3. 如果告警规则恰好配成「查不到样本就视为恢复」，值班人就会收到一条虚假的「已恢复」通知——故障还在烧，现场却被宣布结束

```mermaid
sequenceDiagram
    participant Biz as 业务容器
    participant BB as Blackbox 探测器
    participant Prom as Prometheus
    participant N9E as Nightingale
    participant OC as 值班人

    Note over Biz: 真实故障持续中
    Biz->>BB: /healthz 失败
    BB->>Prom: probe_success = 0
    Prom->>N9E: 规则触发，告警通知
    Note over BB: 探测器自己停机
    BB--xProm: up = 0 / 无新样本
    Note over Prom: 对该目标的查询结果变空
    N9E->>OC: 「查不到样本 = 已恢复」虚假恢复通知
```

所以在 `internal/replay/replay.go` 中，`Judge(target, evaluatedAt, maxAge, up, probe)` 的裁决全程只认证据、不认通知：

- **双样本齐全**：`up == nil || probe == nil` → `insufficient evidence`，证据不够就不下结论
- **同目标 + 新鲜度**：目标不匹配，或 `age = evaluatedAt.Sub(up.ScrapedAt)` 超过 `maxAge` 或为负数 → `insufficient evidence`
- **探测器存活是前提**：只有 `up.Value == 1`（探测器自身确认存活）时，才允许把 `probe.Value == 0` 判为 `probe failed`、把 `probe.Value == 1` 判为 `probe path recovered`；只要 `up.Value != 1`，一律退回 `insufficient evidence`
- **同轮抓取校验**：`up.ScrapedAt` 与 `probe.ScrapedAt` 必须相等，防止拿上一轮的 `up=1` 给新一轮的 `probe` 背书——这条目前还躺在 TODO 上，补一行判断的事

## 实验里的意外发现：宿主 PSI 会替子容器「背锅」

项目写完后的验证不是「编译通过 + 单测全绿」就完事，而是在 Linux 实机上跑通完整闭环：真实 Docker 容器 + n9e 延迟告警基线 → 收缩配额触发告警 → 自动导出 → 撤销配额观察恢复。过程中有一个值得记录的发现：

**Linux cgroup v2 根层的 `psi.some` 会把子容器的限流汇总上来**——限流明明是在单个容器里人为制造的，宿主机根层的 `psi.some` 也会跟着抬高。如果只看宿主 PSI，会把一次容器级限流误判成宿主级 CPU 争用，得出完全错误的归因。

所以分析「容器请求为什么变慢」，必须把 `cpu.max` 配额、节流差值（`nr_throttled`/`throttled_usec` 的增量）与撤销配额前后的对照放在一起看，才能证伪归因——这也正是上篇那个「最小跨层证据三角」存在的意义。

## 把这个项目讲给面试官听

这套 Lab 做完，如果被面试官问到「你这个项目是做什么的」，可以按三步推进。

### 第一步：亮出解决的问题与设计边界

> 这是一个解决值班中「故障与告警不同步」的工具。值班环境下警报到来时，现场往往已经过去了几十秒，环境早就变了——需要一份工具把警报到来前的基线、警报发出的那一刻与后续现场保留下来分析。我用纯 Go 标准库实现了旁路留痕与离线回放的原型：持续采集容器 cgroup v2 的 `cpu.max`/`cpu.stat` 与宿主机内核 CPU 压力，滚存在有界环形缓冲中；警报到达时冻结前窗并继续记录后窗，按 `(Target, RunID)` 核查缺口后落盘为 JSON，供离线核验与跨层复查。

### 第二步：按工程习惯切设计要点

> **身份与增量的边界**：身份不是单一「Target」，而是逻辑身份 `Target` 与运行实例 `RunID` 构成的二元组，样本与事件共同绑定；`DeltaTracker` 据此严格禁止跨实例计数器相减，并在计数器回退时拒绝 uint64 下溢与伪造零，按 RunID 变化或时间戳、累计计数回退重建基线，显式标出 `DeltaValid=false`。
>
> **单 Owner 无锁驱动**：只开一条后台协程隔离阻塞式 HTTP 轮询，定时采样与状态机在唯一 Owner 协程里串行驱动，`Task`/`Ring`/`DeltaTracker` 全程无锁，由协调函数统一发配。
>
> **复发告警的去重**：`TranslateRecord` 过滤恢复通知、绑定 `Target + RunID` 双重身份；`markSeen` 只在 `Exporter.Write` 落盘成功后生效，写失败先清 `active` 防止卡死在 `DecisionBusy`，也不拉黑该键；`hash:first_trigger_time` 复合键既合并同一轮故障的周期性重发，又不吞下一轮真实故障。
>
> **原子落盘与重读校验**：写盘走 `CreateTemp` → 检查 `Close` → `os.Rename`，同目录 `CreateTemp` 保证同一文件系统内原子替换；读盘先验样本严格递增，再复算 `window.Select` 核对样本序列与四类缺口，防止损坏或被改的工件蒙混过关。

### 第三步：主动交代验证范围与已知缺点

> 全项目已通过 Go 静态检查与 race 竞争测试，并在 Linux 上跑完真实的 Docker 容器 + n9e 延迟告警闭环：基线、收缩配额、自动导出、撤销恢复。当然它并非完美：目前聚焦单机单实例、去重状态在内存里——这种规模下无锁单 Owner 能有效降低核心组件复杂度，但面对线上真实环境的慢存储或多实例高吞吐，Owner 中的同步导出写盘会成为瓶颈。真要上线，会把不可变的 `Selection` 拆到有界异步导出队列，并通过回调更新 `seen`。

第三步最容易被省略，但「知道自己设计的边界在哪」恰恰是工程成熟度的信号——这也正是这个项目本身反复强调的东西：缺口要诚实、恢复要证据、边界要交代。

---

witness-go 上下两篇到这里就完整了：上篇是设计内功——身份、时间、采样、窗口、并发；下篇是工程外功——通知翻译、原子落盘、严格重读、假恢复判定。这个 Lab 到此收工，仓库在 [imicola/witness-go](https://github.com/imicola/witness-go)，欢迎围观。
