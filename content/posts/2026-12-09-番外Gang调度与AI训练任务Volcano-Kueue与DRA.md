---
title: "番外：Gang 调度与 AI 训练任务——Volcano、Kueue 与 DRA"
date: 2026-12-09T10:45:00+08:00
tags:
  - "Kubernetes"
  - "调度"
  - "Volcano"
  - "Kueue"
  - "DRA"
categories:
  - "技术"
---

主干四篇讲的是"为在线服务设计的那套 K8s"：资源语义、调度决策、弹性闭环、变更安全网。这套东西有一个共同的隐含前提——**工作负载是许多个小的、互相独立的、可互换的 Pod**。所以调度单位是 Pod，资源是标量，弹性按副本数算。

AI 训练任务把这四个假设一次性全部打翻：它的 Pod 有角色不能互换、互相耦合不能独立、必须同时在場不能部分就绪、而 GPU 根本不是标量。于是调度世界里长出了另外三样东西：**Gang 调度（Volcano）、配额准入（Kueue）、设备声明（DRA）**。这篇番外把它们依次拆开，最后拼成一个训练作业的完整调度链路。

## 一、默认调度器的三个前提，训练任务一个都不满足

先把冲突摆成一张表：

| 默认调度器的前提 | 在线服务的世界 | 训练任务的世界 |
|---|---|---|
| Pod 相互独立，部分就绪可用 | 10 个副本起 7 个也能服务 | 64 个 rank 差 1 个，allreduce 就组不起来 |
| Pod 同质可互换 | 副本无差别，落在哪个节点无所谓 | rank0 / PS / worker 角色分明，拓扑有讲究 |
| 资源是整数标量 | `cpu: 4`、`memory: 8Gi` 就是字面意思 | `nvidia.com/gpu: 1` 是个不透明整数，没法表达型号、切片、拓扑 |

第一行引出的是死锁，第二、三行引出的分别是 gang 之外的拓扑与设备问题。先把最致命的第一行展开。

**半调度死锁**，这是批调度文献里的经典场景。假设集群 16 个节点、每节点 8 卡，共 128 卡，全空。作业 A 和作业 B 先后到达，各自需要 96 卡（12 个 Pod，每个 8 卡）。两个作业的控制器是并发跑着的，各自的 Pod 交错进入调度器。默认调度器逐 Pod 贪心决策，不看"作业"这回事，结果：

```
集群 128 卡
┌──────────────────┬──────────────────┐
│ 作业A 拿到 64 卡  │ 作业B 拿到 64 卡  │
│ 12 个 Pod 起了 8 个│ 12 个 Pod 起了 8 个│
└──────────────────┴──────────────────┘
  A 还差 4 个 Pod      B 还差 4 个 Pod
  集群已满，谁也凑不齐，谁也不释放 → 死锁
```

看清楚荒谬之处：**总供给 128 卡，两个作业各要 96 卡，明明有一个作业能跑，结果谁都跑不了。** 更糟的是那些已经 Bind 的 Pod 会真的进入 Running、拉起容器、初始化 NCCL 集合通信——然后在建立通信组时等到超时（默认分钟级），作业报错重启，再进入下一轮同样的排列，进入"重启-再死"的循环。比干脆 Pending 还浪费：GPU 占着、钱烧着、产出为零。

为什么默认调度器必然如此？三个结构原因：

1. **调度单位是 Pod**，不是作业。它不知道这 12 个 Pod 属于同一个训练作业、少一个全组废掉。
2. **逐 Pod 决策且不可反悔**。第 9 个 Pod 排进去时，前 8 个已经 Bind 写进账本，发现凑不齐也没有"整组退回"的机制。
3. **控制器并发创建 Pod**。两个作业的 Pod 在队列里天然交错，"先到先排"的贪心顺序注定产生"各占一半"的稳态。

这不是调参能解决的问题，是调度模型的问题。

## 二、Gang 调度：原子性从 Pod 上移到 Job

Gang 调度的定义一句话：**一个作业的全部 Pod 必须同时具备落位条件，否则一个都不调度。** 全有或全无，原子性从单个 Pod 上移到整个作业。

实现思路不复杂，难的是把它做进调度事务里。回想上一篇讲过的 Reserve/assume：调度器为单个 Pod 做"假设性占用"，试排通过才真正 Bind。Gang 把这一步扩展成整组的：

