---
title: "ES的search after"
date: 2021-09-14T14:29:27+08:00
tags:
  - "ES"
categories:
  - "技术"
source: https://arvenseyz.github.io/2021/09/14/9-14技术笔记/
---

# search after

es搜索带sort字段时，也会返回，sort对应的值

```json
GET yz_alias/_search?pretty
{
  "size": 10,
  "sort": {
    "date": "asc"
  }
}
```

```
"hits" : [
  {
    "_index" : "yz_test",
    "_type" : "_doc",
    "_id" : "1",
    "_score" : null,
    "_source" : {
      "title" : "Some short title",
      "date" : "2015-01-01",
      "content" : "A very long content field..."
    },
    "sort" : [
      1420070400000
    ]
  },
```

这时把sort的值，放到search after里，可以继续往下搜

```json
GET yz_alias/_search?pretty
{
  "size": 10,
  "sort": {
    "date": "asc"
  },
  "search_after": [
    1420070400000
  ]
}
```

```
"hits" : [
  {
    "_index" : "yz_test2",
    "_type" : "_doc",
    "_id" : "3",
    "_score" : null,
    "_source" : {
      "title" : "Some short title2",
      "date" : "2016-01-01",
      "content" : "A very long content field..."
    },
    "sort" : [
      1451606400000
    ]
  }
]
```

search after的好处是，不用把前n页的数据全部拿到，但是searchAfter也是全部搜索了一遍，只不过在collect过程中添加了一个上一页最后doc和当前返回的doc对比，这个过程时间复杂度为o(n)，也就是说，相比于search，并不能优化速度，时间复杂度还是o(n)，但是至少不会oom，可以搜出来。

举个例子。

一共10个分片，每个分片10条数据。现在需要第91到100条。

from+size的方式，必须的每个分片都吐出所有数据，然后协调者把这100条排序。

因为每个分片不知道其他分片数据的情况。

而search after的数据，只需要每个分片给出大于第90数据的数据即可。但是这个分片依然要扫描所有数据，才知道哪些数据大于90的。
