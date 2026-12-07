---
title: "shardingJDBC"
date: 2019-05-06T15:39:01+08:00
tags:
  - "数据库"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/05/06/5-6技术笔记/
---

## spring配置

shardingJDBC托管了数据源，它不影响sql语句，但解析数据源时，换成了正确的数据源。

所以Spring配置中，sqlSessionFactory和transactionManager的dataSource属性，即数据源，都应该配制成shardingDataSource。

## sharding配置

首先是定义分库分表策略，属性有策略名称，策略作用于哪一行，策略实现。比如inline策略

```xquery
<sharding:inline-strategy id="databaseShardingStrategy" sharding-column="user_id" algorithm-expression="ceres_${(user_id.hashCode()>>>5) &amp; 1}"/>
```

策略作用于userId，方法是后面写的表达式，取哈希值，位运算。

再比如standard策略：

```xquery
<sharding:standard-strategy id="databaseYearShardingStrategy" sharding-column="create_time" precise-algorithm-class="com.fengjr.ceres.sharding.strategy.YearDatePreciseShardingAlgorithm" range-algorithm-class ="com.fengjr.ceres.sharding.strategy.YearDateRangeShardingAlgorithm" ></sharding:standard-strategy>
```

策略作用于create_time，方法是YearDatePreciseShardingAlgorithm，并给出其实现的位置。有两个实现类，分别用于定值查询和范围查询。

然后是指定数据源，数据库，以及其中各个表所采用的策略。

```xquery
<sharding:data-source id="shardingDataSource">
        <sharding:sharding-rule data-source-names="ceres_0, ceres_1,ceres_2017,ceres_2018,ceres_2019">
            <sharding:table-rules>
                <!--userId-->
                <sharding:table-rule logic-table="user_balance_detail" actual-data-nodes="ceres_${0..1}.user_balance_detail_${0..15}" database-strategy-ref="databaseShardingStrategy" table-strategy-ref="tableShardingStrategy"/>
                <!--createDate-->
                <sharding:table-rule logic-table="product_info" actual-data-nodes="ceres_${2017..2019}.product_info" database-strategy-ref="databaseYearShardingStrategy"/>
```

如上，数据源就是spring中配置的shardingDataSource，其中有5个库，ceres_0, ceres_1,ceres_2017,ceres_2018,ceres_2019。

首先是指定user_balance_detail的策略，所作用数据源是ceres_${0..1}，这个表达式意味着ceres_0, ceres_1；取数据库的策略是databaseShardingStrategy，而其中表的策略是tableShardingStrategy。

然后是product_info的策略，类似。

## 分库分表策略

即上文策略的实现类。

ShardingAlgorithm接口有各种子接口，比如standard的两个，分别实现，即写出doSharding方法。

这个方法的意思是，从配置的数据库表中，找到需要的一个。

两个参数分别是数据库表的容器，和逻辑上的表+列名+值。

比如说

```java
@Override
    public String doSharding(Collection<String> availableTargetNames, PreciseShardingValue<Date> shardingValue) {
        SimpleDateFormat sdfYear = new SimpleDateFormat("yyyy");

        String year = sdfYear.format(shardingValue.getValue());

        for (String each : availableTargetNames) {
            if (each.endsWith(year)) {
                return each;
            }
        }

        throw new UnsupportedOperationException();
    }
```

由于值是create_time，只需要取它的年份，比如2019，然后找到ceres.2019库，返回它即可。
