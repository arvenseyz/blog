---
title: "springboot+mongodb"
date: 2018-09-19T15:04:11+08:00
tags:
  - "数据库"
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/19/9-19技术笔记/
---

# 配置

springboot配置使用mongodb并不复杂，大体参考这篇博文[http://blog.720ui.com/2016/springboot_02_data_mongodb/](http://blog.720ui.com/2016/springboot_02_data_mongodb/)

# 概念

mongodb是数据库-集合-文档三级结构。大体相当于关系型数据库的数据库-表-行。  
文档格式类似于  
 {“title”:”hello!”,”recommend”:5,”author”:{“firstname”:”paul”,”lastname”:”frank”}}  
 可见，有点像json，是一组一组的键值对组成，并且可以嵌套。  
 集合中的文档，不要求格式统一，可以各有各的键值对。但相对统一的格式显然有性能优势。

# mongoTemplate

springboot封装了对mongodb的操作，为mongoTemplate。使用其中的Query，Criter完成操作。

```plain
Query query = new Query(Criteria.byExample(author));
List<Author> authorList = mongoTemplate.find(query, Author.class);
```

//“$gt” 、”$gte”、 “$lt”、 “$lte”(分别对应”>”、 “>=” 、”&lt;” 、”&lt;=”)

```plain
Query query=new Query(Criteria.where("operationCode").is("c1").and("recordTime").gte(startDate).lte(endDate));
```

insert插入，save更新，remove删除以外，还有aggregate聚合操作和bulkOPS批量操作。

# 注解

- @ID 主键，不可重复，自带索引，可以在定义的列名上标注，需要自己生成并维护不重复的约束。如果自己不设置@Id主键，mongo会自动生成一个唯一主键，并且插入时效率远高于自己设置主键。在实际业务中不建议自己设置主键，应交给mongo自己生成，自己可以设置一个业务id，如int型字段，用自己设置的业务id来维护相关联的表。
- @Document 标注在实体类上，类似于hibernate的entity注解，标明由mongo来维护该表。
- @Indexed 声明该字段需要加索引，加索引后以该字段为条件检索将大大提高速度。
- @CompoundIndex 复合索引
- @Transient 被该注解标注的，将不会被录入到数据库中。只作为普通的javaBean属性。
- @DBRef 关联另一个document对象。类似于mysql的表关联，但并不一样，mongo不会做级联的操作。 相当于只是关联，并没有内嵌。