```
一次调度会话（Volcano 的做法）
  ① 对整个集群状态拍一份快照（影子账本）
  ② 逐作业处理：把该作业的全部任务放进快照里试排
       ├─ 全部落得下 → 一次性真正 Bind，账本生效
       └─ 任何一个落不下 → 快照整体丢弃，作业回滚，换下一个作业
  ③ 会话结束，快照与真实状态对账
```

关键在 ② 的"整组回滚"：因为所有试排都发生在快照上，失败时真实集群里什么都没发生，不存在"前 8 个 Pod 已经占了资源"的问题。开头那个死锁场景在这里的结局是：A 的 12 个 Pod 试排时，快照里只有 128 卡，A 占掉 96 卡后剩 32 卡；轮到 B 时 96 卡放不下，B 整体回滚、退回排队。A 跑，B 等——**总比两个都死强**。

为什么这件事做不成 kube-scheduler 的一个插件？因为默认调度器的调度周期是"一个 Pod 的一生"：Filter、Score、Bind 走完即提交，框架里没有跨 Pod 的事务语义。社区 scheduler-plugins 里的 coscheduling 插件用 Permit 阶段做了个近似：先到的 Pod 全部卡在 Permit 挂着占位，等组里所有人都到了才一起放行，超时就拒绝重来。能用，但等待期间那批挂着的 Pod 占着账本不干活，且超时重排的语义不如真回滚干净。这也是批调度为什么最终都做成了独立调度器。

Gang 的代价也很直白：**队头阻塞**。队列最前面杵着一个要 512 卡的大作业，后面排着几十个 8 卡的小作业；大作业凑不齐，后面全部饿死。所以 gang 从来不是单独存在的，它必须配一整套制度：队列份额（防止一个租户堵死所有人）、作业优先级（谁有资格堵前面）、抢占与回收（凑不齐的作业该被别人顶掉）。这就引出了 Volcano。

另外 gang 有一个弹性变体值得记住：**`minAvailable` 小于总副本数**。比如 16 个副本、`minAvailable: 12`——凑齐 12 个就先开跑，剩下的 4 个等富余了再补，挂了几个也不至于全组停摆。这是训练场景里的"弹性副本"，和固定死 gang 是两种不同强度的原子性。

## 三、Volcano：把批处理世界的整套制度搬进来

Volcano 源自华为的 kube-batch 项目，2019 年开源，2020 年进入 CNCF，2022 年升为孵化项目；Spark 3.3 起它就是 Spark on Kubernetes 的内置批调度器。它补的从来不只是 gang 那一下，而是把 Hadoop/YARN 世界里验证了二十年的那一整套——队列、份额、公平、抢占、回收——搬进了 K8s。

对象模型三个主角：

```
VolcanoJob (vcjob)            ← 作业：多角色 tasks（master / worker / PS）
    │ 创建
    ▼
PodGroup                      ← gang 的载体：minAvailable 写在这里
    │ 归属
    ▼
Queue                         ← 队列：weight 份额 / capability 上限
    │
    ▼
volcano-scheduler             ← 独立调度器，替换 kube-scheduler 来管这些 Pod
```

`PodGroup` 是 gang 的最小载体。哪怕不用 VolcanoJob、还是跑普通的 Deployment，也可以给一组 Pod 打上同一个 PodGroup 标签，让它们获得原子调度的语义。

调度器一次会话按顺序执行五个 action，这就是它的完整制度：

| Action | 做什么 |
|---|---|
| enqueue | 打开队列闸门：按配额判断哪些作业有资格进本轮调度 |
| allocate | 核心：快照上逐作业试排，gang 判定，全落位才 Bind |
| preempt | 同队列内，高优先级作业抢占低优先级作业（作业间平衡） |
| reclaim | 跨队列，把超份额租户的资源收回来（队列间平衡） |
| backfill | 用边角空闲回填小作业，提高利用率 |

打分和过滤交给插件，几个关键的：

| 插件 | 管什么 |
|---|---|
| gang | minAvailable 原子性 |
| priority | 作业级优先级排序 |
| drf | Dominant Resource Fairness：按作业"最紧张的那类资源"的份额排序，保证小作业不被大作业饿死 |
| proportion / capacity | 队列份额两种口径（见下） |
| binpack | 紧凑装箱：优先填满已有节点、留出整节点，配合缩容也友好 |
| task-topology | 按角色亲和：PS 靠近 worker、同类任务分散，拓扑感知 |
| predicates / nodeorder | 分别对应默认调度器的 Filter / Score |

