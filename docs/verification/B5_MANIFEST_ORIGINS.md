# B5 草案验证：清单属性的来源与旧引用

**移除显式封面属性后，旧图片仍可能是封面。新增普通图片也可能让它自动成为封面。** 两种手工结果都通过了 EPUBCheck 5.3.0。另有一个相反方向的风险：新增 ID 会让旧的无效 `fallback` 变得有效。这些对照用于 [CLI §2.13 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)，不代表现有 CLI 已支持 B5。

[XML 1.0 §3.3.2](../specs/epub-3.3/original/xml.html#sec-attr-defaults) 要求处理器把已读声明为缺失属性提供的默认值报告给应用，`#IMPLIED` 不提供默认值。以下只使用内部声明，无外部标识符或外部实体，见 [EPUB 3.3 §3.9](../specs/epub-3.3/original/epub.html#sec-xml-constraints)。[封面基数](../specs/epub-3.3/original/epub.html#sec-cover-image)和 [fallback 目标](../specs/epub-3.3/original/epub.html#attrdef-item-fallback)约束生效结果；应用还须核对用户请求、来源和原始字节。

## 从同一本书重建 20 包

按 [F1《潮汐手记》](../examples/f1/README.md) 的 LF 源和 Store 规则打包，先核原 ZIP SHA-256 `b497e00842b3ed3a0e66455f285ae0685709521a01cabf9561dbf42e62a2bff7`。各包独立构造，只改 `EPUB/book.opf`，带 `-add` 后缀的包另放入下述 JPEG。除明确写出的空格和换行，均直接拼接，不重新序列化 XML。

前 16 包把 `<manifest>` 和 `</manifest>` 换为 `<p:manifest xmlns:p="http://www.idpf.org/2007/opf">` 和 `</p:manifest>`。紧接 XML 声明原有 LF 后插入 `<!DOCTYPE package [声明]>` 和一个 LF，将“声明”替换为表中指定的字面内容，多条连续拼接。`p:item` 和 `item` 的展开名相同，但这里的 DTD 声明仅匹配前者。

| 代号 | 声明 |
| --- | --- |
| I | `<!ATTLIST p:item properties CDATA #IMPLIED>` |
| D | `<!ATTLIST p:item properties CDATA "cover-image">` |
| F | `<!ATTLIST p:item fallback CDATA "ghost">` |

### 只移走字面属性，默认值会补回旧角色

前 10 包只给原 `sun` 的 `<item ` 加前缀，变为 `<p:item `。所谓移除，是从 `sun` 删除一个 ASCII 空格和 `properties="cover-image"`；切换是在移除后把同一段加在 `route` 的 `/>` 前。下表结果为实际只读清单，未运行 B5 写入。

| 包 | 声明及变化 | 生效封面 | 严格检查 exit |
| --- | --- | --- | --- |
| literal | I，保留原属性 | sun | 0 |
| removed | I，移除 | 无 | 0 |
| switched | I，切换 | route | 0 |
| masked | D，保留原属性 | sun，显式 | 0 |
| revived | D，移除 | sun，默认 | 0 |
| double | D，切换 | sun、route | 1，RSC-005 |
| number | I，把原 `cover-image` 换为 `cover&#45;image` | sun | 0 |
| entity | I 后加 `<!ENTITY role "cover-image">`，把原属性值换为 `&role;` | sun | 0 |
| href | I 后加 `<!ENTITY dir "images/">`，把 `images/sun.png` 换为 `&dir;sun.png` | sun | 0 |
| href-new | 同 href，再切换 | route | 0 |

`literal`、`masked`、`revived`、`number`、`entity`、`href` 的 `inspect --section manifest` 返回完全相同的 `data.value`。但对 `sun` 的 `properties`，`revived` 已知却非显式，`entity` 显式却无 `AttributeBytes`，`number` 有区间却读出 `cover&#45;image`。`href` 中只有该 item 的 `href` 使用内部实体，`properties` 仍有连续字面词。不能凭解码值、区间存在或整份文档解析完整单独授权。

未来在各自导入的 `initial` 上，按[封面请求](../examples/b5-cover-switch-v1.draft.json)绑定 `EPUB/book.opf` 原始摘要、`previous=sun` 和 `next=route` 的完整路径及各自图片摘要。移除时省略 `next`。`literal` 的移除与切换应分别得到 `removed` 和 `switched`；`href` 切换应得到 `href-new`，实体拼写不变。`masked` 移除与切换均应在派生时以 `UNSUPPORTED_INPUT/3` 拒绝，不能写出 `revived` 或 `double`。从 `revived` 开始已在依赖默认值。`number`、`entity` 的角色词不允许改写；保留原角色的 no-op 则应区别于改写，绑定和其他条件仍须满足。

### 新 item 不能暗中取得角色或依赖

接下来的 6 包不改任何既有 item 的前缀，只移除 `sun` 的封面属性。三个起点的 `data.value` 相同。所有 `-add` 包均从[双图请求](../examples/b5-image-pair-v1.draft.json)取第二项，按标准 Base64 解码为 `EPUB/images/tone.jpg`（176 字节，SHA-256 `b482fc9268a16042749762835b44b8650f2ea61f4313a3e93423b6f83e2cbc1a`）。在 `</p:manifest>` 前插入 `<p:item id="tone" href="images/tone.jpg" media-type="image/jpeg"/>`。

| 起点、终点 | 声明 | 新 item 额外生效属性 | 严格检查 exit（前、后） |
| --- | --- | --- | --- |
| plain、plain-add | I | 无 | 0、0 |
| latent、latent-add | D | `properties="cover-image"`，全书唯一封面 | 0、0 |
| ghost、ghost-add | F | `fallback="ghost"`，无此 ID | 0、1，OPF-040 |

后两种额外属性均非显式、没有原字节区间。`ghost-add` 的引用图还报告 `UNKNOWN_MANIFEST_ID`。将来 schema 9 仅保留 JPEG 操作，重绑各起点的 OPF 路径和摘要。`plain` 是来源正控；另两种输入应在推导新 item 时以 `UNSUPPORTED_INPUT/3` 拒绝。新文件没有链接语法，不代表其清单条目没有依赖。

### 不能用新增 ID 修好旧的悬空引用

最后 4 包从原 F1 重新开始，保留 `sun` 封面，不加 DOCTYPE 或前缀。在 `id="route"` 后插入一个 ASCII 空格和 `fallback="tone"`（`dangling`）或 `fallback="sun"`（`valid`）。分别构造 `dangling-add` 和 `valid-add`，沿用上面的 JPEG，但在原 `</manifest>` 前插入不带 `p:` 的同一 item。

`dangling` 的 `opf.idref` 为 `invalid`、`target:null`，报 `UNKNOWN_MANIFEST_ID`，严格检查 exit 1、OPF-040。`dangling-add` 变为 `resolved`，指向 `EPUB/images/tone.jpg`，严格检查 exit 0。`valid`、`valid-add` 始终解析到 `EPUB/images/sun.png`，均 exit 0。前一组必须按基线已存在的悬空 IDREF 拒绝新增（`INVALID_OPERATIONS/2`）；后一组不能因存在不相关的 `fallback` 而拒绝。仅比较终点会漏掉前一组。

## 作者执行记录

2026-12-26 UTC，Debian 13 linux/amd64 Orb，Go 1.27.1、Python 3.13.5、OpenJDK 21.0.13.1。输入 `a73fba77e71e0695f651d23bee58a2420befcb35` / tree `103323364a9f742986e745eb3cb4ecbe95241fb2`，提交前独立输出目录。以下摘要均为 SHA-256。

- 20:20:55–58 核固定依赖并 `go build -o ../kepub ./cmd/kepub`，exit 0，普通 CLI `a513b41a764f492408c46bbde35c95eb341c42bb2903a71a638bc7ee62f1501e`，EPUBCheck 5.3.0 jar `f7f96617c929371821609b88c8484d6dc9f24fe916499863c46094c5fb778a65`，日志 `33c3d4ccfb6d7100d9da14efadd3f8288eb7ee5e6640a43bf737bc5a7da24a28`。探索读取原书时 jq 把 manifest 数组当对象，exit 5，改用 `.data.value` 数组核对。
- 20:22:08–10 `go test -count=1 -run '^(TestSelectV2ExplicitEntityAttributes|TestT1BNotationAndNonvalidatingDefaults|TestAttributeMarkupRejectsGeneratedValues)$' -v ./internal/xmltext ./internal/metadata`，三项通过，exit 0，日志 `3907bed7c97cb1195167a8346feea6c3616b36201d71aa44affafc746addfa65`。
- 20:22:08–20:24:05 Python 独立制前 16 包，Expat 各以 `specified_attributes` 关、开两次取生效和显式属性，与 Go 探针 `xmltext.Parse`、`RequireComplete`、`AttributeKnown`、`AttributeExplicit`、`AttributeBytes` 的 href、properties、fallback 事实及 CLI 清单对照。20:22:39–20:23:26 制后 4 包核引用。均逐包 `timeout 55 java -jar "$jar" BOOK --failonwarnings`，17 包无诊断，3 包各一项错误，退出码如上。两脚本 exit 0，日志分别为 `7b397516e8e2f0a15e19e665081afc279eec8217c9505dcfb763af706e93e1b7`、`e87b1bc85ac8c92c2d73c8ca8babe6f69af9ef19a8069f3c0b6ebb74dea52200`。
- 20:24:36–37 补齐逐包 `inspect BOOK --section manifest --json`、同命令 `--section references` 和 `workspace open BOOK --output DIR --json`，共 60 次均 exit 0，核全部导入文件字节、含 4 个目录的树及诊断。另对 `literal masked revived number entity href` 切换和 `plain latent ghost dangling valid` 新增分别运行 `plan --workspace DIR --operations REQUEST --output PLAN --json`，11 次均为当前版本不支持操作的 `INVALID_OPERATIONS/2`，无 PLAN。核验脚本 exit 0，日志 `cd29b6a69b71a41610d2562e8567497d7910117ec12d1ef0f040d4709c203e84`。

按 `literal removed switched masked revived double number entity href href-new plain plain-add latent latent-add ghost ghost-add dangling dangling-add valid valid-add` 顺序，将每包小写 ZIP 摘要、两个 ASCII 空格、包名含 `.epub`、LF 连续拼接再取摘要，得 `a5060b502d87f14f99ea3889dd230849d9d62a2c84275e615076ccc351bc231c`；改为 `kepub-tree-v1` 树摘要和不带扩展名的包名，同法得 `5121d17d5bcd0b545aefb5dfaeefd6cbb6a5d8df2d5654c03e23e8e5aaccb379`。仅测 UTF-8 OPF。这不是 B5 写入、重放、正式接受或导出结果；悬空 URL、CSS 覆盖及其他前置仍见[准入计划](../B5_RESOURCE_PLAN.md#冻结前清单)。
