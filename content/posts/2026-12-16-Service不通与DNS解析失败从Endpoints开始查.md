---
title: "Service 不通与 DNS 解析失败：从 Endpoints 开始查"
date: 2026-12-16T17:15:00+08:00
tags:
  - "Kubernetes"
categories:
  - "技术"
---

Pod 是 Running，但一调 Service 就是 `connection refused`、`i/o timeout` 或者 `no such host`。这类题的陷阱在于它看起来像一个网络问题，于是很多人一上来就 `tcpdump`、改 CoreDNS、重启 CNI——方向对了，但顺序全反。

上一篇 [Pod 起不来]({{< relref "/posts/2026-12-15-Pod起不来Pending-ImagePullBackOff-CrashLoopBackOff与OOMKilled" >}})讲的是**对象还没跑起来**；这一篇讲对象跑起来了，但**从名字到进程的那条翻译链断了一节**。

## 一、先把"不通"拆成四跳

回忆 [Service 与 ClusterIP]({{< relref "/posts/2026-12-07-Service与ClusterIP一个不存在的IP" >}})那张图：ClusterIP 不是一个设备，而是一条规则。完整链路有四个断点：

```
调用方 ──①解析域名──▶ CoreDNS ──②返回 ClusterIP──▶ 调用方
       ──③连 ClusterIP──▶ kube-proxy 的 DNAT 规则 ──▶ 4 跳
       ──④落到某个后端 Pod 的端口，被监听、被放行
```

任何一跳断了，应用看到的都只是"不通"。分诊的第一刀只需要做一次对照实验：**用 ClusterIP 能通吗？用域名能通吗？**

- 域名不行、IP 行 → 断点 ①：DNS 层；
- IP 和域名都不行 → 断点 ②③④：Service 没后端、规则没下发、或后端没监听；
- 先别 `ping` ClusterIP。ClusterIP 只是 iptables/IPVS 规则里的一个虚拟地址，没有谁会回应 ICMP，**ping 不通是正常现象**，不能作为判据。

## 二、最便宜的一刀：Endpoints 是不是空的

`kubectl get endpoints <svc>`（或更新的 `endpointslices`）比任何抓包都快。它直接回答"kube-proxy 有没有后端可指"。空的原因几乎都在这四条里：

| 原因 | 说明 |
|---|---|
| selector 不匹配 | 最常见的人为错误：Service 的 selector 与 Pod 的 labels 错一个字、错一个版本 |
| Pod 没 Ready | Endpoints 默认只收录 Ready 的后端；readinessProbe 失败或没配好，Pod 在列表里但不在 Endpoints 里 |
| 端口对不上 | Service 的 targetPort 与容器实际监听端口不一致（containerPort 只是声明，不是监听） |
| 没写 selector | ExternalName 类型或手工维护 Endpoints 的 Service，需要看对应配置 |

还有一个容易混的：Service 存在、Endpoints 也有，但请求还是失败——这时**断点在 ③④**，别再盯着 selector 看了。

## 三、DNS 解析失败：查名字之前先查环境和策略

现象通常是 `no such host`、`server misbehaving` 或 `i/o timeout`（后者常见于解析超时）。按代价从小到大：

1. **从同一个 Pod 里直接解析**：`nslookup <svc>` 或 `<svc>.<ns>.svc.cluster.local`。distroless 镜像里没有工具，就在同 namespace 起一个临时调测 Pod 来测。
2. **名字写对了吗**：简写 `svc` 只在同一 namespace 有效；跨 namespace 至少要 `svc.ns`，最稳的是完整域名 `svc.ns.svc.cluster.local`。这是跨 namespace 调不通最常见的低级原因。
3. **Service 本身存在吗、类型对吗**：Headless Service（`clusterIP: None`）解析出的是 Pod IP 而不是 ClusterIP；没有就绪后端时直接返回 NXDOMAIN——见 [Headless Service 与集群 DNS]({{< relref "/posts/2026-12-07-Headless-Service与集群DNS" >}})。
4. **CoreDNS 还活着吗**：`kubectl get pods -n kube-system -l k8s-app=kube-dns`，看副本数、重启次数、日志。CoreDNS 自己挂了，全集群的解析一起挂。
5. **DNS 包被拦了吗**：一旦某个 NetworkPolicy 选中了 Pod，流量就从默认放行变成白名单。只写了 ingress 规则却忘了 egress 放行 53 端口（UDP 和 TCP），表现就是解析超时。
6. **偶发慢而非不通**：`/etc/resolv.conf` 里默认 `ndots:5` 加一串 search 域名，带点的外部域名会先把每个 search 后缀试一遍，全部 NXDOMAIN 后才按原名解析——所以外部域名第一次解析偶发多出几秒是机制，不是抖动。

## 四、名字能解、ClusterIP 也不通：看报错形态和策略

