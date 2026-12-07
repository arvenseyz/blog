---
title: "springboot+JPA"
date: 2018-09-13T18:25:09+08:00
tags:
  - "数据库"
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/13/9-13技术笔记/
---

# JPA注解

- @Table(name=”数据库名”)
- @Entity //实体类的注解
- @GeneratedValue(strategy=GenerationType.AUTO) //主键生成策略，不填则默认为AUTO，会根据数据库
- @Id //主键
- @Column(name = “列名”, nullable = true, unique = true, insertable = ture, updatable = ture) //意思很明白，还有length属性表示字段的长度，当字段的类型为varchar时，该属性才有效，默认为255个字符。precision属性和scale属性表示精度，当字段类型为double时，precision表示数值的总长度，scale表示小数点所占的位数。
- @Transient 表示该属性并非一个到数据库表的字段的映射,ORM框架将忽略该属性.

# JPA Repository

##

- 继承Repository&lt;T,E>类，T为实体类，E为主键数据类型
- 使用注解RepositoryDefinition(domainClass=实体类.class,idClass=主键数据类型.class)

## 查询

1. 简单自定义方法不需要实现，只需按规范写方法名即可。
  ```plain
  User findByUserNameAndPassWordAndNickName(String userName,String passWord,String nickName);
  ```
2. 特殊的参数： 还可以直接在方法的参数上加入分页或排序的参数，比如：
  ```plain
  Page<User> findByName(String name, Pageable pageable);
  List<User> findByName(String name, Sort sort);
  ```

```plain
userRepository.findAll(new Sort(new Sort.Order(Sort.Direction.ASC,"id")));
```

1. 使用Example
  ```plain
  User user = new User();
  user.setUserName("aaa123456");
  List<User> res=userRepository.findAll(Example.of(user));
  ```
2. @Query注解
  ```plain
  @Query("select a from AccountInfo a where a.accountId = ?1")
  public AccountInfo findByAccountId(Long accountId);
  ```
