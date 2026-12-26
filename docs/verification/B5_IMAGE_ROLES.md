# B5 草案验证：双图新增与封面切换

**EPUBCheck 5.3.0 拒绝双封面，却放行了新旧封面声明指向不同图片的书。** 因此要分别核对新旧持有者，不能只数 `cover-image` 或依赖检查器。以下是 [CLI §2.13 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案) 的公开对照，不是可用操作、契约冻结或产品验收。

## 两份请求使用不同的初始版本

1. [双图新增请求](../examples/b5-image-pair-v1.draft.json)基于[原生定义](../examples/newbook-v1.json)的 template 1、`initial`。PNG 在前，JPEG 在后；反序只交换两项。两次都绑定同一个原始 OPF，不能让第二项绑定第一项修改后的摘要。两序都应得到 `pair`。两张图共享一个新增目录，只有一份 OPF 变更，没有旧条目删除。
2. [封面切换请求](../examples/b5-cover-switch-v1.draft.json)基于把下表 `png` 包单独导入后的 `initial`，不是把 `pair` 当已有封面。唯一预期输出是 `jpeg`，只改 OPF。若从原生工作区连续测试，须先接受新增，再指定 PNG 并接受，随后按真实 accepted 重新取得 revision 和摘要；不能把导入示例的 `initial` 或操作摘要照搬过去。

按契约对 **operations 数组** 做 Go JSON 编码并取 SHA-256，不含外壳或末尾 LF，保留 `&` 的 `\u0026` 转义：

| 输入 | operationSetSha256 |
| --- | --- |
| PNG、JPEG | `f9f210a86f3868e7d7bc4dba5c947ca0edb3fb192fa59f183d09de72a53895be` |
| JPEG、PNG | `8daa69d867d319247362721fc33b05d12a88496500f478ced1f84a0c3cbbcade` |
| PNG 切到 JPEG | `df6459eb953ef52d10fa06b15dab07f41ceecc792f8f32b6aa51a49a987e32de` |

## 七个包只在 OPF 上有差别

从基线正式导出的 12 项复制，加入空目录条目 `EPUB/images/` 及请求中的两份原始字节。按标准 Base64 解码并核对各自摘要。`plate-1` 为 70 字节的 2×1 红蓝 PNG；`tone` 为 176 字节的 3×2 灰度 JPEG（JFIF 1.01，上黑下白）。两者为公开合成图，不需要本机文件、字体或联网。不要重新编码图像。

在 `EPUB/package.opf` 的 `</manifest>` 之前插入以下连续字节，不插入换行。图片按路径排列，和请求中的顺序、按 ID 排序都不同。其余基线字节（包括标题、spine、nav）保持不变。

```xml
<item id="tone" href="images/tone.jpg" media-type="image/jpeg"/><item id="plate-1" href="images/%E5%9B%BE&amp;1.png" media-type="image/png"/>
```

从这份 `pair` 分别构造各行：给表列 ID 的 item 在 `/>` 前插入一个 ASCII 空格及 `properties="cover-image"`。有旧声明时，在 `</metadata>` 前紧接插入 `<meta name="cover" content="ID"/>`，将 ID 换为表中旧声明值。ZIP 首项 `mimetype`，其余按完整路径 UTF-8 字节排序，目录保留尾斜线，全部 Store。表中树摘要按 `kepub-tree-v1` 计算，含 15 项，不是 ZIP 摘要。

| 包 | cover-image | 旧声明 | OPF 字节 | 检查器 exit | 用途 |
| --- | --- | --- | ---: | ---: | --- |
| pair | 无 | 无 | 1398 | 0 | 新增两序的共同终点 |
| png | plate-1 | 无 | 1423 | 0 | 切换起点 |
| jpeg | tone | 无 | 1423 | 0 | 切换终点；与起点等长，不能只比大小 |
| both | tone、plate-1 | 无 | 1448 | 1 | 仅报一次 RSC-005，两个合法 item 争同一角色 |
| legacy | plate-1 | plate-1 | 1461 | 0 | 新旧一致；可作保留原角色的正控 |
| stale | tone | plate-1 | 1461 | 0 | 只切角色会留下矛盾，草案不允许该结果 |
| aligned | tone | tone | 1458 | 0 | 与 stale 只差旧声明值；独立构造，不是授权产品改写旧声明 |

