---
title: "把服务暴露出去：NodePort、LoadBalancer 与 MetalLB"
date: 2026-12-07T11:30:00+08:00
tags:
  - "Kubernetes"
  - "网络"
  - "NodePort"
  - "负载均衡"
categories:
  - "技术"
---

"NodePort 就是给节点开个端口，把流量转给本机的 Pod 吧？"

前半句对，后半句错。NodePort 的规则在**每一台节点**上都存在，而流量**不限于本机 Pod**——你访问任意一台节点的 IP 加端口，都可能被转发到集群里另一台节点上的 Pod。

这篇把"集群内外互通"的三种手段讲清楚：NodePort 的真实机制、LoadBalancer 在它之上加了什么、以及裸金属环境里没有云厂商时用什么（MetalLB）。

## 一、四种 Service 类型

| 类型 | 作用 | 典型场景 |
|---|---|---|
| ClusterIP | 集群内虚拟 IP | 内部服务互调（默认） |
| NodePort | 每台节点开一个端口 | 临时调试、自建 LB 的后端、无云环境 |
| LoadBalancer | 在前端加一个真正的负载均衡器 | 生产环境对外暴露 |
| ExternalName | DNS CNAME，不涉及转发 | 把集群内名字指向外部服务 |

它们不是四个并列的东西，而是一条**叠加链**：

```
ClusterIP  ← 基础
   └── NodePort = ClusterIP + 每节点端口规则
          └── LoadBalancer = NodePort + 外部负载均衡器
```

## 二、NodePort 的真实机制

```yaml
kind: Service
spec:
  type: NodePort
  ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30080
```

四个事实：

**1. 规则存在于每一台节点上，不是某一台**

kube-proxy 在每个节点写入相同的规则。所以 `192.168.1.10:30080`、`192.168.1.11:30080`、`192.168.1.12:30080` 全都可用——**没有"入口节点"这个概念**，你在哪台机器上敲都行。

**2. 端口是"规则"不是"监听"**

节点上没有进程在 `30080` 上 listen。`ss -lntp` 看不到。它的实现方式是在内核里对目的端口为 30080 的包做 DNAT。所以严格说它不是"打开了端口"，而是"匹配了这个端口的包被改写"。

**3. 转发目标是全集群的 Ready Pod，不限本机**

`192.168.1.10:30080` 的包可能被转给 `10.244.2.9`——在另一台节点上的 Pod。这意味着：

- 入口节点和出口节点之间多了一跳网络
- 源 IP 默认被 SNAT 成入口节点地址（否则回包路由不对称）

**4. 没有入口负载均衡，也没有入口健康检查**

流量打到哪台节点取决于你的 DNS/客户端，节点之间不协调。如果某台节点挂了，客户端要自己换节点（DNS 多 A 记录或外部 LB 的健康检查）。

NodePort 做的只有一件事：**每条新连接从后端列表里挑一个 Pod**。

## 三、源 IP 问题与 externalTrafficPolicy

默认 `externalTrafficPolicy: Cluster` 下，源 IP 会丢失（被 SNAT）。要保留源 IP：

```yaml
spec:
  externalTrafficPolicy: Local
```

代价：

| | Cluster（默认） | Local |
|---|---|---|
| 可路由后端 | 全集群任意 Pod | **仅本节点上的 Pod** |
| 源 IP | 丢失（SNAT） | 保留 |
| 多一跳 | 可能跨节点 | 无 |
| 某节点无本地 Pod | 仍可转发 | **返回 503** |
| 适用 | 通用 | 需要真实客户端 IP、入口层做健康检查 |

`Local` 模式下，外部负载均衡器必须知道"哪台节点上有 Pod"，所以 kube-proxy 会为它分配一个 `healthCheckNodePort`，LB 只把流量发给健康的节点。

## 四、LoadBalancer：在 NodePort 之上加什么

```yaml
kind: Service
spec:
  type: LoadBalancer
```

