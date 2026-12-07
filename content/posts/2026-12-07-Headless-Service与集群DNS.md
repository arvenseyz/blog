---
title: "Headless Service 与集群 DNS：把选择权交给客户端"
date: 2026-12-07T11:20:00+08:00
tags:
  - "Kubernetes"
  - "网络"
  - "DNS"
  - "gRPC"
categories:
  - "技术"
---

"Service 有了 VIP 做负载均衡，为什么还要一个没有 VIP 的 Headless Service？"

因为 VIP 的负载均衡是**连接级**的：一条 TCP 连接在 DNAT 那一刻就被钉死在一个后端，之后这条连接上跑多少请求都只打这一个 Pod。对 HTTP/2、gRPC 这类长连接协议，这等于没有负载均衡。

Headless Service 的解法不是"换一种转发"，而是**放弃转发**：DNS 直接返回所有 Pod 的地址，让客户端自己选。

## 一、Headless 是什么

```yaml
kind: Service
metadata:
  name: user-service-headless
spec:
  clusterIP: None        # ← 唯一的区别
  selector:
    app: user
  ports:
  - port: 8080
```

`clusterIP: None` 之后：

- 不再分配 VIP，kube-proxy 不为它生成任何转发规则
- CoreDNS 对这个名字返回**全部 Ready 的 Pod IP**（一条 A 记录多个值）
- 客户端拿到的是一组真实地址，直连 Pod，中间没有任何改写

## 二、四种 DNS 记录形态

同一个命名空间下，不同 Service 的解析结果完全不同：

| Service 类型 | 记录 | 解析结果 |
|---|---|---|
| 普通 ClusterIP | A | 一个 VIP，如 `10.96.0.15` |
| Headless | A（多值） | 全部 Ready Pod IP，如 `10.244.1.7`、`10.244.2.9` |
| 任意带命名端口的 Service | SRV | `_8080._tcp.user-service.default.svc.cluster.local` → 主机名+端口 |
| ExternalName | CNAME | 指向外部域名，如 `db.example.com` |

**注意 DNS 只包含 Ready 的 Pod。** 这就是 Headless 的健康检查机制：readinessProbe 不通过的 Pod 不出现在解析结果里，客户端不会连到它。如果有特殊需要（比如有状态集群的成员发现），可以用 `publishNotReadyAddresses: true` 把未就绪的地址也发出去。

## 三、为什么要自己选：gRPC 的案例

gRPC 基于 HTTP/2，一条连接上并发跑所有请求，天然是长连接。如果用 ClusterIP：

```
客户端 ──── 一条 HTTP/2 连接 ────→ VIP ──DNAT──→ Pod A
                                            （所有请求都在 A 上）
Pod B、Pod C 空闲
```

正确做法是 Headless + 客户端负载均衡：

```
客户端 ── DNS 拿到 [10.244.1.7, 10.244.2.9, 10.244.3.4]
       └─ 每条子连接轮询到不同 Pod
```

以 grpc-go 为例，两行配置就够了：

```go
conn, _ := grpc.NewClient(
    "dns:///user-service-headless.default.svc.cluster.local:8080",
    grpc.WithDefaultServiceConfig(`{"loadBalancingConfig":[{"round_robin":{}}]}`),
)
```

`dns:///` 让 grpc-go 用 DNS resolver 解析出全部地址，`round_robin` 在地址间轮询建立子连接。

### 一个真实的迁移案例

我们内部有个基于 `grpcx.Pool` 的封装，原本做的是"手搓客户端负载均衡"：每 3 秒轮询一次 DNS，给每个 Pod IP 维护 `pod_conn_num` 条连接，调用时取一条。实际读代码后发现：

- 它根本不是连接池：取出的连接用完立即归还，不存在独占，每个 Pod 多条连接零收益
- 服务端没开 `MaxConcurrentStreams`（grpc-go 默认无限流），单连接多路复用完全够用
- 轮询重建时旧连接不关闭，每次下游发布，每个客户端实例会泄漏一批连接

迁移到 `grpc.NewClient("dns:///"+target)` + `round_robin` 之后，一个 ClientConn 搞定所有后端，连接数从几十条降到个位数。

前提是下游是 **headless Service**——否则 DNS 只返回一个 VIP，round_robin 拿到的"多个地址"其实是一个，退化回连接级负载均衡。

### DNS resolver 的重解析行为

一个容易误解的点：grpc-go 的 dns resolver **不会无条件周期性重解析**。它主要靠两种触发：

- 子连接失败时触发 `ResolveNow`
- 重解析有 30 秒的最小间隔限制

所以新 Pod 扩出来被客户端发现，依赖的是"连接失败驱动 + 30 秒下限"，而不是"3 秒轮询"。对发布场景（旧 Pod 下线导致连接失败）这个机制反而更快；对纯扩容场景，客户端发现新地址会稍慢一些。这是选型时要清楚的取舍。

## 四、集群 DNS 的解析规则

CoreDNS 的解析行为由 Pod 内 `/etc/resolv.conf` 决定：

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

`ndots:5` 的含义：**如果查询的名字里点的数量少于 5，先依次拼接 search 域尝试**。

所以应用里写 `user-service`（0 个点）时，实际会按顺序查询：

```
user-service.default.svc.cluster.local.  ← 先试这个，命中就停
user-service.svc.cluster.local.
user-service.cluster.local.
user-service.
```

**这意味着一次跨命名空间访问可能产生 6 次无效 DNS 查询。** 高 QPS 服务有两个优化手段：

1. 写全限定名 `user-service.default.svc.cluster.local`（4 个点仍 < 5，还会拼 search 域……所以更彻底的是**
2. 末尾加尾点**：`user-service.default.svc.cluster.local.` —— 尾点表示这是绝对域名，resolver 跳过 search 列表，一次查询命中

跨命名空间调用频繁的服务，这一条能显著降低 DNS 压力。

## 五、什么时候用 Headless，什么时候不用

| 场景 | 选择 |
|---|---|
| 短连接 HTTP 服务，后端无状态 | 普通 ClusterIP，简单够用 |
| gRPC / 长连接，需要客户端分摊 | Headless + 客户端 LB |
| 有状态集群，成员需要互相发现（Kafka、ZooKeeper、MySQL 主从） | Headless + 每个 Pod 的稳定 DNS 名 |
| 需要连"某一个特定实例" | Headless（StatefulSet 的 `pod-name.service-name` 记录） |

StatefulSet 天然配合 Headless：`mysql-0.mysql-headless.default.svc.cluster.local` 永远指向 `mysql-0` 这个 Pod，这是"稳定身份"在网络层的体现。

## 收口

Headless 不是"简化版 Service"，而是**另一种职责**：

- ClusterIP：把选择权收归内核，客户端无感，适合短连接
- Headless：把选择权交给客户端，适合长连接和有状态场景

代价也很明确：客户端必须自己实现健康感知、重连、分摊策略。**Headless 只是把地址给你，怎么用是你的事。**

系列导读见 [K8s 网络体系总览]({{< relref "/posts/2026-12-07-K8s网络体系总览从PodIP到对外暴露" >}})。
