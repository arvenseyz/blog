---
title: "Pod 起不来：Pending、ImagePullBackOff、CrashLoopBackOff 与 OOMKilled"
date: 2026-12-15T14:55:00+08:00
tags:
  - "Kubernetes"
categories:
  - "技术"
---

"Pod 起不来"是最常被问的排查题，也是最多人答偏的题：一上来就 `describe`，翻到 Events 里哪个红字最长就照着重启。其实 `kubectl get pod` 的 STATUS 那一列已经给出了分诊结果，只是很少有人把它当成线索读——它记录的不是错误码，而是**系统当前停在了哪一步**。

上一篇 [排查总览]({{< relref "/posts/2026-12-14-K8s故障排查总览先定位在哪一层再谈为什么" >}})说过：先分层，再归因。这一篇把最常见的那四种状态展开成一条分诊阶梯。

## 一、先读状态：它是进度条，不是错误码

```
STATUS                     说明卡在哪
──────────────────────────────────────────────────────
Pending                    还没调度：调度器没把 Pod 绑到节点
ContainerCreating 长期不停 已调度，节点在准备容器（镜像/卷/网络/配置）
ImagePullBackOff           节点在拉镜像，失败后进入退避
CrashLoopBackOff           容器起来了又退出，kubelet 正在退避重试
Running 但 RESTARTS 在涨  反复被杀（探针、OOM、进程自己退）
```

第一刀只做两件事：

1. `kubectl get pod -o wide` 看 **NODE 列**：为空（`<none>`）说明没走到调度；有节点说明问题在节点和容器侧。
2. `kubectl describe pod` 看末尾 **Events**：每个阶段谁拒绝了你，都会留一条事件。

有了这两条，问题已经从"Pod 起不来"缩小到下面四个分支之一。

## 二、Pending：调度器在说"不"

Pending 的机制很简单：调度器逐节点做过滤（Filter），如果没有任何可行节点，它**不绑定**，Pod 原地等待，并把原因写进 `FailedScheduling` 事件。所以 Pending 几乎总能直接从事件读出来，常见的就四类：

| 事件关键词 | 含义 |
|---|---|
| `Insufficient cpu` / `Insufficient memory` | 节点剩余可分配资源放不下 Pod 的 requests |
| `node(s) didn't match Pod's node affinity/selector`、`had untolerated taint`、`node(s) were unschedulable` | 亲和性、selector、污点容忍不满足，或节点被 cordon |
| `pod has unbound immediate PersistentVolumeClaims` | PVC 没绑定，Pod 在等卷 |
| `didn't match pod anti-affinity rules`、`hostPort` | 反亲和冲突、端口冲突、Pod 数触顶 |

注意资源那一条用的是 **requests** 而不是实际使用率：节点上还有 10G 空闲内存，但已经分配出去的 requests 加起来满了，调度器照样拒绝。这就是 [资源语义]({{< relref "/posts/2026-12-07-资源语义requests-limits-QoS与驱逐" >}})那篇里"请求管调度、限制管生死"的另一面。

**一个反直觉分支：Pending 却连 `FailedScheduling` 都没有。** 说明调度器根本没看过这个 Pod。常见原因：`schedulerName` 写成了不存在的调度器、Pod 被 mutating webhook 加上了永远匹配不上的选择器、或调度器本身没在跑。对象在 apply 阶段就被 ResourceQuota 拒绝的话，则根本不会出现 Pod。

## 三、ImagePullBackOff：节点拉不到镜像

机制：kubelet 通过 CRI（Container Runtime Interface，容器运行时接口）让容器运行时去拉镜像。第一次失败上报的是 `ErrImagePull`；之后 kubelet 按指数退避重试，界面上就变成 `ImagePullBackOff`——"back-off" 是**退避等待**，不是放弃。每次失败原因都在事件里，原文比任何猜测都准：

- `not found` / `manifest unknown`：镜像名或 tag 拼错；
- `401 Unauthorized` / `pull access denied`：认证问题——`imagePullSecrets` 绑到了 ServiceAccount 吗？Secret 与 Pod 在**同一个 namespace** 吗？凭证过期了吗？
- 超时、连接被拒、x509 证书错误：节点到镜像仓库的网络或私有仓库证书问题。

这里有个容易踩的认知坑：**拉镜像是节点干的事，不是控制面干的事。** 你本机 `docker pull` 成功、甚至 API server 所在机器能拉，都不代表某个工作节点能拉。所以认证和网络问题最后一步常常要在节点侧验证。

## 四、CrashLoopBackOff：进程起来了，又退了

这是被误解最多的一个。容器其实**启动成功**了，是进程自己退出，kubelet 按重启策略（Deployment 默认 Always）重启它，间隔从 10 秒起翻倍，上限 5 分钟；退避期间状态显示 `CrashLoopBackOff`。所以它描述的是"重试节奏"，不是"崩溃原因"——原因要去两个地方找：

- `kubectl logs <pod> -p`（previous，看上一次容器实例的日志，不重启前必须看）；
- `kubectl describe pod` 里 `Last State: Terminated` 的 **Reason** 和 **Exit Code**。

退出码是最便宜的线索：

