# 触发提示词速查

把下面的提示词复制给 Claude Code（或任意支持 skill 的 Claude 环境），替换书名与路径即可。

## 标准触发（最常用）

```
请帮我按照 book-summary-skill 的方法对 "D:\大学\推免\语言学知识\《某书》.pdf" 进行分析，
尽可能详细地梳理，输出放在该 PDF 同文件夹下的 "{书名}_详细梳理" 子文件夹中。
```

## 指定用途（影响学习路径与题库侧重）

```
请帮我按照 book-summary-skill 的方法梳理 "D:\路径\某书.pdf"，
用途是保研推免复习，请尽可能详细。
```

## 指定用途：保研推免面试题库（环节⑤）

```
请帮我按照 book-summary-skill 的方法梳理 "D:\路径\某书.pdf"，
用途是保研推免面试，请在三环节之外追加产出中英对照面试题库
（每题按 解释+举例+引申 / Definition+Example+Extension 三段式，中英上下相邻，尽可能多）。
```

## 系列书联动（第 2 本及以后）

```
请按照相同的方式梳理 "D:\路径\另一本.pdf"，
并在 README 和 Comparison 矩阵中加入与《前一本》的对比。
```

## 只做某个环节

```
请用 book-summary-skill 的环节③（StudyBooks）方法，为《某书》生成 12 类目学习笔记与三层自测题库。
```

## 只转换已有 .md 为 Word

```
请用 book-summary-skill 的 scripts/md_to_docx.py 把 "{书名}_详细梳理" 里的 .md 转成 .docx。
```

## 重新检测 PDF 类型

```
请运行 book-summary-skill 的 scripts/check_pdf.py 检测 "D:\路径\某书.pdf" 是文本版还是扫描版。
```
