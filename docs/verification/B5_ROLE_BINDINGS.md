# B5 草案验证：同一次审阅切换导航和封面

**封面 ID 不变，实际图片仍可能换了。** 交换两个 item 的 `href`，或只把 `route.png` 换成 `sun.png` 的字节，EPUBCheck 5.3.0 严格模式都通过。后者连 OPF 摘要也没变。[双角色请求](../examples/b5-role-pair-v1.draft.json)因此同时绑定 ID、路径和字节，审阅时再独立读取候选。本页核对 [CLI §2.13 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案)，不代表 schema 10 已实现。

## 两种顺序只产生一份 OPF 差异

直接使用[导航样包](B5_NAVIGATION.md)的 `u8-old`、`le-old`、`be-old`，各自导入为 `initial`。N 为 `contents` 切到 `alternate`，C 为 `sun` 切到 `route`。两项都填**同一行起点**的 OPF 摘要；反序只交换操作。`both` 从对应的导航 `new` 包移走 `sun` 的 ` properties="cover-image"`（含一个前导空格），将原串插在 `route` 的 `/>` 前，保持原编码和 BOM。其他 13 个文件及四个目录不变，包括仍引用太阳图的封面页；不把角色切换当成换页。

| 编码 | operations SHA-256（NC / CN） | both OPF SHA-256 / kepub-tree-v1 |
| --- | --- | --- |
| UTF-8 | `e2749a47aa22d9296f3e79765f35c6ae493cbaf82bf6252ec497357b2d81ef47` / `39b739940feb2a1ddcfc0f58540b28b5a777b66a6d79f13efd58d7ec2d1e46b4` | `bd6678f95563623776b6159fc675b54ea3fc80c8c59a917a59d2e39c5a142bf0` / `5366e32a8b813bd1f9996610d445c582dc3002e4ee64171a4cf85417415e8263` |
| UTF-16LE | `70d4a814bdee501568cc9ed0052a567dd7579aee0059e47c2d07d1f50bb147a0` / `adc581b2b3c3deb1d3c09b780fa7b6deda3b3c5b78de48335d6a6330c797a6d0` | `1168ee8f78fdbfca067408ca3650e7d141701440dabfdca532f06ca795df1aea` / `3794c45478303b719dda1d50cf1221f1003499f91a34df2cd883c23256f9e001` |
| UTF-16BE | `dd9cd32f6e1379218d5dac39e756aebdde585ecc767409fe27ee825b673b50ca` / `603d9fbd4ee6e104a472383b442a3ce8f00b6e88c0eb58804be1234757db3e1b` | `1e19329bdcae0c8f402ce55a476e6a98fd00337629d0a3398f3f547919ef5926` / `cbc66ef6a377621af11e7b038454c4f03f2241600388ac5cd9e58c2df8dea67b` |

`inspect --section manifest` 实测每包 11 项，按文档顺序列出，不含资源摘要。未来 `workspace manifest` 应在待审期间仍给起点：`contents`、`sun` 持有角色，`route`、`alternate` 的 `properties` 为空串。四个端点的文件大小依次为 918、6733、7208、919 字节，摘要见请求。仅在接受后才读到新角色。`missing` 单独导入时为只读，`route` 仍列出但 `exists:false`，新入口应省略其摘要。

## 40 组请求各交换一次顺序

除注明外，每例从 UTF-8 起点和原请求重新开始。换基线时先重绑两项 OPF 和四端原字节，再做指明的改动；替换端点指复制完整对象。以下都是**拟议结果**。实现后 18 份正控须实际 Plan+Apply 并逐项比整树；62 份拒绝须定位到对应门禁，无计划、无候选。只比两序的退出码不足以验收。

