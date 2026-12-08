---
title: "调度器怎么选节点：Filter、Score 与抢占"
date: 2026-12-08T09:10:00+08:00
tags:
  - "Kubernetes"
  - "调度"
  - "亲和性"
categories:
  - "技术"
---

"调度不就是挑一台最空闲的机器放上去吗？"

"最空闲"只是打分环节里的一个评分项，而且在硬约束面前一文不值——一台余量 90% 的机器，只要没有你需要的那块 GPU 的容忍，分数再高也进不去。调度器真正的形状是一台"先淘汰、再排序"的机器，而且它看的数据，根本不是你在监控面板上看到的那些。

这篇是调度系列的第三篇：讲清一个 Pod 从排队到绑定的全过程——Filter 怎么淘汰、Score 怎么排序、亲和与污点怎么表达约束、以及所有约束都过不去时的最后手段：抢占。

## 一、调度器看到的，和看不到的

调度器的全部决策输入：

- **Pod 的声明**：requests、亲和规则、容忍、优先级；
- **节点的声明**：labels、taints、conditions、capacity/allocatable，以及缓存里"已放置 Pod 的 requests 总和"；
- **存储的拓扑**：PV 的 nodeAffinity、卷挂载数上限（回指存储系列：云盘在哪个可用区，Pod 就只能去哪个可用区）。

它**看不到**：CPU 的实时使用率、page cache、网络流量、磁盘 IO。一个监控上 CPU 已经打到 90% 的节点，只要 requests 记账还剩 4 核，调度器就会继续往上放——真实用量不是它的输入。这解释了两个常见困惑："节点明明快满了还在接活"，以及"集群利用率只有 30% 却一直扩容"（那是 requests 虚高，不是用量高）。

**调度的货币是 requests，不是 usage。** 这是整个调度体系的第一前提。

## 二、一个 Pod 的调度周期

```
  watch 到未绑定 Pod → 优先级队列（按 Pod priority 排序，一次取一个）
        │
        ▼
  ① Filter：硬筛。资源够吗？污点容忍吗？亲和满足吗？卷能挂吗？
        │        任一不过 → 该节点淘汰
        │ 所有节点全挂 → PostFilter：抢占（踢人腾位，见第八节）
        ▼
  ② Score：软排。每个幸存节点打 0~100 分，按插件加权求和
        │        最高分胜出；并列时随机选一个
        ▼
  ③ Reserve：在调度器缓存里"记账扣资源"（assume），防止并发超卖
        ▼
  ④ Permit：允许卡在门口等外部条件（Gang 调度的挂载点）
        ▼
  ⑤ Bind：把 nodeName 写回 apiserver（异步执行）
```

注意两个性质：**这个周期是逐 Pod 串行的**（一个调度器实例同一时刻只调度一个 Pod），而且**是贪心的**——每个 Pod 只求自己当前这一步最优，不回头看整局。全局最优的装箱问题没有在线解，这是工程上的让步。Filter 失败的 Pod 不会被丢弃，它在队列里按退避周期重试，节点增删、资源释放等事件也会把它踢醒。

## 三、Filter：先淘汰，再谈好坏

Filter 是硬约束：一条不满足，这个节点就出局。默认插件里最常出手的几位，以及它们淘汰节点时留下的事件（`kubectl describe pod` 里最该读的那行）：

| 过滤插件 | 检查什么 | 失败事件的样子 |
|---|---|---|
| NodeResourcesFit | Σrequests 是否超 allocatable | `Insufficient cpu` / `Insufficient memory` |
| TaintToleration | 污点是否有对应容忍 | `had untolerated taint {dedicated: gpu}` |
| NodeAffinity | required 节点亲和 | `didn't match Pod's node affinity/selector` |
| InterPodAffinity | required 反亲和 | `didn't satisfy existing pods anti-affinity rules` |
| PodTopologySpread | maxSkew 打散（DoNotSchedule 时） | `didn't match pod topology spread constraints` |
| VolumeBinding | 卷拓扑、WaitForFirstConsumer | `didn't find available persistent volumes` |
| NodeUnschedulable | 节点是否被 cordon | `node(s) were unschedulable` |

