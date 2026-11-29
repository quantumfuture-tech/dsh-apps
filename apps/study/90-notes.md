# 坑

- **引擎重启会停掉服务**：引擎是生命周期中心，重启后要 `node bin/hub.mjs start study`。
- 端口不要写死。服务读 `PORT`，驱动用 `port: "auto"`；写死会在换机器时撞端口。
- 依赖里若有原生模块，Node 升级后要重编（本机 `/usr/local/bin/node`）。
- 终端用 PTY，字号/键盘变化后要同步列宽，否则重绘会留残字。
- `study/var/` 是数据，卸载时要留。
