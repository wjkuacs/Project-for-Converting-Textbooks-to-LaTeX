# AGENTS.md — 教材 PDF 转 LaTeX 重构项目规范

本文件定义本仓库的目录规范、工作流、工具约束与质量标准。所有协作 Agent 在执行任何操作前必须遵循本规范。

---

## 1. 目录结构规范

项目根目录固定结构如下：

```text
Project-for-Converting-Textbooks-to-LaTeX/
├── AGENTS.md                 # 本规范文件
├── TASKS.md                  # 项目任务清单与进度跟踪
├── 原书/                     # 原始教材 PDF 统一存放目录（只读源）
│   └── <书名>.pdf
└── <书名>/                   # 每本书独立的 LaTeX 重构工作目录
    ├── <书名>.pdf            # 从 原书/ 复制而来的工作副本
    ├── ocr/                  # xiaomi-ocr 转录的原始 Markdown 输出
    │   └── ...
    ├── chapters/             # 按章节拆分的 .tex 源文件
    │   ├── ch01.tex
    │   └── ...
    ├── figures/              # 重绘的插图/TikZ 资源与封面
    │   ├── cover.jpg         # 教材封面图（可选，通过 \cover{} 引入）
    │   └── tikz/             # 原生 TikZ / PGFPlots 源码（figX_Y.tex）
    ├── main.tex              # ElegantBook 主控文件
    ├── references.bib        # 参考文献（如有）
    └── build/                # 编译中间产物（可选）
```

### 目录铁律
1. **`原书/` 为只读源目录**：严禁删除、重命名或修改 `原书/` 中的任何原始 PDF 文件。
2. **一书一目录**：重构任何书籍前，必须在项目根目录创建以**书名**命名的文件夹 `<书名>/`，并将 `原书/<书名>.pdf` **复制**（Copy，而非 Move）到 `<书名>/<书名>.pdf`。
3. **书名命名一致**：工作目录名尽量与原 PDF 文件名（去除扩展名）保持一致；如原文件名含杂乱后缀，可在复制时规范化书名并在 `TASKS.md` 中注明对应原文件。
4. **中间产物隔离**：OCR 原始输出放在 `<书名>/ocr/`，章节源码放在 `<书名>/chapters/`，图片放在 `<书名>/figures/`，避免根目录堆积杂散文件。

---

## 2. 转录规范（Xiaomi-OCR）

所有 PDF 文字、公式与表格的转录必须使用本地 **`xiaomi-ocr`** MCP 工具（参考 `xiaomi-ocr` skill）：

1. **优先使用本地文件路径**：调用 `ocr_pdf` 时传入本地绝对路径（如 `<书名>/<书名>.pdf`），不要使用 base64，避免载荷截断。
2. **模式选择**：
   - 印刷体、排版规整的现代教材：使用 `mode="region"`（启用 PP-DocLayoutV3 版面分析与阅读顺序恢复）。
   - 手写笔记、古籍、严重倾斜扫描件或复杂非规整版面：使用 `mode="page"`（整页模式，避免错误切分破坏上下文）。
3. **输出与监控**：
   - 默认 `max_tokens=4096`；若公式/文字极密集导致截断，可在确认推理服务端上下文窗口允许的前提下适当上调。
   - 长任务可通过 `runtime_status` 查询状态；不要把 `Runtime:` 监控文本写入转录正文。
   - 将返回的 Markdown（含 LaTeX 公式与 HTML 表格）按页范围或章节完整保存至 `<书名>/ocr/`。
4. **忠实性原则**：保留模型识别的阅读顺序与不确定性标记，严禁凭空补全或臆造无法辨认的内容；对于模糊处标记 `% TODO: OCR待核对 (p.XX)`。若原书为原生电子版 PDF，对明显的 OCR 乱码或公式错漏应及时与原书 PDF 交叉核对修正。
5. **CPU 预处理 + GPU 满载流水线加速（大部头教材）**：
   - 对于页数较多的教材，推荐采用**两阶段解耦的生产者-消费者流水线**替代逐章串行调用 `ocr_pdf`：
     - **CPU 生产者线程**：单次执行 `PDF 渲染 → PP-DocLayoutV3 版面分析 → 区域裁剪 → Qwen3.5 32px 网格缩放`（消除原链路反复 PNG/Base64 编解码的 4× 往返开销），持续领先 GPU 提前入队，并设置合理队列上限做背压控制。
     - **GPU 消费者池**：跨页、跨章共享同一个区域队列，消除切页与切章等待气泡；复用 HTTP 长连接（`requests.Session`）并设置 `keep_alive=-1` 防止模型在间隙卸载。
     - **显存适配**：根据实际显存合理设置 `num_ctx` 与并发数（例如 4 GB 显存建议 `num_ctx=8192`、`gpu_workers=2`），在保障不 OOM 的前提下让 GPU 保持满载。
     - **等价性要求**：必须直接复用 `Xiaomi-OCR-0` 官方 Prompt、裁剪、OTSL→HTML 转换与页面组装逻辑，确保零精度损失。