- 9 组正控：前三组为上表。把 C、N 或两者的 `next` 分别改为自己的 `previous`，得到 `nav`（即 `u8-new`）、`cover`（仅在 `u8-old` 转移封面）、原树。最后一种写集为空，仍保留两条审阅记录，每条一个端点。只省略 C 的 `next` 得 `removed`（`nav` 去掉 `sun` 角色）；从 `empty`（`u8-old` 去掉 `sun` 角色）省略 C 的 `previous` 得 `u8-both`。从 `twins`（`u8-old` 仅将 `route.png` 内容替换为 `sun.png`）切换两角色得下表 `copy`，不能按相同摘要合并两个 ID。
- 18 组单项变异：下列九种分别只改 N 或只改 C。`bookPath` 换 `EPUB/other.opf`，预期第 2 步拒绝。`revisionId` 换 32 个 `0`，或 `resourceSha256` 换 64 个 `0`，均为第 3 步。以 `next` 覆盖 `previous`、只把 `next.targetPath` 换成旧路径、只把 `next.itemId` 换成 `unknown`，均为第 4 步。仅将 `previous.sha256`、仅将 `next.sha256`、或先以 `previous` 覆盖 `next` 再仅将 `next.sha256` 换成 64 个 `0`，均为第 5 步。
- 5 组第 4 步：仅把 C 新路径换成 `EPUB/images/%72oute.png`；在 `twins` 仅把 C 新路径换成 `sun` 路径；已有封面却省略 C 的 `previous`；把 N 的 `next` 复制给 C；反过来把 C 的 `next` 复制给 N。
- 4 组第 1 步：分别省略 N 的 `previous`、N 的 `next`、C 的两端，或以第二份 N 替换 C 且令第二份 N 的 `next` 为其 `previous`。

剩余四组同时改两项。下表括号内是草案绑定步骤；以上各组同样按第 1、2、4 步 `INVALID_OPERATIONS/2`，第 3、5 步 `INPUT_DRIFT/4` 分类。

| N | C | 两序均预期 |
| --- | --- | --- |
| `next.sha256` 为 `x` | OPF 摘要全 0 | 请求（1） |
| `EPUB/other.opf` | revision 全 0 | 包路径（2） |
| OPF 摘要全 0 | 以 `next` 覆盖 `previous` | 包版本（3） |
| `next.sha256` 全 0 | 以 `next` 覆盖 `previous` | 角色与目标（4） |

## 差异要看整份清单和实际文件

以 `u8-both` 为计划终点，以下每行单独替换候选的一个文件或移除一个文件。草案的 N、C `plannedValue` 始终为 `alternate`、`route`，`oldValue` 为 `contents`、`sun`。正常终点四端 `actual` 等于 `planned`，两旧端 `properties` 为空串。漂移时仍按请求索引、每项先旧端后新端显示。`null` 伴随该操作的 `unavailable`；空串表示已确定无人持有。未列的角色观测仍与计划一致。

| 包 | 相对终点的改动 | schema 10 实测值应怎样显示 | 严格检查实测 |
| --- | --- | --- | --- |
| swap | 互换 `sun` 和 `route` 的 href 值 | C 仍为 `route`，两端实际 href、路径、大小和摘要互换 | 0 |
| copy | `route.png` 换为 `sun.png` 原字节 | C 仍为 `route`，路径不变，实际 6733 字节和太阳图摘要 | 0 |
| missing | 删除 `route.png` | C 为 `null`，只有 `route` 的 `actual:null` | 1，RSC-001 |
| double | 在 `href="images/sun.png"` 后补 ` properties="cover-image"` | C 为 `null`，两端仍可读，均有角色 | 1，RSC-005 |
| removed | 去掉 `route` 的封面属性及前导空格 | C 为空串 | 0 |
| nav | 恢复 `sun` 持有封面、`route` 无角色 | C 为 `sun` | 0 |
| no-nav | 去掉 `alternate` 的导航属性及前导空格 | N 为空串 | 1，RSC-005 |
| third | 从 no-nav 在 `href="text/01.xhtml"` 后补 ` properties="nav"` | N 为 `strait`，端点均无角色；持有者明确但不是合格导航 | 1，RSC-005 |
| conflict | 直接从终点给 `strait` 同样加属性 | N 为 `null`，仅查端点会误报 `alternate` | 1，RSC-005 两次 |

18 包中 `third` 的 `toc` 因结构阻断，`no-nav` 和 `conflict` 因选择阻断，其他均为 `complete`。表外四个 UTF-16 包严格检查各 exit 1、两次 RSC-027 警告；其余表外包 exit 0。不能把检查器通过当作批准漂移。

