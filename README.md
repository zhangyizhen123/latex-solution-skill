# latex-solution

离散数学作业 LaTeX 解答生成 skill，用于 [Claude Code](https://claude.ai/code)。

## 安装

### 方式一：插件安装

```bash
claude plugin install <仓库地址>
```

### 方式二：手动安装

将 `latex-solution.md` 复制到项目根目录的 `.claude/skills/` 下：

```bash
mkdir -p .claude/skills
cp latex-solution.md .claude/skills/
```

## 使用

在 Claude Code 中输入：

```
/latex-solution <作业编号>
```

例如：

```
/latex-solution 8
```

Skill 会读取对应目录的 `作业X.pdf`（或 docx）题目，生成 `LaTeX.txt` 解答源码。

## 前置要求

- 项目目录结构：每个作业一个子目录（如 `8/`），内含 `作业8.docx` 或 `作业8.pdf`（题目）
- 本地需安装 XeLaTeX 以编译生成的 LaTeX 文件（如 MiKTeX 或 TeX Live）

## 风格特点

- **苏联教材风格**：简洁严谨，用"证""设""则""故"串联逻辑
- **Rosen 符号体系**：与《离散数学及其应用》（Kenneth H. Rosen）教材保持一致
- **公式左对齐**：`fleqn` + `\mathindent`，所有公式共享左侧参考线
- **自动编号**：顶级 enumerate 管理题号，嵌套 enumerate 管理小题

## 编译

在对应作业目录下运行：

```bash
xelatex LaTeX.txt
```

## 许可

MIT