---

## 3. LaTeX 重构规范（ElegantBook）

每本书的 LaTeX 工程统一基于 **`ElegantBook`** 模板（当前环境已安装 TeX Live 2026 及 `elegantbook.cls`）。

### 基础模板配置建议
```latex
\documentclass[lang=cn,11pt,normal,color=blue]{elegantbook}
```
> 英文教材将 `lang=cn` 改为 `lang=en`。根据实际需要配置 `title`、`author`、`version`、`date`、`cover` 等元数据。

### 排版与转换要求
1. **编译引擎**：统一使用 **`xelatex`** 编译（中文支持及字体兼容最佳）；涉及参考文献时配合 `bibtex` / `biber`。
   - 标准编译流程：`xelatex -output-directory=build main.tex`（使用 `-output-directory=build` 且正文含 `\include{chapters/...}` 时，需预先创建 `build/chapters/` 目录；如需目录/交叉引用/参考文献，按需多次编译）。
2. **模块化组织**：`main.tex` 只负责导言区、元数据与 `\include{chapters/chXX}`，正文按章节拆分为独立 `.tex` 文件。常用物理与绘图宏包建议包含 `amsmath,amssymb,bm,mathrsfs,extarrows,booktabs,tikz,pgfplots,caption`（`\pgfplotsset{compat=1.18}` 及常用 TikZ 库）。
3. **公式与表格**：
   - 行内公式用 `$...$`，行间公式用 `\[...\]` 或 `equation` / `align` 环境。
   - 将 `xiaomi-ocr` 返回的 HTML `<table>` 转换为规范的 LaTeX `booktabs` 表格（`\toprule`、`\midrule`、`\bottomrule`）。
4. **定理类环境**：充分利用 ElegantBook 内置环境（`definition`、`theorem`、`lemma`、`corollary`、`example`、`exercise`、`proof`、`note`、`remark` 等）。
5. **插图规范（TikZ / PGFPlots 原生重绘优先，禁止直接截图）**：
   - 教材中的概念框图、物理示意图、几何结构、坐标变换、函数曲线等插图，**统一优先使用原生 TikZ / PGFPlots 代码重绘**，源码独立存放在 `<书名>/figures/tikz/figX_Y.tex`，并在正文中通过 `\input{figures/tikz/figX_Y.tex}` 引入。
   - **禁止直接将 PDF 局部截图或裁剪图作为最终成稿插图**；原书局部渲染图仅允许作为重绘比对的临时参考。
   - 曲线图与定量图示应尽量使用 `pgfplots` 按精确方程或参数方程绘制（如摆线、势能曲线等），保持全书统一字体、线宽与配色。
   - **视觉 QA 门禁**：重绘后必须经 `xelatex` 编译并渲染预览图核验，确保无杂文字残留、无标签压线或重叠、无裁切溢出；必要时给压线标签增加白底（`fill=white, inner sep=1pt`）或微调偏移。
   - 习题与例题配图优先使用 `\begin{center}...\captionof{figure}{}\end{center}` 固定在对应题干正下方，避免浮动体错位。
6. **避免盲目覆盖**：人工校对或局部修正过的 `.tex` 章节文件，重新生成时不要直接覆盖。

---

## 4. 标准单书工作流

