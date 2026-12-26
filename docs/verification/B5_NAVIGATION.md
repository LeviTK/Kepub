# B5 草案验证：切换导航时核整份文档

**`toc` 返回 `complete` 时，目录可能指向错误章节中的锚点，目录外也可能有断链。** 还有一种情况：链接能打开文件，目标却不在阅读顺序中。以下用 [F1《潮汐手记》](../examples/f1/README.md) 区分这三类错误。样包均为手工构造，只读结果不授予写权限；[schema 10 请求](../examples/b5-nav-switch-v1.draft.json)仍属 [CLI §2.13 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)。

## 起点已有两份 XHTML，终点只改 OPF

按 F1 的 LF 源文件和打包规则重建原书（13 文件，ZIP SHA-256 `b497e00842b3ed3a0e66455f285ae0685709521a01cabf9561dbf42e62a2bff7`）。下列字面替换均不另加空白或换行。每包仍以 `mimetype` 为首项，其余按路径排序，全部 Store，不写目录条目。

1. 保留 `EPUB/nav.xhtml`，另复制一份为 `EPUB/text/alt.xhtml`。只在副本把 `href="style.css"` 换成 `href="../style.css"`，所有 `href="text/` 换成 `href="`，在 `</body>` 前紧接插入 `<p><a href="02.xhtml#return">归舟</a></p>`。这段不在 `nav` 内。两份导航的原字节摘要分别见请求 `previous` 和 `next`。
2. 在 `EPUB/book.opf` 把 `<manifest>` 换为 `<p:manifest xmlns:p="http://www.idpf.org/2007/opf">`，`</manifest>` 换为 `<p:item id="alternate" href="text/alt.xhtml" media-type="application/xhtml+xml"/></p:manifest>`，所有 `<item ` 换成 `<p:item `。不动 `itemref`。这就是 `u8-old`，`contents` 仍有 `nav`，两份导航都不在 spine 中。
3. 从 `contents` 删除一个 ASCII 空格及其后的 `properties="nav"`，在 `alternate` 的 `/>` 前插入完全相同的这段字节，得到 `u8-new`。切换前后分别从两份导航所在目录解析，按 F1 表核六个一级项和三个二级项的层级、顺序、文字、完整路径和片段。两个“候潮”依次是 `03.xhtml#east` 和 `02.xhtml#west`，不能按标签去重。原六项 spine 顺序、样式表、两份 XHTML 和全部其他文件不变。
4. 分别从两个 UTF-8 端点把 OPF 的 `encoding="UTF-8"` 换成 `encoding="UTF-16"`，按小端或大端编码，各加对应 BOM。只有 OPF 变编码。每个 `old` 单独导入作 `initial`，将请求 `resourceSha256` 换为该行 OPF 摘要。按契约只编码 `operations` 数组，无尾 LF。`operationSetSha256` 依次为 UTF-8 `104f1b599652a31214ced16bfe4106b4e91ab35a63835d0a1194c9a984f6881b`、LE `0fa003f3087c1c2cd02a6344af40e72ea043afb83eb15d0d0bde9fb81ffb368b`、BE `c4a1cd789c194ae018bd0cf102e1e44eae915c93ab12c8d1869443c3f4a7ff61`。

树按 `kepub-tree-v1` 核 14 文件和 4 个隐式目录。三对等长 OPF 都不能只比大小。

| 包 | OPF 字节 | OPF SHA-256 | 树 SHA-256 |
| --- | ---: | --- | --- |
| u8-old | 1651 | `de2375d99a4d444bdc19de74351f1fda6d29ecf130079fb0ea898daee5589712` | `dcaece637dcba2554a38bc98fb75e7de496fabaf37fb178405d748f99e63862b` |
| u8-new | 1651 | `c605847298e33cecc1664e6e06c084ecd05b40e94532d7eb4cf88022228b491e` | `63daa5a080a63a5179863f4a31eb51de0063721cace9592822c97d677f755add` |
| le-old | 3274 | `233004d2fb99348700a25b38a3a10ac350bd70d33319fd8d07c63d906cf9715d` | `76fbdbe41f14a33f8fa133d42de8c847ceb3f3e4432ecf42e5353ee6a2db3ac5` |
| le-new | 3274 | `645f6a7a706648561a0a406d32b8650944c755801747f7ed6508a267e73b3145` | `f52b184e5f0b377b061d3763462fc3f22e8b229f28523b02049a4dd0116ce92d` |
| be-old | 3274 | `8ba27fd0d7fc92c9794f4ec8c1530273ab9f33e33aa7406ecab0b1bdbc0e0a91` | `2a78288951c6deb0b257e31c646ed9e95204457f285a40ddcac94cd2cc0fbb9a` |
| be-new | 3274 | `a4914b945cc4efc38f0fb9d7fd6c6fc4eee8ef999922070d05d8964eb8a19f4d` | `69aa94e3082aa6fccd831c1b6554566da151a312401d1c18b551d4277f109609` |

六包 `toc` 均为 `complete`，来源从 `EPUB/nav.xhtml` 变为 `EPUB/text/alt.xhtml`。EPUBCheck 5.3.0 `--failonwarnings` 对两份 UTF-8 包均无诊断、exit 0。四份 UTF-16 包各报两次 RSC-027、零错误，严格模式 exit 1，默认模式 exit 0。不能把编码保真对照写成严格检查成功。

## 九个变体区分选取、结构、锚点和阅读顺序

除注明者，各自从 `u8-new` 开始。改链接仅改 `alt.xhtml`。末列为严格模式，除 `on` 外均 exit 1，各有一个错误；附带的 NAV-011 为警告。

