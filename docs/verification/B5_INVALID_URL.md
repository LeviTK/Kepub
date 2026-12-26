# B5 草案验证：非法转义能否确定旧图片目标

**同一个 `%zz` 放在查询串中，Kepub 仍能确定文件路径；放在片段或路径中，parser v2 返回空目标。** 后两种情况下，按文件查不到入链，EPUBCheck 却在加图后不再报告缺文件。仅靠入链数会漏掉风险，按诊断出现顺序决定错误码又会让正文顺序改变结果。

## 九组起点与手工终点

沿用[悬空图片 URL 对照](B5_INCOMING_URL.md)的 F1 原书、制包规则、插入位置和 JPEG。表中每个值都加上 `../images/` 前缀，写成 `<img src="值" alt=""/>`，紧贴 `EPUB/text/01.xhtml` 的 `<figcaption>` 之前；多个标签按列出顺序紧邻插入。`A` 代表 `tone.jpg#%zz`，`B` 代表 `%74one.jpg?#xywh=0,0,1,1`。`badfrag` 两包与 [#88](https://github.com/LeviTK/Kepub/pull/88) 独立审查的 `edge-badfrag` 原反例逐字节相同。

每行另制 `-add` 包。T、L 均在 `EPUB/images/` 下写入[双图请求](../examples/b5-image-pair-v1.draft.json)第二项的 176 字节 JPEG。在 `EPUB/book.opf` 的 `</manifest>` 前紧贴插入对应字面串，双图时按目标路径字节升序先 L 后 T，无分隔。其他字节不变。

- T：文件 `tone.jpg`，插入 `<item id="tone" href="images/tone.jpg" media-type="image/jpeg"/>`。
- L：文件 `tone%zz.jpg`，插入 `<item id="literal" href="images/tone%25zz.jpg" media-type="image/jpeg"/>`。文件名中的 `%` 是字面字符。

检查器列为 EPUBCheck 5.3.0 严格模式起点 → 终点，省略 `RSC-`。`020` 为非法 URL，`033` 为相对 URL 含查询，`007` 为缺文件，`009` 为非 SVG 图片带片段警告。无诊断 exit 0，其他均 exit 1。最右列只列 [CLI §2.13 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)对旧 URL 接管这一项的预期。

| 起点 | `src` 后缀 | 新增 | 检查器 | 草案预期 |
| --- | --- | --- | --- | --- |
| badfrag | A | T | 020、007 → 020、009 | 不确定 |
| badquery | `tone.jpg?%zz` | T | 020、033、007 → 020、033 | 命中 |
| badpath | `tone%zz.jpg` | L | 020、007 → 020 | 不确定 |
| escaped | `tone%25zz.jpg` | L | 007 → 无 | 命中 |
| hash | `tone.jpg%23%25zz` | T | 007 → 007 | 未命中 |
| other | `route.png?next=tone.jpg%23%25zz` | T | 033 → 033 | 未命中 |
| control | `route.png` | T | 无 → 无 | 未命中 |
| unknown-first | A、B | L、T | 020、033、007×2 → 020、033、009×2 | 命中 |
| known-first | B、A | L、T | 033、020、007×2 → 033、020、009×2 | 命中 |

## 11 份草案请求中，6 份明确命中，2 份不确定

用 schema 9，为每个新增文件取上述 JPEG 操作，绑定 `initial` 和 `EPUB/book.opf` 原字节 SHA-256 `1aedcaeb4e57b6b3aea5b13af73d71245fc94be90b74421103df9a18ba27169c`。按 T、L 定义填写完整 `targetPath` 及 `itemId`。最后两行各试 L、T 和 T、L 两种请求顺序，手工终点不随请求顺序改变。

- `badfrag`、`badpath` 的旧边前后均为 `invalid/blocked`、`target:null`，全图和过滤结果都保留 `INVALID_REFERENCE`。起点按新增文件查入链为零，查空片段也无边、无阻断。草案预期 `UNSUPPORTED_INPUT/3`。不能从检查器对非法 URL 的处理反推 [Kepub 的解析器](../../internal/bookpath/path.go)已经给出了路径。
- `badquery` 的 `query` 原样为 `%zz`，路径为 T。`escaped` 解码一次后指向 L。旧边均从 `missing` 变成 `resolved`，草案预期 `INVALID_OPERATIONS/2`。`escaped-add` 检查器无诊断也不能代替作者授权。
- 后两行各有一条 A 空目标和一条 B 确定指向 T 的断链。交换两者会交换 `INVALID_REFERENCE` 和 `MISSING_REFERENCE_TARGET` 的次序。B 保留 `forceQuery:true` 和非空片段，起点按 T 查文件和精确片段各一条，查空片段为零条且无阻断。终点 B 为 `resolved/not_checked`。四种组合都应报 `INVALID_OPERATIONS/2`，不能在看到 A 或检查完 L 时先返回。
- 其余三份未命中。`hash` 指向文件名 `tone.jpg#%zz`，不能把解码后的 `#` 再拆成片段。`other` 和 `control` 只指向已有的 `route.png`。未命中不证明整笔可写，也不代表符合 [EPUB 3.3 §4.2.5](../specs/epub-3.3/original/epub.html#sec-container-iri)。

## 作者执行记录

2026-12-26 UTC，基线 `727f7193e5f96361d87151afcbbf1d10d5737d9e` / tree `7702579f3a57e6c0c7cac2b177ee84ab371b0dff`，Debian 13 linux/amd64 Orb，Go 1.27.1、Python 3.13.5、OpenJDK 21.0.13.1、EPUBCheck 5.3.0（jar SHA-256 `f7f96617c929371821609b88c8484d6dc9f24fe916499863c46094c5fb778a65`）。以下摘要均为 SHA-256。探针和脚本为本地临时文件，未修改产品。

- 22:20:56–22:21:00 `go mod verify`、`go build -o ../kepub ./cmd/kepub`、构建普通 Go 查询探针、`go test -count=1 -v -run '^(TestResolveReferenceComponents|TestHTMLURLPeripheralWhitespace|TestCertainIncomingCoverage|TestCoverageAndFiltersCannotHideUnknownIncoming|TestCompleteExtractionStillReportsContentErrors)$' ./internal/bookpath ./internal/references` 均 exit 0，日志 `65a46cb0bb766468b1d3185637bd3bb227e0134ed42f7bd5790f80668748f114`。22:21:33–40 同五项加 `-race`，exit 0，日志 `6d6b6510b0f67bbdb06941fe59244513efae3443c9dc4c9e11b0360e3bc52f11`。
- 22:21:26–22:23:04 Python 制包，每包执行 `inspect BOOK --section references --json` 均 exit 0；`timeout 55 java -jar "$jar" BOOK --failonwarnings` 最多并发两包，3 包 exit 0、15 包 exit 1。两次提前查看尚未生成的日志，均取原进程结果。末段修改了两份草案文字，检查器输入是已制好的包。脚本 exit 0，日志 `4e162006f8b453ddeedbe0e956ad3f03a61de27c6cd6665af5ae42573553c40d`。
- 22:22:03–07 每包对 T、L 分别用同一 inspect 加 `--resource PATH --direction incoming`，用普通 Go 探针核 `CertainIncoming` 和 `Filter`，`workspace open BOOK --output DIR --json` 核全体文件字节、目录和树，均 exit 0。11 次 `plan --workspace DIR --operations REQUEST --output PLAN --json` 均因当前版本不支持操作而 `INVALID_OPERATIONS/2`，未生成计划。核验脚本 exit 0，日志 `e895f3f8b49606204385e2aaa6cb63a31e4eb3b26fb3933f38c56cb42d30978a`。
- 22:22:19–31 `go test -count=1 -timeout=10m -run '^(TestN2LegacySchemas|TestN2LegacyReferenceLifecycle|TestCoreMetadataMixedFrozenTransaction)$' -v ./internal/workspace` 三项通过，exit 0，日志 `f1fe129b2d1caca125723c8d3f31b04dadbfb240bdc4229f5d7518f9014ab868`。

按表序每行先起点再终点，沿用[上一组的摘要格式](B5_INCOMING_URL.md#作者执行记录)，18 包 ZIP 清单摘要 `e7b7355c4c8b4dfb00abfcee83a137b622a3feeae964ba17b9a7911c6c3a08ea`，树清单摘要 `2e71fa6ea23d64ff03c57c6b5600dc1366f2e8b3301ddf41b75789e836ec9306`。未执行 B5 写入、重放或恢复，未验证 CSS 完整覆盖、角色端点和跨阶段错误优先级，见[准入清单](../B5_RESOURCE_PLAN.md#冻结前清单)。
