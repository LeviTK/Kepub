# Kepub 开发全景与长期清单

**先让一本已经创建的书能安全加章、加图、调整阅读顺序，再做复杂排版和桌面界面。** 主线能一次生成 1–64 章、编辑已有内容并正式导出。[B5 #48](https://github.com/LeviTK/Kepub/issues/48) 的[契约草案](CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)提出先把图片和 OPF 清单一起提交、一起回滚，再单独切换封面和导航角色。下一步核定预算、补齐正反样例和独立审查，同时准备 [F1 #64](https://github.com/LeviTK/Kepub/issues/64) 的公开样书。B5 尚未冻结或交付代码。

盘点日期：2026-12-27（台北），截至 [#82 合并后的主线快照](https://github.com/LeviTK/Kepub/commit/5b919936d88e4cab88a8ccd66bfbe70039adbd6b)，tree `0a831a40d56b502611dcea578147cf3cf2681874`。下文按 [开发方案 §0.2](DEVELOPMENT_PLAN.md#02-最小制书闭环优先八域三级拆分与交付顺序) 编号；例如 C1 指章节维护，不是早期同名的 CLI 诊断批次。本文用于排期和查证，不改变[操作契约](CLI_CONTRACT.md)或授权范围。

## 49 条开放 Issue 中，32 条是未结模块

| GitHub 记录 | 总数 | 已处理 | 待处理 |
| --- | ---: | --- | --- |
| [Issue](https://github.com/LeviTK/Kepub/issues?q=is%3Aissue) | 62 | 13 已关闭：9 项基础修复、B1–B3、1 项 B3 回归 | 49 开放：32 模块、9 个路线及领域父项、8 个跨域跟踪项 |
| [PR](https://github.com/LeviTK/Kepub/pulls?q=is%3Apr) | 20 | 9 已合并，10 关闭未单独合并，提交已集成 | 1 开放：环境修复与 B5 草案 #81 |
| [制书路线 #31](https://github.com/LeviTK/Kepub/issues/31) 下的模块 | 35 | 3 个已验收关闭，11 条三级任务已勾选 | 32 个仍开放，117 条三级任务未勾选 |

第三行是 Issue 的子集。128 条三级任务只统计 #40–#74 正文中的模块编号清单。**未勾选不代表零实现，勾选比例也不代表工期进度。** 例如 F1 已有无图片、单层目录的首增量证据，完整样书仍缺。M0 与 M1 合计 14 个模块，剩 11 个；M1 单独剩 10 个。

| 领域父项（均开放） | 已关模块 / 总数 | 已勾细项 / 总数 | 主要缺口 |
| --- | ---: | ---: | --- |
| [A 结构分析 #32](https://github.com/LeviTK/Kepub/issues/32) | 0/4 | 0/12 | 从分项查询整理出文件、阅读顺序和内容角色视图 |
| [B 出版管理 #33](https://github.com/LeviTK/Kepub/issues/33) | 3/5 | 11/17 | 资源新增、扩展元数据 |
| [C 章节导航 #34](https://github.com/LeviTK/Kepub/issues/34) | 0/5 | 0/19 | 增章、重排、目录同步，后续改名和拆章 |
| [D 正文注释 #35](https://github.com/LeviTK/Kepub/issues/35) | 0/4 | 0/14 | 语义模板、脚注往返、批语来源 |
| [E 样式图片 #36](https://github.com/LeviTK/Kepub/issues/36) | 0/6 | 0/23 | 固定模板参数、封面插图、保真 CSS 与字体诊断 |
| [F 验证交付 #37](https://github.com/LeviTK/Kepub/issues/37) | 0/5 | 0/20 | 完整样书、跨操作恢复、端到端与平台验收 |
| [G 旧书迁移 #38](https://github.com/LeviTK/Kepub/issues/38) | 0/3 | 0/12 | 离线输入资格、显式转换、特殊字形研究 |
| [H 工作台 #39](https://github.com/LeviTK/Kepub/issues/39) | 0/3 | 0/11 | 双树、隔离预览、可视编辑评估 |

## 主线已经能编辑，新增文件还缺事务支持

| 已有能力与代码入口 | 后续开发可以复用什么 | 当前边界 |
| --- | --- | --- |
| [能力注册](../internal/app/app.go)、[查询与导出](../internal/app/workspace.go) | `info`、`inspect`、`toc`、`content`、`search`、打包与正式导出 | 分项查询不等于 A1/A2。`resource.rename`、`workspace.list`、`preview`、`amp` 仍标为 planned |
| [新建](../internal/workspace/newbook.go)、[核心元数据](../internal/workspace/core_metadata.go) | 定义 v1 生成横排 XHTML、固定 CSS 和单层目录；schema 8 可改已有标题、作者、语言、标识符和修改时间 | 创建时的章节列表不能当成创建后加章或重排；B3 不提供任意增删字段或贡献者角色管理 |
| [编辑与差异](../internal/workspace/edit.go)、[结构门禁](../internal/workspace/structure.go) | 多资源编辑、受控 XHTML 结构、替换、跨资源子树移动；`compareTrees` 能识别新增项 | `writeCandidateFile` 先打开已有目标，`expectedDiff` 只遍历基线条目。仅放开写文件仍会漏掉新增文件和父目录的预期差异 |
| [出版物](../internal/publication/)、[引用](../internal/references/)、[修复](../internal/fix/) | 解析 OPF、XML 来源和引用；已有提案、诊断差异及两条原生修复 | 提取完整不授予写权限。CSS、脚本等未知依赖不能当作无引用；完整 T2 仍欠字体混淆资格、旧工作区重评及 OPF、NCX、SVG、CSS 等联动 |
| [生命周期](../internal/workspace/lifecycle.go)、[恢复](../internal/workspace/checkpoint.go) | 候选、实际差异、拒绝、接受、来源重算、检查点和恢复 | `AcceptedSnapshot` 已复用本次验证结果，仍复制并核验整书。版本链尚未按内容去重 |

源码与发行包分开看。[Linux amd64 预发行 v0.1.0-alpha.1](https://github.com/LeviTK/Kepub/releases/tag/v0.1.0-alpha.1) 指向 [PR #76 的合并提交](https://github.com/LeviTK/Kepub/commit/217d42b46798f9039d8df3cd2e8bdc0fe0005b16)，不含 [#79 的修复](https://github.com/LeviTK/Kepub/pull/79)。当前没有稳定版或 Mac 发行包。主线相对 [#79 合并点](https://github.com/LeviTK/Kepub/commit/cdc35feb5330564ab25f7da085578f439b1404b0) 增加了文档、规则配置与 CI 分流脚本和测试，未改变 Go 产品。

## 核心优先：用同一本书验收 M0 和 M1

以下每个勾选框对应一个模块，链接保留原始细项、难度和前置要求。已勾选的三项不用重写。建议先并行准备 B5 契约和 F1 样书；F1 满足前置后开展只读报告。F2 随每次写入能力一起验证，F3 最后汇总。

### 已交付的起点

- [x] [B1 #44](https://github.com/LeviTK/Kepub/issues/44) 原生来源与初始已接受版本，旧导入工作区保持兼容。
- [x] [B2 #45](https://github.com/LeviTK/Kepub/issues/45) 从定义创建最小 EPUB3，正式检查后原子发布并重开。见[新建收据](verification/NATIVE_EPUB3_MINIMUM.md)。
- [x] [B3 #46](https://github.com/LeviTK/Kepub/issues/46) 核心元数据查询和受控修改，保留非目标字节。见[B3 收据和修复附录](verification/B3_CORE_METADATA.md)。

### 第一批：先确定样书和资源新增的失败边界

- [ ] [F1 #64](https://github.com/LeviTK/Kepub/issues/64) 补齐公开样书和分阶段预期：封面、前言、至少三章、附录、插图、重复标题与卷章两层目录。预先写明 ZIP 清单、阅读顺序、目录目标和拒绝后应保留的字节。
- [ ] [B5 #48](https://github.com/LeviTK/Kepub/issues/48) 依赖 B1/B2。按下表分三步交付；只有普通资源和必要属性都验收后才结项。
- [ ] [F2 #65](https://github.com/LeviTK/Kepub/issues/65) 依赖 F1/B1。每批核真实候选、拒绝历史、正式接受、仅导出已接受版本；测试中断后再次恢复、输入漂移、旧格式、无变化和不覆盖输出。
- [ ] [A1 #40](https://github.com/LeviTK/Kepub/issues/40) 依赖 F1。报告有界 ZIP 树、显式与隐式目录、压缩与展开大小、资源类型；终端与 JSON 对账。
- [ ] [A2 #41](https://github.com/LeviTK/Kepub/issues/41) 依赖 F1。区分文件树、OPF 的 spine 阅读顺序和 nav 目录；用文件名排序不同于阅读顺序、多 rootfile 的样书验证。

| [B5 准入计划](B5_RESOURCE_PLAN.md) | 要交付的结果 | 进入下一步的条件 |
| --- | --- | --- |
| P0 契约设计，当前步骤 | 确定输入字节如何冻结、路径与清单身份、媒体与引用范围、新操作版本及混用规则、预算和错误、差异和历史重算 | 比较内联数据与不可变输入资产的持久化成本；冻结样例及反例，独立审查和父验收通过后进入 P1 |
| P1 普通资源，B5.1 与 B5.3 | 新文件、必要目录和 manifest 条目同一事务生效。计划后外部文件变化不能悄悄改变结果 | 拒绝后重开无孤立文件；同名、路径别名、超限、陈旧输入和部分写入均有对照；不误删外来文件。接受、导出、重开逐项核字节 |
| P2 必要属性，B5.2 | 验证 nav、cover-image 等声明的唯一性、切换和资源一致性 | 重复、冲突及合法替换均有证据；属性通过不代替 C2 的目录生成或 E3 的图片制作 |

### 第二批：把资源能力变成章节、导航和图片

- [ ] [C1 #49](https://github.com/LeviTK/Kepub/issues/49) 依赖 B5/B3。整章新增同步 XHTML、manifest、spine；可显式重排并保留 `linear` 语义。暂不拆章或删除。
- [ ] [C2 #50](https://github.com/LeviTK/Kepub/issues/50) 依赖 C1。按作者确认的卷章结构生成两层目录和地标；改标题或顺序按显式规则同步，重复标题不能串章。
- [ ] [D1 #54](https://github.com/LeviTK/Kepub/issues/54) 依赖 C1。用原生操作生成标题、段落、强调、链接、列表和引文，保留混合内容与来源。
- [ ] [E2 #59](https://github.com/LeviTK/Kepub/issues/59) 依赖 B2/D1。仅调整有版本绑定的横排模板，检查窄屏、大字号、长标题与图片；不新增嵌入字体。
- [ ] [E3 #60](https://github.com/LeviTK/Kepub/issues/60) 依赖 B5/C1。验证图片内容、尺寸和预算；同步封面页、清单、导航，检查图题和替代文本。仅明确为装饰图时允许空 `alt`。

### 第三批：用实际导出的书判定是否完成

- [ ] [F3 #66](https://github.com/LeviTK/Kepub/issues/66) 汇总 A1、A2、B2、B3、B5、C1、C2、D1、E2、E3、F2。用真实 CLI 新建、加章和图片、重排、编辑、查看差异、拒绝，再重新计划、执行、接受、正式导出并重开。

建议用三章中的两章同名，文件顺序为甲乙丙，阅读顺序改为丙甲乙，目录另按卷分组。按路径和锚点核对每章正文与插图，不能按标题配对。第一次拒绝的内容不得出现在最终 ZIP 中；独立比较目录项、OPF、spine、nav、引用、未改动资源字节和重开结果。实际运行 EPUBCheck 5.3.0 并检查基本阅读器显示，缺工具、超时和跳过单列。**F3 通过只证明最小制书闭环。**

## 长期清单按依赖推进，不让 GUI 阻塞 CLI

### M2：完成校注和阅读适配

- [ ] [B4 #47](https://github.com/LeviTK/Kepub/issues/47) B3 后支持作者、编校角色、扩展字段和关联关系，检查多值与删除依赖。
- [ ] [A3 #42](https://github.com/LeviTK/Kepub/issues/42) A2/C2 后将卷章、前言、附录等角色定位到资源、锚点和对应版本；推断须确认。
- [ ] [D3 #56](https://github.com/LeviTK/Kepub/issues/56) C1/C2/D1 后交付一对一脚注和返回链接；重编号不改变身份，迁移后无断链。
- [ ] [D2 #55](https://github.com/LeviTK/Kepub/issues/55) D1/D3 后支持多来源批语及校注；关闭样式或朗读时仍能区分作者和批评者。
- [ ] [E4 #61](https://github.com/LeviTK/Kepub/issues/61) E2/D2/D3 后检查会评样式、分页提示、深色对比和读者覆盖。
- [ ] [F4 #67](https://github.com/LeviTK/Kepub/issues/67) F3/D3/E4 后分别记录语义、键盘、朗读、人工检查和工具覆盖缺口。

### M3：安全维护复杂书籍

- [ ] [E1 #58](https://github.com/LeviTK/Kepub/issues/58) F1/B5 后做保真 CSS 解析与定位编辑，保留注释、顺序和未知规则，验证导入链、转义及循环。
- [ ] [C3 #51](https://github.com/LeviTK/Kepub/issues/51) B5/C2/E1 后做资源改名与章节删除；全书入站、出站引用覆盖不足时拒绝。
- [ ] [C4 #52](https://github.com/LeviTK/Kepub/issues/52) C1/C2/D3/E1 后先预览标题切点，再按确认结果拆章；正文不丢不重，脚注、目录和 CSS 引用同步。
- [ ] [C5 #53](https://github.com/LeviTK/Kepub/issues/53) C2 后支持独立排序、多级导航和有明确来源的真实页码，拒用屏幕分页代替。
- [ ] [A4 #43](https://github.com/LeviTK/Kepub/issues/43) A2/E1/D3 后报告样式、字体、图片与注释依赖，区分声明、实际使用和未知覆盖。
- [ ] [D4 #57](https://github.com/LeviTK/Kepub/issues/57) D1/D3 后支持诗词、注音、语义表格及多处引用同一注释，返回位置可区分。
- [ ] [E5 #62](https://github.com/LeviTK/Kepub/issues/62) E1 后核 Linux/Mac 系统字体、替代匹配和缺字，输出不泄漏本机路径。

### M4：在已交付范围上验收平台，不必等完 M3

- [ ] [F5 #68](https://github.com/LeviTK/Kepub/issues/68) F3 后复用 #28，分别实测 Linux 和 Apple Silicon Mac 的构建、安装、卸载、依赖提示与包来源，记录大小、哈希和限制。发行准备不自动发布，也不替代完整 T6。

### 后置与可选：按需启动，研究结论不算功能交付

- [ ] [G1 #69](https://github.com/LeviTK/Kepub/issues/69) F1 后固定 EPUB2 离线资产、许可、哈希和允许列表；不读取任意外部实体。
- [ ] [G2 #70](https://github.com/LeviTK/Kepub/issues/70) G1/B5/C2 后显式转换 OPF、NCX、封面和受限 XHTML，原书不变；依赖 CSS 改写的输入等 E1 后另验。
- [ ] [H1 #72](https://github.com/LeviTK/Kepub/issues/72) A3/F3 后接入文件树与内容树，表单走现有用例，明确候选、历史和已接受状态。
- [ ] [H2 #73](https://github.com/LeviTK/Kepub/issues/73) H1/F3 后实现隔离预览、版本化资源与定位映射，真实 Mac 上验证权限隔离和失败回退。
- [ ] [G3 #71](https://github.com/LeviTK/Kepub/issues/71) 研究，依赖 A4/E5。仅用授权样本评估特殊字形映射，交付可行性与停止条件，不自动改写不确定内容。
- [ ] [E6 #63](https://github.com/LeviTK/Kepub/issues/63) 可选，依赖 E1/E5/F1。评估字体许可和高级图文排版；未另获政策变更前不新增字体嵌入。
- [ ] [H3 #74](https://github.com/LeviTK/Kepub/issues/74) 可选，依赖 H1/H2/F2。评估可视编辑保真、撤销和 Agent 权限，不允许绕过审阅接受。

## 八个跨域 Issue 另行验收，不重复计算模块

| 跟踪项 | 剩余交付与关闭条件 |
| --- | --- |
| [#14 路径预算](https://github.com/LeviTK/Kepub/issues/14)、[#28 Mac 验收](https://github.com/LeviTK/Kepub/issues/28) | Linux 修复已集成。Apple Silicon 实测 125–128 层合法路径、129 层与超 4096 字节拒绝、不同工作区前缀、恢复和正式导出；区分宿主限制和产品预算 |
| [#15 查询与历史成本](https://github.com/LeviTK/Kepub/issues/15)、[#29 剩余 A](https://github.com/LeviTK/Kepub/issues/29) | 在 1/10/100 修订上比较读写量、遍历、快照与临时占用；同尺寸篡改、取消和恢复仍须拒绝或正确处理。无法证明等价时保留整书复制，B 部分仍依赖 #2 |
| [#2 内容寻址历史](https://github.com/LeviTK/Kepub/issues/2) | 共享不可变 Blob/Tree/Revision，验证旧工作区迁移、损坏检测、恢复和历史增长成本，不另建并行版本库 |
| [#1 差异审核 UI](https://github.com/LeviTK/Kepub/issues/1) | 用真实候选数据展示多文件源码、语义和样式影响；与 H2 预览分工，终端 diff 不能代替 |
| [#3 EPUB 3.3](https://github.com/LeviTK/Kepub/issues/3) | [S0 资产与矩阵](EPUB33_SUPPORT_MATRIX.md) 已有有限验收。S1 无损往返、S2 作者预览、S3 版式媒体交互、S4 官方用例及人工无障碍仍须逐项证明 |
| [#4 生态与许可](https://github.com/LeviTK/Kepub/issues/4) | 按[开发方案 §11.9](DEVELOPMENT_PLAN.md)逐项核采用版本、许可、对照样本和工具隔离；不以安装全部上游为目标 |

另有未独立编号的计划能力：全局工作区注册表、预览服务与生产 Agent 接入。按实际需求另定契约，不能把原型或 `planned` 计入已交付。旧批次的 [T2 五项增量](verification/T2_MULTI_OPERATION.md)、T3 转换、T4 新建维护、T5 排版和 T6 完整 CLI 仍按开发方案 §11.7 的原范围核收，不另加到 35 个模块上。

## 20 个 PR 的去向

| 状态 | PR | 结果和剩余工作 |
| --- | --- | --- |
| 开放 | [#81](https://github.com/LeviTK/Kepub/pull/81) | Debian 13 初始化修复、B5 草案与本清单。同步主线后需按新提交重新验证和审查；不计 B5 实现 |
| 已合并 | [#80](https://github.com/LeviTK/Kepub/pull/80)、[#82](https://github.com/LeviTK/Kepub/pull/82) | [首次安装](https://github.com/LeviTK/Kepub/actions/runs/38677846522)运行全套；[纯 README 修订](https://github.com/LeviTK/Kepub/actions/runs/51975627978)走文档检查，`product_tests=not_run`。混合改动、后续修改分类器和基线变动须另验 |
| 已合并 | [#16](https://github.com/LeviTK/Kepub/pull/16)、[#27](https://github.com/LeviTK/Kepub/pull/27) | 持久化预算及整组修复。#16–#26 的 head 均为 #27 合并提交的祖先，不能重复计交付 |
| 关闭未单独合并 | [#17](https://github.com/LeviTK/Kepub/pull/17)、[#18](https://github.com/LeviTK/Kepub/pull/18)、[#19](https://github.com/LeviTK/Kepub/pull/19)、[#20](https://github.com/LeviTK/Kepub/pull/20) | ZIP 库存、替换预算、IDREF、文件资格，由 #27 集成 |
| 关闭未单独合并 | [#21](https://github.com/LeviTK/Kepub/pull/21)、[#22](https://github.com/LeviTK/Kepub/pull/22)、[#23](https://github.com/LeviTK/Kepub/pull/23)、[#24](https://github.com/LeviTK/Kepub/pull/24) | I/O、引用图、终端安全、manifest 索引，由 #27 集成 |
| 关闭未单独合并 | [#25](https://github.com/LeviTK/Kepub/pull/25)、[#26](https://github.com/LeviTK/Kepub/pull/26) | 路径边界回归与调用内复用，由 #27 集成。#14、#15 仍部分完成 |
| 已合并 | [#30](https://github.com/LeviTK/Kepub/pull/30)、[#77](https://github.com/LeviTK/Kepub/pull/77) | README、交付记录、治理与 B5 准入计划；不计 B5 实现 |
| 已合并 | [#75](https://github.com/LeviTK/Kepub/pull/75)、[#76](https://github.com/LeviTK/Kepub/pull/76)、[#79](https://github.com/LeviTK/Kepub/pull/79) | B1/B2、B3、[#78](https://github.com/LeviTK/Kepub/issues/78) 显式属性选择回归与独立的拒绝历史来源修复 |

已关闭的基础修复按原范围保留：[持久 JSON #5](https://github.com/LeviTK/Kepub/issues/5)、[ZIP 库存 #6](https://github.com/LeviTK/Kepub/issues/6)、[替换预算 #7](https://github.com/LeviTK/Kepub/issues/7)、[IDREF #8](https://github.com/LeviTK/Kepub/issues/8)、[文件资格 #9](https://github.com/LeviTK/Kepub/issues/9)、[读取和取消 #10](https://github.com/LeviTK/Kepub/issues/10)、[引用图 #11](https://github.com/LeviTK/Kepub/issues/11)、[终端转义 #12](https://github.com/LeviTK/Kepub/issues/12)、[检索索引 #13](https://github.com/LeviTK/Kepub/issues/13)。后续共享改动复用这些回归，不能把旧树的验收直接移给新树。

## 每次合并后怎样更新这份清单

1. 分页读取 GitHub 全状态 Issues 和 Pull Requests，排除 Issues 接口中的 PR；按 `merged_at` 区分合并与关闭。对照模块原清单、最新讨论、主线实际内容和发行 tag，更新日期、基线、计数及剩余范围。
2. 开工前按[开发流程](DEVELOPMENT_WORKFLOW.md)明确目标、依赖、契约、风险、角色和授权。新增能力先冻结版本化契约。旧格式和未知来源不扩权，所有显式输入逐次核验，全事务派生后统一检查身份和引用。
3. 共享核心增量按[回归规则](DEVELOPMENT_NOTES.md)执行定向正反例、相关 race、旧格式、实际 CLI 和固定检查器，再依序跑全仓普通测试、race、vet。比较实际候选和独立预期；保留失败、跳过、未测项及证据归属。
4. 用[交接收据](templates/CHANGE_RECEIPT.md)记录固定输入、独立批准、父验收、准确 PR head CI、合并提交和复测结论。原范围验收并按授权关闭后才勾选；部分完成写明缺口。父项、发行和部署单独核对。

盘点依据为 GitHub、Git 历史、源码、已有收据及本地主线的 `capabilities --json` 和 `doctor --json`。当前 Debian 13 Orb 已在登录 shell 验证 Java 21 与 EPUBCheck 5.3.0；非登录进程需显式配置 `KEPUB_EPUBCHECK_JAR`。未重跑产品全套、实机或发行验证。B5 计划中的 1–2 个工作日只估算 P0，假设独立审查及时且无资产缺口。实现与余下 M1 在契约冻结后重估。
