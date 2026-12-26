# Project-for-Converting-Textbooks-to-LaTeX

将教材 PDF 通过本地 **`Xiaomi-OCR-0`** 转录与 **`ElegantBook` + 原生 TikZ / PGFPlots** 重构为高质量、可编辑、可编译 LaTeX 电子教材的工程仓库。

---

## 目录结构

```text
Project-for-Converting-Textbooks-to-LaTeX/
├── AGENTS.md                 # 项目协作规范（目录、OCR、LaTeX、TikZ、Git）
├── README.md                 # 项目说明（本文件）
├── TASKS.md                  # 任务清单与进度跟踪
├── .gitignore                # Git 忽略规则（排除编译中间产物与临时切片）
├── 原书/                     # 原始教材 PDF（只读源目录）
├── 经典力学 高显/            # 已完成重构的教材工程（197 页，173 幅 TikZ）
└── 力学（物理类）-舒幼生/    # 已完成重构的教材工程（397 页，600 幅插图 + 原生 TikZ 封面）
    ├── main.tex              # ElegantBook 主控文件
    ├── chapters/             # 按章节拆分的 11 个 .tex 源文件
    ├── figures/
    │   ├── cover.jpg         # 教材封面图
    │   └── tikz/             # 600 幅原生 TikZ / PGFPlots 插图源码
    ├── ocr/                  # xiaomi-ocr 转录的原始 Markdown 输出
    └── build/                # 编译输出（main.pdf）
```

---

## 已完成教材

### 1. 《经典力学》（高显，中山大学理论力学讲义）
- **原书信息**：373 页，中文原生电子版 PDF
- **重构成果**：
  - 全部 **20 个部分**（前言、绪论、第 1–17 章、数学附录）均已模块化写入 `chapters/`
  - 全部 **173 幅插图**均采用原生 **TikZ / PGFPlots** 重绘，无 PDF 局部截图嵌入
  - 已配备定制经典力学主题封面图（`figures/cover.jpg`）
  - 经两遍 `xelatex` 编译通过：**197 页，0 错误，0 未定义引用**
  - 输出成稿：`经典力学 高显/build/main.pdf`

### 2. 《力学（物理类）》（舒幼生，北京大学出版社 2005 年第 1 版）
- **原书信息**：408 页，中文扫描版 PDF（ISBN 7-301-09401-9）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **401 页、9,110 个区域，0 错误**（稳态 **0.86 s/区域**）
  - 全部 **11 个部分**（前言、第 1–8 章、附录数学补充知识、习题答案）均已模块化写入 `chapters/`
  - 全部 **600 幅插图**均采用原生 **TikZ / PGFPlots** 重绘，无 PDF 局部截图嵌入
  - 已配备原生 TikZ 绘制的专属主题封面图（`figures/tikz/cover_art.tex` → `figures/cover.jpg`）
  - 经 `xelatex` 编译通过：**397 页，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`力学（物理类）-舒幼生/build/main.pdf`

---

## 本地编译方式

环境要求：**TeX Live**（含 `xelatex` 与 `elegantbook.cls`）。

```powershell
cd "经典力学 高显"
New-Item -ItemType Directory -Force -Path build/chapters | Out-Null
xelatex -interaction=nonstopmode -output-directory=build main.tex
xelatex -interaction=nonstopmode -output-directory=build main.tex
```

编译完成后可在 `经典力学 高显/build/main.pdf` 查看生成的 PDF。

---

## Git 仓库与同步

- **远端仓库**：`https://github.com/wjkuacs/Project-for-Converting-Textbooks-to-LaTeX`（公开仓库，主分支 `main`）
- **日常提交与推送**：
  ```powershell
  git add .
  git commit -m "docs: update notes"
  git push origin main
  ```
- 若在 Windows 代理环境下出现 `schannel` SSL 握手失败，可切换为 OpenSSL 后端：
  ```powershell
  git -c http.sslBackend=openssl push origin main
  ```
- 编译中间文件与 `ocr/chunks/` 临时分章 PDF 已通过 `.gitignore` 自动忽略，仅保留源码与最终成稿 `build/main.pdf`。

---

## 工作流与规范

完整的目录铁律、Xiaomi-OCR 两阶段 CPU+GPU 流水线、ElegantBook 排版规范、TikZ 原生重绘与视觉 QA 门禁以及 Git 管理规范，请参阅 [AGENTS.md](AGENTS.md)。

当前进度与验收记录请参阅 [TASKS.md](TASKS.md)。
