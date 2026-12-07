---
title: "Date，Calendar，Time"
date: 2018-10-18T16:43:25+08:00
tags:
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/10/18/10-18技术笔记/
---

# Date

实际上Date大部分方法都被废弃了，只剩无参构造函数：根据现在时间构造date，Long参数构造函数：根据相对Unix时间戳的时间构造Date，以及各种比较方法。根据我的理解，Date类现在想表达的，是相对时间戳过去的豪秒数。setTime转化为Calendar。

# Calendar

Calendar就是日期类，静态方法getInstance获得日期对象，set函数设值，getTime转化为Date，add方法调时间，get获得任何想要的。  
**坑点一：月份从0开始编号，或者使用Calendar类中的静态常量。  
坑点二：每周第一天是星期天，第二天是星期一:)**  

```plain
Calendar calendar =Calendar.getInstance();
calendar.set(2018,5-1,12,17,24,52);
calendar.set(2018,Calendar.MAY,12);
calendar.add(Calendar.MINUTE,20);
int week = calendar.get(Calendar.DAY_OF_WEEK);
Date i = calendar.getTime();
System.out.println(i);
```

# SimpleDateFormat

格式化输出Date，构造方法接受一个字符串，为格式化方法，format方法把Date转化为String。parse方法把String转化为Date。  
**注意:MM是月，mm是分钟；HH是24小时制，hh是12小时制;a上午还是下午**  

```plain
SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss a");
System.out.println(simpleDateFormat.format(new Date()));
date = simpleDateFormat.parse("2018-10-19 11:08:15 上午");
System.out.println(date);
```

# Time

java8新的Time包，优点在于，第一是线程安全；第二是消歧义；精确区分了瞬间，时间段，日期，时刻，时区时间，机器时间等。  
LocalDate只有日期，LocalTime只有时间，LocalDateTime包括日期和时间，Zonedatetime还包括时区，这四者操作类似。  

```plain
LocalDateTime localDateTime = LocalDateTime.now();
localDateTime = LocalDateTime.of(2018,7,13,1,1,50);
int month = localDateTime.getMonthValue(); //是7
System.out.println(localDateTime.getDayOfWeek());//输出FRIDAY
localDateTime.plusDays(40);
localDateTime.plus(1, ChronoUnit.MONTHS);
DateTimeFormatter dateTimeFormatter =  DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
System.out.println(localDateTime.format(dateTimeFormatter));
Date date = Date.from( localDateTime.atZone(ZoneId.systemDefault()).toInstant());
```
