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
├── 力学（物理类）-舒幼生/    # 已完成重构的教材工程（397 页，600 幅插图 + 原生 TikZ 封面）
├── 现代光学基础(第二版)-钟锡华/ # 已完成重构的教材工程（352 页，417 幅插图 + 原生 TikZ 封面）
├── 统计力学(第三版)-Pathria/   # 已完成重构的教材工程（493 页，147 幅插图 + 原生 TikZ 封面）
├── 近代物理学（第4版）/        # 已完成重构的教材工程（347 页，180 幅插图 + 原生 TikZ 封面）
├── 数学物理方法-杨孔庆/        # 已完成重构的教材工程（311 页，75 幅插图 + 原生 TikZ 封面）
├── 经典力学的数学方法-Arnold/  # 已完成重构的教材工程（360 页，248 幅插图 + 原生 TikZ 封面）
├── General Relativity for the Gifted Amateur/ # 已完成重构的英文教材工程（716 页，305 幅原生 TikZ，双栏边注版式）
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

### 3. 《现代光学基础（第二版）》（钟锡华，北京大学出版社 2012 年第 2 版）
- **原书信息**：474 页，中文扫描版 PDF（ISBN 978-7-301-17469-2）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **466 页、9,099 个区域，0 错误**（稳态 **0.67 s/区域**）
  - 全部 **10 个部分**（内容简介与前言/序、第 1–9 章）均已模块化写入 `chapters/`
  - 全部 **417 幅插图**均采用原生 **TikZ / PGFPlots** 重绘，无 PDF 局部截图嵌入
  - 已配备原生 TikZ 绘制的专属光学主题封面图（`figures/tikz/cover_art.tex` → `figures/cover.jpg`）
  - 经双遍 `xelatex` 编译通过：**352 页，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`现代光学基础(第二版)-钟锡华/build/main.pdf`

### 4. 《统计力学（第三版）》（R. K. Pathria, Paul D. Beale 著；方锦清、戴越译；高等教育出版社 2017 年第 3 版）
- **原书信息**：726 页，中文扫描版 PDF（ISBN 978-7-04-047913-3；原文件 `原书/统计力学 (第三版) (R. K. Pathria) OCR+书签修正.pdf`）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **655 页（1 页空白跳过）、13,144 个区域，0 错误**（稳态 **0.64 s/区域**）
  - 全部 **19 个部分**（前言与历史的回顾、第 1–16 章、附录 A–I、译后记）均已模块化写入 `chapters/`（共 **16,038 行** LaTeX 源码）
  - 全部 **147 幅正文与附录插图**均采用原生 **TikZ / PGFPlots** 重绘，无 PDF 局部截图嵌入
  - 已配备原生 TikZ 绘制的专属统计力学主题封面图（`figures/tikz/cover_art.tex` → `figures/cover.jpg`）
  - 经双遍 `xelatex` 编译通过：**493 页，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`统计力学(第三版)-Pathria/build/main.pdf`

### 5. 《近代物理学（第4版）》（徐克尊、陈向军、陈宏芳 编著，中国科学技术大学出版社 2019 年第 4 版）
- **原书信息**：474 页，中文纯扫描版 PDF（ISBN 978-7-312-04219-5；原文件 `原书/近代物理学（第4版）.pdf`）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **451 页、6,125 个区域，0 错误**（稳态 **1.10 s/区域**）
  - 全部 **13 个部分**（编审委员会/总序/前言、第 1–9 章、附录 I–V、习题答案、主要参考书目）均已模块化写入 `chapters/`（共 **8,617 行** LaTeX 源码）
  - 全部 **180 幅正文、习题与附录插图**均采用原生 **TikZ / PGFPlots** 重绘，无 PDF 局部截图嵌入
  - 已配备原生 TikZ 绘制的专属量子/原子物理主题封面图（`figures/tikz/cover_art.tex` → `figures/cover.jpg`）
  - 经双遍 `xelatex` 编译通过：**347 页，2.97 MB，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`近代物理学（第4版）/build/main.pdf`

### 6. 《数学物理方法》（杨孔庆 编著，高等教育出版社 2012 年第 1 版）
- **原书信息**：409 页，中文扫描版 PDF（ISBN 978-7-04-036403-3；原文件 `原书/数学物理方法 (杨孔庆) OCR+书签.pdf`）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **399 页、9,041 个区域，0 错误**
  - 全部 **25 个部分**（前言、第 1–22 章、附录分离变量法、主要参考文献）均已模块化写入 `chapters/`
  - 全部 **75 幅正文与习题插图**均采用原生 **TikZ / PGFPlots** 重绘，无 PDF 局部截图嵌入；附录原书流程图已重构为原生 TikZ 框图与规范 `booktabs` 摘要表
  - 已配备原生 TikZ 绘制的专属数学物理主题封面图（`figures/tikz/cover_art.tex` → `figures/cover.jpg`）
  - 经双遍 `xelatex` 编译通过：**311 页，2.05 MB，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`数学物理方法-杨孔庆/build/main.pdf`

### 7. 《经典力学的数学方法》（V. I. Arnold 著，齐民友 译，GTM 60）
- **原书信息**：523 页，中文纯扫描版 PDF（原文件 `原书/GTM060.经典力学的数学方法，Arnold，齐民友译.pdf`）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **522 页、7,082 个区域，0 错误**（稳态 **0.94 s/区域**）
  - 全部 **26 个部分**（第一至第三部分共 10 章、附录 1–13、参考文献、译后记、汉—英名词对照）均已模块化写入 `chapters/`（共 **16,465 行** LaTeX 源码，**0 处 `% TODO` 遗留**）
  - 全部 **248 幅正文与附录插图**（图 1–246 及附录 2 两幅交换图）均采用原生 **TikZ / PGFPlots** 重绘，无任何 PDF 局部截图嵌入
  - 已配备原生 TikZ 绘制的专属辛几何/不变环面主题封面图（`figures/tikz/cover_art.tex` → `figures/cover.jpg`）
  - 经双遍 `xelatex` 编译通过：**360 页，2.52 MB，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`经典力学的数学方法-Arnold/build/main.pdf`

### 8. *General Relativity for the Gifted Amateur*（Tom Lancaster, Stephen J. Blundell, Oxford University Press 2025）
- **原书信息**：641 页，英文原生电子版 PDF（ISBN `978-0-19-286740-7`，DOI `10.1093/oso/9780192867407.001.0001`；原文件 `原书/General Relativity for the Gifted Amateur (Tom Lancaster, Stephen Blundell) (z-library.sk, 1lib.sk, z-lib.sk).pdf`）
- **重构成果**：
  - 两阶段 CPU+GPU OCR 流水线转录 **620/620 页、15,755 个区域，0 错误**
  - 采用还原原书 Oxford GRGA 风格的**非对称双栏教材版式**（正文主栏 + 60 mm 宽外侧边栏，奇数页在右、偶数页在左，自动承载 `\grsidenote` 边注、`\mfig` 边栏插图与 `grtip` 提示框）
  - 全部 **58 个部分**（前言、第 0–50 章跨 Part I–VI、附录 A–E、双栏索引）均已模块化写入 `chapters/`（共 **26,613 行** LaTeX 源码，**0 处 `% TODO` 遗留**）
  - 全部 **305 个**原生 **TikZ / PGFPlots** 插图源码（`figures/tikz/`），无任何 PDF 局部截图嵌入
  - 经双遍 `xelatex` 编译通过：**716 页，0 错误，0 未定义引用，0 Missing chars**
  - 输出成稿：`General Relativity for the Gifted Amateur/build/main.pdf`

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