典型的失败事件长这样：

```
0/5 nodes are available: 3 Insufficient memory, 2 node(s) had untolerated taint {dedicated: gpu}.
```

这一行就是排障的入口：是资源不够，还是容忍没配——两个方向的处理完全不同。**"排不上"永远是 Filter 的判决，和打分高低无关**；Score 只在幸存者之间排序。

## 四、Score：没有最优，只有加权求和

幸存节点进入打分，每个插件给 0~100 分，默认权重全是 1，求和取最高。默认插件及偏好：

| 打分插件 | 偏好什么 |
|---|---|
| NodeResourcesFit | 默认 LeastAllocated 策略：平均余量比例越高的节点分越高 |
| NodeResourcesBalancedAllocation | CPU/内存的**用量比例**越均衡分越高（防止一边打满一边闲置） |
| ImageLocality | 本地已有镜像层的节点（少拉一次镜像） |
| InterPodAffinity / NodeAffinity | 满足 preferred 规则的节点 |
| PodTopologySpread | 让分布更均匀的节点 |
| TaintToleration（PreferNoSchedule） | 避开软污点节点 |

两个常被忽略的细节：

1. **并列随机。** 最高分相同的节点里随机选——这就是为什么批量扩容的副本会"大致均匀"地散开，而不是全挤在清单里的第一个节点。
2. **LeastAllocated 不是唯一价值观。** 把 NodeResourcesFit 换成 MostAllocated 就变成 bin packing（优先填满已有节点，省出空节点给伸缩），混部降本的集群常用；代价是碎片和更高争抢风险。同一批机器，打分策略换了，集群形状就完全不同。

## 五、Reserve 与并发正确性

调度器基于缓存快照决策，而快照和现实之间有时间差。如果只有"选节点"没有"占位"，两个同时调度的 Pod 可能看中同一份余量，双双绑上去，超卖。解法在 Reserve 阶段：**选中的一瞬间，就在缓存里把资源扣掉（assume）**，后续 Pod 看到的余量已经扣减过；Bind 失败则 Unreserve 回滚。Permit 阶段则允许插件"卡住"这个 Pod 等外部确认（超时或被拒就重来）——这一格现在是空闲的，等 Gang 调度来用它（系列后文）。

## 六、亲和：必须与尽量

**nodeAffinity / nodeSelector** 挑节点标签：可用区、机型、GPU 型号。"required（必须）"进 Filter，"preferred（尽量）"进 Score——同一套表达式，两种强度。

**podAffinity / podAntiAffinity** 表达相对位置，`topologyKey` 定义"同一域"：`kubernetes.io/hostname` 是同一节点，`topology.kubernetes.io/zone` 是同一可用区。经典用法是 HA 打散：required 反亲和 + hostname，保证同一服务的两个副本不落同一台机器。

反亲和有两个频繁翻车的实践问题：

1. **required 反亲和 + 副本数超过域数 → 永远 Pending。** 3 台机器、4 个副本、必须互斥：第 4 个永远排不上。
2. **滚动更新被反亲和卡住。** 旧 Pod 未退、新 Pod 要先起，两个都要占"每个节点最多一个"的名额——`maxSurge > 0` 时新副本无家可归，滚动到一半停滞。较新的 API 给了 `matchLabelKeys` 这类手段让不同版本互不排斥，或者干脆换下面的工具。

**topologySpreadConstraints** 是"打散"的现代化表达：不再逐个互斥，而是描述均匀度——3 个可用区、`maxSkew: 1`、`whenUnsatisfiable: DoNotSchedule`：任何区的副本数比最少区多出 1 个以上，节点就进不来。它兼顾了多域均匀和滚动更新的容忍度：

```
  可用区 A: 2 个   可用区 B: 1 个   可用区 C: 1 个
  新 Pod 想去 A ？ 2+1 - 1 = 2 > maxSkew(1) → 淘汰
  新 Pod 想去 B ？ 1+1 - 1 = 1 ≤ 1        → 放行
```

## 七、污点与容忍：节点有拒绝权

亲和是 Pod 挑节点；污点是**节点筛 Pod**，方向相反：

