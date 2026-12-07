---
title: "PV、PVC 与 StorageClass：需求、记录与配方"
date: 2026-12-07T10:40:00+08:00
tags:
  - "Kubernetes"
  - "存储"
  - "PV"
  - "PVC"
  - "StatefulSet"
categories:
  - "技术"
---

"PVC 是抽象，PV 是实现，对吧？"

这句话把关系说反了。**PV 里没有一行"怎么挂载"的逻辑**，它只有 ID、参数和拓扑约束——它是一个**登记记录**，不是一个实现。

这篇把这三个对象的关系彻底理清：谁提需求、谁是记录、谁是配方；然后是两个最容易出事故的点：回收策略和 StatefulSet 的 PVC 生命周期。

## 一、先纠正：PV 是记录，不是实现

看一个真实的 PV：

```yaml
kind: PersistentVolume
metadata:
  name: pvc-9f3a1c2b-....
spec:
  capacity: { storage: 100Gi }
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Delete
  csi:
    driver: ebs.csi.aws.com              # 找谁
    volumeHandle: vol-0a1b2c3d4e5f6789   # 哪一块
    fsType: ext4                         # 怎么格式化
  nodeAffinity: ...                      # 在哪能用
```

`driver` 是**服务名**，`volumeHandle` 是**实例 ID**，`volumeAttributes` 是**调用参数**。K8s 按名字找到驱动进程，把 ID 传过去，驱动去做真正的操作。这和 gRPC 的服务发现 + RPC 是同一个模型。

两个可以立刻验证的证据：

1. `reclaimPolicy: Retain` 时 `kubectl delete pv`，**云上的盘和数据原封不动**
2. 手写一份 PV yaml 指向一块已有的盘，不需要任何代码，Pod 就能挂上

**所以实现写在两处**：厂商的 CSI 驱动代码（跑在集群里的两个工作负载）、后端存储系统本身。K8s 里只有记录和编排。

## 二、三个对象的分工

```
PVC（命名空间级）      "我要 100Gi、单节点读写、SSD 档"
   │  引用
StorageClass（集群级）  "这类存储怎么建：用哪个驱动、什么参数、什么回收策略"
   │  供给
PV（集群级）            "这块具体存储存在：ID、参数、拓扑"
   │  绑定 1:1
PVC                    Bound
```

关系要说准：

- **PVC ↔ PV 是绑定**：一对一、排他、有状态机（Pending → Bound）
- **PVC ↔ StorageClass 是引用**：一个外键，多对一，SC 不持有任何 PVC 列表

## 三、StorageClass：存储的"产品目录"

```yaml
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "6000"
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

| 字段 | 决定什么 |
|---|---|
| `provisioner` | 找哪个 CSI 驱动 |
| `parameters` | 建什么样的卷（值必须是字符串，数字会报错） |
| `reclaimPolicy` | **删 PVC 时数据是否被删** |
| `volumeBindingMode` | 立即建卷，还是等 Pod 调度后再建 |
| `allowVolumeExpansion` | 能不能扩容 |

同一个驱动可以被多个 SC 引用，差别只在参数——这就是"产品档位"：`gp3 通用盘`、`io2 数据库盘`、`st1 归档盘` 背后是同一条生产线。

**关键时序：SC 的信息在建卷时被"抄"到 PV 上，之后两者脱钩。** 改 SC 的参数不影响已创建的 PV；改 SC 的 reclaimPolicy 也不影响存量。想给老数据换档位，只能新建 PVC + 迁移数据。

## 四、storageClassName 的三态

这是 K8s API 里少见的"三态字段"：

| PVC 写法 | 含义 |
|---|---|
| `storageClassName: fast-ssd` | 指定 SC，动态供给 |
| **字段不写** | 用集群的默认 SC |
| **`storageClassName: ""`** | **显式禁用动态供给**，只匹配静态 PV |

"不写"和"写空字符串"完全不同。默认 SC 由注解标记（`storageclass.kubernetes.io/is-default-class: "true"`），且：

- 只能有一个默认；同时存在多个时，**不带 SC 的新 PVC 会创建失败**
- 默认值是在 **PVC 创建时**由 admission 填进去的——改默认 SC **不影响已存在的 PVC**

## 五、回收策略与三个"删除"

`reclaimPolicy` 最终写在 **PV** 上，不是 PVC 上。所以有个保命操作：想保住某块盘，直接 patch 那个 PV 为 `Retain`，不用动 SC：

```
kubectl patch pv pvc-9f3a1c2b... -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

三个删除的后果：

| 操作 | 结果 |
|---|---|
| 删 Pod | 卸载，PVC/PV/数据都在 |
| 删 PVC | `Retain`：PV 变 Released，数据在；`Delete`：**驱动调云 API 删除后端存储** |
| 删 PV | 通常由系统按策略自动执行 |

`Delete` 策略下，`pvc-protection` finalizer 只在**还有 Pod 在用**时保护 PVC。**应用已停，保护就不存在**——这是经典事故的入口：

> 发布时把 StatefulSet 缩到 0，接着有人 `kubectl delete pvc -l app=mysql`——没有 Pod 在用，finalizer 放行，生产库的盘被删除。

防御：数据库类 SC 一律 `Retain`；生产 SC 收紧 RBAC；备份落到独立存储系统。

## 六、访问模式：为什么云盘只能是 RWO

| 模式 | 含义 | 现实约束 |
|---|---|---|
| `ReadWriteOnce` (RWO) | **单节点**读写 | 同节点多 Pod 可共用，跨节点不行 |
| `ReadOnlyMany` (ROX) | 多节点只读 | 块设备基本做不到；NFS 可以 |
| `ReadWriteMany` (RWX) | 多节点读写 | 必须有共享文件系统（NAS/CephFS） |
| `ReadWriteOncePod` (RWOP) | 单 Pod 读写 | 较新版本才稳定 |

云盘天生 RWO，两层原因：块设备同一时刻只能 attach 到一台机器；ext4/xfs 是单机文件系统，内核里根本没有多机协调写的逻辑。**RWX 靠的是背后的共享文件系统，不是 K8s 的魔法。**

## 七、StatefulSet：PVC 跟着身份走

```yaml
kind: StatefulSet
spec:
  serviceName: mysql-headless
  replicas: 3
  volumeClaimTemplates:
  - metadata: { name: data }
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: fast-ssd
      resources: { requests: { storage: 100Gi } }
```

生成三条 PVC：`data-mysql-0`、`data-mysql-1`、`data-mysql-2`。三条规则：

1. **Pod 名稳定**：`mysql-0` 删了重建还是 `mysql-0`
2. **PVC 跟着身份走**：调度到任何节点，挂的永远是 `data-mysql-0`
3. **缩容不删 PVC**：`replicas: 3 → 1`，`mysql-1/2` 的 Pod 删掉，**PVC 保留**

第 3 条是故意的，但经常坑人：缩容后没人清理的 PVC 和云盘会一直计费，攒到资产盘点时才被发现。

## 收口

三句话：

1. **PVC 是需求，PV 是登记记录，StorageClass 是配方**
2. **PV 里的 `driver` 是服务名、`volumeHandle` 是实例 ID，实现不在 K8s 里**
3. **删除的语义由 `reclaimPolicy` 决定，事故多发于此**

系列导读见 [K8s 存储体系总览]({{< relref "/posts/2026-12-07-K8s存储体系总览容器没有硬盘之后" >}})。
