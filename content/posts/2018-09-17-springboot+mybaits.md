---
title: "springboot+mybaits"
date: 2018-09-17T19:28:57+08:00
tags:
  - "springboot"
  - "mybaits"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/17/9-17技术笔记/
---

用了一天跑通了springboot+mybaits，中间也遇见了不少坑，下次应该记录下来的。  
大体参考这篇博客，[https://www.cnblogs.com/zslli/p/8779449.html](https://www.cnblogs.com/zslli/p/8779449.html)

1. 直接new spring即可，然后可以先选上需要的依赖
2. 配置里写，关于mabaits这两点应该写对，不然会报mybatis Invalid bound statement (not found)异常
  ```plain
  mybatis.type-aliases-package=com.example.demo.pojo
  mybatis.mapper-locations=classpath*:/mapping/*.xml
  ```
3. mybatis genetator的配置文件，注意数据库连接账号密码，生成文件路径，然后再run里编辑maven启动项，注意不要多次运行，运行通一次即可，多次的话xml文件会重复生成。账号密码有误等，可能报Access denied for user ‘root‘@’localhost’ (using password: YES)
4. @RestController，网页呈现return的内容。@Controller，网页呈现返回的字符串对应的文件的网页。
5. @GetMapping=@RequestMapping（Method=GET）,当然@PostMapping等注解也是一致
6. jackson注解：  
@JsonFormat(pattern = “yyyy-MM-dd HH:mm:ss”, timezone = “GMT+8”)  
指定Date类字段序列化时的格式；  
@JsonInclude()，可以填一个Include枚举中的参数，指定当什么时候；  
@JsonIgnore序列化时忽略此字段；  
@JsonIgnoreProperties({“id”, “created”, “steps”})类注解，指定序列化时忽略这些属性，可以用于覆盖超类中默认输出的属性；
