---
title: "mongo的数据类型和bson"
date: 2020-12-28T10:32:52+08:00
tags:
  - "mongo"
categories:
  - "技术"
source: https://arvenseyz.github.io/2020/12/28/12-28技术笔记/
---

# bosn

mongo的数据格式很像json，但是有所不同，因为json有所缺陷，

例如,JSON没有日期类型,只有一种数字类型,无法区分浮点数和整数,更别说区分32为和64位数字了。再者,JSON无法表示其他一些通用类型,如正则表达式或函数。所以mongo使用的bson，相当于是json在类型上进行了扩展。

# 数字类型

值得说明的是其数字类型，mongoDb默认将数字认为double类型，如果想使用其他的类型，需要使用转化函数。

值得注意的是，mongodb shell实际上是一个js引擎，使用数字时，是先转化成double，继续转，所以可能先失真了一次。例如大整数时失真。

# $type 运算符

如果想获取 “col” 集合中 title 为 String 的数据，可以使用以下命令：

```plain
db.col.find({"title" : {$type : 2}})
或
db.col.find({"title" : {$type : 'string'}})
```
