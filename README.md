# C++ 并发编程实战 · 中文译注

Anthony Williams《C++ Concurrency in Action》（Manning，2012，第一版）的逐章中文译注，使用 MkDocs + Material 构建为可在线阅读的静态站点。

- 正文 10 章 + 附录 A–D，共约 20 万字、20 幅插图。
- 全书术语集中收录在附录的术语表页（构建后为 `/glossary/`），共 384 条。
- 译文仅供学习交流，原书版权归原作者与出版方所有，请勿用于商业用途。

## 内容

| 卷 | 章节 |
|---|---|
| 第一卷 并发基础 | 第 1 章 你好，C++ 并发世界；第 2 章 线程管理；第 3 章 线程间共享数据；第 4 章 同步并发操作 |
| 第二卷 内存模型与数据结构 | 第 5 章 C++ 内存模型与原子类型操作；第 6 章 基于锁的并发数据结构设计；第 7 章 无锁并发数据结构设计 |
| 第三卷 设计与实践 | 第 8 章 设计并发代码；第 9 章 高级线程管理；第 10 章 多线程应用的测试与调试 |
| 附录 | 附录 A C++11 语言特性简要参考；附录 B 并发库简要比较；附录 C 消息传递框架与完整的 ATM 示例；附录 D C++ 线程库参考 |

## 本地构建

需要 Python 3.10+。

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# 生成章节页、目录、术语表与导航
.venv/bin/python scripts/build_site.py

# 严格模式构建
.venv/bin/mkdocs build --strict

# 本地预览（默认 http://127.0.0.1:8000/）
.venv/bin/mkdocs serve
```

构建产物在 `site/`。`docs/chapters/`、`docs/images/`、`docs/contents.md`、`docs/glossary.md` 都由 `scripts/build_site.py` 生成，不纳入版本库；首次构建前请先运行该脚本。

## 目录结构

```text
book.yml                 卷与章的注册表（唯一的项目配置）
mkdocs.yml               站点配置（nav 由构建脚本写入标记区间）
c1.md … c10.md           正文各章
c11.md … c14.md          附录 A–D
images/chNN/             插图
data/glossary.tsv        全书术语表
docs/
  index.md               封面
  about.md               关于本书
  assets/                CSS、JS、字体、favicon
overrides/               Material 主题覆写
scripts/
  build_site.py          生成章节页、目录、术语表、导航、封面统计
  check_links.py         检查站内链接与锚点
```

## 发布到 GitHub Pages

1. 新建仓库并推送本项目。
2. 修改 `book.yml` 与 `mkdocs.yml` 中的 `site_url`，以及 `book.yml` 的 `repo`。
3. 在仓库 Settings → Pages 中把 Source 选为 **GitHub Actions**。
4. 推送到 `main` 后，`.github/workflows/deploy.yml` 会自动运行 `scripts/build_site.py`、`mkdocs build --strict` 并发布 `site/`。

## 说明

- 译文由 AI 辅助完成，经过按章分片翻译与术语统一；代码缩进、被 PDF 拆行的标识符已按上下文还原。建议对第 5 章内存模型、第 7 章无锁数据结构和附录 D 的 API 细节再做人工审校。
- 原书 PDF 与中间抽取、草稿文件不在本仓库中。
- 原书自身的少量代码笔误按原样保留，未擅自改动语义。
- 附录 B 的六列对照表在窄屏上需要横向滚动。
