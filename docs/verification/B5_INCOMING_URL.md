# B5 草案验证：新增图片会接管哪些旧链接

**查询空片段会漏掉指向同一张图片的带片段链接。** `frag` 和 `alias` 两个起点在 [现有引用图](../../internal/references/references.go) 上调用 `CertainIncoming("EPUB/images/tone.jpg", "")` 都是零条边、零个阻断项。按文件查入链却各有一条，带非空片段，文件缺失。两种查询都符合各自的用途。[CLI §2.13 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)需要覆盖整个文件，不能用其中一个片段代表所有入链。

## 从九个起点重建 19 包

按 [F1《潮汐手记》](../examples/f1/README.md) 的 LF 源和 Store 规则重建原书，ZIP SHA-256 为 `b497e00842b3ed3a0e66455f285ae0685709521a01cabf9561dbf42e62a2bff7`。每个起点只在 `EPUB/text/01.xhtml` 的 `<figcaption>` 前紧贴插入 `<img src="值" alt=""/>`，保留原图，不加换行。将“值”换成下表原始 XML 字节。`space` 的两端各有一个 ASCII 空格，分别在 `&#9;` 前和 `&#13;` 后。

每个起点另制 `-add` 包：取[双图草案](../examples/b5-image-pair-v1.draft.json)第二项，Base64 解码为 `EPUB/images/tone.jpg`，176 字节，SHA-256 `b482fc9268a16042749762835b44b8650f2ea61f4313a3e93423b6f83e2cbc1a`。在 `EPUB/book.opf` 的 `</manifest>` 前紧贴插入 `<item id="tone" href="images/tone.jpg" media-type="image/jpeg"/>`。不再修改正文或其他文件。另从 `percent` 起点制 `percent-literal`：只把上述新增文件名换成字面 `%74one.jpg`、插入项的 href 换成 `images/%2574one.jpg`，其余与 `percent-add` 相同。

下表列第二个 `img` 在 `EPUB/images/` 下的实际目标和文件状态。检查器列为 EPUBCheck 5.3.0 严格模式的起点 → `-add` 诊断，`007`、`033` 分别为 RSC-007 缺文件、RSC-033 相对 URL 带查询错误，`009` 为 RSC-009 非 SVG 图片带片段警告。无诊断 exit 0，有诊断 exit 1。

| 起点 | 原始 `src` 值 | 文件名 | 文件状态 | 检查器 |
| --- | --- | --- | --- | --- |
| plain | `../images/tone.jpg` | `tone.jpg` | 缺失 → 已解析 | 007 → 无 |
| empty | `../images/tone.jpg?` | `tone.jpg` | 缺失 → 已解析 | 033、007 → 033 |
| query | `../images/tone.jpg?v=%23A&amp;n=2` | `tone.jpg` | 缺失 → 已解析 | 033、007 → 033 |
| frag | `../images/tone.jpg#xywh=0,0,1,1` | `tone.jpg` | 缺失 → 已解析 | 007 → 009 |
| alias | `../images/./%74one.jpg?#xywh=0,0,1,1` | `tone.jpg` | 缺失 → 已解析 | 033、007 → 033、009 |
| space | ` &#9;../images/%74one.jpg&#13; ` | `tone.jpg` | 缺失 → 已解析 | 007 → 无 |
| percent | `../images/%2574one.jpg` | `%74one.jpg` | 缺失 → 缺失 | 007 → 007 |
| other | `../images/route.png?next=tone.jpg` | `route.png` | 已解析 → 已解析 | 033 → 033 |
| control | `../images/route.png` | `route.png` | 已解析 → 已解析 | 无 → 无 |

