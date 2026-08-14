# book-summary-skill

> 人文社科教材与原典的超详细阅读方法论 —— 三环节流水线：Wiki-Graph 知识图谱 → The-Knowledge-Guy 结构化提取 → StudyBooks 学习笔记

这是一个 **Claude Code Skill**：把"尽可能详细地梳理一本教材/原典"这件事，沉淀成一套可复用的流水线方法论，并配套 PDF 文本层检测与 Markdown→Word 转换脚本。已在 8 本语言学/文化类书籍（17 页薄册到 528 页大部头、文本版与扫描版均有）上完整验证。

---

## 一句话说明

把一本书拆成**可推理的知识图谱 + 可复用的框架工具包 + 可自测的学习笔记**，三环节递进、数量可核验、Markdown/Word 双格式交付，并对扫描版的局限如实声明——让"读过"变成"读通"。

## 适用人群

- 人文社科专业本科生/研究生：保研推免复习、课程精读、开题文献梳理
- 需要把厚书压缩成可快速检索知识资产的学习者
- 想要输出 Word 版（可打印/可提交）阅读成果的辅导者或 AI 使用者

## 三环节流水线

| 环节 | 方法来源 | 产出 |
|---|---|---|
| ① Wiki-Graph | Wiki 式图谱编辑思路 | 实体清单（人物/概念/方法）＋ SPO 三元组（主语-谓语-宾语，40~60 条按 Miller 定律组块）＋ 证据索引（20 条可溯源）＋ 认知组块（7±2）＋ 跨章节概念链（7 条） |
| ② The-Knowledge-Guy | Map-Reduce 阅读法 | Tier-1 统摄性命题＋分析框架＋全书架构；Tier-2 每章五件套工具包（骨架/深解/数据/误区/思考题）；8 种查询模式（Nutshell/Cheatsheet/Glossary/Walk/Course/Library/Comparison/路线图） |
| ③ StudyBooks | 学习笔记法 | 12 类目（CAT-01~CAT-12）四段式笔记；3 条学习路径（快速入门/系统精读/专题深化）；三层自测题库（基础/分析/论述，40~50 题附答题要点）；8 部延伸阅读索引 |

## 输出结构

每本书一个文件夹（默认建在 PDF 同目录下）：

```
{书名}_详细梳理/
├── README.md / .docx              ← 总索引：成果目录、数量概览、独特价值、PDF 处理声明
├── 01_知识图谱/                    ← 环节①：实体 + SPO + 证据 + 组块 + 概念链
├── 02_结构化提取/                  ← 环节②：Tier-1/Tier-2 + 8 种查询模式
└── 03_学习笔记/                    ← 环节③：12 类目 + 学习路径 + 自测题库 + 资源索引
```

所有文件 **Markdown 与 Word 双格式**，Word 版由 `scripts/md_to_docx.py` 一键生成（微软雅黑、Table Grid 表格、引用块、代码块均已内置处理）。

## 使用方法

### 安装到 Claude Code

把本仓库克隆/复制到 `~/.claude/skills/book-summary-skill/`（Windows 为 `C:\Users\{用户名}\.claude\skills\book-summary-skill\`），新会话中即可用。触发示例见 [QUICK_PROMPTS.md](QUICK_PROMPTS.md)。

### 触发提示词

> 请帮我按照 book-summary-skill 的方法对 "D:\大学\推免\语言学知识\某某书.pdf" 进行分析，尽可能详细地梳理

### 脚本工具

| 脚本 | 用途 |
|---|---|
| `scripts/check_pdf.py` | PDF 文本层检测：判断文本版/扫描版，决定提取路线还是知识化路线 |
| `scripts/md_to_docx.py` | Markdown→Word 转换：复制到输出文件夹、改顶部 `BASE_DIR`/`FILES` 后 `PYTHONUTF8=1 python md_to_docx.py` |

依赖：`pip install PyMuPDF python-docx`。详见 [scripts/README.md](scripts/README.md)。

## 核心原则（摘要）

1. **三环节递进不跳步**——后一环节引用前一环节成果，结论可回溯到图谱证据
2. **数量显式承诺、交付显式兑现**——README 写"SPO 58 条、自测题 48 道"，实际只多不少
3. **Miller 定律组块**——图谱一律按 7±2 组织认知单元
4. **扫描版知识化处理 + 诚实声明**——不硬啃 OCR，基于书籍领域知识生成内容，README 如实写明
5. **双格式同步交付**——每个 .md 必配 .docx

完整方法论见 [SKILL.md](SKILL.md)（含环节关卡、坑位清单、100 分验收 Rubric）。

## 参考实现案例

方法论已在 8 本书上完整验证（输出保留在用户本地，不随仓库发布），其中最具代表性的一例：

- **《汉语语法学（修订本）》邢福义**（528 页扫描版）→ 30 学者实体 + 80 概念实体 + 58 条 SPO + 27 认知组块 + 7 概念链 + 20 证据索引；10 个专题工具包 + 8 查询模式 + 三体系对比矩阵（邢福义 vs 朱德熙 vs 胡裕树/张斌）；48 道自测题 + 8 部延伸阅读。

## 版本

- v1.0（2026-08-14）：首次发布，三环节方法论 + 两脚本，见 [CHANGELOG.md](CHANGELOG.md)

## License

MIT © 2026 zhihanxie78-cloud —— 可自由复制、修改、分发，见 [LICENSE](LICENSE)。
