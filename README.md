# C++ 并发编程实战

**C++ Concurrency in Action**

中文译注 · Anthony Williams · Manning Publications, 2012 · 第一版

[书库首页](https://juanniaoxx.github.io/CS-Books-Chinese/) · [开始阅读](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/) · [完整目录](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/contents/) · [术语表](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/glossary/) · [GitHub 源码](https://github.com/juanniaoxx-books/C-Concurrency-in-Action-Chinese-Version)

> 内存模型、同步原语、无锁结构与并发设计，C++11 多线程实战。

## 导读

《C++ Concurrency in Action》第 1 版围绕 C++11 线程库与内存模型展开：线程管理、共享数据同步、原子操作与内存序、基于锁与无锁的数据结构、并发代码设计、线程池与测试调试。

它的示例不是玩具：从线程安全的队列、无锁栈到完整的 ATM 消息传递框架，逐步把「怎样写对」和「怎样写快」放到一起讨论。附录 A–D 还提供 C++11 特性速查、并发库比较与线程库 API 参考。

**适合读者**：已掌握 C++、需要编写多线程或高并发程序的工程师；准备并发方向面试的读者。

**阅读建议**

- 第 1–4 章是基础：线程管理、共享数据、同步操作。
- 第 5–7 章进入内存模型、原子操作与锁/无锁数据结构。
- 第 8–10 章讲并发代码设计、高级线程管理与测试调试；附录 A–D 当参考。

## 内容概览

正文 10 章 + 附录 A–D 全译。

| 卷 | 主题 | 范围 | 篇数 |
| --- | --- | --- | --- |
| 第一卷 | 并发基础 | 第 1–4 章 | 4 |
| 第二卷 | 内存模型与数据结构 | 第 5–7 章 | 3 |
| 第三卷 | 设计与实践 | 第 8–10 章 | 3 |
| 附录 | 四篇附录 | 附录 A–D | 4 |

<details>
<summary>展开完整章目（14 篇）</summary>

**第一卷　并发基础**

- 第 1 章　你好，C++ 并发世界
- 第 2 章　线程管理
- 第 3 章　线程间共享数据
- 第 4 章　同步并发操作

**第二卷　内存模型与数据结构**

- 第 5 章　C++ 内存模型与原子类型操作
- 第 6 章　基于锁的并发数据结构设计
- 第 7 章　无锁并发数据结构设计

**第三卷　设计与实践**

- 第 8 章　设计并发代码
- 第 9 章　高级线程管理
- 第 10 章　多线程应用的测试与调试

**附录　四篇附录**

- 附录 A　C++11 语言特性简要参考
- 附录 B　并发库简要比较
- 附录 C　消息传递框架与完整的 ATM 示例
- 附录 D　C++ 线程库参考

</details>

## 译本特色

- 10 章正文 + 附录 A–D，附录含 C++11 特性速查、并发库比较与 ATM 完整示例。
- 内存模型与原子操作的示例完整保留，便于对照标准。
- 术语首次出现写作「中文（English）」，书末[术语表](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/glossary/)收录 384 条。
- 全文可检索，支持浅色/深色模式、字号调节与阅读进度；插图可点击放大；代码块可一键复制。

## 书库导航

同一书架上的全部书目：

| 分类 | 书目 |
| --- | --- |
| 系统与底层 | [操作系统：三个简单部分](https://juanniaoxx-books.github.io/OSTEP_Chinese/) · [UNIX 环境高级编程](https://juanniaoxx-books.github.io/APUN-Chinese/) · [Linux/UNIX 系统编程接口](https://juanniaoxx-books.github.io/Linux-UNIX-/) · [深入理解计算机系统](https://juanniaoxx-books.github.io/CSAPP-Chinese/) · [计算机程序的构造和解释](https://juanniaoxx-books.github.io/SICP-Chinese/) |
| C++ 语言与工程 | [C++ Primer 第 5 版](https://juanniaoxx-books.github.io/C-Primer_Chinese/) · [Effective C++ 双卷中文译注](https://juanniaoxx-books.github.io/Effective-morden-C-Chinese-Version/) · [C++ 模板：完整指南](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/) · **C++ 并发编程实战** · [STL源码剖析](https://juanniaoxx-books.github.io/STL-/) |
| 数据、网络与算法 | [数据库系统概念](https://juanniaoxx-books.github.io/CMU15445_Book/) · [数据密集型应用系统设计](https://juanniaoxx-books.github.io/DDIA-Chinese/) · [算法导论](https://juanniaoxx-books.github.io/CLRS-Chinese/) · [深入浅出 SQL](https://juanniaoxx-books.github.io/Head-First-SQL-Chinese/) · [计算机网络：自顶向下方法](https://juanniaoxx-books.github.io/ComputerNetwork_Top_to_Down_Chinese/) · [破解编程面试：189 道编程题与解答](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/) |
| 数学基础 | [具体数学](https://juanniaoxx-books.github.io/Concrete-Mathematics-Chinese/) |

## 版权说明

本书译文仅供学习交流。原书版权归 Anthony Williams 与 Manning Publications, 2012 所有，请勿用于商业用途。
