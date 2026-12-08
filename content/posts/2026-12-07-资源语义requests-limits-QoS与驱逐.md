---
title: "资源语义：requests、limits、QoS 与驱逐"
date: 2026-12-07T17:55:00+08:00
tags:
  - "Kubernetes"
  - "资源管理"
  - "QoS"
categories:
  - "技术"
---

"requests 是保底、limits 是上限，调一调就行？"

这个类比只描述了四分之一。这两个数字实际上同时驱动四套机制：调度记账、时间片分配、运行时限速、驱逐排序。任何一处理解偏差，都会在生产上以完全不同的面目出现——Pending、延迟毛刺、OOMKilled、Evicted，四个症状其实来自同一组数字的四个侧面。

这篇是调度系列的第二篇，把 requests 和 limits 拆开，逐个讲清它们真正喂给了谁。

## 一、两个数字，四个消费者

```
  requests ──▶ ① 调度器记账：节点上 Σrequests ≤ allocatable 才放得下
           ──▶ ② CPU 份额：节点争抢时按 requests 比例分时间片（cpu.weight）
           ──▶ ③ 驱逐排序：超出 requests 越多，压力越大越先出局

  limits   ──▶ ④ 运行时硬墙：cpu.max 节流 / memory.max 越线 OOM kill
```

**① 调度记账。** 调度器对每个节点算 `sum(requests of existing pods) + new pod requests ≤ allocatable`，放得下才进来。注意 `allocatable = capacity − kubeReserved − systemReserved − evictionHard`——节点不是把整机资源交出去，先扣掉系统预留和驱逐余量。没写 requests 的 Pod 在调度器眼里记账为 0，等于"免费乘客"，会被塞到任何角落。这是 BestEffort 集群混乱的起点。

**② CPU 份额。** cgroup 的 `cpu.weight`（v1 叫 `cpu.shares`）由 requests 比例换算。节点 CPU 不够分的时候，不按"谁需要"分，按 requests 份额分：requests.cpu 设 100m 和 1 的两个容器争抢时，时间片大约 1:10。所以 requests.cpu 定小了不只是调度问题，还会在高峰时被邻居按在地上摩擦。

**③ 驱逐排序。** 节点压力时 kubelet 赶人，排序依据是 QoS 等级 + "实际用量超出 requests 多少"。

**④ 运行时硬墙。** limits 落到 cgroup：CPU 是 `cpu.max`，内存是 `memory.max`。

## 二、CPU 墙是软的，内存墙是硬的

这是整篇文章最重要的一条不对称：

```
  CPU 超 limit ──▶ cgroup 节流（throttle）
                   cpu.max = "50000 100000"
                   每 100ms 周期最多用 50ms，下个周期重新发额度
                   进程不流血，只是"跑得断断续续"

  内存超 limit ──▶ cgroup OOM killer
                   memory.max 越线的瞬间挑进程杀
                   容器退出码 137（128 + SIGKILL）
                   kubectl describe 里 Last State: OOMKilled
```

由此推出生产上最常见的两个误判：

**CPU limit 卡太死的表现是延迟毛刺，不是 CPU 打满。** 典型 Java/Go 服务 limit = requests = 1 核，突发流量时每个 100ms 周期被节流几十毫秒，P99 直接起飞；而监控上看 CPU 利用率只有 50%——因为节流期间进程根本跑不了，用量统计当然低。要看真相得看 `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` 的比例。社区实践共识因此是：**CPU 可以不设 limit（只设 requests），或者 limit 给 requests 的 2~4 倍**，把 CPU 墙留软。

**内存 limit 卡太死的表现是 OOMKilled，而且凶手常常不是日志里报"内存不足"的那个进程。** cgroup OOM 的现场要去 Events 和内核日志里找，容器里的应用日志往往只留一个突然中断。

## 三、QoS：谁先死，由两个数字的组合决定

| QoS | 条件 | oom_score_adj | 节点压力时 |
|---|---|---|---|
| Guaranteed | 所有容器都设了 requests == limits | -997 | 最后被驱逐 |
| Burstable | 至少设了 requests 或 limits 之一，但不满足 Guaranteed | 2~999（按 requests 占比） | 中间，超 requests 越多越靠前 |
| BestEffort | 一个都没设 | 1000 | 最先被驱逐 |

两种"死法"要分清：

- **节点级驱逐**（kubelet）：默认 `memory.available < 100Mi`、`nodefs.available < 10%`、`imagefs.available < 15%` 触发，按上面的顺序赶 Pod，维持节点自身存活。
- **节点级 OOM**（内核）：内存真见底时内核按 `oom_score_adj` 挑人杀，BestEffort 的 1000 最先中枪。

