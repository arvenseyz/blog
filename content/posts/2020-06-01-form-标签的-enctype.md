---
title: "<form> 标签的 enctype"
date: 2020-06-01T16:43:41+08:00
tags:
  - "计算机网络"
categories:
  - "技术"
source: https://arvenseyz.github.io/2020/06/01/6-1技术笔记/
---

| 值 | 描述 |
| --- | --- |
| application/x-www-form-urlencoded | 在发送前编码所有字符（默认） |
| multipart/form-data | 不对字符编码。数据通过二进制的形式传送。 |
| text/plain | 空格转换为 “+” 加号，但不对特殊字符编码。 |

在Form元素的语法中，EncType表明提交数据的格式 用 Enctype 属性指定将数据回发到服务器时浏览器使用的编码类型。 例如： application/x-www-form-urlencoded： 窗体数据被编码为名称/值对。这是标准的编码格式。 multipart/form-data： 窗体数据被编码为一条消息，页上的每个控件对应消息中的一个部分，这个一般文件上传时用。浏览器会把整个表单以控件为单位分割，并为每个部分加上Content-Disposition(form-data或者file),Content-Type(默认为text/plain),name(控件name)等信息，并加上分割符(boundary)。

text/plain： 窗体数据以纯文本形式进行编码，其中不含任何控件或格式字符
