---
title: "内存泄漏与synchronized"
date: 2019-02-22T11:20:13+08:00
tags:
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/02/22/2-22技术笔记/
---

# 对象锁，类锁

1. **普通同步方法，锁是当前实例对象；**
2. **静态同步方法，锁是当前类的class对象；**
3. **同步方法块，锁是括号里面的对象。**

当synchronized作用在方法上时，锁住的是对象实例(this),作用在静态方法上锁住的就是对象对应的Classs实例，由于Class实例存在于永久代，因此静态方法锁相当于类的一个全局锁，当synchronized作用在一个对象实例上，锁住的就是一个代码块。

# 内存泄漏

内存泄漏是指对象已经没用了，但还在内存中，白白占据了内存。

由于GC的存在，java没有不可达的无用对象这种c的内存泄漏方式，但仍然存在可达的无用对象的内存泄漏。

```java
Vector v=new Vector(10);
for (int i=1;i<100; i++)
{
    Object o=new Object();
    v.add(o);
    o=null; 
}
```

比如这个，虽然o已经置为null，但Vector里还有该对象。所以它还是可达的。

找到的方法是使用一下小工具，比如Optimizeit，Optimizeit可以监视内存的使用曲线(如下图)，包括JVM申请的堆(heap)的大小，和实际使用的内存大小。
