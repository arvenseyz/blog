---
title: "LinkedHashMap与缓存算法"
date: 2019-02-19T11:16:08+08:00
tags:
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/02/19/2-19技术笔记/
---

# LinkedHashMap

原来一直以为LinkedHashMap就是用链表法的哈希表，也没有意识到哈希表本来就是用链表法的，那linked什么。

是指，哈希表中所有元素，都用同时用一个双向链表储存起来。

1

2->3

4->5

这是链表法的哈希表。他们的插入顺序21345。那么还同时维护着2\&lt;->1\&lt;->3\&lt;->4\&lt;->5的双向链表。两者同时存在。实际结构。

![5c6bc235219f0](/images/1d427031-5c6bc235219f0.png)

这样做的意义是。查询时走哈希，插入删除走链表，速度都达到了o(1)。

那么代价呢，一是结构复杂，空间占用大。二是操作麻烦，增加删除都得同时考虑这两个数据结构。

# LRU与FIFO

LRU是缓存替换算法，最近最少使用，但他是基于使用而不是添加，也就是get()操作会影响。

其实LinkedHashMap也是支持的，首先有个protected方法removeEldestEntry()，基类返回false，什么意思呢，是讲什么时候删除最老的元素（怎么定义最老下文说），其实本来是因为不删除的，因为hashMap会自动扩容，满了扩容即可，所以基类永远返回false。但用于LRU需要删除最近最少使用的元素，并且不想让缓存扩容，所以重写该方法，快达到负载因子密度就删除。

```java
LinkedHashMap map = new LinkedHashMap<K, V>(capacity, DEFAULT_LOAD_FACTORY, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
                return size() > MAX_CACHE_SIZE;
            }
        }
```

第二个问题是初始容量，int capacity = (int)Math.ceil(MAX_CACHE_SIZE / DEFAULT_LOAD_FACTORY) + 1;很容易理解，初始容量=缓存大小/负载因子+1；

第三个问题是，LRU中的最老并不是最早put进hashMap的，而是哈希表中最久没被get的。LinkedHashMap的构造函数第三个参数accessOrder，是boolean类型，它影响了get()操作，如果为ture，get元素时会将改元素重置到双向链表的头部。

FIFO其实和LRU一样，区别在于最老元素的定义，get不影响，所以accessOrder为false，其他都一样。
