# 项目任务清单 (TASKS.md)

## 阶段 1：项目初始化与环境确认
- [x] 建立 `原书/` 目录用于存放原始教材 PDF
- [x] 编写 `AGENTS.md` 项目规范（含 CPU+GPU 两阶段流水线、原生 TikZ/PGFPlots 重绘与视觉 QA 门禁、单章 `.md` 落盘即写 `.tex` 规则）
- [x] 验证本地 `xelatex` 与 `elegantbook.cls` 可用（TeX Live 2026）
- [x] 确认 `xiaomi-ocr` 本地推理服务与 MCP 连接就绪（Ollama `longwayxu/xiaomi-ocr-0:bf16` + PP-DocLayoutV3 CPU）
- [x] 确认 `xiaomi-ocr` 的 `mode="region"` 就绪并完成单页实测（p.15）

## 阶段 2：准备教材《经典力学》（高显）
- [x] 将原始教材 PDF 放入 `原书/经典力学 高显.pdf`（只读源，未修改）
- [x] 在项目根目录创建 `经典力学 高显/` 工作目录及子目录（`ocr/`、`chapters/`、`figures/tikz/`、`build/chapters/`）
- [x] 将 `原书/经典力学 高显.pdf` 复制到 `经典力学 高显/经典力学 高显.pdf`
- [x] 记录该书基本信息（373 页，中文，LaTeX/xdvipdfmx 原生电子版 PDF；正文 20 部分共 364 页：前言 p.2–4、绪论 p.13–14、第 1–17 章 p.15–365、数学附录 p.366–373）

## 阶段 3：Xiaomi-OCR 全书转录
- [x] 两阶段解耦 CPU 预处理 + GPU 满载流水线完成全部 343 页追加转录（总计 **7,565 个区域，0 错误**，平均 1.62 s/区域）
- [x] 全书 20 个部分 `.md` 文件全部落盘至 `经典力学 高显/ocr/`（`preface.md`、`intro.md`、`ch01.md`–`ch17.md`、`appendix.md`）

## 阶段 4：ElegantBook 模板搭建与逐章重构
- [x] 创建基于 `ElegantBook` 的 `经典力学 高显/main.tex`（`lang=cn,11pt,normal,color=blue`）
- [x] 完成全部 20 个部分 `.tex` 源文件写入并挂载于 `main.tex`
- [x] 全部 **173 幅**插图采用原生 TikZ / PGFPlots 重绘（`经典力学 高显/figures/tikz/`），无任何 PDF 截图嵌入成稿
- [x] 清理 `figures/` 目录下不再使用的 29 个早期临时 PDF 截图

