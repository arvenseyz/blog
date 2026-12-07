---
title: "kafka-admin"
date: 2019-11-03T18:11:45+08:00
tags:
  - "消息队列"
source: https://arvenseyz.github.io/2019/11/03/11-3技术笔记/
---

常见的有kafka manager和 eagle

大致是kafka从0.11.0.0版本开始， 提供了一个工具类 org.apache.kafka.clients.admin.KafkaAdminClient，不仅可以用来管理 broker、配置和 ACL（Access Control List），还可以用来管理主题，KafkaAdminClient 继承了 org.apache.kafka.clients.admin.AdminClient 抽象类，并提供了多种方法。诸如，

- 创建主题：CreateTopicsResult createTopics(Collection newTopics)。
- 删除主题：DeleteTopicsResult deleteTopics(Collection topics)。
- 列出所有可用的主题：ListTopicsResult listTopics()。
- 查看主题的信息：DescribeTopicsResult describeTopics(Collection topicNames)。
- 查询配置信息：DescribeConfigsResult describeConfigs(Collection resources)。
- 修改配置信息：AlterConfigsResult alterConfigs(Map&lt;ConfigResource, Config> configs)。
- 增加分区：CreatePartitionsResult createPartitions(Map&lt;String, NewPartitions> newPartitions)。

把这个做成一个可视化的，即admin的基础。

edge功能如下

![mT6oKS9ZWdiUELJ](/images/df1b01b8-mT6oKS9ZWdiUELJ.png)

甚至还可以看消息发送和消费情况