队列份额有两种口径，二选一。**proportion** 是比例制：A 队 `weight: 3`、B 队 `weight: 1`，空闲时 A 能用到 75%、B 用到 25%，超出的空份额允许被对方借走（reclaimable）。**capacity** 是三段制：`guarantee`（保底，别人碰不了）≤ `deserved`（应得，即 proportion 算出来的那份）≤ `capability`（封顶，再空闲也不许超）。前者适合资源池经常变动的集群，后者适合要给每个团队写死承诺的场合。

一个精简的 VolcanoJob 长这样：

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: ddp-training
spec:
  minAvailable: 16            # gang：16 个任务全落位才开跑
  schedulerName: volcano
  queue: training-queue
  tasks:
  - name: worker
    replicas: 16
    template:
      spec:
        containers:
        - name: trainer
          image: training:latest
          command: ["torchrun", "--nnodes=16", "train.py"]
          resources:
            requests:
              nvidia.com/gpu: 8
```

排障入口也就三个：`kubectl get podgroup` 看 gang 是否凑齐，VolcanoJob 的 phase（Pending → Running → Restarting/Completed/Aborted）看作业生命周期，调度器事件里会直接写"12/16 tasks in gang unschedulable"这种话。

## 四、Kueue：更便宜的那一半——配额准入

Volcano 是换掉调度器。但很多团队复盘下来发现：真正杀死他们的往往不是"最后 200 米怎么落节点"，而是"谁有资格进场"。Kueue 的洞察在于把这两件事拆开了——

> **Kueue 不问"去哪个节点"，只问"现在准不准你进来"。** 它根本不碰调度，和默认调度器是叠加关系。

机制靠一个非常巧妙的开关：**suspend**。

```
用户提交 Job（suspend: true）        ← 注意：此刻连一个 Pod 都不存在
        │
        ▼
控制器生成 Workload ──▶ LocalQueue ──▶ ClusterQueue
        │                                 │
        │            配额账本判定（能不能放下 / 要不要借或抢）
        ▼                                 ▼
   准入成功 ──▶ 把 Job 的 suspend 改成 false
        │
        ▼
