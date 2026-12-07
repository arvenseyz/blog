---
title: "Mysql-proxy"
date: 2020-03-11T20:40:31+08:00
tags:
  - "数据库"
categories:
  - "技术"
source: https://arvenseyz.github.io/2020/03/11/3-11技术笔记/
---

MySQL Proxy就是这么一个中间层代理，简单的说，MySQL Proxy就是一个连接池，负责将前台应用的连接请求转发给后台的数据库，并且通过使用lua脚本，可以实现复杂的连接控制和过滤，  
 从而实现读写分离和负载平衡。对于应用来说，MySQL Proxy是完全透明的，应用则只需要连接到MySQL Proxy的监听端口即可。

当然，这样proxy机器可能成为单点失效，但完全可以使用多个proxy机器做为冗余，在应用服务器的连接池配置中配置到多 个proxy的连接参数即可。

这么看MySQL Proxy就类似nginx，通过代理能实现负载均衡/主写从读/失败重试等功能。