`percent-literal` 中旧链接解析到 `%74one.jpg`，严格检查无诊断。19 包共 5 包无诊断。`frag-add` 另跑普通模式，仍有同一警告，exit 0。[EPUB 3.3 §4.2.5](../specs/epub-3.3/original/epub.html#sec-container-iri) 规定了相对 URL 的形式和目标存在性。文件解析成功不证明查询或片段合规，也不说明作者同意修复旧链接。

## 七次会接管旧链接，三次没有命中

拟议 schema 9 请求只保留该 JPEG 操作，绑定每个起点的 `initial`、`EPUB/book.opf` 及其原字节摘要。`percent` 另试 `targetPath` 为 `EPUB/images/%74one.jpg`，不改 `itemId` 或载荷。以下是**文件接管这一项的判断**，没有执行 B5 写入：

- 前六行增加 `tone.jpg` 及 `percent` 增加 `%74one.jpg` 都应拒绝。基线 `xhtml.src` 为 `missing/blocked`，报 `MISSING_REFERENCE_TARGET`。新增文件后旧边变为 `resolved`，`frag`、`alias` 的片段状态变为 `not_checked`，其余为 `not_applicable`。不能因为 `plain-add`、`space-add` 和 `percent-literal` 检查无诊断就允许写入。
- `percent` 增加 `tone.jpg` 不命中，原断链仍在。`other` 的 `tone.jpg` 只在查询值中，`control` 是没有查询的合法正控，两者都不命中。不能对路径二次解码或在属性里搜索文件名。未命中不豁免其他检查。
- `empty`、`alias` 均保留 `forceQuery:true`；`query` 的 `query` 字段为 `v=%23A&n=2`。`space` 只在解析路径时去掉外围 ASCII 空白，边的 `href` 保留 XML 解码后的空格、制表符和回车。`frag`、`alias` 用精确片段 `xywh=0,0,1,1` 各查到一条基线边。两份终点再按文件查，各有旧 `src` 和新清单 `href` 两条边，正文的 `fragment` 覆盖为 `partial`。

所有样包的 `css.grammar` 都是 `partial`。这些对照不证明 CSS 依赖已收齐，也不解决多个独立故障间的错误优先级。剩余条件见[准入清单](../B5_RESOURCE_PLAN.md#冻结前清单)。

## 作者执行记录

2026-12-26 UTC，Debian 13 linux/amd64 Orb，Go 1.27.1、Python 3.13.5、OpenJDK 21.0.13.1、EPUBCheck 5.3.0（jar SHA-256 `f7f96617c929371821609b88c8484d6dc9f24fe916499863c46094c5fb778a65`）。主实验输入 `a73fba77e71e0695f651d23bee58a2420befcb35` / tree `103323364a9f742986e745eb3cb4ecbe95241fb2`。以下摘要均为 SHA-256。

- 21:21:00–03 核依赖、`go build -o ../kepub ./cmd/kepub`、`go test -count=1 -run '^(TestResolveReferenceComponents|TestHTMLURLPeripheralWhitespace|TestCertainIncomingCoverage)$' -v ./internal/bookpath ./internal/references`，三项通过，exit 0。普通 CLI `5998cab4008893d7801a48808f70bdd3d74abd9028f5149c0c8ba1dac00233e3`，日志 `774f560b5c3615371f4f7acd7a00e73378e4aeae83d8e46ac2f72b25b4c92001`。
- 21:21:42–21:23:19 Python 独立制包，逐包 `inspect BOOK --section references --json` 均 exit 0，`timeout 55 java -jar "$jar" BOOK --failonwarnings` 最多两包并发，退出码如表。脚本 exit 0，日志 `b2545513791728edaf3457d162a96ad24fa3268aaceab40c492ffd49e4278bc0`。探索时在首个 checker 输出前读取日志未找到文件，按原进程完成的记录核验。
- 21:22:31–35 对已生成的包逐一用相同 inspect 加 `--resource EPUB/images/tone.jpg --direction incoming`，并 `workspace open BOOK --output DIR --json`，均 exit 0。核其他边、诊断、全体导入文件字节、四个目录及树摘要。普通 Go 探针读完整图，对两种文件名分别调用 `CertainIncoming` 和 `Filter`。对十份草案请求执行 `plan --workspace DIR --operations REQUEST --output PLAN --json`，当前版本均不支持，`INVALID_OPERATIONS/2`，无计划。脚本 exit 0，日志 `bcb29f57c354dd4e599c6cb78158d2218a7df206f13995b58817162ee4aba5cc`。
- 21:23:40–47 在 `da56e2228a234a349eb8c70de903b77d55c494a8` / tree `27395d405c7727434e0f20a9738e590f65b570f1` 对原 `frag-add` 另跑同一 checker 去掉 `--failonwarnings`，exit 0，日志 `9ed7f206e64e1af9db833cb729b4bc31a0c495c147dc83cc699be4ef41933db5`。

按表中顺序，每行先起点再 `-add`，`percent-add` 后紧接 `percent-literal`。每包按小写 ZIP 摘要、两个 ASCII 空格、含 `.epub` 的包名和 LF 拼接，19 行总摘要 `732951b73ad8654efd340b8098a6c358818e6c477be97184c55ba3079f54a3c3`。换成 `kepub-tree-v1` 摘要和不含扩展名的包名，同法得 `d7326203817bbf467789e89063d6ddecf721d73a5b09bc26a8133a6f83e0b867`。
