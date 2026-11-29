# 学习台

手机上的 TypeScript 课程：教材、代码、验收、REPL 终端。

跑在本机上的一个小服务，两个面：

- **网页**：`/course` 列表、课文、练习
- **终端**：`node course/tools/grade.mjs 01` 验收某一课

| | |
| --- | --- |
| 项目仓库 | https://github.com/quantumfuture-tech/ts-study |
| 运行时 | Node ≥ 22（本机自带 24） |
| 端口 | 由驱动分配（`port: "auto"`），服务读 `PORT` |
| 数据 | `study/var/`（备份要，卸载要留） |
