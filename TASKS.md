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
