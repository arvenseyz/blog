---
title: "HashMap,ConcurrentHashMap"
date: 2019-02-14T16:08:07+08:00
tags:
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/02/14/2-14技术笔记/
---

# HashMap线程不安全

## resize死循环

resize转移的时候链表是逆序的。假如转移前链表顺序是1->2->3，那么转移后就会变成3->2->1。

如果两个线程同时做该操作，就会形成环形链表，即有死循环。

## fail-fast

如果在使用迭代器的过程中有其他线程修改了map，那么将抛出ConcurrentModificationException，这就是所谓fail-fast策略。

# **ConcurrentHashMap**

## 1.7

和hashmap类似，不过采用了segment，每次segment内部加锁，所以支持segment数的并发，更多并发将被锁阻塞。

## 1.8

用了CAS无锁。节点加锁，用CAS的方式，先赋-1，表示正在操作，其他线程读到-1就知道并发。