到了这一层，两个报错要分开对待，它们指向完全不同的位置：

- **`connection refused`**：包到了某台主机，但那个端口上没有进程监听。看 targetPort 是否写错、应用是否只绑定在 `127.0.0.1`（容器里只监听 loopback，同 Pod 内能通，从外面永远不通）、后端容器是否挂了。
- **`i/o timeout`**：包被丢了，没人回。看 NetworkPolicy 是否拦了、节点上 kube-proxy 规则是否还在（`iptables-save | grep <ClusterIP>` 或 `ipvsadm -Ln`）、CNI/kube-proxy 是否异常。

另外两种"看起来像网络、其实是状态"的情况：

- **readiness 与滚动**：滚动更新期间后端在变，请求间歇失败，先看 Endpoints 里后端数量是否在频繁抖动；
- **conntrack 缓存**：后端 Pod 重建，旧连接记录还在，短暂打到已消失的地址，表现为偶发超时，通常几十秒自愈，不是配置问题。

## 五、外层不通时，别从外往里猜

如果是 NodePort、LoadBalancer 或 Ingress 暴露的服务，先确认**集群内直接调 ClusterIP 通不通**。集群内都不通，外面的一律不用看；集群内通而外面不通，才轮到 Ingress 规则、Service 端口映射、云 LB 健康检查。这与总览里"先圈影响面、每层只回答自己的问题"是同一条纪律。

## 六、现象速查表

| 应用侧现象 | 最可能的断点 |
|---|---|
| `no such host` | 名字或 namespace 写错、Service 不存在、CoreDNS 异常 |
| 解析阶段 `i/o timeout` | CoreDNS 不可达、NetworkPolicy 拦了 53、ndots 多轮搜索超时 |
| `connection refused` | targetPort 写错、应用只监听 `127.0.0.1`、后端没在监听 |
| 连接阶段 `i/o timeout` | NetworkPolicy 拦截、kube-proxy 规则缺失、节点网络问题 |
| 偶发超时、几十秒自愈 | 滚动更新期间 Endpoints 抖动、conntrack 缓存旧地址 |
| Endpoints 列在、但请求始终失败 | 资源本身存在，问题在 ③④：规则、监听地址或策略 |

## 七、命令链

```
先圈断点
  kubectl get svc <svc> -o yaml             看 ClusterIP、selector、ports
  kubectl get endpoints <svc>               是否为空、后端是不是预期的 Pod
  kubectl get endpointslices -l kubernetes.io/service-name=<svc>

空 / 后端不对
  kubectl get pods --show-labels            对照 selector
  kubectl describe pod <pod>                Ready 条件、readiness 探针结果

域名不通（IP 通）
  kubectl exec <pod> -- nslookup <svc>.<ns>
  kubectl get pods -n kube-system -l k8s-app=kube-dns
  kubectl logs -n kube-system -l k8s-app=kube-dns

IP 也不通
  kubectl get networkpolicy -A               是否有策略选中了该 Pod
  kubectl get pods -n kube-system | grep kube-proxy
  kubectl describe pod <backend>             targetPort 与容器实际端口、监听地址
```

## 八、面试 30 秒答法

> 先问清方向：谁调谁、什么报错。第一刀看 Service 的 Endpoints：空的，九成是 selector 不匹配、Pod 没 Ready 或 targetPort 对不上；非空的，做一次对照——用 ClusterIP 通但域名不通是 DNS 层，查名字是否跨 namespace 写全、CoreDNS 是否正常、NetworkPolicy 是否拦了 53；IP 也不通就看容器监听地址和 NetworkPolicy，并用报错区分：`connection refused` 说明到了主机没进程监听，`i/o timeout` 说明包被丢了。另外 ClusterIP ping 不通是正常的，不作为判据。

这段答法的骨架和总览里的模板一致：现象 → 一份最便宜的证据（Endpoints）→ 按对照实验劈开两种可能 → 最后才提机制。

## 九、防复发

- 每个后端 Service 都配 readinessProbe，否则未就绪的 Pod 也会进 Endpoints；
- selector 与 Deployment 的 labels 尽量用 Helm 模板同源生成，不手抄；
- 有 NetworkPolicy 的集群里，默认放行 DNS（UDP/TCP 53）要写进基线；
- 应用监听 `0.0.0.0` 而不是 `127.0.0.1`；
- 对"Endpoints 数量为 0"加告警，比等业务报障快得多。

## 收口

Service 的整条链只有两句话：**DNS 把名字翻译成 ClusterIP，kube-proxy 把 ClusterIP 翻译成某个 Pod IP。** 排查就是找出哪一步翻译丢了：空 Endpoints 是第一刀，refused 与 timeout 之分是第二刀。

下一篇换视角：Pod 本身没坏，但**节点**出了问题——NotReady、压力驱逐、drain 卡住。
