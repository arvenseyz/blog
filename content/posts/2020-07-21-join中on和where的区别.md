---
title: "join中on和where的区别"
date: 2020-07-21T10:36:35+08:00
tags:
  - "数据库"
categories:
  - "技术"
source: https://arvenseyz.github.io/2020/07/21/7-21技术笔记/
---

两个表在，join时，首先做一个笛卡尔积，on后面的条件是对这个笛卡尔积做一个过滤形成一张临时表，如果没有where就直接返回结果，如果有where就对上一步的临时表再进行过滤。

在使用left jion时，on和where条件的区别如下：

1、on条件是在生成临时表时使用的条件，它不管on中的条件是否为真，都会返回左边表中的记录。

2、where条件是在临时表生成好后，再对临时表进行过滤的条件。这时已经没有left join的含义（必须返回左边表的记录）了，条件不为真的就全部过滤掉。

从这来看，从结果的角度，对于inner join来说，条件在where还是on没有区别，只是在哪一层过滤而已。

```sql
select * from orders inner join sub_orders on orders.order_id = sub_orders.order_id and orders.order_id=6851559448792635150

select * from orders inner join sub_orders on orders.order_id = sub_orders.order_id where orders.order_id=6851559448792635150
```

对于left join就不一样了，因为left join要留下左表所有的数据。对于left join，on是连接右表的条件，而不是查找左边的条件。也就是说，on 后面的and，筛不了左表。比如这么写

```sql
select * from sub_orders left join orders on (orders.order_id = sub_orders.order_id and sub_orders.order_id=6843974166572439310)
```

会返回左表所有数据，右表只有order_id=6843974166572439310的数据，其他全是null。

如果条件写在where里

```sql
select * from sub_orders left join orders on orders.order_id = sub_orders.order_id where orders.order_id=6843974166572439310
```

可获得想要的结果。
