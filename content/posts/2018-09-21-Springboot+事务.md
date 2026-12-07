---
title: "Springboot+事务"
date: 2018-09-21T19:37:47+08:00
tags:
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/21/9-21技术笔记-1/
---

Spring Boot 默认集成事务，只需用在service层注解@Transactional即可进行事务管理。

1. 数据库引擎需要是InnoDB，这样数据库才支持事务。
2. 异常需要是RuntimeException异常。
3. 需显式抛出异常，即没有处理。
4. @Transactional可以是类注解，也能注解到方法层面。
5. @Transactional属性包括事务管理器，隔离级别等等。

```plain
@Transactional
public void add3(Paper paper) {
    this.paperDao.save(paper);
    if(paper.getNews().length() < 5){
        throw new RuntimeException("author real name is too long.");
    }
}
```
