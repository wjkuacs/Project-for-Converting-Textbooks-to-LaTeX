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


---

## 第七本书：《经典力学的数学方法》（V. I. Arnold，齐民友译）

> 对应原文件：`原书/GTM060.经典力学的数学方法，Arnold，齐民友译.pdf`（只读源，未修改）

### 阶段 1：建档复制与环境勘察
- [x] 确认 `原书/GTM060.经典力学的数学方法，Arnold，齐民友译.pdf` 存在（只读源，未修改）
- [x] 创建 `经典力学的数学方法-Arnold/` 及子目录（`ocr/`、`chapters/`、`figures/tikz/`、`build/chapters/`）
- [x] 将原 PDF 复制至工作目录 `经典力学的数学方法-Arnold/经典力学的数学方法-Arnold.pdf`（规范化书名）
- [x] 记录该书基本信息（523 页纯扫描版 PDF，GTM 60 俄文 1974 年版中译本，齐民友译；偏移量 `PDF页码 = 书页码 + 1`，PDF p.1 为下载封页，PDF p.2–523 为书页码 p.1–522；共 3 部分 10 章 + 附录 1–13 + 参考文献 + 译后记 + 汉—英名词对照，计 26 个部分 522 页）

### 阶段 2：Xiaomi-OCR 两阶段流水线转录（已完成）
- [x] `ch01` 第一部分 牛顿力学 + 第1章 实验事实（PDF p.2–13，12 页，192 区域，0 错误）-> `ocr/ch01.md`（已重构 `chapters/ch01.tex` 386 行 + 8 幅原生 TikZ，0 错误 / 0 溢出）
- [x] `ch02` 第2章 运动方程的研究（PDF p.14–52，39 页，602 区域，0 错误）-> `ocr/ch02.md`（已重构 `chapters/ch02.tex` 1,512 行 + 32 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `ch03` 第二部分 拉格朗日力学 + 第3章 变分原理（PDF p.53–74，22 页，338 区域，0 错误；尾行接 p.75 顶部）-> `ocr/ch03.md`（已重构 `chapters/ch03.tex` 797 行 + 13 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `ch04` 第4章 流形上的拉格朗日力学（PDF p.75–99，25 页，377 区域，0 错误；尾行接 ch05 开头）-> `ocr/ch04.md`（已重构 `chapters/ch04.tex` 881 行 + 21 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `ch05` 第5章 振动（PDF p.100–125，26 页，388 区域，0 错误；尾行接 p.126 上半）-> `ocr/ch05.md`（已重构 `chapters/ch05.tex` 1,012 行 + 28 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `ch06` 第6章 刚体（PDF p.126–165，40 页，613 区域，0 错误）-> `ocr/ch06.md`（已重构 `chapters/ch06.tex` 1,512 行 + 32 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `ch07` 第三部分 哈密顿力学 + 第7章 微分形式（PDF p.166–205，40 页，659 区域，0 错误；尾行接 p.206 上半）-> `ocr/ch07.md`（已重构 `chapters/ch07.tex` 1,798 行 + 31 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `ch08` 第8章 辛流形（PDF p.206–240，35 页，519 区域，0 错误；尾行接 p.241 上半）-> `ocr/ch08.md`（已重构 `chapters/ch08.tex` 1,290 行 + 14 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `ch09` 第9章 典则形式（PDF p.241–280，40 页，0 错误；尾行接 p.281 上半）-> `ocr/ch09.md`（已重构 `chapters/ch09.tex` 1,065 行 + 31 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `ch10` 第10章 微扰理论引论（PDF p.281–314，34 页，500 区域，0 错误）-> `ocr/ch10.md`（已重构 `chapters/ch10.tex` 1,160 行 + 19 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `app01` 附录 1 黎曼曲率（PDF p.315–333，19 页，231 区域，0 错误）-> `ocr/app01.md`（已重构 `chapters/app01.tex` 474 行 + 6 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `app02` 附录 2 李群上具不变度量的测地线与理想流体的流体动力学（PDF p.334–361，28 页，344 区域，0 错误）-> `ocr/app02.md`（已重构 `chapters/app02.tex` 672 行 + 2 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `app03` 附录 3 代数流形上的辛构造（PDF p.362–368，7 页，101 区域，0 错误）-> `ocr/app03.md`（已重构 `chapters/app03.tex`，0 错误 / 0 溢出 / 0 缺字）
- [x] `app04` 附录 4 接触构造（PDF p.369–392，24 页，313 区域，0 错误）-> `ocr/app04.md`（已重构 `chapters/app04.tex` + 2 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `app05` 附录 5 具有对称性的动力系统（PDF p.393–403，11 页，145 区域，0 错误）-> `ocr/app05.md`（已重构 `chapters/app05.tex` + 1 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `app06` 附录 6 二次哈密顿函数的标准形式（PDF p.404–408，5 页，54 区域，0 错误）-> `ocr/app06.md`（已重构 `chapters/app06.tex`，0 错误 / 0 溢出 / 0 缺字）
- [x] `app07` 附录 7 哈密顿方程组在驻定点和闭轨附近的标准形式（PDF p.409–424，16 页，166 区域，0 错误）-> `ocr/app07.md`（已重构 `chapters/app07.tex` + 3 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `app08` 附录 8 条件周期运动的摄动理论和柯莫戈洛夫定理（PDF p.425–444，20 页，196 区域，0 错误）-> `ocr/app08.md`（已重构 `chapters/app08.tex` + 1 幅原生 TikZ，0 错误 / 0 溢出 / 0 缺字）
- [x] `app09` 附录 9 庞加莱的几何定理，它的推广和应用（PDF p.445–454，10 页，117 区域，0 错误）-> `ocr/app09.md`（已重构 `chapters/app09.tex`，0 错误 / 0 缺字）
- [x] `app10` 附录 10 依赖于参数的本征频率的重数以及椭球（PDF p.455–468，14 页，133 区域，0 错误）-> `ocr/app10.md`（已重构 `chapters/app10.tex` + 1 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `app11` 附录 11 短波渐近（PDF p.469–477，9 页，93 区域，0 错误）-> `ocr/app11.md`（已重构 `chapters/app11.tex` + 1 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `app12` 附录 12 拉格朗日奇点（PDF p.478–485，8 页，88 区域，0 错误）-> `ocr/app12.md`（已重构 `chapters/app12.tex` + 2 幅原生 TikZ，0 错误 / 0 缺字）
- [x] `app13` 附录 13 Korteweg-de Vries 方程（PDF p.486–489，4 页，44 区域，0 错误）-> `ocr/app13.md`（已重构 `chapters/app13.tex`，0 错误 / 0 缺字）
- [x] `references` 参考文献（PDF p.490–502，13 页，160 区域，0 错误）-> `ocr/references.md`（已重构 `chapters/references.tex`，俄/英/法/德/日文献规范化排版，0 缺字）
- [x] `afterword` 译后记（PDF p.503–504，2 页，16 区域，0 错误）-> `ocr/afterword.md`（已重构 `chapters/afterword.tex`，0 缺字）
- [x] `glossary` 汉—英名词对照（PDF p.505–523，19 页，163 区域，0 错误）-> `ocr/glossary.md`（已重构 `chapters/glossary.tex` 规范 `longtable` + `booktabs` 双栏对照表，补全扫描漏行）
  - **OCR 汇总**：522 页，共 **7,082 个区域，0 错误**，稳态 **0.94 s/区域**（总耗时 6,629.7 s）

