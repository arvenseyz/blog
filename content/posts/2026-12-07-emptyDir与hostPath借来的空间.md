---
title: "emptyDir 与 hostPath：两种\"借来\"的空间"
date: 2026-12-07T12:00:00+08:00
tags:
  - "Kubernetes"
  - "存储"
  - "emptyDir"
  - "hostPath"
categories:
  - "技术"
---

"emptyDir 和 hostPath 不都是挂节点上的目录吗，有什么区别？"

它们物理上确实都落在节点，但**生命周期、调度语义、安全边界完全不同**：emptyDir 是"Pod 内部的一块草稿纸"，hostPath 是"在容器里开一个通往节点文件系统的窗口"。放在一起讲，正好看清"临时"和"借来"的边界在哪。

## 一、emptyDir 落在哪

Pod 调度到节点后，kubelet 创建一个目录：

```
/var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~empty-dir/<volume名>/
```

然后 bind mount 进容器。默认情况下，它和这些东西**共用同一个分区**：

- 节点操作系统
- 镜像和容器可写层（`/var/lib/containerd`）
- 容器日志（`/var/log/pods`）

所以一个 Pod 往 emptyDir 写满，是在和系统盘、镜像、日志抢空间。

## 二、约束的真相：sizeLimit 不是硬限

```yaml
volumes:
- name: cache
  emptyDir:
    sizeLimit: 1Gi
```

| 类型 | sizeLimit 的实际效果 |
|---|---|
| 默认（节点磁盘） | **不是硬限**。写入不会被拦截；kubelet 只把它当作驱逐时的排序依据 |
| `medium: Memory`（tmpfs） | 是硬限，直接变成 tmpfs 的 `size=` 挂载参数 |

内存型的实际大小是 `min(sizeLimit, Pod 内所有容器 memory limits 之和)`；不设 sizeLimit 时，默认取**节点内存的一半**。而且 tmpfs 的页记在 Pod 的内存账上——写多了是 **OOMKill**，不是磁盘驱逐。

### 磁盘型 emptyDir 写满之后

1. `nodefs.available < 10%` 或 `inodesFree < 5%` → 节点进入 `DiskPressure`
2. kubelet 按 QoS 排序开始驱逐：BestEffort 先死，**不看是谁把盘写满的**
3. 驱逐速度赶不上写入速度时：kubelet 写不了自身状态 → 节点 `NotReady` → **整台节点的 Pod 全部重调度**

注意 inode 那条：写几百万个 1KB 小文件，空间还剩 80%，节点照样进入 DiskPressure。

**"K8s 为什么不给 emptyDir 一个真正的磁盘配额"**，这个问题背后是 cgroup 的一个结构性空缺，在 [local PV 与 cgroup 管不了的磁盘容量]({{< relref "/posts/2026-12-07-localPV与cgroup管不了的磁盘容量" >}}) 里单独讲。

## 三、hostPath：固定目录，但不是 emptyDir 的变体

```yaml
volumes:
- name: varlog
  hostPath:
    path: /var/log
    type: Directory
```

三处本质差异：

| | emptyDir | hostPath |
|---|---|---|
| 谁创建 | kubelet 自动创建，每 Pod 私有 | **没人创建**（除非 `DirectoryOrCreate`） |
| 谁删除 | Pod 删除时一起删 | **没人删**，永久留在节点上 |
| 调度感知 | 不需要（每次都是空的） | **完全不感知**，调度器不知道目录只在一台机器上 |

第三行是最要命的。`DirectoryOrCreate` 的行为：

- Pod 被调度到节点 A → 目录存在，数据正常
- Pod 被调度到节点 B → kubelet **静默建一个空目录**，应用以为是全新实例

**数据静默分叉，而且没有任何报错。** 所以如果一定要用 hostPath，`type` 应该写 `Directory`——宁可 Pod 起不来，也不要静默建空目录。

另外 hostPath 有一个隐藏属性：**不计入 `ephemeral-storage` 记账**。K8s 只统计容器可写层、日志和 emptyDir，一个 Pod 往 hostPath 写 200G，在额度体系里它的用量是 0。

## 四、hostPath 与 DaemonSet：为什么天然适配

hostPath 的核心缺陷是"存储位置是节点属性，调度器看不见"。DaemonSet 把这个前提消掉了：

- 每个（符合条件的）节点上都跑一个 Pod
- 控制器显式设置 `spec.nodeName`，Pod 与节点的绑定是稳定的
- "用哪台机器的盘"这个问题不再存在

更本质的一点：**这类工作负载通过 hostPath 传递的不是业务数据，而是节点环境本身**——日志采集器读 `/var/log`、监控 agent 读 `/proc`、CNI 读 `/var/run/netns`、CSI 节点插件读 `/dev`。这些数据本来就属于节点，丢了是应该的。

但要注意：**目录不是 DaemonSet 建的**。DaemonSet 只保证"每台节点都有 Pod 跑"，目录的存在性得靠节点初始化（镜像、cloud-init、MachineConfig）。K8s 没有"节点初始化"这个原语，这是这个组合里唯一需要集群外补齐的一环。

## 五、决策三问

一个目录要不要用、用哪个：

1. **丢了会疼吗？** 疼 → PV，两个都别用
2. **需要跨 Pod 或跨副本共享吗？** 需要 → RWX 类型的 PV
3. **数据是"节点的"还是"我的"？** 节点的（日志、设备、运行时状态）→ hostPath；我的 → 用 PV

三问之外，量级也要有数：单个 emptyDir 的峰值建议控制在 **MiB 到几百 MB**，并且显式设置 `sizeLimit`。稳定超过 1GiB，就该考虑 local PV 了——真正的问题不是"量大"，而是"你已经没办法给它设边界"。

## 收口

- **emptyDir**：Pod 的草稿纸。生命周期等于 Pod，介质是节点盘或内存，有软边界但没硬配额
- **hostPath**：节点的窗口。生命周期等于节点，调度不可见，没有归属、没有清理

两者都不解决"数据不能丢"的问题。需要数据活过 Pod 迁移的那一刻，就该进入 PV/PVC 的世界了。

系列导读见 [K8s 存储体系总览]({{< relref "/posts/2026-12-07-K8s存储体系总览容器没有硬盘之后" >}})。