## 阶段 5：编译调试与质量验收
- [x] 使用 `xelatex -interaction=nonstopmode -output-directory=build main.tex` 完成双遍全书完整编译，输出 [main.pdf](file:///d:/Work/Project-for-Converting-Textbooks-to-LaTeX/经典力学%20高显/build/main.pdf)（**197 页**）
- [x] 清零全部编译错误与未定义引用（**0 errors, 0 undefined references**）
- [x] 核查 `% TODO: OCR待核对` 标记（无遗留）
- [x] 抽检新重构章节（`ch11`–`ch17`、`appendix`）关键 TikZ 插图渲染效果

---

## 第二本书：《力学（物理类）》（舒幼生）

### 阶段 1：建档复制与环境勘察
- [x] 确认 `原书/力学（物理类）-舒幼生.pdf` 存在（只读源，未修改）
- [x] 创建 `力学（物理类）-舒幼生/` 及子目录（`ocr/`、`chapters/`、`figures/tikz/`、`build/chapters/`）
- [x] 将原 PDF 复制至工作目录，并提取封面 `figures/cover.jpg`
- [x] 记录该书基本信息（408 页扫描版 PDF，北京大学出版社 2005 年 9 月第 1 版，ISBN 7-301-09401-9；偏移量 `PDF页码 = 书页码 + 10`；共 11 个部分 401 页：前言 p.5–7、第 1–8 章 p.11–366、数学附录 p.367–396、习题答案 p.397–408）

### 阶段 2：Xiaomi-OCR 两阶段流水线转录
- [x] `preface`（p.5–7，15 个区域，0 错误，30.2 s）-> `ocr/preface.md`
- [x] `ch01` 第1章 质点运动学（p.11–45，35 页，0 错误）-> `ocr/ch01.md`
- [x] `ch02` 第2章 牛顿定律 动量定理（p.46–86，41 页，0 错误）-> `ocr/ch02.md`
- [x] `ch03` 第3章 机械能定理（p.87–120，34 页，0 错误）-> `ocr/ch03.md`
- [x] `ch04` 第4章 角动量定理 天体运动（p.121–158，38 页，0 错误）-> `ocr/ch04.md`
- [x] `ch05` 第5章 质心 刚体（p.159–210，52 页，0 错误）-> `ocr/ch05.md`
- [x] `ch06` 第6章 流体（p.211–239，29 页，0 错误）-> `ocr/ch06.md`
- [x] `ch07` 第7章 振动和波（p.240–315，76 页，0 错误）-> `ocr/ch07.md`
- [x] `ch08` 第8章 狭义相对论（p.316–366，51 页，0 错误）-> `ocr/ch08.md`
- [x] `appendix` 附录 数学补充知识（p.367–396，30 页，0 错误）-> `ocr/appendix.md`
- [x] `answers` 习题答案（p.397–408，12 页，0 错误）-> `ocr/answers.md`
  - **OCR 汇总**：401 页，共 **9,110 个区域，0 错误**，稳态 **0.86 s/区域**

### 阶段 3：ElegantBook 重构与原生 TikZ 绘图
- [x] 初始化 `力学（物理类）-舒幼生/main.tex`
- [x] `chapters/preface.tex`（已核对原书 p.6 修正扫描形近字）
- [x] `chapters/ch01.tex` 第1章 质点运动学（52 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined / 0 Overfull hbox，36 页）
- [x] `chapters/ch02.tex` 第2章 牛顿定律 动量定理（59 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined / 0 Overfull hbox / 0 Missing chars，42 页）
- [x] `chapters/ch03.tex` 第3章 机械能定理（63 幅原生 TikZ 图，独立 `xelatex` 多轮编译 0 errors / 0 warnings，35 页）
- [x] `chapters/ch04.tex` 第4章 角动量定理 天体运动（59 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined / 0 Overfull hbox）
- [x] `chapters/ch05.tex` 第5章 质心 刚体（106 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined）
- [x] `chapters/ch06.tex` 第6章 流体（55 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined / 0 Missing chars，30 页）
- [x] `chapters/ch07.tex` 第7章 振动和波（123 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined / 0 Overfull hbox / 0 Missing chars，3488 行）
- [x] `chapters/ch08.tex` 第8章 狭义相对论（48 幅原生 TikZ 图，独立 `xelatex` 双遍编译 0 errors / 0 undefined / 0 Overfull hbox，47 页）
- [x] `chapters/appendix.tex` 附录 数学补充知识（35 幅原生 TikZ 图，独立 `xelatex` 编译 0 errors / 0 Overfull hbox，31 页）
- [x] `chapters/answers.tex` 习题答案（全 1–8 章 + 附录，共 372 题，独立 `xelatex` 编译 0 errors / 0 Overfull hbox / 0 Missing chars，11 页）

### 阶段 4：编译校验与质量验收
- [x] 全书双遍 `xelatex -interaction=nonstopmode -output-directory=build main.tex` 编译通过，输出 [main.pdf](file:///d:/Work/Project-for-Converting-Textbooks-to-LaTeX/力学（物理类）-舒幼生/build/main.pdf)（**397 页，0 errors，0 undefined references，0 Missing chars**）
- [x] 使用原生 TikZ 重绘专属 16:9 矢量封面 `figures/tikz/cover_art.tex` → `figures/cover.jpg`，替换原书扫描封面
- [x] 统计全书正文与附录原生 TikZ / PGFPlots 插图共 **600 幅**（加封面共 601 个 TikZ 源码，零 PDF 截图嵌入）
- [x] 扫描 `% TODO` 标记（共 12 处：11 处为原书印刷勘误注记，1 处为 `answers.tex:614` 附-25 待核对字样）
- [x] 抽检生成的 `build/main.pdf` 封面、目录及正文渲染效果
- [x] 同步更新 `README.md` 与 `TASKS.md`，提交并推送
