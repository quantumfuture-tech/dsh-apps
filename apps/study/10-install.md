# 怎么装

本机没有 `curl`/`wget`，用 git。

## 1 取代码

```sh
git clone https://github.com/quantumfuture-tech/ts-study.git /root/apps/study
cd /root/apps/study && pnpm i --prod
```

## 2 取驱动

```sh
node bin/hub.mjs deploy github:quantumfuture-tech/dsh-apps@main:apps/study/20-driver.json
```

## 3 起服务

```sh
node bin/hub.mjs start study
```

## 4 验收

```sh
node bin/hub.mjs apps
node -e 'fetch("http://127.0.0.1:4322/api/courses").then(r=>console.log(r.status))'
```

看到 `200` 就是通了。端口见 `node bin/hub.mjs driver study`。

## 如果要手动跑

```sh
cd /root/apps/study && PORT=4322 node study/server.mjs
```