它不改变转发机制，只是**在 NodePort 前面加了一个真正的负载均衡器**：

```
客户端 ──→ 公网 IP（LB）──→ 选一台节点:NodePort ──→ 选一个 Pod
              ↑ 第一层选择            ↑ 第二层选择
```

两层选择互相独立：LB 只负责把包分给节点，节点上的 kube-proxy 再选 Pod。LB 通常配有节点健康检查，节点挂了自动摘除。

谁负责创建这个 LB？**不是 kube-apiserver，而是 cloud-controller-manager（云上）或专门的 LB 控制器**。它 watch `type=LoadBalancer` 的 Service，调云 API 创建负载均衡器、配置监听和后端，然后把分配到的 IP 写回 `status.loadBalancer.ingress`。

两种实现模式值得区分：

- **实例模式**：LB 的后端是"节点 + NodePort"（绝大多数云厂商的默认方式）
- **Direct Pod 模式**：LB 直接以 Pod IP 为后端（如 AWS NLB 的 IP target、Cilium 的 LB IPAM），少一跳

### 节点 IP 是真的，但不一定是公网 IP

这里经常混淆三样东西：

| 地址 | 在哪 | 是否公网可达 |
|---|---|---|
| 节点 IP（如 `192.168.1.10`） | 节点物理网卡 | 取决于 VPC 路由、安全组、是否有 EIP |
| EIP | **不在任何网卡上**，是 NAT 映射 | 是 |
| LoadBalancer IP | LB 实例/虚拟 IP | 通常是 |

所以"给节点开个 NodePort 就能从公网访问"是个常见误解——只在节点本身有公网地址（或有 EIP 且安全组放行）时成立。

## 五、裸金属怎么办：MetalLB

云上 `type: LoadBalancer` 有云厂商实现；自建集群里没人给你建 LB，Service 会永远卡在 `<pending>`。MetalLB 补的就是这一块。

两种工作模式：

**L2 模式（ARP/NDP）**

- 从地址池里分配一个 VIP，选定**一个节点**作为入口
- 该节点通过 ARP 宣告"这个 IP 在我这"，二层网络里的流量自然打到它
- 节点挂了，VIP 漂到另一个节点
- 缺点：带宽受单节点网卡限制，没有真正的多节点分流

**BGP 模式**

- 节点与上游路由器建立 BGP 会话，宣告 VIP 的 /32 路由
- 路由器 ECMP 到多个节点，真正的多路径
- 需要网络设备配合

两个工程细节：

- L2 模式在 IPVS 模式下需要开启 **strictARP**（`kube-proxy --ipvs-strict-arp`），否则节点会响应不属于它的 ARP 请求
- MetalLB 常被称为"纯软件 LB"，这个说法不准确：**控制面是软件，数据面是寄生在节点上的**——L2 模式借用一个节点的网卡和 ARP，带宽、故障域都跟那台节点绑定

## 六、怎么选

| 环境 | 推荐 |
|---|---|
| 云上生产 | `type: LoadBalancer` + `externalTrafficPolicy: Local`（配合 LB 健康检查） |
| 云上临时调试 | NodePort |
| 自建/裸金属 | MetalLB（有 BGP 条件优先 BGP） |
| 只需要七层入口 | 不必直接用 NodePort/LB，交给 Ingress Controller，它内部会创建对应的 Service |

## 收口

三者的关系是一条叠加链，不是三个方案：**ClusterIP 提供稳定地址，NodePort 把它暴露到节点，LoadBalancer 把节点前面再加一层真正的分流和健康检查。** 每一层都在补上一层的缺口——NodePort 补了"集群外可达"，LoadBalancer 补了 NodePort 缺失的入口级负载均衡和节点健康检查。

系列导读见 [K8s 网络体系总览]({{< relref "/posts/2026-12-07-K8s网络体系总览从PodIP到对外暴露" >}})。
