---
title: "SpringMVC+jsp"
date: 2018-11-07T11:13:45+08:00
tags:
  - "SpringMVC"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/11/07/11-6技术笔记/
---

1. 需要视图解析器
  ```plain
  <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="viewClass" value="org.springframework.web.servlet.view.JstlView"/>
    <property name="prefix" value="/WEB-INF/view/"/>
    <property name="suffix" value=".jsp"/>
  </bean>
  ```

如果用jstl，还需要加依赖  

```plain
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
    <version>1.2</version>
</dependency>
<dependency>
    <groupId>taglibs</groupId>
    <artifactId>standard</artifactId>
    <version>1.1.2</version>
</dependency>
```

1. 为了避免.jsp进入spring的 DispatcherServlet类。DispatcherServlet中ServletMapping需要是/而不是/*
  ```plain
  <servlet-mapping>
      <servlet-name>dispatcher</servlet-name>
      <url-pattern>/</url-pattern>
  </servlet-mapping>
  ```

&lt; url-pattern > / &lt;url-pattern> 不会匹配到.jsp，即：.jsp不会进入spring的 DispatcherServlet类 。  
&lt; url-pattern > /*&lt;url-pattern> 会匹配*.jsp，会出现返回jsp视图时再次进入spring的DispatcherServlet 类，导致找不到对应的controller所以报404错。

关于web.xml的url映射规则：  
&lt; url-pattern>/&lt;url-pattern> 会匹配到/login这样的路径型url，不会匹配到模式为*.jsp这样的后缀型url  
&lt; url-pattern>/\* 会匹配所有url：路径型的和后缀型的url(包括/login,.jsp,.js和*.html等)

1. 属性值引号冲突  
如果属性的内容有引号，属性值的引号会冲突。实际上，HTML 中,属性值用双引号、单引号、不加引号都可以。此时，把双引号换成单引号即可。
