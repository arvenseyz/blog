---
title: "Struct Tag和定时器"
date: 2019-06-19T16:24:09+08:00
tags:
  - "Go"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/06/19/6-19技术笔记/
---

# Struct Tag

结构体的字段后可以添加一个信息，写法就是字段后单引号中一个字符串，规范上字符串应该是JSON的形式，即’name:”zhangsan”‘格式的k:”v”,还可以有空格隔开的多对。

写法如下：

```go
type Server struct {
    ServerName string `key1:"value1" key11:"value11"`
    ServerIP   string `key2:"2"`
}
```

想要拿到其中的数据，需要反射，反射拿到结构体的某个StructField，然后其有Tag字段

```go
s := Server{}
st := reflect.TypeOf(s)

field1 := st.Field(0)
fmt.Printf("key1:%v\n", field1.Tag.Get("key1"))
```

Tag字段即该字符串，还有些方法，Get拿value之类，Lookup方法还会返回成功失败。

# Ticker和Timer

Ticker的结构体里有个只读的通道C，和一个定时器，用户操作前者，后者系统管理，调用其time.NewTicker(d Duration)，系统会每间隔该时间间隔d，往通道写入数据，用户只需要监听通道读取到数据，就完成定时。读取数据可以 for range ticker.C{}，也可以

```go
for {
        select {
        case <-ticker.C:
            fmt.Println(time.Now())
        }
    }
```

Timer是个定时器，区别在于只执行一次，即在给定时间后，通道会有一次数据。比如：

```go
func main() {
    ticker := time.NewTimer(time.Second * 3)
    defer ticker.Stop()

    select {
    case <-ticker.C:
        fmt.Println(time.Now())
    }

}
```

拿不到数据，select会阻塞，直到三秒后，拿到数据，输出后程序退出。
