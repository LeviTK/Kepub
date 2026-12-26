# B5 恢复对照：旧候选何时消失

**仅在执行恢复时检查文件归属已经太晚。** 在 24 个有外来文件的 schema 8 样本中，16 个在首次打开时失去了这些文件，其中 12 个连失败记录也没有列出它们。已接受版本始终是 `initial`。这是现有整树回滚的边界，不能把它当作 [B5 草案](../CLI_CONTRACT.md#213-b5-资源新增与清单角色p0-草案) 的清理许可。

[Open](../../internal/workspace/workspace.go) 先完成已发布的恢复决定，再清理 staging，最后才恢复活动执行。[recoverRestore](../../internal/workspace/checkpoint.go) 核验恢复后的树，随后整树移除 `restore-old`。没有已发布的恢复日志时，[execution](../../internal/workspace/edit.go) 对缺结果的 `running` 先在内存中计算实际差异，回滚成功后才写入失败记录。有日志时，它看到的可能已是基线。失败记录的空差异不能证明旧候选上从未出现别的文件。

## 只在一次性副本上重建

以下命令在干净 checkout 根执行，父目录的输出名须全新。按 [README](../../README.md) 配好固定检查器。只取[混合请求](../examples/b5-resource-add-v1.draft.json)的第二项，真实计划只改标题，**不拥有任何图片**。

```sh
go build -o ../kepub ./cmd/kepub
jq '{schemaVersion:8,operations:[.operations[1]]}' docs/examples/b5-resource-add-v1.draft.json > ../ops.json
../kepub workspace create --definition docs/examples/newbook-v1.json --output ../seed --json
../kepub plan --workspace ../seed --operations ../ops.json --output ../plan.json --json
../kepub apply --workspace ../seed --plan ../plan.json --json
```

确认 `review_required`，进程退出后每格复制一份完整 `seed`。从 `tasks/active/edit-start.json` 取 `taskId` 和 `checkpoint`，保留消费记录。以下 `pub` 指 `tasks/active/work/pub`，`new`、`old` 指 `staging/restore-new`、`staging/restore-old`。每份根目录另写 `outside.txt`（ASCII `must stay`，无换行）。

| 阶段 | 从种子构造的状态 | 无外来文件时 status | 有外来文件时 status / 文件去向 | edit-result 的 diff.changes |
| --- | --- | --- | --- | --- |
| intent | 去掉 edit-start.json 和 edit-result.json，把候选 OPF 还原为初始值 | failed | candidate_drift / 保留 | 仅外来项，干净时为空 |
| running | 只去掉 edit-result.json | failed | failed / 清除 | OPF 及存在的外来项 |
| journal | 在 running 上备好 new 并发布恢复日志 | failed | failed / 清除 | 空 |
| moved | 在 journal 上把 pub 改名为 old | failed | failed / 清除 | 空 |
| published | 在 moved 上把 new 改名为 pub | failed | failed / 清除 | 空 |
| result | 保留完整种子 | review_required | candidate_drift / 保留 | 仅 OPF，记录的是原执行 |

`new` 复制自 `tasks/active/checkpoints/<checkpoint>/pub`。`journal/restore.json` 写入 `{"version":1,"checkpoint":"<checkpoint>","sha256":"<hash>"}` 加 LF，替换为真实 ID 与同级 `checkpoint.json` 的 `tree.sha256`。第 31 例在 journal 阶段使用下列第三种输入，唯独将日志摘要换成 64 个 `0`。

每行分别构造五种输入，操作对象是 **old 若存在，否则 pub**。后四种都创建 `EPUB/images/图&1.png` 及父目录，初始图片取混合请求第一项的 `payloadBase64`，严格解码为 70 字节并核 `payloadSha256`。

1. 干净对照，不加文件。
2. 仅加图片。
3. 另加同目录 `note.txt`，内容为 ASCII `outside sibling` 加 LF。
4. 以临时文件原子替换图片，写 ASCII `outside replacement` 后补 `!` 至 70 字节。
5. 同法替换为原图。实测替换前后 inode 不同，但此格与第二格在打开前的整个工作区路径、目录和文件字节完全相同。两者都是外来输入，未模拟产品合法新增。

## 两次打开与拒绝后的结果

对每份副本分别起进程执行 `kepub task <动作> <taskId> --workspace <副本> --json`，每次限时 30 秒。共 146 次，无超时。

- 连续两次 `status`。表内 30 例各 exit 0，两次后的整份工作区路径、目录和文件字节一致。原 checkpoint 和 revisions 不变，未产生 `accepted.json`，根目录哨兵不变，journal 和 staging 均空。坏日志两次均 `IO_ERROR/6`，报 `restore checkpoint hash mismatch`，整份副本与打开前一致，不再操作。
- 24 例外来输入尝试 `accept`，保留文件的 8 例均为 `INPUT_DRIFT/4`，清除文件的 16 例均为 `TASK_CONFLICT/4`。没有成功接受。
- 表内 30 例各 `reject` 并再查一次历史 `status`，均 exit 0，状态 `rejected`。核对 `tasks/<taskId>/work/pub` 的完整库存及字节：中间四行回到 12 项基线，首尾两行保留打开前候选。预期标题修改仅将 `EPUB/package.opf` 的 `最小制书示例 &amp; Unicode` 换成 `卷一 &amp; 图`；其余基线条目逐字节不变。

## B5 仍需证明的两件事

正常中断时，真正由本次写入的图片和新建空目录应能安全回滚，不留下孤立项。把同一目标换成外来文件或增添外来兄弟项时，须在首次及再次恢复中保留无法确认归属的内容和决定，覆盖旧候选已移走、基线已发布的状态。只比较内容无法区分同字节替换；全部拒绝也过不了正常对照。归属依据、工作区搬迁后的适用性、再次中断与安全重试仍须在[冻结前](../B5_RESOURCE_PLAN.md#冻结前清单)确定。

## 作者执行记录

2026-12-26 UTC，Debian 13 linux/amd64 Orb，Go 1.27.1 普通 CLI，Python 3.13.5、Java 21.0.13.1、EPUBCheck 5.3.0（主 JAR SHA-256 `f7f96617c929371821609b88c8484d6dc9f24fe916499863c46094c5fb778a65`）。干净提交 `17ab2816359deeb970d6e3a8e0d2d8599ec827c9`，tree `9b5e8195c94a4df7f6ec30fc59dc3fc7e5be94fc`。以下均为 SHA-256，日志摘要标记原执行，随机 ID 和时间不作为重建期望。

- 18:21:30–39 执行上述构建与种子命令，exit 0。`ops.json` 为 `4cf06de8fc818bc2f1b7025462f9f828e146172e0798085022a5fcc096763702`，基线树 `8a9a2d80d766d1c8955982682f38720a3d02c8de1ba2ed277a95977aea441e1c`，仅改标题的树 `b69b919c3d3a7c89910d7cbcc209947c02f25a25924b4aa277233aa025c8ad22`，`seed.log` 为 `795949b0982ad8fd89341e57c6518ae2ae0aca6e9b121791c94fb1f3f876b957`。
- 18:22:12–16 在 checkout 父目录执行外置 `python3 -B -u probe.py matrix seed kepub`，exit 0。脚本 `922aaa67bfc7ed311b0afbebf9f5047fcc47a5d5674a53e1295e06600f9e8f18`，`matrix.log` 为 `4027ec4cc17f315afc0bca2a758cb9d87351e5475f0dba5f314bf65f8f51b2d9`。这是合成持久状态的真实 CLI 观察，未测断电、并发写入、Mac、成功接受或 B5 产品操作。
