# 下一任务：B5 资源新增与 OPF 清单原子维护

状态：**已起草 [CLI §2.13](CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)，未冻结、未编码。** 所属 [B5 #48](https://github.com/LeviTK/Kepub/issues/48)，父项#33；原B5.1–B5.3清单完整保留。此计划不提前注册available能力、不扩旧schema、不关闭Issue。当前开发授权覆盖准入后的实现；草案入库不代表通过准入。

## 目标、依赖与非目标

将作者明确提供的新资源字节和对应manifest条目纳入同一个原生事务，供后续 [C1 #49](https://github.com/LeviTK/Kepub/issues/49) 章节新增、E3封面/图片使用。前置B1/B2已在main交付；B3已由PR76合并，后续实体属性与rejected来源修复由[PR #79](https://github.com/LeviTK/Kepub/pull/79)交付。当前产品基线[cdc35fe](https://github.com/LeviTK/Kepub/commit/cdc35feb5330564ab25f7da085578f439b1404b0)/8850ea9b9478ebd6b5a18dfd353f3e4178bbc9eb；旧计划基线217d42b/e0f88851仅为历史记录。后续纯文档提交须另核适用性，不把编码分支当origin/main。

非目标：联网抓取、任意shell/XML patch、删除/改名既有资源、字体嵌入、EPUB2隐式升级、自动拆章、spine重排、GUI或完整M1。C1负责章节/spine；nav生成/同步属C2，不能把B5的manifest properties当完整导航维护。

## P0：先交付版本化契约并独立准入

六项决策以 CLI §2.13 为唯一行为定义。草案先让普通图片和清单条目一起进入候选，再单独审阅已接受条目的角色切换。以下是审查范围，不能作为实现授权。

1. **输入来源**：明确调用者给定的本机文件/字节如何有界读取、冻结hash并持久绑定；Plan后外部文件漂移必须拒绝或只消费已冻结字节。不能在Apply/history重推中依赖未绑定的外部路径。比较内联payload与工作区受限不可变输入资产方案，说明持久JSON与资源预算代价。
2. **路径与身份**：BookPath、父目录规则、目标不存在、manifest ID/href/media-type、大小写/编码alias与碰撞。新增/既有资源一并派生完整最终库存及identity事实，不按单资源局部放行。
3. **首版类型与属性**：冻结允许的媒体类型、内容真实性和新增URL/IDREF提取范围；普通资源先行。nav/cover-image的唯一性和切换策略单列，不因此暗授现有OPF任意属性写权限；不新增字体本体。
4. **版本与混合**：新增operation ID/version、请求schema、policy、能力shape及只读绑定入口；与metadata/content操作的混合规则单列。不能把B5混入旧schema1–8作为隐式扩权。
5. **预算与失败**：单资源、完整最终出版物、文件数、持久记录、操作数、失败码；依已有预算选确定规则，不以私有长度/内存捷径拒绝合法输入。明确Plan/Apply/恢复各阶段无半写的可观察结果。
6. **审阅和来源**：diff显示新增资源及manifest变更，证明所有非目标字节保留；history/recovery能够从持久冻结输入重派生，而非相信写集合。新资源中未改写的引用也进入完整门禁。

P0退出：六项均确定、规范资产满足当前流程、公开非对称fixtures和正反矩阵冻结、独立契约准入与父核收完成；不是产品PASS。

### 冻结前清单

- [x] 给出版本、输入来源取舍、最终库存、字节保真、持久化和恢复草案。提供[图文混合请求](examples/b5-resource-add-v1.draft.json)及两序摘要、完整树和封面预期。
- [x] 提供[双图新增与封面切换对照](verification/B5_IMAGE_ROLES.md)。列出 PNG/JPEG 两序、双封面及旧声明冲突的完整树预期和检查器结果；尚未执行产品操作。
- [x] 提供[导航切换对照](verification/B5_NAVIGATION.md)。三编码带前缀 OPF 的起止树、目录内外断链和 spine 资格分别核对。仅完成样例与只读实验，不代表已能切换导航。
- [x] 提供[默认属性与悬空 IDREF 对照](verification/B5_MANIFEST_ORIGINS.md)。区分角色删除后默认值恢复、新 item 获得未请求的属性、原 `fallback` 被新增 ID 接管，以及只读选择和实际改写的差别。仅核样例与草案。
- [x] 提供[悬空图片 URL 对照](verification/B5_INCOMING_URL.md)。核 XHTML 中片段、空查询、百分号别名和不相关路径，区分文件级入链和精确片段查询。尚未覆盖 CSS 或执行 B5 写入。
- [x] 提供[非法转义与两序对照](verification/B5_INVALID_URL.md)。区分无法排除的旧引用和已确定的文件接管；交叉交换正文引用和新增操作顺序。只确定 P1 旧 URL 检查内的错误优先级。
- [x] 提供[双角色绑定与漂移对照](verification/B5_ROLE_BINDINGS.md)。同一 OPF 上交换导航和封面操作，区分陈旧包、错误端点与摘要不符，给出只读绑定和实际差异预期。实跑的候选漂移使用旧 schema 8，未执行 P2 写入。
- [ ] 核定资产。已对照 [EPUB 3.3](specs/epub-3.3/original/epub.html) §§3.2、4.2.3、5.6.1–2、7、D.6.1/3（SHA-256 `f927cf3182598c552037445837b73faee346f97d4a396059440830e49e737d99`）。按[外部依赖表](specs/epub-3.3/external-dependencies.json)逐项判定 PNG、JPEG/JFIF、URL 等适用版本、存档与许可；仅有外链不算冻结。
- [ ] 核定跨阶段多故障错误优先级。分别组合请求绑定、属性来源、内容与引用预算、记录预检和候选漂移；不得把 P2 绑定内部的顺序套到恢复、取消或实际 I/O 故障。
- [ ] 证明新增路径不会接管旧 CSS 引用。用外部样式表中的 `url(hidden.png)` 和 `image-set("hidden.png" 1x)` 分别指向同一缺失文件，另配不相关路径正控。[现有 CSS 用例](../internal/references/css_test.go)中后者没有边，`css.url`、`css.import` 仍可为 `complete`。冻结前须说明 B5 如何识别或阻断未覆盖语法，不得单凭 `CertainIncoming` 放行或改变旧解析器的重放结果。
- [ ] 验证恢复时的文件归属。[旧版中断对照](verification/B5_RECOVERY.md)已覆盖外来同目录文件、异内容及同内容替换、旧候选移走和基线重新发布。冻结前须给出 B5 归属依据和重试规则，分别证明外来字节保留、恢复记录可追溯、accepted 未推进，以及正常中断无孤立文件。不能用旧版整树回滚结果勾选此项。
- [ ] 在硬隔离下核像素上限、解码工作量、最大 OPF 与多操作组合，以及计划可存但执行记录超限的边界。无数据前不冻结像素数。
- [ ] 固定完整文档、样例和证据身份，独立审查及父核收通过后再进入 P1 编码。P2 保留单独验收，不以 P1 代替。

### 设计探针：检查器接受了截断 PNG

2026-12-26 作者在 Debian 13 linux/amd64 Orb，Go 1.27.1、Java 21、EPUBCheck 5.3.0，使用提交前工作树（HEAD `ed4647c92e4cba38da0a8a43579c665d35d024ef`，基树 `f560fbd63d2e2c3ae8fb112d4802f3b96fa90682`，另有文档改动）。现有 CLI 从[公开定义](examples/newbook-v1.json)新建并正式导出基线，ZIP SHA-256 `6d6e21bf456a8bf099d7d775cac918196cce4c207aa749b3cb3063cd55a6771a`。后续 ZIP 由作者按 §2.13 独立拼接，逐本运行 `java -jar "$KEPUB_EPUBCHECK_JAR" CASE.epub`，**没有执行 B5 Plan/Apply**。

| 合成输入 | 检查器结果 | 对契约的影响 |
| --- | --- | --- |
| 新增图片并改标题、再指定封面 | 各 exit 0，无警告 | 可作预期输出，不能证明事务安全 |
| 新增样例的 PNG 仅保留前 33 字节，含完整 IHDR | exit 0，无警告；Go `png.DecodeConfig` 成功，`png.Decode` 返回 `unexpected EOF` | 负例须用截断字节重算 payload 摘要，确保由完整解码拒绝，不能只测散列漂移 |
| 重复 ID、重复 nav、缺 nav | 各 exit 1，RSC-005 | 保留身份和角色唯一性反例 |
| href 别名、把 CSS 也指定为封面、错报 JPEG、伪造图片头 | 各 exit 1，分别含 OPF-074、OPF-012/RSC-005、OPF-029、PKG-021 | 别名及双封面同时触发其他错误，不能算单因素证明 |

本次十个 CASE 依次为 `add alias badheader cover duplicate-cover duplicate-id duplicate-nav false-type missing-nav truncated`。按该顺序对相对文件名运行 `sha256sum CASE1.epub … CASE10.epub | sha256sum` 得 `1a8436808b04c824f10cd7dcf545a94c741a0a6ab866e0c43647e24e9a70a9c4`，同法对 `.log` 合并输出得 `f90686eb82566ba253eef42d342ad3d1571a50a0fc834e6b9b81c6cf7ca45269`。ZIP 时间等封装细节不作为跨运行期望，重建时按 §2.13 核条目字节和树摘要。以上仅为作者探索，未替代公开固定夹具、独立审查或产品验收。

## 后续实现增量（须先通过准入）

- **P1 / B5.1 + B5.3**：首版允许族的普通资源＋manifest条目原子新增；打通Plan/Apply/diff/Reject/history/recovery/正式Accept/Export/reopen。未实现B5.2时Issue保持开放。
- **P2 / B5.2**：按独立冻结规则处理nav/cover-image等必要属性、重复/切换/一致性。所有B5清单满足后才能关闭#48。
- **随后 C1**：基于B3/B5，新增章节并同步XHTML/manifest/spine，再做显式阅读顺序；不能通过直接改候选文件冒充原生能力。

## 已确认的所有权与缺口

- `internal/app/app.go` 能力声明，`cmd/kepub/`入口；`internal/workspace/edit.go`严格请求/schema/policy、Plan/Apply/预期diff/执行恢复。
- `workspace.writeCandidateFile`目前要求目标已存在；`expectedDiff`只替换基线entry。新增文件及父目录、added diff、来源重推不是现成能力，不能只改写入函数。
- `internal/workspace/structure.go`、`tree.go`和`core_metadata.go`拥有当前全事务事实、库存和净预算；`internal/publication/`拥有manifest/身份/XML事实，`internal/references/`提取引用。读取complete不授予新增/修改权限。
- `lifecycle.go`、`checkpoint.go`拥有history、审阅、接受与恢复；`internal/app/workspace.go`负责正式导出。复用这些所有者，不另造事务/版本库或直接调用外部写工具。

## 验收矩阵与执行安全

合法新资源→编辑/混合两序→实际diff→Reject后重开→重新Plan/Apply→真实checker Accept→Export/reopen；完整ZIP库存、OPF/spine/nav和非目标字节用独立oracle比较。碰撞、越界、陈旧revision/hash、Plan后输入漂移、未知媒体/未知来源、预算边界、失败/中断无孤立文件及未知外来文件不删除分别配反例和合法正控。

涉及XML的首版允许族须覆盖UTF-8/UTF-16LE/BE、entity/default/unknown、alias/query和新增引用事实；仅对实际支持的类型声称覆盖。普通→race→vet、冻结回归、真实CLI/固定EPUBCheck、独立固定树审查及父组合接受仍必需。

压力探针必须一次性、整个进程组有硬内存/禁swap/超时限制，不使用失败自动重启服务；GOMEMLIMIT不是硬隔离。大OPF＋多操作病例必须在边界内完成或按已冻结预算拒绝，OOM/skip不是PASS；缓存只复用解析，不缓存授权。

角色：父线程协调/P0编写；既有独立Claude Code reviewer审核固定文档与后续产品；编码者在P0准入及用户授权后指定。旧“两次定向修复失败后Claude Code、再high”的升级要求保留，不因权限403升级模型。低置信估算：P0约1–2工作日（独立review及时、无资产缺口）；实现工期在契约冻结后重估。
