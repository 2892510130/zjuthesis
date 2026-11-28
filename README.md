# 浙江大学硕士学位论文 · zjuthesis

基于 [zjuthesis](https://github.com/TheNetAdmin/zjuthesis) 模板撰写的硕士学位论文源码。

- 题目：基于在线稀疏高斯过程回归的模型预测控制
- 类型：硕士专业学位论文（工程师学院 · 控制工程）
- 排版引擎：**XeLaTeX**（模板依赖 ctex/xeCJK 处理中文，不能用 pdflatex）
- 参考文献：biblatex + biber，样式 `gb7714-2015`

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `zjuthesis.tex` | 主文件：封面信息（题目、姓名、学号等）与各部分 include 顺序 |
| `body/graduate/chapter_1..5.tex` | 正文五章 |
| `body/graduate/post/` | 参考文献、附录、作者简历 |
| `body/ref.bib` | 参考文献库 |
| `page/graduate/` | 封面、题名页、摘要、目录、缩略词表、致谢等固定页 |
| `config/` | 版式、字体、页面、编号等配置（一般不需要改） |
| `figure/` | 插图，由 `config/path.tex` 中的 `\graphicspath{{figure/}}` 指定 |
| `out/` | 编译产物，已在 `.gitignore` 中忽略 |

## 怎么编译

### 命令行

在仓库根目录直接执行：

```bash
latexmk          # 或 make，等价
```

产物为 `out/zjuthesis.pdf`。根目录的 `.latexmkrc` 已经配好，不需要额外传参：

- `$pdf_mode=5`：走 xelatex → xdvipdfmx 流程（这是中文能正常排版的前提）；
- `$out_dir="out"`：中间文件与 PDF 都放在 `out/`；
- `@default_files=('zjuthesis.tex')`：默认编译主文件。

常用清理命令：

```bash
latexmk -c       # 只删中间文件，保留 pdf
latexmk -C       # 连 pdf 一起删，相当于全量重编
```

目录、交叉引用与参考文献由 latexmk 自动跑足够多遍，无需手动执行 bibtex/biber。

### VS Code（推荐）

需要安装扩展 **LaTeX Workshop**（工程里的 `.vscode/settings.json` 已针对它做过配置）。

**在任意一个 `.tex` 文件里保存就会触发编译，子文件（如 `body/graduate/chapter_2.tex`）也可以。** 原因是：

- `latex-workshop.latex.autoBuild.run` 默认为 `onFileChange`，保存文件即增量编译；
- 根文件不需要手动指定：扩展会向上搜索包含 `\documentclass` 的 `.tex`，自动锁定根目录的 `zjuthesis.tex`；
- `latex-workshop.latex.outDir` 设为 `%DIR%/out`，与 `.latexmkrc` 的输出目录一致。

工程里预置了三个编译配方（recipe），**默认使用第一个，不要换成第二个**：

| 配方 | 实际命令 | 说明 |
| --- | --- | --- |
| `latexmk (latexmkrc)` | `latexmk zjuthesis.tex` | ✅ 默认，读取 `.latexmkrc`，即 XeLaTeX 流程 |
| `latexmk` | `latexmk -pdf -outdir=…` | ❌ 带 `-pdf` 会按 pdflatex 编译，xeCJK 直接报错 |
| `xelatex -> bibtex -> xelatex * 2` | 手动四连 | 备用，不推荐（模板用 biblatex，应走 biber） |

快捷键：`Ctrl+Alt+B` 手动编译，`Ctrl+Alt+V` 查看 PDF。

首次编译约需 1–2 分钟（110+ 页、插图较多）；之后在子文件里保存的增量编译通常十几秒。编译进度和报错看 VS Code 的 “LaTeX Workshop” 输出面板或 “Problems” 面板。

## 写作约定（备忘）

- 正文一段一行，不手工折行，便于 diff 与查重比对；
- 图表标题统一 `\caption{文字}\label{fig:xxx}`，label 不要放进 `\caption{}` 里；
- 交叉引用统一用 `\autoref{}`，参考文献用 `\cite{}`；
- 表格文字用 `\small`（五号），不要用 `\resizebox` 缩放整张表；
- 新增术语、缩写时同步维护 `page/graduate/term-translation.tex` 的缩略词表。

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `Font "SimSun"/"SimHei" not found` | 缺中文字体；Windows 自带，Linux/macOS 需自行安装宋体、黑体、楷体、仿宋 |
| PDF 没有更新、引用显示 `??` | 用 `latexmk -C` 清干净后重新编译；或检查是否误选了第二个 recipe |
| 改了 `.bib` 但文献没变 | 保存即可触发；若无反应按 `Ctrl+Alt+B`。必要时删掉 `out/` 重编 |
| 图片找不到 | 图片应放在 `figure/` 下，代码里写相对路径（如 `gpmpc/fig1.pdf`） |

## 待办

- [x] 补充仿真与实车实验中参考轨迹的说明
- [x] 说明为何选用 Bijl 与 ASGP 作为对比方法（已写入 3.4.3：Bijl 为非变分在线稀疏 GP 的代表，ASGP 为轻量级遗忘型在线学习策略，二者均可满足 20 Hz 实时性，因此具有可比性）
- [ ] 全文润色
- [ ] 评估是否补充 Gazebo 仿真实验（可能与现有仿真重复）