1. **建档复制**：确认 `原书/<书名>.pdf` 存在 -> 创建 `<书名>/`、`ocr/`、`chapters/`、`figures/` -> 复制 PDF 至 `<书名>/<书名>.pdf`。
2. **环境确认**：确认 `xiaomi-ocr` 推理后端与 MCP 可用，确认 `xelatex` 与 `elegantbook.cls` 可用。
3. **结构梳理**：查看教材目录、总页数与章节页码范围，制定转录分段计划。
4. **OCR 转录与流式写入（单章 `.md` 落盘即写 `.tex`）**：使用 `xiaomi-ocr`（或两阶段流水线）分段转录至 `<书名>/ocr/`。**硬性触发规则：只要某一章节的 PDF 完全转化为 `<书名>/ocr/<stem>.md` 并落盘完成，必须立即启动该章的 `.tex` 写入重构，严禁等待全书或其他章节 OCR 全部完成**。同步完成该章的公式/正文核对、原生 TikZ/PGFPlots 插图重绘、`\include` 挂载与编译校验，实现转录与重构的完全流水线重叠。
5. **模板初始化**：基于 `ElegantBook` 创建 `<书名>/main.tex` 及基本元数据。
6. **逐章增量重构与提交**：每完成一章的 `<书名>/chapters/chXX.tex` 与对应 `figures/tikz/figX_Y.tex`，立即写入工程并更新 `main.tex` 与 `TASKS.md`，避免积压在上下文或临时输出中。
7. **编译与校验**：使用 `xelatex` 编译生成 PDF，排查报错、警告、公式渲染、目录引用与版面溢出问题。
8. **人工抽检收尾**：核对 `TODO: OCR待核对` 标记项，抽检关键章节公式与图表，同步更新 `TASKS.md` 与 `README.md`。
9. **提交并推送 GitHub**：验收通过后，按第 6 节规范清理/忽略临时日志与中间产物，执行 `git add`、`git commit` 与 `git push` 推送至 `origin/main`。

---

## 5. 环境现状备注

- **TeX 发行版**：TeX Live 2026（已安装 `xelatex`）
- **模板类**：`elegantbook.cls`（已内置于系统 TeX 树）
- **OCR 工具**：`xiaomi-ocr` MCP（Ollama 后端 `longwayxu/xiaomi-ocr-0:bf16` + PP-DocLayoutV3 CPU；本机显卡为 NVIDIA GeForce RTX 3050 Laptop GPU 4 GB VRAM，注意合理控制 `num_ctx` 与并发数）

---

## 6. Git 与仓库管理规范

1. **远端仓库**：GitHub 公开仓库 `origin` 为 `https://github.com/wjkuacs/Project-for-Converting-Textbooks-to-LaTeX.git`，默认主分支为 `main`。
2. **忽略编译中间产物与临时日志**：通过 `.gitignore` 排除 `**/build/` 下的辅助与日志文件（`.aux`、`.log`、`.toc`、`.out`、`.fls`、`.fdb_latexmk`、`.synctex.gz`、`.xdv` 等）、`**/ocr/chunks/`、`**/ocr/_page_cache/` 临时切片与缓存，以及 `**/ocr/*.log` 流水线日志，保留最终成稿 `**/build/main.pdf`。
3. **保留最终成稿与源码**：`chapters/*.tex`、`figures/tikz/*.tex`、`figures/cover.jpg`、`main.tex`、`ocr/*.md`、`build/main.pdf` 以及根文档 `AGENTS.md`、`README.md`、`TASKS.md` 均应纳入版本控制。
4. **只读源保护**：严禁在 Git 操作或清理脚本中删除、重命名或修改 `原书/` 中的原始文件。
5. **文档同步**：每完成阶段性里程碑（新增书籍、完成章节重构、修复关键插图或编译验收通过）后，同步更新 `TASKS.md` 与 `README.md`。
6. **提交与推送规范**：
   - 提交前先用 `git status` 检查待提交文件与扩展名，避免误提交临时日志或无关产物；同时留意单文件体积（GitHub 建议 ≤ 50 MB，硬限制 100 MB；如后续新增超大 PDF，建议评估启用 Git LFS）。
   - 提交信息简洁明确，推荐使用 `feat:`、`fix:`、`docs:`、`refactor:` 前缀描述变更内容。
   - **每完成一本书的重构验收或阶段性里程碑（以及经用户确认）后**，主动执行 `git add`、`git commit` 与 `git push` 提交到 GitHub `origin/main`。
   - 若在 Windows 代理环境下遇到 `schannel: failed to receive handshake, SSL/TLS connection failed`，改用 OpenSSL 后端推送；推送大体积 PDF 时可同时增大 `http.postBuffer`（如 500 MB）：
     ```powershell
     git -c http.sslBackend=openssl -c http.postBuffer=524288000 push origin main
     ```
   - 推送完成后核对远端分支引用更新（如 `<old>..<new>  main -> main`）及是否有阻塞报错。
