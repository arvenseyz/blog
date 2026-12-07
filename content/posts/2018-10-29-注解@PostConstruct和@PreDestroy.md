---
title: "注解@PostConstruct和@PreDestroy"
date: 2018-10-29T16:45:30+08:00
tags:
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/10/29/10-29技术笔记/
---

# @PostConstruct和@PreDestroy

方法注解，实现Bean初始化之前和销毁之前的自定义操作。  
在项目中@PostConstruct主要应用场景是在初始化Servlet时加载一些缓存数据等。  

```plain
@Service
public class TsyeService {
    public void show(){
        System.out.println("ok");
    }
    @PostConstruct
    void post(){
        System.out.println("before");
    }
    @PreDestroy
    void pre(){
        System.out.println("after");
    }
}
```
