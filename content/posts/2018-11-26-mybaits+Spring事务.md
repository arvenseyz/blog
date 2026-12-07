---
title: "mybaits+Spring事务"
date: 2018-11-26T14:26:57+08:00
tags:
  - "mybaits"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/11/26/11-26技术笔记/
---

1. Spring.XML  
需要命名空间xmlns:tx
2. 事务管理器
  ```plain
  <bean name="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
            <property name="dataSource" ref="dataSource"></property>
  </bean>
  ```
3. mybaits配置
  ```plain
  <!-- mybatis mappers, scanned automatically -->
  <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
      <property name="basePackage">
          <value>
              com.baobao.persistence.test
          </value>
      </property>
      <property name="sqlSessionFactory" ref="sqlSessionFactory" />
  </bean>
  ```
4. 事务管理注解  
开启注解
  ```plain
  <tx:annotation-driven  transaction-manager="transactionManager" />
  ```
5. 事务注解@Transactional  
有传播级别，隔离级别设置，读写只读等属性