| 包 | 唯一变化或构造 | 只读结果 | EPUBCheck |
| --- | --- | --- | --- |
| both | 在 `contents` 的 `href="nav.xhtml"` 后加 ` properties="nav"` | `toc` blocked，NAVIGATION_SELECTION | RSC-005、NAV-011 |
| none | 删除 `alternate` 上的 ` properties="nav"` | blocked，NAVIGATION_SELECTION | RSC-005 |
| chapter | 从 none 在 `href="text/01.xhtml"` 后加 ` properties="nav"` | blocked，NAVIGATION_STRUCTURE | RSC-005 |
| twotoc | 复制从 `<nav ` 到 `</nav>`（含两端），紧接插在 `</body>` 前 | blocked，NAVIGATION_STRUCTURE | RSC-005、NAV-011 |
| wrong | 把 `03.xhtml#reef` 换成 `02.xhtml#reef` | complete，`nav.href` 缺锚点 | RSC-012、NAV-011 |
| extra | 只把末段的 `02.xhtml#return` 换成 `02.xhtml#reef` | complete，`xhtml.href` 缺锚点 | RSC-012 |
| before | 从 `u8-old` 只把末段的 `02.xhtml#return` 换成 `../nav.xhtml` | complete，旧导航为目录来源，链接 resolved | RSC-011 |
| off | 从 `u8-new` 同上改末段 | complete，新导航为目录来源，链接 resolved | RSC-011 |
| on | 从 off 在 `</spine>` 前插入 `<itemref idref="contents" linear="no"/>` | complete，链接 resolved，spine 末项为 contents | exit 0，无诊断 |

全部 15 包的 references 汇总都因 `css.grammar` 覆盖为 `partial`。仅 `wrong`、`extra` 各有一条 `MISSING_FRAGMENT`：文件 `resolved`，`fragmentStatus=missing`。`before` 和 `off` 的错误在切换前后都存在，不能归因于切换。`on` 说明非线性项也在 spine 中，不授权 B5 自动补项。

## 实现后仍须独立验收

[唯一 nav](../specs/epub-3.3/original/epub.html#sec-nav-prop)、[唯一 toc](../specs/epub-3.3/original/epub.html#confreq-navdoc-toc)、[指定导航类型的目标](../specs/epub-3.3/original/epub.html#confreq-nav-a-href-default)和[整份导航的超链接目标入 spine](../specs/epub-3.3/original/epub.html#spine-inclusion-req)是不同条件。这里只实验了 toc 和普通段落，未覆盖 landmarks、page-list、脚本链接或 fallback 链。不能以 `toc`、文件存在、汇总覆盖或检查器任一结果代替完整门禁。

实现后应将三组切换的实际 Plan+Apply 候选逐项对照相应 `new` 树，核 diff 的真实持有者和接受前漂移。测试 `wrong`、`extra` 时从相应变体还原旧角色再导入，重绑新端点原字节摘要，避免先触发陈旧绑定；两次都应拒绝。另在 `u8-old` 上保留 `previous`，用它的完整值覆盖 `next` 作空写集正控，再只换错 `next.sha256`，命中同资源也应拒绝。拒绝后重开、正式检查与导出另计，不能据此勾选 [P0 准入](../B5_RESOURCE_PLAN.md#冻结前清单)。

## 作者执行记录

2026-12-26 UTC，Debian 13 linux/amd64 Orb，Go 1.27.1、Python 3.13.5、Java 21.0.13.1。基线 `a4eafa40be9bff60d12900ad09956da569e2ed71` / tree `42a951f548e3302cb723f64966ee552bdc7e294f`。以下均为提交前实验，摘要为 SHA-256。

- 19:21:13–16 核固定依赖并 `go build -o ../kepub ./cmd/kepub`，exit 0，普通 CLI `15084eb2e4ef42171a71b4705c7ca58313dcd6053231a4cd3c75b08df4f29514`，EPUBCheck jar `f7f96617c929371821609b88c8484d6dc9f24fe916499863c46094c5fb778a65`，日志 `b681d4d3bd0bead92ce8f53bc54b75ca4ef4f8007529028818b7b81124cad48b`。
- 19:22:22–19:24:00 Python 按上述规则制包，逐包 `toc BOOK --json`、`inspect BOOK --section references --json` 及同命令 `--section spine`，六端点另跑 `workspace open BOOK --output DIR --json`，均 exit 0。逐包 `timeout 55 java -jar "$jar" BOOK --failonwarnings`，退出码见表。14 包脚本 exit 0，日志 `87aef188f9d28477552968b96a084643cf45a7d6d16be0d0df7566b3664eeb25`。另跑 `before`（19:23:02–13），脚本 exit 0，日志 `aeca2152f79a88e9ba5c01fb1fef4d763836a36ecba1ce6a7cba654e18a3d28d`。19:23:24–19:24:02 去掉严格选项核四包，日志 `129c3f7652daa5c2d6a275ffe76549385b298c7d3fcffb110bb4fd36ab8c583b`。
- 19:24:45 对 `u8-old` 执行 `plan --workspace DIR --operations REQUEST --output PLAN --json`，请求文件 `033baffe36f73f6ea0c48212e9e8c20577640beed6e53238c4e49e00a8806e00`。当前 CLI 按不支持的操作拒绝，`INVALID_OPERATIONS/2`，未生成 PLAN，日志 `a61031e4d15d7da6c3e61af44a4864a5998d8fcdaabfe68cc24216618d9675b2`。19:25:11 Python 逐包核目录、spine、诊断及六端点导入文件字节、角色转移和请求摘要，exit 0，日志 `59462f8c93622ed19071bad71da6b30161f80ad936bb08bf44a7c34e74dfbcd3`。未执行 B5 Apply。
