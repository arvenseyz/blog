---
title: "shellscript数组与函数"
date: 2019-09-17T11:32:57+08:00
tags:
  - "linux"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/09/17/9-17技术笔记-1/
---

# 数组

Bash Shell 只支持一维数组（不支持多维数组），初始化时不需要定义数组大小，并且从0开始。

Shell 数组用括号来表示，元素用”空格”符号分割开。即

```bash
array_name=(value1 ... valuen)
```

也可以用下标来定义

```bash
array_name[0]=value0
array_name[1]=value1
array_name[2]=value2
```

和其他类似，@和*表示所有，#表示长度

```bash
#!/bin/bash
marray[0]=A
marray[1]=B

echo "content: ${marray[@]}"
echo "lenth: ${#marray[*]}"
```

```plain
yangzhuo@n224-019-077:~/file$ ./array.sh
content: A B
lenth: 2
```

# 函数

函数严格定义，

```bash
[ function ] funname [()]

{

    action;

    [return int;]

}
```

而function关键字可以省略，返回值也可以省略，将以最后一条命令运行结果，作为返回值。而函数不用写形式参数，传入参数后，就像bash，直接用@123取参数，就像bash，#*等的意义

| 参数 | 说明 |
| --- | --- |
| $# | 参数个数 |
| $* | 以一个单字符串显示所有向脚本传递的参数 |
| $$ | 脚本运行的当前进程ID号 |
| $! | 后台运行的最后一个进程的ID号 |
| $@ | 与$*相同，但是使用时加引号，并在引号中返回每个参数。 |
| $- | 显示Shell使用的当前选项，与set命令功能相同。 |
| $? | 显示最后命令的退出状态。0表示没有错误，其他任何值表明有错误。 |

```bash
#!/bin/bash

func(){
        sum=0
        for num in $*
        do
                sum=`expr $sum + $num`
        done
        echo "sum=$sum"
}

func 1 2 3 4 5
```

```plain
yangzhuo@n224-019-077:~/file$ ./func.sh
sum=15
```

如上，expr是运算符，表数字运算.

直接用加法就是字符串拼接，结果会是”sum=0+1+2+3+4+5”
