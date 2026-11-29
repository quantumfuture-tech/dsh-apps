# dsh-apps

一份给人看、也给机器取的「应用清单」。

人点进 `apps/<id>/` 从上往下读；机器用引用 API 按路径取其中任意一份。

## 目录就是格子

`apps/<id>/` 里一个文件一格，**文件名前缀就是顺序**：

| 前缀 | 文件 | 给谁 |
| --- | --- | --- |
| `00-` | 这是什么 | 人 |
| `10-` | 怎么部署 | 人 / 师傅 |
| `20-` | 驱动（bindings） | 机器 |
| `90-` | 坑 | 人 |

没有清单文件，也没有 schema —— 这就是"有序的知识列表"，GitHub 自己会把目录排好。

## 怎么用

人：点进 `apps/study`，从 00 读到 90。

装了发行版的机器（引用形式 `<owner>/<repo>@<commit>:<path>`）：

```sh
node bin/hub.mjs ref    github:quantumfuture-tech/dsh-apps@main:apps/study/00-what.md
node bin/hub.mjs probe  github:quantumfuture-tech/dsh-apps@main:apps/study/20-driver.json
node bin/hub.mjs deploy github:quantumfuture-tech/dsh-apps@main:apps/study/20-driver.json
```

`@main` 是弱承诺（我哪天看到的是这样）；钉到 commit sha 才是强承诺。

## 这个仓库不管什么

- **不放应用代码**。代码在应用自己的项目仓库里，`10-` 那一格写清楚在哪。
- **不放额度、密码、私人路径**。这些属于本机，不属于这里。

## 应用

| id | 名字 | 能部署吗 |
| --- | --- | --- |
| `study` | 学习台 | 能（先 clone 项目仓库，再取 20-driver.json） |
