---
name: latex-solution
description: 根据离散数学作业题目生成解答的 LaTeX 源码
---

# 生成离散数学作业 LaTeX 解答

根据输入的作业编号，读取对应题目，生成 LaTeX 解答代码并写入 `LaTeX.txt`。

## 工作流程

1. 读取 `{编号}/作业{编号}.pdf`（或 docx）理解题目
2. 参考已有 `LaTeX.txt`（如 1、2、3、6 目录）了解格式
3. 生成 LaTeX 代码，写入 `{编号}/LaTeX.txt`
4. 编译验证：`xelatex LaTeX.txt`（在对应目录中）

## 行文风格

- **苏联教材风格**：简洁、严谨，无冗余字句。用"证""设""则""故"串联逻辑，不用"我们可以知道""现在让我们来考虑"等啰嗦表达。每步推理紧跟一句理由，不铺陈。
- **Rosen 符号体系**：逻辑联结词用 $\land$ `\land`、$\lor$ `\lor`、$\neg$ `\neg`、$\to$ `\to$、$\leftrightarrow$ `\leftrightarrow`；量词用 $\forall$ `\forall`、$\exists$ `\exists`。模运算用 `\pmod{n}` 或 `\bmod n`。数论符号 `\gcd`、`\mid`、`\nmid`。
- **冒号规则**：冒号可用于划分主要部分（如"解""证"），但**逻辑推理步骤内部不使用**，改用空格、"为""如下"等。

| 场景 | 写法 |
|------|------|
| 大题开头（可用冒号） | `解` 或 `证` 后接内容 |
| 推理步骤中的标签 | `\textbf{前提} $...$` 不加冒号 |
| 过渡性说明 | `逐次平方取模如下` 用"如下"代替冒号 |
| 验证步骤 | `验证 $...$` 直接空格 |

## 文档结构（核心）

**整份作业包在一个顶级 enumerate 中**，每道大题是一个 `\item`：

```latex
\documentclass[fleqn]{article}
\usepackage[UTF8]{ctex}
\usepackage{amsmath,amssymb}
\usepackage{enumitem}
\usepackage[margin=1in]{geometry}
\setlength{\mathindent}{1.5em}
% 按需：pifont（带圈数字）、tikz（关系图）

\begin{document}

\section*{第X次作业}

\begin{enumerate}[label=\textbf{\arabic*.}, leftmargin=*]
\item % 第1题

\item % 第2题
...

\end{enumerate}
\end{document}
```

- **不用 `\subsection*{1.}` 分题** — 全部改为顶级 enumerate 的 `\item`
- `fleqn` — 公式左对齐
- `\mathindent{1.5em}` — 公式左边界缩进
- `enumitem` — 必加载，控制列表对齐

## 题号与文字、公式的对齐

1. 顶级 `enumerate` 用 `[label=\textbf{\arabic*.}, leftmargin=*]`，题号加粗、换行对齐
2. 嵌套 `enumerate` 用 `[label=(\arabic*), leftmargin=*, labelsep=0.5em]`，内层用 `[label=\arabic*., leftmargin=*, labelsep=0.5em]`
3. `itemize` 推理步骤用 `[leftmargin=*, labelsep=0.5em]`
4. `\[ \]` 公式通过 `fleqn` + `\mathindent` 左对齐

## 公式排版

### 多行推导（默认格式）

```latex
\[
\begin{aligned}
22^1   &\equiv 22 \pmod{101} \\
22^2   &\equiv 484 \equiv 80 \pmod{101}
\end{aligned}
\]
```

`&` 放在关系符前，各行对齐到同一列；末尾不加 `\\`。

### 与题号同行的推导

仅在 `\item` 后紧跟公式时用：

```latex
\item $\begin{aligned}[t]
(p \to r) \land (q \to r) &\equiv (\neg p \lor r) \land (\neg q \lor r) \\
&\equiv (p \lor q) \to r
\end{aligned}$
```

`[t]` 使首行与题号顶部对齐。

### 方程组

```latex
\[
\begin{cases}
x \equiv 1 \pmod{2} \\
x \equiv 2 \pmod{3}
\end{cases}
\]
```

### 真值表 / 数据表

```latex
\begin{center}
\begin{tabular}{c|c}
\hline
$k$ & $22^{2^k} \bmod 101$ \\ \hline
0 & 22 \\
1 & 80 \\
\hline
\end{tabular}
\end{center}
```

## 推理步骤格式

```latex
\begin{itemize}[leftmargin=*, labelsep=0.5em]
  \item[1.] $P(x)$ \quad (P)
  \item[2.] $Q(x)$ \quad (US, 1)
\end{itemize}
```

## 分类讨论

```latex
\item[$1^\circ$] 情况一
\item[$2^\circ$] 情况二
```

## 推理前提/结论标注

```latex
\textbf{前提} $(\forall x)(P(x) \to Q(x))$ \quad \textbf{结论} $(\exists x)Q(x)$
```

## 常用推理规则简写

| 简写 | 含义   | 简写 | 含义     |
|------|--------|------|----------|
| P    | 前提   | US   | 全称特指 |
| CP   | 条件证明 | ES   | 存在特指 |
| MP   | 假言推理 | UG   | 全称推广 |
| MT   | 拒取式 | EG   | 存在推广 |

## 间距

- 大题之间：`\bigskip`
- 小题之间：`\vspace{1ex}`
- 推理步骤表中额外行距：`\\[1ex]`
