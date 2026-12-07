---
title: "threadLocal原理和内存泄漏"
date: 2019-05-07T14:47:23+08:00
tags:
  - "多线程"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/05/07/5-7技术笔记/
---

# threadLocal原理

1. Thread类中有一个ThreadLocalMap，就是ThreadLocal的Map。这个Map是自己实现的，其实就是Entry的数组，而Entry是弱引用，键是ThreadLocal，值就是其中存的值。初始容量16，数量到达2/3扩容。可以想像到，每个线程对应很多ThreadLocal，把它们都放在这个ThreadLocalMap中，是Thread的成员变量。
2. get()方法先拿到当前线程，然后拿到当前线程的成员变量ThreadLocalMap，再从Map中，通过哈希运算，找到对应的key。
3. set()方法，没有map，先建立map，有map，就放入map中，位置是哈希法，哈希冲突怎么办，找数组中的下一个位置。

# threadLocal内存泄漏

```
ThreadLocal 本身并不存储值，它只是作为一个 key保存到ThreadLocalMap中，但是这里要注意的是它作为一个key用的是弱引用。 因为没有强引用链，弱引用在GC的时候可能会被回收。这样就会在ThreadLocalMap中存在一些key为null的键值对（Entry）。 因为key变成null了，我们是没法访问这些Entry的，但是这些Entry本身是不会被清除的，为什么呢？因为存在一条强引用链。即线程本身->ThreadLocalMap->Entry 也就是说，恰恰我们在使用线程池的时候，线程使用完了是会放回到线程池循环使用的。由于ThreadLocalMap的生命周期和线程一样长，如果没有手动删除对应key就会导致这块内存即不会回收也无法访问，也就是内存泄漏。 其实，ThreadLocalMap的设计中已经考虑到这种情况，也加上了一些防护措施：在ThreadLocal的get(),set(),remove()的时候都会清除线程ThreadLocalMap里所有key为null的value。但是这些举动不能保证内存就一定会回收,因为可能这条线程被放回到线程池里后再也没有使用，或者使用的时候没有调用其get(),set(),remove()方法。
```
