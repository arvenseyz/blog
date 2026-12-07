---
title: "SimpleDateFormat"
date: 2019-04-10T17:36:27+08:00
tags:
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/04/10/4-10技术笔记/
---

# 多线程不安全原因

因为我们吧SimpleDateFormat定义为静态变量，那么多线程下SimpleDateFormat的实例就会被多个线程共享，B线程会读取到A线程的时间，就会出现时间差异和其它各种问题。SimpleDateFormat和它继承的DateFormat类也不是线程安全的。

SimpleDateFormat的format方法实际操作的就是Calendar。

因为我们声明SimpleDateFormat为static变量，那么它的Calendar变量也就是一个共享变量，可以被多个线程访问。

假设线程A执行完calendar.setTime(date)，把时间设置成2019-01-02，这时候被挂起，线程B获得CPU执行权。线程B也执行到了calendar.setTime(date)，把时间设置为2019-01-03。线程挂起，线程A继续走，calendar还会被继续使用(subFormat方法)，而这时calendar用的是线程B设置的值了，而这就是引发问题的根源，出现时间不对，线程挂死等等。

# 解决方法

1. 只在需要的时候创建新实例，不用static修饰。->显然性能不好
2. synchronized大法好。->并发量大的时候会对性能有影响，线程阻塞。
  ```java
  private static final SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

  public static String formatDate(Date date) throws ParseException {
      synchronized(sdf){
          return sdf.format(date);
      }
  }

  public static Date parse(String strDate) throws ParseException {
      synchronized(sdf){
          return sdf.parse(strDate);
      }
  }
  ```
3. ThreadLocal
  ```java
  private static ThreadLocal<DateFormat> threadLocal = new ThreadLocal<DateFormat>() {
      @Override
      protected DateFormat initialValue() {
          return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
      }
  };

  public static Date parse(String dateStr) throws ParseException {
      return threadLocal.get().parse(dateStr);
  }

  public static String format(Date date) {
      return threadLocal.get().format(date);
  }
  ```
4. DateTimeFormatter->Java8新时间类，解决问题。
