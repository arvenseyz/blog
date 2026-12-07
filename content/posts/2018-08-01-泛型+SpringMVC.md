---
title: "泛型+SpringMVC"
date: 2018-08-01T11:14:09+08:00
tags:
  - "java基础"
  - "SpringMVC"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/08/01/8-1技术笔记/
---

# 泛型

- 类泛型
  ```plain
  class Test<T>
  {
      private T t;
      public void show(T t)
      {

      }
  }
  ```
- 方法泛型(&lt;T>是标识符，T表示返回类型为T)
  ```plain
  public <T> T show()
  {
      operation about T...
  }
  ```
- 泛型限定（此处用于限定T类型继承自Comparable,因为T类型可以调用compareTo方法。）
  ```plain
  public <T extends Comparable> shwo(T a, T b)
  {
      int num = a.compareTo(b);
  }
  ```
- 数组中不能泛型，泛型会类型擦除，实际上没有泛型，因此静态不能泛型

# SpringMVC

- @RestController = @RespondBody + @Controller
- @ResponseBody 注解表示该方法的返回的结果直接写入HTTP 响应正文（ResponseBody）中，一般在异步获取数据时使用。  
通常在使用 @RequestMapping 后，返回值通常解析为跳转路径，加上 @Responsebody 后返回结果不会被解析为跳转路径，而是直接写入HTTP 响应正文中。
- @PathVariable 绑定URI模板变量值,用来获得请求url中的动态参数的,将请求URL中的模板变量映射到功能处理方法的参数上。  
(配置url和方法的一个关系 @RequestMapping (“item/{itemId}”))
- @RequestParam 直接是传过来的参数，表单来的
