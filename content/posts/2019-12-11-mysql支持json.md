---
title: "mysql支持json"
date: 2019-12-11T14:16:54+08:00
tags:
  - "数据库"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/12/11/12-11技术笔记-1/
---

mysql自5.7开始支持json。

## 数据库建表

```sql
CREATE TABLE `json_test` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` bigint(20) NOT NULL DEFAULT '1' COMMENT '用户ID ',
  `attr` json NOT NULL COMMENT '属性类型',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8mb4;
```

## 数组中查询

```sql
INSERT INTO `json_test` (attr) VALUES ('[1, 2, 3]');


SELECT * FROM json_test WHERE JSON_CONTAINS(attr, '2')
```

```sql
id	user_id	attr	    update_time	        create_time
1	1	    [1, 2, 3]	2019-12-11 11:45:06	2019-12-11 11:45:06
```

## key-value查询

```sql
INSERT INTO `json_test` (attr) VALUES ('{"color":"red","height":1.5}');

SELECT * FROM json_test WHERE attr->'$.color' = 'red'
```

```
id	user_id	 attr                               update_time create_time
2	1	     {"color": "red", "height": 1.5}	2019-12-11 11:54:44	2019-12-11 11:54:44
```

也可以查key存在

```sql
SELECT * FROM json_test WHERE JSON_CONTAINS_PATH(attr,'all','$.color')
```

或者用 JSON_EXTRACT查value存在

## 更新

全部更新和插入类似。

也可以指定key，更新value

```sql
UPDATE json_test SET attr = JSON_SET(attr, '$.color', 'blue') WHERE id = 2;
```