**旧版生命周期实测。** 单独导入 `u8-both`，用 schema 8 的一项 `metadata.set` v2 将无 ID 的 DC title 从“潮汐手记”设为原值，得到空写集和未改动的待审候选。一个对照不动，另七个一次性工作区在 Apply 后分别注入表中前七行的文件变化。七次 `task diff` 都只报告相对 `u8-both` 的那一项差异，`matchesExecution:false`；七次接受均返回 `INPUT_DRIFT/4`。对照无差异，未尝试接受。八次均能拒绝，任务期间和拒绝重开后的元数据相同，`initial` 全文件字节不变。这里的基线是终点包；未来双角色任务从 `u8-old` 开始，文件差异必须相对自己的基线计算，不能照抄旧版差异数。

## 作者执行记录

2026-12-26 UTC，Debian 13 linux/amd64 Orb，Go 1.27.1、Python 3.13.5、Java 21.0.13.1。提交前基线 `755ef5dcb17e136a80a90a96c339a37c7af5476a` / tree `23b3b8abb6f315583853a429f521f7679372b9fb`。23:20:44 起 `go build -o ../kepub ./cmd/kepub`，普通 CLI SHA-256 `97e4fb4ae93a4c154afc1742bbda402794a54bc27897c017f9a0edf7ce91dab3`，无单独构建日志。EPUBCheck 5.3.0 jar `f7f96617c929371821609b88c8484d6dc9f24fe916499863c46094c5fb778a65`。以下摘要均为 SHA-256。

- 23:21:03–12，`go test -race -v -timeout=5m -count=1 ./internal/workspace -run 'Test(StructureCrossMoveEndpointHashBinding|MultiOperationSameFileTargetsAndNoOpMix|CandidateDriftCanReviewAndReject|CoreMetadataEveryBindingAndAlias|AcceptedSnapshotDoesNotExposeStateEntries)$'`，五项旧版测试 exit 0，日志 `511b1f4b2ac66eb3771302c9017adf6b6025c0826fcccc36a08c9b800e463eb7`。
- 23:21:46–23:23:07 和 23:24:35–45，按 [F1 打包规则](../examples/f1/README.md)制 16 包及最后两包，逐包 `inspect BOOK --section manifest`、`toc BOOK`、`workspace open BOOK --output DIR`、`workspace metadata --workspace DIR` 均加 `--json`，exit 0，逐项核导入树与原字节。`timeout 55 java -jar "$jar" BOOK --failonwarnings` 退出见上。两次脚本 exit 0，日志 `760ea27d8598c151d77b76d9ecefcac05570e5e494cc9573c1b3950c66396b7c`、`73a53d599bbba6d580dade401a347136829a4f4183158a2781ad51fbbf83f9dc`。在包目录 `LC_ALL=C sha256sum *.epub | sha256sum` 得 `46a64367a0bbfbd45c14dfdfcf6f7d6bdbcfab21dc7182946437951d3f91f529`，文件名为上述包名加 `.epub`，编码前缀为 `u8-`、`le-`、`be-`。
- 23:22:49–53，新增请求文件 `9bb24405464e30e5180d82614d28e8ed20eaa253555aead36b4ffd49f1fc55e9`。Python 按清单和库存独立分类并核对应终点，80 次 `plan --workspace DIR --operations FILE --output PLAN --json` 均因 `unsupported operation` 返回 `INVALID_OPERATIONS/2` 且无 PLAN。脚本 exit 0，日志 `90bdc35c093823cf9b58f607c41c6d3404c7e0c3dbf1751103e71a0fd93c9670`。未执行新读入口、schema 10 Apply 或角色 diff。
- 23:23:49–51，旧版实验逐例 open、plan、`apply --workspace DIR --plan PLAN`、`task diff/accept/reject ID --workspace DIR` 和两次 metadata，均加 `--json`，除上述七次接受外均 exit 0，脚本 exit 0，日志 `1bbc2db22efbe8ec613ea3003484675e4c6d356a77324a87733bd55d54d83832`。两次工具错误另记：首次制包目录已存在，未制包；首次旧版对照将命令回执写到外部 PLAN 同一路径，Apply 因 `ok` 未知字段返回 `INVALID_PLAN/2`。两次脚本均 exit 1，分别改用独立目录和分离的输出文件，原日志 `9611d85f85072f5dc72486e5fef6cf2ca7c9be215795d90277a41bfdf1883f12`、`126449bffd5767ae636afcc61320d31b1c8b03732076fdaafa09269c67234441`，不计产品结果。
