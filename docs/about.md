---
title: 关于本书
hide:
  - toc
---

# 关于本书

<div class="chap-en">About This Book</div>

《C++ 并发编程实战》（*C++ Concurrency in Action*）第一版的中文译注。原书由 Anthony Williams 撰写，Manning Publications 于 2012 年出版；它是第一本系统讲解 C++11 标准并发设施的书，从 `std::thread` 一直讲到内存模型、无锁数据结构与线程池。

本站把逐章翻译的 Markdown 组织成一本可在浏览器里连续阅读的电子书：统一的排版、可检索的全文、按卷编排的目录，以及随页面出现的插图。

## 原书结构

原书分三部分：第 1–4 章打基础（线程、互斥量、条件变量、future）；第 5–7 章进入内存模型与并发数据结构；第 8–10 章讨论并发代码的设计、线程管理与测试调试。四个附录分别介绍 C++11 相关语言特性、并发库比较、消息传递框架与完整的 ATM 示例，以及 C++ 线程库参考。

## 体例

- 译文尽量忠实于原文，专业术语首次出现时以「中文（English）」标注，其后统一使用中文；代码、标识符、标准库名称保留原文。
- 每章开头的「本章导读」交代该章的问题线索；全书术语集中收录在附录的[术语表](glossary.md)，按卷编排，不附在各章末尾。
- 图、表编号沿用原书；代码清单以可复制的代码块呈现，示意图与截图以图片呈现。
- 原书页边的边栏（如「This chapter covers」）以列表形式移到章首或相应位置。

## 技术实现

- 源文件：根目录下的 <code>cN.md</code> 与 <code>images/</code> 插图目录。
- 构建：<code>scripts/build_site.py</code> 生成章节页、目录、术语表与导航，MkDocs + Material 渲染。
- 部署：GitHub Actions 构建并发布到 GitHub Pages（见 <code>.github/workflows/deploy.yml</code>）。

本书译文仅供学习交流，不得用于商业用途。
