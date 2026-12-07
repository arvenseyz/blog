---
title: "ES的store、source、index属性"
date: 2021-08-10T14:59:40+08:00
tags:
  - "ES"
categories:
  - "技术"
source: https://arvenseyz.github.io/2021/08/10/8-10技术笔记-1/
---

# index

index的含义还比较容易简单，一共3个值，no,analyzied，not_analyzied，分别对应’不对该字段进行索引（无法搜索）’，’分词后索引’，’以单个关键词进行索引’。

# source

es里除了倒排索引，当然还会把文档原文存储一遍，存储的这一遍就是source。

官方文档解释如下：

> 默认地，Elasticsearch 在 `_source` 字段存储代表文档体的JSON字符串。和所有被存储的字段一样， `_source` 字段在被写入磁盘之前先会被压缩。
>
> 这个字段的存储几乎总是我们想要的，因为它意味着下面的这些：
>
> - 搜索结果包括了整个可用的文档——不需要额外的从另一个的数据仓库来取文档。
> - 如果没有 `_source` 字段，部分 `update` 请求不会生效。
> - 当你的映射改变时，你需要重新索引你的数据，有了_source字段你可以直接从Elasticsearch这样做，而不必从另一个（通常是速度更慢的）数据仓库取回你的所有文档。
> - 当你不需要看到整个文档时，单个字段可以从 `_source` 字段提取和通过 `get` 或者 `search` 请求返回。
> - 调试查询语句更加简单，因为你可以直接看到每个文档包括什么，而不是从一列id猜测它们的内容。
>
> 然而，存储 `_source` 字段的确要使用磁盘空间。如果上面的原因对你来说没有一个是重要的，你可以用下面的映射禁用 `_source` 字段。

[![fY9nJ0.png](https://z3.ax1x.com/2021/08/10/fY9nJ0.png)](https://imgtu.com/i/fY9nJ0)

当然可以关闭该属性。

```
{
    "mappings":{
        "_source":{
            "enabled":false
        },
        "properties": {
            ... 
        }
    }
}
```

或者选择性开启某些字段

```
{
    "mappings":{
        "_source": {
          "includes": [
            "*.count",
            "meta.*"
          ],
          "excludes": [
            "meta.description",
            "meta.other.*"
          ]
        }
        "properties": {
            ... 
        }
    }
}
```

于是问题来了，既然搜不出，我干嘛要用。

答案是，虽然搜不出来，但是可以搜到，比如我们只用es搜索，用这些字段可以搜出id，然后内容存在某个kv数据库中，再用该id去这个kv数据库搜。

# store

store和source的include似乎结果上是相同的，即某些字段可以被搜出来。

官方解释

> 默认情况下，字段值被[index](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-index.html)以使其可搜索，但它们不会被*存储*。这意味着可以查询该字段，但无法检索原始字段值。
>
> 通常这无关紧要。字段值已经是[`_source`字段的](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-source-field.html)一部分， 默认情况下存储。如果您只想检索单个字段或几个字段的值，而不是整个`_source`，那么这可以通过[源过滤](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-fields.html#source-filtering)来实现 。
>
> 在某些情况下，它可能对`store`某个领域有意义。例如，如果您有一个包含 a `title`、 a`date`和一个非常大的`content` 字段的文档，您可能只想检索 the`title`和 the`date`而不必从大`_source`字段中提取这些字段：