默认调度器照常逐 Pod 调度（或交给 Volcano 做 gang）
```

为什么优雅：没被准入的作业**零 Pod、零占用、零烧钱**——不存在"占着 GPU 等配额"的死锁素材；公平性全部在配额账本上计算（Workload 里声明了 podSets：每种 Pod 模板各要几个、每个 requests 多少），不跟节点状态纠缠；调度器是谁无所谓，默认的、Volcano 的、云厂商的都行。

对象模型是一组"队列的队列"：

| 对象 | 角色 |
|---|---|
| Workload | 一个作业的配额声明（由 Job/TrainJob/MPIJob 等自动生成） |
| LocalQueue | namespace 级入口，团队把作业投到自己的队列 |
| ClusterQueue | 资源池：nominalQuota（份额）、允许的 ResourceFlavor |
| Cohort | 一组互相借还的 ClusterQueue |
| ResourceFlavor | 机型抽象（A100 池 / H100 池），靠节点 label 和 taint 匹配 |

借还语义是 Kueue 的核心行为。同一 Cohort 里，A 队闲着 48 卡、B 队超额用着，这是允许的（借）；A 队来了新作业要回自己的名义份额，按抢占策略把 B 队借走的部分驱逐回去：

```
Cohort
┌────────────────┬────────────────┐
│ ClusterQueue A │ ClusterQueue B │
│ nominal 64 GPU │ nominal 64 GPU │
│ 实用 16        │ 实用 96        │   ← B 借了 A 的 32
└────────────────┴────────────────┘
A 来活 → 触发抢占 → B 被驱逐回队列，资源还给 A
```

抢占策略三档，按激进程度排：`LowerPriority`（只抢优先级更低的）、`LowerOrEqualPriority`（同优先级也抢）、`FairSharing`（按使用历史倾向抢超额更多的）。加上 borrowingLimit / lendingLimit 的上下限，这套语义和公司里"预算额度共享"的规则几乎一一对应。

一个必须知道的边界：**Kueue 只保证配额账本上放得下，不保证落点一定成功。** Workload 声明"16 个 Pod、每 Pod 8 卡"，准入时这 128 卡在账本上是齐的；但从解除 suspend 到 Pod 真正 Bind 之间有个时间窗，节点状态可能被别的 Pod 改变，严格 gang 在落点层依然需要 Volcano。这也是为什么两者经常组合出现：**Kueue 管准入（quota），Volcano 管落点（placement）**，Kueue 对 Volcano 有原生集成，准入之后把 PodGroup 语义原样带过去。

选型一句话：

| 你的问题 | 选择 |
|---|---|
| 配额公平、多团队治理，不想换调度器 | Kueue + 默认调度器 |
| 严格 gang、队列、抢占，一体化 | Volcano（自带队列） |
| 配额治理 + 严格 gang 都要 | Kueue 准入 + Volcano 调度 |

## 五、DRA：让 GPU 从数字变回设备

第三个前提——"资源是整数标量"——的修补来得最晚，因为它是 API 层的重构。旧模型里 `nvidia.com/gpu: 8` 是 extended resource，一个不透明整数，调度器对它只会做减法。它表达不了：

- **型号与容量**：A100 80G 还是 H100？80GB 还是 40GB？
- **切片规格**：MIG 的 `1g.10gb` 还是 `3g.40gb`？一张 H100 能切 7 份，每份算几卡？
- **拓扑与协同**：这 8 张卡在不在同一个 NVLink 域？GPU 和 RDMA 网卡能不能落在同一节点配对？
- **共享**：一张卡同时切给多个推理 Pod 用

Dynamic Resource Allocation（DRA）的模型几乎是照抄存储世界的 PV/PVC，对照记忆即可：

| 存储世界 | 设备世界 | 干什么 |
|---|---|---|
| StorageClass | DeviceClass | 设备类别（由各家驱动提供） |
| PV | ResourceSlice | 节点侧设备清单：每张卡的属性、容量 |
| PVC | ResourceClaim | 用户对设备的声明，带选择器 |
| —— | ResourceClaimTemplate | Pod 模板里按 Pod 自动生成 claim |

选择器用 CEL 写，按设备**属性**过滤，而不是按节点标签人肉编排：

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: h100-big-slice
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu.nvidia.com
          selectors:
          - cel:
              expression: >-
                device.attributes["gpu.nvidia.com"].productName.startsWith("H100") &&
                device.capacity["gpu.nvidia.com"].memory.compareTo(quantity("40Gi")) >= 0
```

调度时的机制：Pod 引用 claim 之后，调度器在 Filter 阶段逐节点核对"这个节点的 ResourceSlice 里有没有满足表达式的设备"，分配结果写回 `claim.status.allocation`；kubelet 拿到分配结果，通过 CDI（Container Device Interface）把具体设备挂进容器。一个 Pod 挂多个 claim（GPU + RDMA 网卡）时，调度器强制**所有 claim 落在同一节点**——"GPU 和网卡配对"这种过去要写一堆亲和性还防不住的问题，变成调度器的一条内建约束。

版本节奏：1.26 alpha、1.32 结构化参数（Structured Parameters）beta、**1.34 转 GA**（`resource.k8s.io/v1`）。转 GA 之后还在继续加料：1.37 设备污点和容忍 GA——单张卡故障或维护，可以只给这张卡打污点，不用 cordon 整个节点；可分区设备（KEP-4815）进 alpha——按需在分配时切片，而不是预先切好所有组合。

对 AI 的意义，一个数字就够了：有厂商统计过生产集群的平均 GPU 利用率在**个位数百分比**——整数 GPU 模型下"要么整张卡被占着闲着，要么整张卡分给别人"，中间地带不存在。MIG 切分成为可调度对象之后，一张 H100 切 7 份给 7 个实验 Pod，每份有独立的算力、显存带宽和 L2，这是硬件隔离，不是时间片轮转。GPU 利用率从个位数提到三四成，账单就少一半。

## 六、拼起来：一个训练作业的完整路径

现在把三样东西和主干系列拼成一条端到端链路。用户提交一个 TrainJob（Kubeflow）或 JobSet（多模板作业），接下来的旅程是：

