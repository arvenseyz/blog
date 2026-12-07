---
title: "TIME_AWAIT大量出现及解决办法"
date: 2020-04-24T11:05:52+08:00
tags:
  - "计算机网络"
categories:
  - "技术"
source: https://arvenseyz.github.io/2020/04/24/4-24技术笔记/
---

## TIME_WAIT状态产生背景

![](https://s1.ax1x.com/2020/06/01/tGDc2d.jpg)

在tcp四次挥手中，断联一方，收到被断联方的FIN后，发出ACK，并不会直接到close状态，而是先处于TIME—WAIT，等待两个MSL（报文最大生存时间）后，才会到closed态。

这样做是为了保证可靠性，由于网络原因，ACK可能会发送失败，那么这个时候，被动一方会主动重新发送一次FIN，这个时候如果主动方在TIME_WAIT状态，则还会再发送一次ACK，从而保证可靠性。那么从这个解释来说，2MSL的时长设定是可以理解的，MSL是报文最大生存时间，如果重新发送，一个FIN＋一个ACK，再加上不定期的延迟时间，大致是在2MSL的范围。

### 服务端TIME_WAIT过多

在HTTP1.1协议中，有个 Connection 头，Connection有两个值，close和keep-alive，这个头就相当于客户端告诉服务端，服务端你执行完成请求之后，是关闭连接还是保持连接，保持连接就意味着在保持连接期间，只能由客户端主动断开连接。还有一个keep-alive的头，设置的值就代表了服务端保持连接保持多久。

HTTP默认的Connection值为close，那么就意味着关闭请求的一方几乎都会是由服务端这边发起的。那么这个服务端产生TIME_WAIT过多的情况就很正常了。

虽然HTTP默认Connection值为close，但是现在的浏览器发送请求的时候一般都会设置Connection为keep-alive了。所以，也有人说，现在没有必要通过调整参数来使TIME_WAIT降低了。