| 退出码 | 含义 | 常见来源 |
|---|---|---|
| 1 | 进程主动报错退出 | 配置错、依赖连不上、参数错 |
| 137 | 128 + 9，被 SIGKILL 杀 | OOMKilled，或被 liveness 探针强杀 |
| 143 | 128 + 15，被 SIGTERM 杀 | 探针失败、滚动更新、被删除 |
| 139 | 128 + 11，段错误 | 原生库崩溃、内存越界 |

还要学会排除两个字面很像的分支：**容器根本没启动起来**（缺 ConfigMap/Secret 的 key、挂载失败）时状态是 `CreateContainerConfigError`，不是 CrashLoop，事件里会写清楚缺什么；日志为空但反复 CrashLoop，往往是入口命令有问题（二进制不存在、架构不匹配），要看 Events 里容器运行时的报错。

## 五、OOMKilled：被内核杀的

记一条机制就够：Pod 的 memory limit 会写进 cgroup（control group，控制组）的硬上限，容器内所有进程的内存之和碰到它，内核的 OOM killer 就会杀掉 cgroup 里的进程——退出码 137，`Last State.Reason` 写着 `OOMKilled`。这和"节点内存不够被驱逐"是两回事：前者是容器越界，后者是节点压力（节点那一篇再展开）。

排查 OOM 有三个常见误判：

- **137 不等于 OOM。** liveness 探针失败也会 SIGKILL 出 137，区别在 `describe` 里是 `OOMKilled` 还是 `Error`，以及 Events 里有没有 `Liveness probe failed`。
- **"limit 设得够大"是感觉，不是证据。** JVM 的 `-Xmx` 只是堆，还有元空间、线程栈、堆外内存；Go 的 GOGC 也会让 RSS 贴着限制走。容器看到的是 cgroup 限额，不是宿主机内存。
- **出事后再 `top` 看不出峰值。** 容器已经重启，内存归零了。峰值要靠监控指标回看（总览篇说的"指标是趋势不是现场"）。

处理方式和区分很重要：如果是 leak 或配置不当，上调 limit 只是把爆炸时间往后推；确认是峰值型负载，再依据实测峰值上调 limit 并同步上调 request。

## 六、命令链：按状态选，不用全敲

```
任意状态
  kubectl get pod -o wide              看 STATUS、NODE、RESTARTS
  kubectl describe pod                 看 Events 和 Last State

Pending（NODE 为空）
  kubectl describe pod | 看 FailedScheduling 事件
  kubectl get nodes                    节点是否 Ready / SchedulingDisabled
  kubectl describe node <node>         看 Allocated resources
  kubectl get pvc                      卷是否 Bound

ImagePullBackOff（NODE 有值）
  kubectl describe pod | 看 Failed to pull image 原文
  kubectl get secret <pull-secret>     核对 registry 与 namespace

CrashLoopBackOff / RESTARTS 在涨
  kubectl logs <pod> -p                上一次容器实例的日志
  kubectl describe pod | 看 Last State 的 Reason 与 Exit Code
  kubectl top pod                      只是当前值，峰值要靠监控回看
```

顺序本身就是纪律：每一条命令都是让假设空间减半，而不是碰运气。尤其是 Pending 分支——在没读 `FailedScheduling` 原文之前就去看 Pod 日志，那里一定是空的。

## 七、面试 30 秒答法

"Pod 起不来"的通用答法，按分诊顺序说：

> 先看 `get pod` 的 STATUS 和 NODE 列，区分是没调度、没拉起来、还是起来又退。Pending 直接读 `FailedScheduling` 事件，通常是 requests 不够、节点约束、或 PVC 没绑定；`ImagePullBackOff` 看事件里的拉取错误，区分镜像名、认证、节点到仓库的网络；`CrashLoopBackOff` 看上一次日志和 `Last State` 的退出码，137 再区分 `OOMKilled` 还是探针强杀。判断完改配置；像镜像名写错、配置缺失这种是永久失败，不应该靠反复重建碰运气，而资源暂时不足这类可以等调度或扩容。

## 八、防复发

- 镜像用不可变 tag 或 digest，避免"昨天能拉今天不能"；
- request/limit 依据监控峰值设置，Java/Go 应用让运行时按容器限额自适应；
- 慢启动的服务加 startupProbe，别让 liveness 在启动阶段误杀；
- 启动时快速校验配置，失败就立刻退出并打清日志，而不是带病跑进 CrashLoop；
- 把 `CreateContainerConfigError` 这类缺配置错误尽量前移到 CI 或启动自检。

## 收口

这四种状态分属三层：Pending 是**调度层**（调度器拒绝），ImagePullBackOff 和 CrashLoopBackOff 是**节点与运行时层**（拉取、启动、重启策略），OOMKilled 是**容器内进程层**（cgroup 限额被内核执行）。记住这条分界，再看到任何异常 Pod 状态，都能先归位再动手。

下一篇换一个对象：Pod 是 Running，但服务就是不通——Service 与 DNS 那条链上的每一跳怎么查。

调度背后的机制见 [调度器怎么选节点]({{< relref "/posts/2026-12-08-调度器怎么选节点Filter-Score与抢占" >}})；状态与退避的层级地图见 [K8s 故障排查总览]({{< relref "/posts/2026-12-14-K8s故障排查总览先定位在哪一层再谈为什么" >}})。
