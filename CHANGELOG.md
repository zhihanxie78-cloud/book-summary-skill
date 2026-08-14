# Changelog

## [1.0] - 2026-08-14

首次发布。方法论源自 8 本语言学/文化类书籍（含 17 页薄册与 528 页大部头、文本版与扫描版）的完整梳理实践。

### 新增

- **SKILL.md**：三环节流水线完整方法论——Wiki-Graph 知识图谱（实体/SPO/证据/组块/概念链）、The-Knowledge-Guy 结构化提取（Tier-1/Tier-2/8 查询模式）、StudyBooks 学习笔记（12 类目/3 路径/三层题库）；环节关卡、绝对原则、坑位清单、100 分验收 Rubric
- **scripts/check_pdf.py**：PDF 文本层检测（文本版/扫描版/混合版三档判定 + 页面样本）
- **scripts/md_to_docx.py**：Markdown→Word 转换器（微软雅黑、Table Grid 表格、引用块、代码块、列表、h1 居中；支持特殊字符文件名与 UTF-8 输出）
- **QUICK_PROMPTS.md**：6 类触发提示词模板
- **README.md**：项目说明、输出结构、使用方法、核心原则
- **LICENSE**：MIT

### 沉淀自实战的坑位（详见 SKILL.md §5）

Windows GBK 中文输出报错、fitz `doc[i].get_text()` API 用法、扫描版知识化处理协议、python-docx 段落清空炸裂、Word 锁文件、数量承诺核验、Miller 组块超载、bash 中文特殊字符文件名等 13 条。
