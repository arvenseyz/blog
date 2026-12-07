---
title: "java类库+lamdba"
date: 2018-08-02T11:15:46+08:00
tags:
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/08/02/8-2技术笔记/
---

# java类

## Preconditions

Preconditions类似与断言，使用其可以做参数校验

1. checkNotNull(T reference)：校验对象是否为空。
2. checkNotNull(T reference, @Nullable Object errorMessage)：对象为空时显示指定的错误信息。
3. checkNotNull(T reference, @Nullable String errorMessageTemplate,@Nullable Object… errorMessageArgs)：允许在错误信息中使用占位符。

一般使用第二个重载方法，比如

```plain
Preconditions.checkNotNull(productInvestQueryReq.getBusType(), "产品类型不能为空");
```

其他方法比如checkArgument来校验有效性

```plain
Preconditions.checkArgument(age>0, "age为%d",age);
```

## CollectionUtils

该工具类除了有个常用的CollectionUtils.isNotEmpty()外，还可以进行集合交并补差运算，以及不可变集合（后面几个运算返回新的集合才是运算结果。

## StringUtils

使用String.isNotBlank()来校验字符串为空，可包括多种情况（null,””,” “,”\t \n \f \r”)

# lamdba

## 表达式格式

lamdba表达格式为  
(parameters) -> expression  
或  
(parameters) ->{ statements; }

λ表达式本质上是一个匿名方法。  
原方法

```plain
public int add(int x, int y) {
        return x + y;
    }
```

转化为lamdba表达式  
(int x,int y) -> { return x + y; }  
省略参数类型和return  
(x,y) -> x+y;  
如果只有一个参数且可以被Java推断出类型，那么参数列表的括号也可以省略：  
x -> x+1;

## 匿名内部类

λ表达式主要用于替换以前广泛使用的内部匿名类，各种回调，比如事件响应器、传入Thread类的Runnable等。比如匿名内部类：

```plain
Thread oldSchool = new Thread( new Runnable () {
    @Override
    public void run() {
        System.out.println("This is from an anonymous class.");
    }
} );
```

使用lamdba表达式为

```plain
Thread gaoDuanDaQiShangDangCi = new Thread( () -> {
    System.out.println("This is from an anonymous method (lambda exp).");
} );
```

## 内部迭代

现在java集合类（包括List）现在都有一个forEach方法，对元素进行迭代（遍历），所以我们不需要再写for循环了。forEach方法接受一个函数接口Consumer做参数，所以可以使用λ表达式。

```plain
for(Object o: list) { // 外部迭代
       System.out.println(o);
   }

list.forEach(o -> {System.out.println(o);}); //forEach函数实现内部迭代
```
