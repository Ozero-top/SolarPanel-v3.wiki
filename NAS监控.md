# NAS 监控

主页可展示宿主机与容器状态。该功能**默认关闭**，需要在部署时挂载宿主机目录，并在后台开启。

## 开启步骤

1. 启动容器时补两个挂载与两个环境变量：

```bash
-v /:/host:ro \
-v /var/run/docker.sock:/var/run/docker.sock \
-e NAS_HOST_ROOT=/host \
-e DOCKER_SOCKET=/var/run/docker.sock
```

2. 登录后台 →「站点设置 → NAS 监控」→ 开启展示
3. 选择展示位置：右侧悬浮 / 左侧悬浮 / 左右双侧 / 卡片下方状态条（移动端统一为状态条）
4. 需要异常提醒时打开告警开关

## 指标来源

| 指标 | 来源 |
|---|---|
| CPU 使用率与核心数 | 宿主机 `/proc/stat` |
| 内存与 Swap | `/proc/meminfo` |
| 负载 | `/proc/loadavg` |
| 网络速率 | `/proc/net/dev` |
| 温度 | `/sys/class/thermal`（无传感器时为空） |
| 存储池 | `/etc/mtab` + 平台目录规则 |
| 容器列表与状态 | Docker API（`/var/run/docker.sock`） |

没有挂载 `/var/run/docker.sock` 时只显示主机信息，容器区块为空，不影响其他指标。

## 平台识别

自动识别以下系统并采用对应的存储路径规则：

- 群晖 DSM
- 绿联 UGOS
- 飞牛 fnOS
- 威联通 QTS
- 极空间 ZOS
- iStoreOS / OpenWrt

存储自动扫描 `/volume*`、`/vol*`、`/share/CACHEDEV*_DATA`、`/mnt/*`、`/media/*`、`/overlay`。

## 展示效果

- 近 10 分钟 / 1 小时 / 24 小时三档曲线
- 点击任意指标打开详情弹窗，查看历史曲线与容器明细
- 悬浮模式在移动端自动降级为状态条，避免遮挡内容

## 常见问题

**面板没有数据**

- 确认 `NAS_HOST_ROOT` 指向的目录在容器内真实存在；目录不存在时程序会把它置空并退回容器自身视角
- 确认后台「NAS 监控」已开启
- 磁盘与温度依赖 `/:/host:ro`，未挂载时对应字段为空属正常

**网速明显偏低**

bridge 网络下只统计容器自身网卡。需要整机速率时改用 `--network host` 并去掉端口映射。

**容器列表为空**

`/var/run/docker.sock` 未挂载，或当前用户无权访问该 socket。群晖等平台需确认 socket 路径仍是 `/var/run/docker.sock`。

**存储池不显示**

部分系统把存储挂在非标准路径，可在日志中确认扫描结果；也可通过 `NAS_HOST_ROOT` 指向包含挂载信息的根目录。

## 安全提示

挂载 `/var/run/docker.sock` 等价于把宿主机 Docker 控制权交给容器。仅在内网、可信环境使用；不需要 NAS 面板时不要加这个挂载。