```
用户提交 TrainJob / JobSet / MPIJob
        │
        ▼
┌─ Kueue：准入层 ──────────────────────────┐
│ Workload 进 LocalQueue → ClusterQueue      │
│ 配额账本判定（借 / 抢）→ 准入 → 解除 suspend │
└───────────────────────────────────────────┘
        │ Job 解除挂起，控制器创建出 Pod
        ▼
┌─ Volcano：落点层（gang）──────────────────┐
│ PodGroup 聚合 → 会话快照试排 → 全落位才 Bind │
└───────────────────────────────────────────┘
        │
        ▼
┌─ DRA：设备层 ─────────────────────────────┐
│ ResourceClaim 分配：MIG 切片 / GPU+网卡配对 │
└───────────────────────────────────────────┘
        │
        ▼
kubelet + CDI 挂设备 → 容器启动 → torchrun/NCCL 组网通信
```

每层回答一个不同的问题，互不越界：

| 层 | 回答的问题 | 组件 |
|---|---|---|
| 作业形状 | 这活长什么样：几个角色、各几副本、什么重启策略 | JobSet / TrainJob / MPIJob / RayJob |
| 准入 | 现在准不准进来、最多占多少 | Kueue |
| 落点 | 落在哪些节点、是否原子 | Volcano / kube-scheduler |
| 设备 | 给你哪几张卡、哪块网卡、什么规格 | DRA |
| 执行 | 起容器、挂设备、报状态 | kubelet + 运行时 |

排障也可以按层切开——一个训练作业卡住，先看它卡在哪一层，四种"Pending"是完全不同的病：

| 现象 | 看哪里 | 常见原因 |
|---|---|---|
| 连 Pod 都没有 | Workload 对象（Kueue） | 配额不足、未准入，事件里写明借不到/抢不到 |
| Pod 起了但 Pending，PodGroup 不 Running | Volcano 事件 | gang 凑不齐："x/y tasks in gang unschedulable" |
| Pod Pending，claim 未分配 | ResourceClaim status | 无匹配设备：选择器太苛刻，或切片已分完 |
| Pod Pending，普通 Filter 失败 | 调度器事件 | 回到主干篇：资源不足、污点、亲和性 |

顺带一提 JobSet 是什么：把"多模板作业"（trainer + workers + evaluator 各一套 Pod 模板）打包成一个原子单元，统一重启策略。它和 gang 是同一层语义的往上一格——gang 管"这些 Pod 同时落位"，JobSet 管"这些作业同生共死"。

## 七、收口：这是另一个时代

回到开头那张前提表，现在可以给每个崩坏的前提标上对应的修补：

| 崩坏的前提 | 造成的病 | 修补 | 本质 |
|---|---|---|---|
| Pod 独立、部分可用 | 半调度死锁 | Gang 调度（Volcano） | 调度单位从 Pod 升到 Job：**原子性** |
| 同质可互换（其实还有"谁先玩"） | 大作业饿死小作业 / 租户互踩 | 队列份额与配额准入（Volcano Queue / Kueue） | 资源分配的**公平性** |
| 资源是整数标量 | MIG、NVLink、GPU+NIC 无法表达 | DRA | 资源模型的**真实性** |

这三步的递进关系值得再看一眼：gang 解决"凑不齐就别占着"；配额解决"凑得齐也轮不到你时按什么顺序来"；DRA 解决"轮到你时给的是不是你要的那张卡"。原子性、公平性、真实性——正好是调度系统半个世纪历史里三个永恒的话题，K8s 用三个平行的机制把它们补了回来。

而总览里的那句话依然成立：**没有任何东西在"直接调"谁，全是在改声明、等收敛。** 变的只是假设——主干四篇教你理解"一台机器怎么放下一万个互不相干的请求"，这篇番外是"十六台机器怎么放不下一个作业"。后者，才是当下机房里最烧钱的那道题。

上一篇：[弹性闭环与变更安全网]({{< relref "/posts/2026-12-08-弹性闭环与变更安全网" >}})；调度决策的基础见 [调度器怎么选节点：Filter、Score 与抢占]({{< relref "/posts/2026-12-08-调度器怎么选节点Filter-Score与抢占" >}})；系列导读见 [K8s 组件体系总览]({{< relref "/posts/2026-12-07-K8s组件体系总览Docker之后集群还缺什么" >}})。