| 包 | OPF SHA-256 | 树 SHA-256 |
| --- | --- | --- |
| pair | `76f859a2a7dfe9fd55b3f4ea39be458cfac55450349190f92ac17e252fc0c007` | `1813038f858ecc0eabebe26d28430e2d13283bc6cea5ca48285b03f3706afb5d` |
| png | `00618a499c4fc89cbbda6a11970e67a3bf026c5e39b770e2a26ed8d7a82c99a8` | `e676f987de60113633bd663bbb25c45cc5923546f68ccfaf3437910827436792` |
| jpeg | `fdeb1d47b98e670b4d05c91b089e0e65a9c6118634a2a28f08459bee59cfbd94` | `592343209496115790ee5cce86aaf5df11fd3840964a580d0e2df6bc5bd5e6f8` |
| both | `560c9f8863a43727931cd03ff56eb8392a1897289e99a1d683d905981c4d27a0` | `9c113ed2dfa36a3b5f55e6fd63c0fed3d8af4276cd3add3947372640757ad42a` |
| legacy | `2dd3984cac0b1daa9869fa5068e4f5a8dad7d6780804125711460434ffca8fd9` | `7c6ab7688e2f4fbb56e29f899360d45b3e4973f65038c41d642a0509ec848113` |
| stale | `6109740f8f2f828ca49a462e78308ea3233f75c67c72910e1c595119a13d33f0` | `29441d4c7145d1c17908a01da2a47898ddd8c00765882c63b39d32ee5db13ccf` |
| aligned | `a0f8929b8f91906fa9c8f99eb906d12cf21c6edc3214a716577a8334e4db0fb3` | `7a915043c92b2f5d6eb24735abf66fbe0c8781c03be3cb46260d7fb2888608f4` |

## 实现后必须区分的失败

- 在 `legacy` 导入基线上重绑原始 OPF 摘要后，尝试切至 `tone` 应拒绝，不能写出 `stale` 或偷偷改成 `aligned`。把 `next` 完整改为 `previous` 则应为空写集。若只把这个 no-op 的 `next.sha256` 改成 JPEG 摘要，应因端点漂移拒绝，不能因命中缓存而成功。
- `png` 上切换时，若候选仍为 `png`，diff 应报告实际 `plate-1` 而非计划值 `tone`；若实际为 `both`，持有者多义，不能回显任一 ID 充当结果。两者均不得接受。拒绝后重开，核已接受版本和完整库存。
- 双图新增任一项的 OPF 摘要改成 `pair` 的摘要，两序都应拒绝。合法两序均须比较实际 Plan+Apply 候选与 `pair` 的全部条目；不因共享父目录重复记账，不留下孤立图片。具体错误语义以 CLI 契约为准。

## 作者执行记录

2026-12-26 UTC，Debian 13 linux/amd64 Orb，Go 1.27.1、Python 3.13.5、Java 21.0.13.1、固定 EPUBCheck 5.3.0。产品输入为 `2cf2543e82091e76ef0f0aa1dbbfc5a26e044e96` / tree `207f0bec36416fd9eefefbad28abdb9db2f8bafb`。17:21:32–44 编译普通 CLI、按 [README](../../README.md) 执行 `workspace create` 和正式 `workspace export`，均 exit 0；基线 ZIP SHA-256 `6d6e21bf456a8bf099d7d775cac918196cce4c207aa749b3cb3063cd55a6771a`，日志 `259e028f3c7c00e76ed9127f104e82b5b2a3349c2dac227760978d020679c285`。

17:22:13–49 使用提交前工作树的双图请求（文件 SHA-256 `5a46199c2ebb82725e034f748570b3fdc772a7745e4eb8fbea7c79022eb109eb`），由 Python 按上述字面值独立制包，逐包执行 `timeout 60 java -jar "$jar" CASE.epub --failonwarnings`。结果如表，退出 0 的六包均无诊断。按表序在输出目录对相对文件名执行 `sha256sum {pair,png,jpeg,both,legacy,stale,aligned}.log | sha256sum`，得 `5b059c7cbc78ff904024eb609d9c8c0d521274facce86e1aaaada6e445bbe027`。这是原执行索引，诊断路径会影响日志摘要。

以上未运行 B5 产品操作。检查器结果不代表图片规范全文核定、编辑许可、历史恢复或正式产品验收。其余前置见 [B5 准入清单](../B5_RESOURCE_PLAN.md#冻结前清单)。
