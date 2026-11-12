# SolarPanel V3 · 轻量自托管导航面板

Go 单二进制 + 纯 Go SQLite，零 CGO、无外部数据库，前端全部内嵌；三架构 Docker 镜像约 14MB。

| 入口 | 地址 |
|---|---|
| 项目仓库 | <https://github.com/Ozero-top/SolarPanel-v3> |
| 镜像 | <https://hub.docker.com/r/ovitor/solarpanel-v3> |
| 在线演示 | <https://demo.ozero.top> |
| 下载扩展 / 历史版本 | <https://github.com/Ozero-top/SolarPanel-v3/releases> |

## 能力一览

- **两级分组导航**：父分组折叠、子分组缩进，搜索按「卡片 → 子分组 → 父分组」三级命中
- **十一套主题**：液态玻璃、Tab 标签页、柔和浮雕、Soft 小浮雕、工程蓝图、动态极光、IRIS 深空、铅笔手绘、复古怀旧、企业简洁、新野兽派；明暗模式与卡片样式独立配置
- **热点新闻聚合**：24 个内置源 + 自定义 RSS
- **NAS 运行状态面板**：CPU / 内存 / 存储池 / 网络 / 温度 / 容器，含曲线与详情弹窗
- **天气与每日壁纸**：多源合并、失败重试、图库管理
- **内外网自动切换**：同一卡片配置公网与内网地址，按访问网段自动选路
- **剪藏**：浏览器扩展、iOS 快捷指令、Android 分享、网页入口共用同一套 API；支持正文快照、全文检索、AI 摘要、整页截图
- **安全**：Session + CSRF、接口限流、四级角色、TOTP 双因子、受信设备、审计日志
- **PWA**：离线缓存、可安装、Android 分享目标

## 三分钟部署

```bash
docker run -d \
  --name solarpanel-v3 \
  --restart unless-stopped \
  -p 10086:10086 \
  -v $(pwd)/data:/app/data \
  ovitor/solarpanel-v3:latest
```

访问 `http://<你的IP>:10086`，首次使用 `admin` / `admin123` 登录，**登录后立即修改密码**。

需要 NAS 监控时再补两个挂载，详见 [NAS 监控](NAS监控)。

## 文档导航

| 文档 | 内容 |
|---|---|
| [安装部署](安装部署) | Docker / Compose / 单二进制 / ARM 与 OpenWrt / 反向代理 / 升级 |
| [配置说明](配置说明) | 环境变量、数据目录、上传限制、数据库位置 |
| [功能使用](功能使用) | 分组卡片、主题字体、搜索、天气壁纸、新闻、快捷键 |
| [NAS 监控](NAS监控) | 挂载要求、平台识别、展示方式与指标来源 |
| [剪藏指南](剪藏指南) | 扩展安装配置、其他入口、令牌、错误码 |
| [备份与迁移](备份与迁移) | JSON / HTML 导出导入、自动备份、书签导入、V2 升级 |
| [API 参考](API参考) | 公共接口、剪藏 API v1、后台接口、限流 |
| [安全与权限](安全与权限) | 角色、双因子、CSRF、审计、更新检查机制 |
| [开发与构建](开发与构建) | 本地构建、主题新增、迁移规范、发版脚本 |
| [常见问题](常见问题) | 端口、500、架构不匹配、WAL、剪藏报错等 |

## 版本

当前版本以仓库顶部徽章与 [Releases](https://github.com/Ozero-top/SolarPanel-v3/releases) 为准；完整变更记录见仓库内 `updates.md`。
