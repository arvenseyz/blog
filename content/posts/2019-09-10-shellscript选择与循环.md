---
title: "shellscript选择与循环"
date: 2019-09-10T15:30:22+08:00
tags:
  - "linux"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/09/10/9-10技术笔记/
---

## 条件命令

在bash脚本编程中，我们经常做一些条件判断， 我们主要用到了三种，test，单中括号，双中括号。

```plain
[ $? –eq 0 ]

[[ $myvar == “mysql” ]]

test 1 -eq 0
```

### test

test是bash内建命令

```bash
yangzhuo@n224-019-077:~/file$ test 1 -ne 0 &&echo ok
ok
```

ne是不等于的意思，即1不等于0，就输出ok.

man test可以看见所有参数用法，摘录一点

```plain
( EXPRESSION )
       EXPRESSION is true

! EXPRESSION
       EXPRESSION is false

EXPRESSION1 -a EXPRESSION2
       both EXPRESSION1 and EXPRESSION2 are true

EXPRESSION1 -o EXPRESSION2
       either EXPRESSION1 or EXPRESSION2 is true
       
       STRING1 = STRING2
       the strings are equal

STRING1 != STRING2
       the strings are not equal

INTEGER1 -eq INTEGER2
       INTEGER1 is equal to INTEGER2

INTEGER1 -ge INTEGER2
       INTEGER1 is greater than or equal to INTEGER2

INTEGER1 -gt INTEGER2
       INTEGER1 is greater than INTEGER2
```

### 单中括号

实际上[ 这个是个内建命令，可以执行which [查看。

这样就可以理解奇怪的规定。即然是命令，那么命令与后面的参数就得用空格隔开，使用[时后面需要有一个空格的原因。所以[1=2]这样的写法将会报错。单中括号与test命令是等价的。

这里有一个陷阱，既然 `都是以参数的形式传递给`test` 命令的， 那么如果参数解析的结果是空或者带空格，那么就会因为缺少参数或者参数数量不丢而崩掉。

所以最好参数用双引号包起来。

### 双中括号

双中括号不是命令，而是shell关键字。因为不是命令，因此不受制与 Shell 的 **参数展开**，比如 不需要用引号包裹所有变量，也支持类似 `&&`，`||` 这样的逻辑操作而不需要用类似 `-a`，`-o` 这样的参数。

### 双小括号

算术展开的语法是 `$((expression))`，这是从其他编程语言来的人最顺手的算术操作方式。与 `test` 命令相比，

- C 风格的算术操作语法
- Shell 会把 `expression` 内容的每一项都当做就像被引号包裹了一样。
- 会依次进行**参数展开**、**命令替换**，和 **引号移除**。

因此可以不需要像 `test` 命令那样用引号包裹所有变量，也不需要注意空格，也可以写 C 风格的操作。

然后，对于C，1是ture，0是false。bah相反。

### 逻辑运算符

因为test和[]是命令，所以逻辑运算符是以参数的形式体现。

```bash
yangzhuo@n224-019-077:~/file$ [ 1 -ne 0 ]&&echo ok
ok
yangzhuo@n224-019-077:~/file$ [ 1 -ne 0 || 1 -gt 0 ]&&echo ok
-bash: [: missing `]'
-bash: 1: command not found
```

只能这样

```bash
yangzhuo@n224-019-077:~/file$ [ 1 -ne 0 ] || [ 1 -gt 0 ]&&echo ok
ok
```

当然[[]]就不受限制

```plain
yangzhuo@n224-019-077:~/file$ [[ 1 -ne 0  ||  1 -gt 0 ]]&&echo ok
ok
```

甚至

```bash
yangzhuo@n224-019-077:~/file$ [[ 1 != 0  ||  1 > 0 ]]&&echo ok
ok
```

## 选择语句

```bash
read -p "num?" num
if [ ${num} -gt 10 ]; then
        echo "big"
elif [ ${num} - eq 10]; then
        echo "equal"
else
        echo "small"
fi
```

## 循环

```bash
while [ "${yn}" != "yes" -a "${yn}" != "YES" ]
do
read -p "Please input yes/YES to stop this program: " yn 
done
echo "OK! you input the correct answer."
```

while do done结构，也有until do done，直到。。。其实没啥用

```bash
s=0 # 这是加总的数值变量
i=0 # 这是累计的数值，亦即是 1, 2, 3....
while [ "${i}" != "100" ]
do
i=$（（$i+1）） # 每次 i 都会增加 1
s=$（（$s+$i）） # 每次都会加总一次！
done echo "The result of '1+2+3+...+100' is ==> $s"
```

这是while的一般用法。

for循环支持for in 和三段式

```bash
read -p "Please input a number, I will count for 1+2+...+your_input: " nu
s=0
for （（ i=1; i<=${nu}; i=i+1 ））
do
s=$（（${s}+${i}））
done
echo "The result of '1+2+3+...+${nu}' is ==> ${s}"
```

```bash
for animal in dog cat elephant
do
echo "There are ${animal}s.... " done
```

即in后面接空格隔开的，或者seq联系数字.

也可以直接使用 bash 的内置机制来处理！可以使用 {1..100} 来取代 $（seq 1 100） 。 大括号内的前面/后面用两个字符，中间以两个小数点来代表连续出现的意思。例如要持续输出 a, b, c…g 的话， 就可以使用“ echo {a..g} ”这样的表 示方式！

```bash
for sitenu in $（seq 1 100） # seq 为 sequence（连续） 的缩写之意
do
# 下面的程序在取得 ping 的回传值是正确的还是失败的！
ping -c 1 -w 1 ${network}.${sitenu} &> /dev/null && result=0 || result=1
# 开始显示结果是正确的启动 （UP） 还是错误的没有连通 （DOWN）
    if [ "${result}" == 0 ]; then
        echo "Server ${network}.${sitenu} is UP." 
    else
        echo "Server ${network}.${sitenu} is DOWN." 
    fi
done
```
