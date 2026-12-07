---
title: "Ingress 与 Gateway API：接口、实现与适配器"
date: 2026-12-07T11:40:00+08:00
tags:
  - "Kubernetes"
  - "网络"
  - "Ingress"
  - "Gateway API"
  - "Kong"
categories:
  - "技术"
---

"入口这块，用 Ingress 还是用 Kong？"

这个问法本身就错位了。**Ingress 是一份接口规范，Kong 是一个实现了它的产品**——两者不在一个层面上，就像问"用 HTTP 还是用 nginx"。

先把四层和七层的分工说清楚，再把"接口、产品、适配器"这三层拆开，最后看 Gateway API 为什么存在。

## 一、为什么需要七层入口

NodePort 和 LoadBalancer 都是四层转发：**只看 IP 和端口，不看内容**。于是：

- 一个 443 端口要承载十个域名的服务，四层做不到按域名分流
- 想按 `/api/v1/*`、`/static/*` 分给不同后端，做不到
- TLS 证书集中管理、灰度、限流、鉴权，这些都需要看懂 HTTP

所以集群边缘需要一个**七层代理**：它监听 80/443，解析 HTTP/gRPC，按规则把请求转发到后端的 Service。

问题是：这个代理有十几种实现（nginx、Envoy、Traefik、HAProxy、APISIX……），K8s 该怎么统一配置它们？

## 二、Ingress：一份配置规范，不是一个组件

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

**这个 YAML 不会自己生效。** 它只是声明"我希望这样路由"，真正干活的是一个叫 **Ingress Controller** 的进程：它 watch Ingress 对象，把规则翻译成自己数据面的配置，然后 reload/热更新。

所以第一层辨析：

| 概念 | 是什么 | 例子 |
|---|---|---|
| **Ingress** | API 对象 / 接口规范 | `kind: Ingress` |
| **IngressClass** | 声明"这份配置归哪个 Controller 管" | `ingressClassName: nginx` |
| **Ingress Controller** | 真正干活的产品 | ingress-nginx、Traefik、Kong、APISIX |

## 三、Kong 到底是什么

Kong 的定位比 Ingress Controller 大：

```
Kong 网关（数据面，跑在节点上的代理进程）
   ├── 配置入口 1：Admin API（Kong 原生）
   ├── 配置入口 2：声明式配置文件（decK）
   └── 配置入口 3：Kong Ingress Controller（KIC）
                        └── 把 K8s 的 Ingress/CRD 翻译成 Kong 配置
```

**Kong Ingress Controller 只是 Kong 的一个"适配器"**，负责把 K8s 的声明翻译成 Kong 的配置。Kong 本身还有很多 Ingress 规范表达不了的能力：插件体系（认证、限流、熔断、日志）、多协议代理、服务目录。

所以准确的选型问法是：

> **"入口层用 ingress-nginx 还是 Kong？"** —— 两个都是产品，都能实现 Ingress 规范，差别在产品能力和运维成本。

而"用 Ingress 还是 Kong"的问题，等价于"用 HTTP 还是用 nginx"，层级不对。

## 四、Ingress 规范的局限，逼出了 Gateway API

Ingress 是 2015 年设计的，只解决最基础的需求：host + path 路由。之后所有扩展都靠 **annotation** 往 Controller 里塞：

```yaml
annotations:
  nginx.ingress.kubernetes.io/rewrite-target: /
  nginx.ingress.kubernetes.io/proxy-body-size: "100m"
```

问题有三：

1. **不可移植**：`nginx.ingress.kubernetes.io/*` 的注解换个 Controller 就全废
2. **职责混在一起**：同一个 Ingress 对象里，基础设施提供者（监听哪个 IP、用什么证书）、集群运维（多大配额、怎么限流）、应用开发者（哪个域名给哪个服务）三种角色的配置搅在一起
3. **协议表达力不足**：只覆盖 HTTP，gRPC、TCP、UDP、TLS passthrough 都得靠 annotation 或自定义 CRD

**Gateway API 是 Ingress 的继任者**，核心改变是**按角色拆对象**：

```
GatewayClass   ← 基础设施提供者：我提供什么类型的网关（类似 StorageClass）
    ↓
Gateway        ← 集群运维：具体开一个网关实例，监听哪些端口、哪些域名
    ↓
HTTPRoute      ← 应用开发者：我的服务挂在哪个域名/路径下
GRPCRoute
TCPRoute / UDPRoute / TLSRoute
```

好处：

- **角色与权限分离**：应用团队只能写 Route，不能动监听端口和证书
- **表达能力原生**：Header 匹配、权重分流、重定向、gRPC 路由都是一等公民
- **跨命名空间有显式授权**：Route 想引用别的命名空间的服务，必须有 `ReferenceGrant`

## 五、选型参考

| 场景 | 选择 |
|---|---|
| 单一团队、简单 host/path 路由 | Ingress + ingress-nginx，够用且生态最成熟 |
| 需要 API 网关能力（认证、限流、插件、多协议） | Kong / APISIX 这类网关产品，按其自身方式配置为主 |
| 多团队共用集群、需要角色隔离 | Gateway API（HTTPRoute + Gateway 分离） |
| 已经上了 Service Mesh | 入口可以直接用 mesh 的 Gateway，不必再叠一层 |

## 收口

三句话记住这个领域：

1. **Ingress 是接口，不是组件**——它必须有一个 Controller 去实现，单独存在时什么都不做
2. **Kong 是产品，不是 Ingress 的替代品**——它实现了 Ingress，但能力远大于 Ingress
3. **Gateway API 解决的不是"路由"，而是"治权"**——把基础设施、集群运维、应用开发者的配置拆成不同对象，各管各的

系列导读见 [K8s 网络体系总览]({{< relref "/posts/2026-12-07-K8s网络体系总览从PodIP到对外暴露" >}})。
