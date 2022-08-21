Welcome to the Tai-e wiki!

因为太菜了，看不懂代码，所以写点记录。

# 太阿的运行

一般看不懂/懒得看代码的时候，先观察输入和输出，根据输出一步一步往前推。因此第一步工作是运行太阿。
太阿运行指南里面介绍太阿是 Gradle 项目，IDEA 运行 Gradle 项目的时候会生成一些冗余信息，因此作者建议使用 IDEA 而非 Gradle 构建和运行太阿。

关于 Java 项目的构建方式，常见的除了 Gradle 外，还有 Maven。
- Maven 基于 XML，比如 SpringBoot 项目中的 pom.xml 文件。适合中小型项目。
- Gradle 使用有向无环图确定运行任务的顺序，是一个完全自动化的构建自动化系统。适合大型项目。

## 准备
需要下载 benchmark。运行 `git submodule update --init --recursive`，好，失败了。



