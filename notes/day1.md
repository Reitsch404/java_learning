# 一、硬件与软件

## 硬件

1. CPU：执行指令，核心
2. 内存：数据存储，临时存储器
3. 硬盘：永久存储器

> 前两个决定性能

## 软件

系统软件和硬件进行交互，应用软件在系统软件上运行

# 二、计算机语言

计算机程序是由计算机语言编写而成的

- 第一代：二进制代码，CPU 直接执行
- 第二代：汇编语言，注记符
- 第三代及以后：高级语言

向人类更容易理解的方向发展

# 三、Java 语言概述

底层 C++

http://www.oracle.com —— Oracle 数据库

JVM 不通用，屏蔽了各操作系统之间的差异

JDK 包含 JRE，JRE 里套着 JVM

> 开发　运行　→ JDK
> 运行　　　　→ JRE

版本线：

- 2014：Java SE 8
- 2018：Java SE 11
- 2021：Java SE 17
- 2023：Java SE 21
- 2025：Java SE 25

Java SE 标准版，Java EE 企业版，Java ME 微型版（嵌入式开发）

API：应用程序编程接口

API 源码、API 字节码、API 帮助文档

特点：

- 面向对象
- **平台无关性（跨平台性）**
  > JVM 立大功，JVM 将字节码 → 机器码
- 安全性
- 高性能
- 多线程支持
- **垃圾回收机制**
  > GC，自动内存管理机制。内存泄漏 → 内存溢出，后台线程实现

字节码不是二进制码，不是机器码——>deepseek注释：字节码是二进制，但它不是机器码，机器码是给 CPU 直接执行的指令，字节码是给 JVM 执行的指令，中间还隔着一层解释

`.java` 叫源文件，编译成 `.class` 字节码文件，JVM 给解释成机器码

操作系统执行机器码和硬件平台交互

# 四、Java 加载和执行

编译阶段、运行阶段可以在不同操作系统上进行

`javac` 启动 Java 编译器，`java` 启动 JVM

Windows 上后缀 `.exe`

配置在系统变量作用于所有用户

`path` 环境变量

Windows 找命令：

1. 从当前路径下找
2. 从 path 环境变量找
3. 报错

`javac` 后面是一个文件路径，`java` 后面跟类名

例：`A.class`，`A` 是类名

`java A` → JVM → 类加载器 classloader 启动 → 类加载器通过环境变量去硬盘找 `A.class` → 把 `A.class` 解释为机器码 → 操作系统执行机器码与底层硬件平台进行交互

当 Java 源文件语法合法，经过 `javac` 编译，会生成 1-n 个 class 文件

`path` 环境变量与 Java 无关，是 OS 级别的一个环境变量

`classpath` 是隶属于 Java 的，和操作系统无关，给类加载器指路

classloader 从 classpath 环境变量指定的路径中搜索字节码文件，找到则执行，找不到报错

例：

```
错误：找不到或无法加载主类 Test
原因：java.lang.ClassNotFoundException: Test
```

当 classpath 未配置，classloader 默认去当前路径下找

找到后执行：执行 `T.class` 中入口方法：`main` 方法
