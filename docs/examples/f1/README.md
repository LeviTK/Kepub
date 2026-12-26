# 《潮汐手记》：F1 公开合成目标书

[展开的 EPUB](book/) 是 [F1.3](https://github.com/LeviTK/Kepub/issues/64#issuecomment-8097937475) 的手工目标，供 [F3](https://github.com/LeviTK/Kepub/issues/66) 独立比对。**正文按 03 → 01 → 02 阅读**。开头和结尾两章都叫“候潮”，交换它们不会改变标题序列。

文字、署名、引文和两幅几何图均为本例虚构或绘制，无私有书、外部资源或嵌入字体。目标是正常 Unicode、可重排横排、系统字体的 EPUB 3.3。此书不是 Kepub 导出物，不能传给 `workspace create --definition`；[definition v1 示例](../newbook-v1.json) 和 [CLI 契约 §2.0.1](../../CLI_CONTRACT.md#201-原生-epub3-最小新建-v12026-10-13-冻结) 的单层纯文本模板不变。

## 阅读顺序和目录必须同时匹配

从 `META-INF/container.xml` 唯一 rootfile 进入 [book.opf](book/EPUB/book.opf)（`version="3.0"`）。`uid` 指向 `urn:uuid:2545ac46-56f3-4784-bd9c-ffd873f2e335`，书名“潮汐手记”，作者“观潮小组”，语言 `zh-Hans`，修改时间 `2026-12-26T00:00:00Z`。

按 `spine/itemref/@idref` 解析到 manifest，依次核对下表。独立遍历 [nav.xhtml](book/EPUB/nav.xhtml) 的 `toc`：六个一级项分别指向这些文件的 `h1`，三个二级项按表内顺序指向父项同文件的 `h2`，无其他层级。每个标签等于目标标题，片段在对应文件内恰好命中一次。

| idref | 一级目标（相对 nav） | 标题 | 二级目标与文字 | 识别依据 |
| --- | --- | --- | --- | --- |
| `cover` | `text/cover.xhtml#title` | 潮汐手记 | 无 | 封面页，太阳与海浪 |
| `intro` | `text/preface.xhtml#preface` | 前言 | 无 | 三页散纸，两段文字 |
| `east` | `text/03.xhtml#east` | 候潮 | `#reef` 礁石、`#bell` 铜铃 | 东岸，清晨五点；`blockquote > p` 为“听见第二声，再解缆。” |
| `strait` | `text/01.xhtml#strait` | 过峡 | 无 | 正午，图一与图例链接 |
| `west` | `text/02.xhtml#west` | 候潮 | `#return` 归舟 | 西岸，傍晚六点；第七级 |
| `notes` | `text/appendix.xhtml#notes` | 附录 | 无 | `#key` 解码后含 `A & B` 和 `<7`，源字节使用 `&amp;` 和 `&lt;` |

manifest 共十项。上述六项和唯一 `nav` 项 `contents` 都是 `application/xhtml+xml`，目录不在 spine 中。七份 XHTML 均链接 `EPUB/style.css`（`style`，`text/css`）。另两项是 `image/png`，需实际解码并对照原图字节、`src`、尺寸与 `alt`：

| id / 图片 | 像素 / 字节 | SHA-256 | 使用位置 |
| --- | --- | --- | --- |
| `sun` / [sun.png](book/EPUB/images/sun.png) | 240×360 / 6733 | `1721cc702a86e2d641681be16d95f361923b10a6e43f480e028c615d354f9fb0` | 唯一 `cover-image`，由封面页引用 |
| `route` / [route.png](book/EPUB/images/route.png) | 360×180 / 7208 | `a03a96def7a9c4b02d529d8db0d3858e051ac8c6f424b24436a3c4d54372f8f2` | `01.xhtml` 的 `figure#chart`，图注“图一：过峡航线，北向上。” |

从每份引用文档所在目录解析相对路径。正文的“附录图例”指向 `appendix.xhtml#key`，附录的“过峡航线图”返回 `01.xhtml#chart`。不能用全书 ID 集合代替按路径查找。

## 从源码复现同一包

在仓库根运行（Linux、LF 检出、Python 3.13 标准库、GNU coreutils、[现有 setup](../../../.agents/setup) 安装的 Java 17+ 和 EPUBCheck 5.3.0）。只打包 `book/`；不在仓库保存第二份 ZIP。首项 `mimetype` 为无换行的 20 字节 `application/epub+zip`，其余路径按 ASCII 排列，全部 Store，无目录项、额外字段或注释。

```bash
set -euo pipefail
out=$(mktemp -d)/tides.epub
python3 - "$out" <<'PY'
from pathlib import Path
from sys import argv
from zipfile import ZipFile, ZipInfo
root = Path('docs/examples/f1/book')
files = sorted(p.relative_to(root).as_posix() for p in root.rglob('*') if p.is_file())
files.remove('mimetype')
with ZipFile(argv[1], 'x') as out:
    for name in ['mimetype', *files]:
        entry = ZipInfo(name, (2026, 12, 26, 0, 0, 0))
        entry.create_system = 3
        entry.external_attr = 0o100644 << 16
        out.writestr(entry, (root / name).read_bytes())
PY
printf '%s  %s\n' b497e00842b3ed3a0e66455f285ae0685709521a01cabf9561dbf42e62a2bff7 "$out" | sha256sum -c -
checker="$HOME/.local/lib/kepub-epubcheck-5.3.0"
(
    cd "$checker"
    echo '2a5456d59b1a2aebedea1a58afc98fb36546d74be39624c3f79ae624fe34a835  SHA256SUMS' | sha256sum -c -
    export LC_ALL=C
    sha256sum epubcheck.jar lib/*.jar | cmp SHA256SUMS -
)
timeout 60 java -jar "$checker/epubcheck.jar" "$out" --failonwarnings
```

正控应为 21,358 字节、13 个唯一文件，ZIP 中央目录和本地头一致，解包逐路径与 `book/` 全量逐字节相等。检查器应退出 0、无错误或警告；缺工具、超时或检查失败均不能通过。整包摘要只约束此打包方法，不规定未来产品的序列化。

## 用副本区分错序、断链与拒绝泄漏

每次取全新副本，只改指定位置并重新打包。反例跳过正控整包摘要，直接检查语义，避免用摘要不同代替判错。

1. 在 spine 交换 `east` 和 `west`，同时交换目录中这两个完整的 `li` 子树。链接仍有效，目录与 spine 仍一致，但首章变成西岸，二级项分布从 2/0/1 变成 1/0/2。即使 EPUBCheck 放行，也必须判错序。
2. 仅将正文 `appendix.xhtml#key` 改为 `appendix.xhtml#chart`。`chart` 在 `01.xhtml` 存在，在附录不存在。按文件解析应判为断链，EPUBCheck 应报错并非零退出。

后续 F3 可从 01 → 02 → 03 重排到表中顺序，以西岸末段的“第六级”为编辑起点。先提议“第九级”并拒绝，确认仍为“第六级”；重计划后接受“第七级”。正式导出和重开均须核对完整文字与结构，任何出版资源不得泄漏“第九级”。对照编辑前已接受版本逐字节检查非目标资源，尤其是同名东岸章、CSS 和两幅图；不得用此手工包直接替代新建流程。

## 验收边界

按[开发计划 §0.2](../../DEVELOPMENT_PLAN.md#02-最小制书闭环优先八域三级拆分与交付顺序)区分阶段：

- M0 本增量只核上述手工样书、可复现打包、真实 checker 与正反例，须经固定树独立审查及父验收。F1.2 各批契约另行准入。
- M1a/b 须由产品查询结构、原生新建并维护元数据、章节、目录、正文、样式和图片。重排后核对表中顺序、层级和资源关系，不能依赖同一套生成逻辑给出预期。
- M1c 须用真实 CLI 串联上述步骤及 plan/apply、diff、拒绝、重计划、接受、正式导出和重开；另核越界、重名、陈旧 revision、失败无部分写入、取消与恢复。真实导出物还须独立核 ZIP/XML/字节、跑固定 checker、检查基本阅读器显示并完成普通/race/vet 和固定输入审查。

本样书不验收产品流程、阅读器显示、Mac、无障碍或完整规范符合性，不代表 #64 或 #66 完成。
