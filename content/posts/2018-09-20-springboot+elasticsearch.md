---
title: "springboot+elasticsearch"
date: 2018-09-20T17:35:44+08:00
tags:
  - "数据库"
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/20/9-20技术笔记/
---

# 概念

## 时机

1. 新系统开发尝试使用ES作为存储和检索服务器；
2. 现有系统升级需要支持全文检索服务，需要使用ES。

## ES核心概念

1. Cluster：集群。ES可以作为一个独立的单个搜索服务器。不过，为了处理大型数据集，实现容错和高可用性，ES可以运行在许多互相合作的服务器上。这些服务器的集合称为集群。
2. Node：节点。形成集群的每个服务器称为节点。
3. Shard：分片。当有大量的文档时，由于内存的限制、磁盘处理能力不足、无法足够快的响应客户端的请求等，一个节点可能不够。这种情况下，数据可以分为较小的分片。每个分片放到不同的服务器上。当你查询的索引分布在多个分片上时，ES会把查询发送给每个相关的分片，并将结果组合在一起，而应用程序并不知道分片的存在。即：这个过程对用户来说是透明的。
4. Replia：副本。为提高查询吞吐量或实现高可用性，可以使用分片副本。副本是一个分片的精确复制，每个分片可以有零个或多个副本。ES中可以有许多相同的分片，其中之一被选择更改索引操作，这种特殊的分片称为主分片。当主分片丢失时，如：该分片所在的数据不可用时，集群将副本提升为新的主分片。
5. 全文检索。全文检索就是对一篇文章进行索引，可以根据关键字搜索，类似于mysql里的like语句。全文索引就是把内容根据词的意义进行分词，然后分别创建索引，例如”你们的激情是因为什么事情来的” 可能会被分词成：“你们“，”激情“，“什么事情“，”来“ 等token，这样当你搜索“你们” 或者 “激情” 都会把这句搜出来。

## ES数据架构的主要概念

1. 关系型数据库中的数据库（DataBase），等价于ES中的索引（Index）
2. 一个数据库下面有N张表（Table），等价于1个索引Index下面有N多类型（Type），
3. 一个数据库表（Table）下的数据由多行（ROW）多列（column，属性）组成，等价于1个Type由多个文档（Document）和多Field组成。
4. 在一个关系型数据库里面，schema定义了表、每个表的字段，还有表和字段之间的关系。 与之对应的，在ES中：Mapping定义索引下的Type的字段处理规则，即索引如何建立、索引类型、是否保存原始索引JSON文档、是否压缩原始JSON文档、是否需要分词处理、如何进行分词处理等。
5. 在数据库中的增insert、删delete、改update、查search操作等价于ES中的增PUT/POST、删Delete、改_update、查GET.

# 配置

elasticsearch的配置坑还是有些，主要是因为版本冲突问题吧。  
elasticsearch有两个主要大版本，2和5，（其实5就是3），然后流传各地版本不同。  
首先是和redis冲突的问题，因为都依赖于luccene，而依赖的版本不同，导致bug，解决方法是在Application启动之前，系统设置。

```plain
System.setProperty("es.set.netty.runtime.available.processors", "false");
```

其次是,elasticsearch不要安装在c盘的，这样在启动时由于权限原因，无法正常启动。

# 注解

- @Document(indexName = “springbootdb”, type = “news”)实体类上的注解，指定索引和type名
- @Field(type = FieldType.Date, format = DateFormat.basic_date_time, analyzer = “ik_smart”) 属性注解
- @CreatedDate；@Id 创造时间和Id注解

# QueryBuilder

transportClient.prepareSearch返回一个SearchRequestBuilder对象（也可以提前自己构建），使用其来构造各种搜索条件，其中QueryBuilders下，有等值搜索、匹配查询、范围搜索等多种搜索类型。用SearchHit查看搜索结果。  
addSort进行结果排序

```plain
SearchResponse response = transportClient.prepareSearch("springbootdb")
        .setTypes("news")
        .setSearchType(SearchType.DFS_QUERY_THEN_FETCH)
        .setQuery(QueryBuilders.rangeQuery("id").from(1).to(12))
        .addSort("id", SortOrder.ASC)
        .setFrom(0).setSize(60)                //这里就是一个分页功能
        .setExplain(true)
        .get();
SearchHits hits=response.getHits();
System.out.println(hits.getTotalHits());
for (SearchHit hit:hits.getHits()) {
    Map<String, Object> source=hit.getSource();
    System.out.println(source);
}
```

# ElasticsearchRepository

实体类的Dao应该继承 ElasticsearchRepository，其间有大量的基础增删改查功能。
