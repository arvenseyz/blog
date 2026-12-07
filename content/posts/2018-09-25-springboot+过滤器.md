---
title: "springboot+过滤器"
date: 2018-09-25T15:06:23+08:00
tags:
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/25/9-25技术笔记/
---

# 使用方法

1. 类注解@Configuration
2. 类注解@WebFilter(urlPatterns = “/*“) 和 @Order(1),，order数字越小，优先级越高。
3. 实现Filter接口，有三个方法，init()，doFilter()，destroy()。
  ```plain
  public class WebConfiguration implements Filter {
  ```
4. 主要过滤操作在doFilter()的重写中
  ```plain
  public void doFilter(ServletRequest servletRequest, ServletRequest servletResponse, FilterChain filterChain) throws IOException, ServletException {
      HttpServletRequest request= (HttpServletRequest) servletRequest;
  //  XssHttpServletRequestWrapper xssRequest = new XssHttpServletRequestWrapper((HttpServletRequest)servletRequest);
      HttpServletResponse response = (HttpServletResponse) servletResponse;
      System.out.printf("过滤器实现");
      filterChain.doFilter(request,response);
  }
  ```

对ServletRequest和ServletRequest进行修改，实现过滤操作，修改完成后，通过filterChain.doFilter(request,response)完成链式过滤。

# xss攻击的防御

## xss攻击

XSS攻击就是攻击者通过各种办法，在用户访问的网页中插入自己的脚本，让其在用户访问网页时在其浏览器中进行执行。攻击者通过插入的脚本的执行，来获得用户的信息，比如cookie，发送到攻击者自己的网站(跨站了)。所以称为跨站脚本攻击。

## 防御方法

XSS 存在的根本原因是，对URL中的参数，对用户输入提交给web server的内容，没有进行充分的过滤。如果我们能够在web程序中，对用户提交的URL中的参数，和提交的所有内容，进行充分的过滤，将所有的不合法的参数和输入内容过滤掉，那么就不会导致“在用户的浏览器中执行攻击者自己定制的脚本”。  
XSS防御的总体思路是：对输入(和URL参数)进行过滤，对输出进行编码。  
其中输入过滤就是通过过滤器实现。