### 阶段 3：ElegantBook 重构与原生 TikZ 绘图
- [x] 初始化 `经典力学的数学方法-Arnold/main.tex` 与专属矢量封面 `figures/tikz/cover_art.tex` -> `figures/cover.jpg`（已完成视觉 QA）
- [x] 全部 **26 个部分**（第一至第三部分共 10 章、附录 1–13、参考文献、译后记、汉—英名词对照）完成写入并挂载于 `main.tex`（共 **16,465 行** LaTeX 源码）
- [x] 全部 **248 幅**正文与附录插图采用原生 TikZ / PGFPlots 重绘（加专属矢量封面共 **249 个** TikZ 源码，零 PDF 截图嵌入）

### 阶段 4：编译校验与质量验收
- [x] 全书双遍 `xelatex` 编译通过，输出 [main.pdf](file:///d:/Work/Project-for-Converting-Textbooks-to-LaTeX/经典力学的数学方法-Arnold/build/main.pdf)（**360 页，2.52 MB，0 errors，0 undefined references，0 Missing chars**；仅 20 处轻微 `Overfull \hbox`）
- [x] 扫描 `% TODO` 标记（**0 处遗留**）
- [x] 抽检封面、目录、正文、附录、参考文献、译后记与汉—英名词对照渲染效果
- [x] 清理临时 `build/test_*` 编译产物，仅保留最终成稿 `build/main.pdf`
- [x] 同步更新 `README.md` 与 `TASKS.md`

---

## 第八本书：《General Relativity for the Gifted Amateur》（Tom Lancaster, Stephen J. Blundell）

> 对应原文件：`原书/General Relativity for the Gifted Amateur (Tom Lancaster, Stephen Blundell) (z-library.sk, 1lib.sk, z-lib.sk).pdf`（只读源，未修改）

### 阶段 1：建档复制与环境勘察
- [x] 确认 `原书/` 中原始 PDF 存在（只读源，未修改）
- [x] 创建 `General Relativity for the Gifted Amateur/` 及子目录（`ocr/`、`chapters/`、`figures/tikz/`、`build/chapters/`）
- [x] 将原 PDF 复制至工作目录 `General Relativity for the Gifted Amateur/General Relativity for the Gifted Amateur.pdf`（规范化书名，去除杂乱后缀）
- [x] 提取封面图至 `figures/cover.jpg`（1134×1489，重构时可按需用原生 TikZ 封面替换）
- [x] 记录该书基本信息（641 页，英文原生电子版 PDF，Oxford University Press 2025 年版，ISBN 978-0-19-286740-7，DOI `10.1093/oso/9780192867407.001.0001`；偏移量 `PDF页码 = 书页码 + 17`；含前言、第 0 章 Overture、第 I–VI 部分共 50 章、附录 A–E、索引）
- [x] 初始化基于 `ElegantBook`（`lang=en,11pt,normal,color=blue`）的 `main.tex` 并预置全部章节与附录 `\include` 占位注释
- [x] 验证本地 `xiaomi-ocr` / Ollama 推理服务已就绪（`http://127.0.0.1:11434`，`longwayxu/xiaomi-ocr-0:bf16` 已常驻 `100% GPU`，`CONTEXT 8192`，`UNTIL Forever`）

### 阶段 2：OCR 转录与流式重构（全部完成）
- [x] 前言 `preface`（PDF p.6–7，已落盘 `ocr/preface.md` 并完成 `chapters/preface.tex` 核对重构与挂载编译）
- [x] 第 0 章 `ch00` Overture（PDF p.18–27，已落盘 `ocr/ch00.md`，完成 `chapters/ch00.tex` 与 6 幅原生 TikZ 图 `fig0_1`–`fig0_6` 重绘及挂载编译，并完成视觉 QA 修正）
- [x] 第 1 章 `ch01` Special relativity（PDF p.29–38，已落盘 `ocr/ch01.md`，完成 `chapters/ch01.tex` 与 10 幅原生 TikZ/PGFPlots 图 `fig1_1`–`fig1_10` 重绘及挂载）
- [x] 第 2 章 `ch02` Vectors in flat spacetime（PDF p.39–52，已落盘 `ocr/ch02.md`，完成 `chapters/ch02.tex` 与 8 幅原生 TikZ 图 `fig2_1`–`fig2_8` 重绘及挂载）
- [x] 第 3 章 `ch03` Coordinates（PDF p.53–59，已落盘 `ocr/ch03.md`，完成 `chapters/ch03.tex` 与 6 幅原生 TikZ 图 `fig3_1`–`fig3_6` 重绘及挂载）
- [x] 第 4 章 `ch04` Linear slot machines（PDF p.60–72，已落盘 `ocr/ch04.md`，完成 `chapters/ch04.tex` 与 6 幅原生 TikZ 图 `fig4_1`–`fig4_6` 重绘及挂载）
- [x] 第 5 章 `ch05` The metric（PDF p.73–83，已落盘 `ocr/ch05.md`，完成 `chapters/ch05.tex` 与 3 幅原生 TikZ 图 `fig5_1`–`fig5_3` 重绘及挂载） — **Part I 全部完成！（74 页，0 errors，已推送 `dd281f4`）**
- [x] 第 6 章 `ch06` Finding a theory of gravitation（PDF p.85–97，已落盘 `ocr/ch06.md`，完成 `chapters/ch06.tex` 与 6 幅原生 TikZ 图 `fig6_1`–`fig6_6` 重绘及挂载）
- [x] 第 7 章 `ch07` Parallel lines and the covariant derivative（PDF p.98–107，已落盘 `ocr/ch07.md`，完成 `chapters/ch07.tex` 与 6 幅原生 TikZ 图 `fig7_1`–`fig7_6` 重绘及挂载）
- [x] 第 8 章 `ch08` Free fall and geodesics（PDF p.108–117，已落盘 `ocr/ch08.md`，完成 `chapters/ch08.tex` 与 7 幅原生 TikZ 图 `fig8_1`–`fig8_7` 重绘及边栏挂载）
- [x] 第 9 章 `ch09` Geodesic equations and connection coefficients（PDF p.118–124，已落盘 `ocr/ch09.md`，完成 `chapters/ch09.tex` 与 2 幅原生 TikZ 图 `fig9_1`–`fig9_2` 重绘及边栏挂载）
- [x] 第 10 章 `ch10` Making measurements in relativity（PDF p.125–136，已落盘 `ocr/ch10.md`，完成 `chapters/ch10.tex` 与 3 幅原生 TikZ 图 `fig10_1`–`fig10_3` 重绘及边栏挂载）
- [x] 第 11 章 `ch11` Riemann curvature and the Ricci tensor（PDF p.137–147，已落盘 `ocr/ch11.md`，完成 `chapters/ch11.tex` 与 5 幅原生 TikZ 图 `fig11_1`–`fig11_5` 重绘及边栏挂载）
- [x] 第 12 章 `ch12` The energy-momentum tensor（PDF p.148–157，已落盘 `ocr/ch12.md`，完成 `chapters/ch12.tex` 与 4 幅原生 TikZ 图 `fig12_1`–`fig12_4` 重绘及边栏挂载）
- [x] 第 13 章 `ch13` The gravitational field equations（PDF p.158–167，已落盘 `ocr/ch13.md`，完成 `chapters/ch13.tex` 与 2 幅原生 TikZ 图 `fig13_1`–`fig13_2` 重绘及边栏挂载）
- [x] 第 14 章 `ch14` The triumphs of general relativity（PDF p.168–173，已落盘 `ocr/ch14.md`，完成 `chapters/ch14.tex` 与 3 幅原生 TikZ 图 `fig14_1`–`fig14_3` 重绘及边栏挂载） — **Part II 全部完成！（187 页，0 errors, 0 undefined, 0 missing chars，78 个原生 TikZ 源码）**
- [x] 第 15 章 `ch15` An introduction to cosmology（PDF p.175–185，已落盘 `ocr/ch15.md`，完成 `chapters/ch15.tex` 与 5 幅原生 TikZ 图 `fig15_1`–`fig15_5` 重绘及边栏挂载）
- [x] 第 16 章 `ch16` Robertson--Walker spaces（PDF p.186–197，已落盘 `ocr/ch16.md`，完成 `chapters/ch16.tex` 与 6 幅原生 TikZ 图 `fig16_1`–`fig16_6` 重绘及边栏挂载）
- [x] 第 17 章 `ch17` The Friedmann equations（PDF p.198–204，已落盘 `ocr/ch17.md`，完成 `chapters/ch17.tex` 及边栏挂载）
- [x] 第 18 章 `ch18` Universes of the past and future（PDF p.205–217，已落盘 `ocr/ch18.md`，完成 `chapters/ch18.tex` 与 15 幅原生 TikZ/PGFPlots 图 `fig18_1`–`fig18_15` 重绘及边栏挂载）
- [x] 第 19 章 `ch19` Causality, infinity, and horizons（PDF p.218–233，已落盘 `ocr/ch19.md`，完成 `chapters/ch19.tex` 与 22 幅原生 TikZ 图 `fig19_1`–`fig19_22` 重绘及边栏挂载） — **Part III 全部完成！（249 页，0 errors, 0 undefined, 0 missing chars）**
- [x] Part IV: Orbits, stars, and black holes — 第 20–29 章（PDF p.234–323）
  - [x] 第 20 章 `ch20` Newtonian orbits（8 幅原生 TikZ）
  - [x] 第 21 章 `ch21` The Schwarzschild geometry
  - [x] 第 22 章 `ch22` Motion in the Schwarzschild geometry（7 幅原生 TikZ）
  - [x] 第 23 章 `ch23` Orbits in the Schwarzschild geometry（5 幅原生 TikZ）
  - [x] 第 24 章 `ch24` Photons in the Schwarzschild geometry（8 幅原生 TikZ）
  - [x] 第 25 章 `ch25` Black holes（11 幅原生 TikZ）
  - [x] 第 26 章 `ch26` Black-hole singularities（7 幅原生 TikZ）
  - [x] 第 27 章 `ch27` Kruskal--Szekeres coordinates（9 幅原生 TikZ）
  - [x] 第 28 章 `ch28` Hawking radiation（3 幅原生 TikZ）
  - [x] 第 29 章 `ch29` Charged and rotating black holes（6 幅原生 TikZ）
- [x] Part V: Geometry — 第 30–38 章（PDF p.324–427，已全部完成并通过 **461 页** 零错误双遍编译验收）
  - [x] 第 30 章 `ch30` Classical curvature（8 幅原生 TikZ）
  - [x] 第 31 章 `ch31` A reintroduction to geometry（10 幅原生 TikZ）
  - [x] 第 32 章 `ch32` Differential forms（5 幅原生 TikZ）
  - [x] 第 33 章 `ch33` Exterior and Lie derivatives（5 幅原生 TikZ）
  - [x] 第 34 章 `ch34` Geometry of the connection（3 幅原生 TikZ）
  - [x] 第 35 章 `ch35` Riemann curvature revisited（4 幅原生 TikZ）
  - [x] 第 36 章 `ch36` Cartan's method（1 幅原生 TikZ）
  - [x] 第 37 章 `ch37` Duality and the volume form（1 幅原生 TikZ）
  - [x] 第 38 章 `ch38` Forms, chains, and Stokes' theorem（2 幅原生 TikZ）
- [x] Part VI: Classical and quantum fields — 第 39–50 章（PDF p.428–570，已全部完成并通过 **601 页** 零错误双遍编译验收）
  - [x] 第 39 章 `ch39` Fluids as dry water（2 幅原生 TikZ）
  - [x] 第 40 章 `ch40` Lagrangian field theory（1 幅原生 TikZ）
  - [x] 第 41 章 `ch41` Inflation（7 幅原生 TikZ）
  - [x] 第 42 章 `ch42` The electromagnetic field（3 幅原生 TikZ）
  - [x] 第 43 章 `ch43` Charge conservation and the Bianchi identity（3 幅原生 TikZ）
  - [x] 第 44 章 `ch44` Gauge fields（5 幅原生 TikZ）
  - [x] 第 45 章 `ch45` Weak gravitational fields
  - [x] 第 46 章 `ch46` Gravitational waves（5 幅原生 TikZ/PGFPlots）
  - [x] 第 47 章 `ch47` The properties of gravitons（2 幅原生 TikZ）
  - [x] 第 48 章 `ch48` Higher dimensional spacetime（1 幅原生 TikZ）
  - [x] 第 49 章 `ch49` From classical to quantum gravity（13 幅原生 TikZ）
  - [x] 第 50 章 `ch50` The Big-Bang singularity（4 幅原生 TikZ）
- [x] 附录 A–E（PDF p.571–630）与索引（PDF p.631–641）— **全部完成！**
  - [x] 附录 A `appA` Further reading（符号约定 `booktabs` 表、分章推荐阅读与参考文献）
  - [x] 附录 B `appB` Conventions and notation（电磁单位制、矢量/1-形式/张量与协变导数）
  - [x] 附录 C `appC` Manifolds and bundles（21 幅原生 TikZ 图 `figC_1`–`figC_21`）
  - [x] 附录 D `appD` Embedding（8 幅原生 TikZ 图 `figD_1`–`figD_8`）
  - [x] 附录 E `appE` Answers to selected problems（197 题解答 + `figE_1` 原生 TikZ 图）
  - [x] 索引 `index`（双栏 `multicols` 完整 1,050 条索引项）
  - **OCR 汇总**：620/620 页，**15,755 个区域，0 错误**

### 阶段 3：编译校验与质量验收（全部完成）
- [x] 全书 **58 个部分**双遍 `xelatex` 编译通过，输出 [main.pdf](file:///d:/Work/Project-for-Converting-Textbooks-to-LaTeX/General%20Relativity%20for%20the%20Gifted%20Amateur/build/main.pdf)（**716 页，0 errors，0 undefined references，0 Missing chars**）
- [x] 全部 **305 个**原生 TikZ / PGFPlots 源码文件（`figures/tikz/`），无 PDF 局部截图嵌入
- [x] 全书 **26,613 行** LaTeX 源码，**0 处 `% TODO` 遗留**
- [x] 抽检附录 C、D、E 及索引成稿页面视觉效果
- [x] 同步更新 `README.md` 与 `TASKS.md`，提交并推送至 `origin/main`