再加上第二节的 cgroup OOM——那就是第三种死法：**容器超自己的 limit 被杀，是自己撞墙；节点 OOM 是邻居和内核替你算账。** 三种的死因、排查路径完全不同。

## 四、内存的经典坑：你以为没超，Linux 说你超了

cgroup 的内存账本 = 匿名内存（堆、栈、直接内存）+ page cache（可回收）+ 内核对象。文件读写多时 page cache 会推高 `memory.current`，但通常可回收；真正致死的是匿名内存。两类常见语言的翻车方式：

**Go。** Go 1.19 之前 GC 按宿主总内存定目标，容器 limit 2Gi、宿主 64Gi 的机器上，堆冲到 20Gi 才触发 GC——早就被 cgroup 杀了。GOMEMLIMIT（1.19 起）让 GC 知道墙在哪；Go 1.25 起 GOMAXPROCS 也默认按 cgroup CPU limit 设置了。给 Go 服务的经验值：**memory limit ≈ GOMEMLIMIT + 20~30% 缓冲**。

**Java。** 8u191 之后容器感知默认开，但堆上限默认只取 limit 的 1/4（MaxRAMPercentage 25%）。更隐蔽的是堆外：直接内存（Netty）、元空间、线程栈、JIT 代码缓存都不吃 `-Xmx`——Java 服务 OOMKilled 的头号原因是"Xmx 设满了，堆外没留"。稳妥做法是 `-XX:MaxRAMPercentage=70~75`，给堆外留 25~30%。

## 五、requests 怎么定：它是承诺，不是愿望

- **CPU requests**：取实际用量的 P90~P95 再乘 1.2。定小了 → 节点超卖、争抢时份额小、尾延迟烂；定大了 → 集群利用率低、Pod 排不上队。
- **内存 requests**：实践中常设成等于 limit，凑成 Guaranteed，用调度保守换取稳定性。
- **现成工具**：VPA 的 `updateMode: "Off"` 只出建议不执行，用历史用量反推合理值；`kubectl top` 是裸数据。没有历史数据就先按"跑一周再调"来。

一个反直觉的点：**requests 写小不会占到便宜。** 它只会让调度器误以为节点还很空，把更多 Pod 塞进来，最后所有人一起挤——虚报的容量迟早以毛刺和驱逐的形式还回来。

## 六、namespace 两道闸：LimitRange 与 ResourceQuota

**LimitRange** 在 admission 阶段给没写 requests/limits 的 Pod 填默认值（也可设 min/max）。它是 QoS 的隐形之手：一个 namespace 的 default limits 能把全场从 BestEffort 变成 Burstable。注意它只对**新创建**的 Pod 生效，改了不影响存量。

**ResourceQuota** 是 namespace 的总量配额。它有个把人卡死过的坑：**一旦对 cpu/memory 设了 quota，新建 Pod 必须显式写 requests/limits，否则直接被拒**。"加了 quota 之后所有发布全部失败"的根因几乎都在这里。

两者在 admission 里的顺序是 **LimitRange 先补默认值，ResourceQuota 再做检查**——所以正确的组合拳是：先配 LimitRange 填默认，再上 quota 兜总量，已有的部署不会被误伤。

## 七、四类事故的判别

| 症状 | 判别点 | 常见根因 |
|---|---|---|
| Pod Pending | describe 事件：`Insufficient cpu/memory` | requests 总和超过节点 allocatable，集群侧容量不足或 requests 虚高 |
| 延迟毛刺但 CPU 显示不高 | CFS throttled periods 比例 | CPU limit 过紧 |
| OOMKilled（137） | Last State: OOMKilled | limit 太小，或堆外内存没算进预算 |
| Evicted | node pressure 事件 | 节点资源见底，BestEffort / 超 requests 最多的先走 |

## 收口

一句话把这一篇压扁：**requests 是承诺，limits 是硬墙；CPU 墙是软的（扣时间），内存墙是硬的（杀人）；QoS 不过是两个数字的组合派生，决定压力来临时谁先出局。**

调优的顺序也因此固定：先 requests（保证调度正确），再 limits（把墙放在该在的位置），最后才看 QoS 组合。下一篇讲调度器怎么用这些数字做决策——Filter/Score 两阶段、亲和与打散、污点与抢占。

系列导读见 [K8s 组件体系总览]({{< relref "/posts/2026-12-07-K8s组件体系总览Docker之后集群还缺什么" >}})。
