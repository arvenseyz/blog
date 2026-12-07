---
title: "shellScript入门"
date: 2019-09-08T14:56:26+08:00
tags:
  - "linux"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/09/08/9-8技术笔记/
---

## 使用者输入变量内容

```bash
#!/bin/bash
read -p "enter cnt" cnt
echo "will go $cnt num"

yangzhuo@n224-019-077:~/file$ vim test.sh
yangzhuo@n224-019-077:~/file$ sh test.sh
enter cnt7
will go 7 num
```

read让用户输入参数

## 时间处理

```bash
yesterday=`date -d last-day +%Y-%m-%d`
echo $yesterday

curday=`date +%Y-%m-%d`
echo $curday

echo "现在时间：`date '+%Y%m%d %T'`"
echo "现在时间：`date '+%Y%m%d %H%M%S'`"

echo `date '+%Y%m%d-%H%M%S'`

send=`date --date='3 hours ago' '+%Y-%m-%d %H:%M:%S'`
echo $send
```

```plain
2019-09-07
2019-09-08
现在时间：20190908 15:14:56
现在时间：20190908 151456
20190908-151456
2019-09-08 12:14:56
```

## 默认参数

***= 变量为null时, 同时改变变量值***

```plain
[root@linuxidc /]# unset name
[root@linuxidc /]# echo ${name=linuxmi}
linuxmi
[root@linuxidc /]# echo $name
linuxmi
[root@linuxidc /]# name=""
[root@linuxidc /]# echo ${name=linuxmi}

[root@linuxidc /]#
```

***- 变量为null时, 取默认值***

***:- 变量为null或空字符时, 取默认值***

***:= 变量为null时, 同时改变变量值***