```
  nodeAffinity / nodeSelector ：Pod ──挑──▶ Node     （约束写在使用方）
  taint / toleration          ：Node ──拒──▶ Pod      （约束写在提供方）
```

三种效果：

- `NoSchedule`：新 Pod 不进（已在跑的不动）；
- `PreferNoSchedule`：尽量不进（软约束，进 Score）；
- `NoExecute`：已在跑的也要赶走——配合 `tolerationSeconds` 给宽限期（容忍 N 秒后仍驱逐）。

最典型用例：GPU 节点打 `dedicated=gpu:NoSchedule`，只有明确带容忍的训练任务能进，普通业务被挡在门外；spot/抢占式实例节点打污点，让关键业务主动避开。另一个天天发生但没人注意的是：节点 NotReady 时 node-controller 自动打上 `not-ready`/`unreachable` 污点，而所有 Pod 默认带 300 秒的容忍——这就是节点失联后 Pod 还"挂"在旧节点上五分钟的机制来源。

## 八、抢占：所有节点都过不去时的最后手段

Filter 淘汰了所有节点，调度并没有结束——PostFilter 阶段的 DefaultPreemption 会尝试**踢人腾位**：

```
  新 Pod（priority 100）调度失败
    │
    ▼
  逐个节点模拟：假设踢掉这个节点上所有低优 Pod，能放下吗？
    │
    ▼
  选"代价最小"的节点（受害者数量少、优先级低、尽量少违反 PDB）
    │
    ▼
  标记受害者 → 优雅终止（terminationGracePeriod）
    preemptor 的 status.nominatedNodeName 指向该节点
    │
    ▼
  受害者真正退出、资源释放后，preemptor 完成绑定
```

几个必须知道的边界：

- **只跨优先级生效**：同优先级之间不互相抢占，高优排不上就排不上；
- **PDB 只是尽力**：选受害者时会尽量少违反 PodDisruptionBudget，但不保证；
- **有代价**：被抢占的 Pod 是被删除的，由它的 controller 重新创建——新副本不一定还回到原节点；优先级接近的负载互抢，会形成来回抖动；
- `preemptionPolicy: Never` 的 Pod 只排队、不抢人，适合"甘愿等"的批任务。

## 九、调度失败怎么读

| 事件 | 含义 | 方向 |
|---|---|---|
| `Insufficient cpu/memory` | 节点 requests 记账已满 | 扩节点 / 检查 requests 虚高 / 换 bin-pack 策略 |
| `untolerated taint` | 污点没容忍 | 加 toleration 或去掉污点 |
| `didn't match Pod's node affinity` | 标签对不上 | 检查节点 label 与选择器 |
| `didn't satisfy anti-affinity` | 互斥名额已满 | 换 spread / 降副本 / 加域 |
| `didn't match topology spread` | maxSkew 超了 | 检查域数与副本数、maxSkew |
| `Unschedulable` | 节点被 cordon | 节点在维护中 |

监控侧看两个指标：`scheduler_schedule_attempts_total{result="unschedulable"}`（排不上的计数）和 `scheduler_framework_extension_point_duration_seconds`（各阶段耗时，调度慢了先看它）。

## 收口

把这一篇压成三句话：

1. **调度是"先 Filter 后 Score"的一次性贪心决策**——硬约束决定"能不能"，打分只决定"谁更好"，并列随机；
2. **它的输入全是声明，不是观测**——requests 账本 + 节点标签/污点，真实用量它一概不知；
3. **它只决定出生，不负责运行**——Pod 跑起来之后的拥挤、倾斜、失衡，调度器不会回头看一眼。

第三句话就是下一篇存在的理由：弹性闭环（HPA/VPA/CA、descheduler）和变更安全网（滚动更新、PDB、drain）——它们是调度器之外那一圈"让集群持续正确"的系统。

上一篇：[资源语义：requests、limits、QoS 与驱逐]({{< relref "/posts/2026-12-07-资源语义requests-limits-QoS与驱逐" >}})；系列导读见 [K8s 组件体系总览]({{< relref "/posts/2026-12-07-K8s组件体系总览Docker之后集群还缺什么" >}})。
