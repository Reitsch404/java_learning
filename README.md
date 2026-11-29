# java_learning

Java 从零开始的练习仓库。每天写一点，提交一点。

目标：2027 年春招投 Java 后端开发，这里记录打基础的过程。

## 进度

| 时间 | 内容 | 目录 |
| --- | --- | --- |
| 2026-06-01 ~ 06-04 | 变量、键盘输入、分支、循环 | `src/basics` |

## 目录结构

```
src/
└── basics/                    语法基础
    ├── Calculate.java         四则运算（Scanner 读入两个整数）
    ├── GradeClassifier.java   成绩分级（if-else 多分支）
    ├── Multiplication_Table.java  九九乘法表（双层 for 循环）
    └── RangeSumPrinter.java   1~100 求和（循环累加）
```

## 环境

- JDK 17（Eclipse Temurin 17.0.21.1），装在自己机器的 `D:\Java\jdk-17`
- VSCode + Extension Pack for Java

编译和运行单个文件：

```bash
javac -encoding UTF-8 -d out src/basics/Calculate.java
java -cp out Calculate
```

## 备注

代码里留了不少当初踩坑时写的注释，比如 `print` 和 `println` 的区别、循环变量该在哪儿声明，都当笔记留着，不删。
