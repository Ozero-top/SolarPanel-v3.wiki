# API 参考

## 约定

- 导航接口挂在 `/api/` 下（历史原因保留 `.php` 后缀），剪藏接口为 `/api/v1/`
- 统一响应：`{"code": 0, "data": ..., "msg": ""}`，`code != 0` 表示业务失败
- 登录会话写操作需带 `X-CSRF-Token`
- 剪藏 Bearer 请求不走 Cookie / CSRF

## 公共路由（无需登录）

| 方法 | 路径 | 说明 | 限流 |
|---|---|---|---|
| GET | `/api/public.php` | 主页数据：设置 + 分组 + 卡片 + 站点信息 | 60/min |
| GET / POST | `/api/install.php` | 安装状态 / 默认管理员提示 | — |
| GET | `/api/weather.php` | 天气数据 | 30/min |
| GET | `/api/lunar.php` | 农历与宜忌（本地计算，按日缓存） | 60/min |
| GET / POST | `/api/news.php` | 新闻分发 | 120/min |
| GET | `/api/news/meta` | 新闻源元数据 | 120/min |
| GET | `/api/news/all` | 全部源聚合 | 120/min |
| GET | `/api/news/source` | 单源数据 | 120/min |
| GET / POST | `/api/wallpaper.php` | 壁纸调度：`daily` / `preview` / `pin` / `unpin` | 30/min |
| GET / POST | `/api/auth.php` | 登录 / 双因子 / 访客登录 / 登出 / 受信设备 | — |
| GET | `/api/favicon.php?host=xxx` | 图标代理（三源抓取 · 磁盘缓存 · ETag） | 120/min |
| GET / POST | `/api/nas.php` | NAS 主机与容器状态（需后台开启） | 240/min |
| GET | `/api/version.php` | 版本检查，`?refresh=1` 跳过缓存 | 30/min |

## 剪藏 API v1

鉴权：`Authorization: Bearer <Token>` 或登录会话。

- CORS 允许 `*`，`OPTIONS` 直接返回 204
- IP 限流 120/min，Bearer 另加 60/min 令牌限流

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/v1/clips` | 新建剪藏；`url` 必填，可选 `title` / `note` / `group_id` / `capture` / `force` / `client_id` |
| GET | `/api/v1/clips` | 列表（筛选 / 排序 / 分页） |
| PATCH | `/api/v1/clips/{id}` | 标记已读 / 收藏（本人或管理员） |
| DELETE | `/api/v1/clips` | 撤销剪藏，请求体 `{"id":N}` |
| GET | `/api/v1/clips/search` | 全文检索，参数 `q` / `limit` / `offset` |
| GET | `/api/v1/clips/export` | 按当前筛选导出 ZIP（逐条 Markdown + `clips.csv`） |
| GET | `/api/v1/clips/duplicates` | 重复链接分组 |
| GET | `/api/v1/clips/{id}` | 卡片详情 + 快照 + 标签 |
| POST | `/api/v1/clips/{id}/refetch` | 重新抓取正文 |
| POST | `/api/v1/clips/{id}/screenshot` | 上传整页截图（≤ 15 MB） |
| DELETE | `/api/v1/clips/{id}/content` | 删除快照与截图，保留卡片 |
| GET | `/api/v1/me` | 当前身份 |
| GET | `/api/v1/groups` | 可见分组 |
| POST | `/api/v1/preview` | 只抓元数据不写库 |
| GET / POST / DELETE | `/api/v1/tokens` | 令牌列表（含明文）/ 创建 / 吊销 |

检索说明：3 个字符及以上走 FTS5 索引并按相关度排序，1–2 个字符自动改用 `LIKE` 兜底。

## 登录后路由

`RequireLogin` 保护，写操作校验 CSRF。

| 方法 | 路径 | `action` / 说明 |
|---|---|---|
| GET / POST | `/api/settings.php` | `list` / `save`（`save` 仅 `admin`） |
| GET / POST | `/api/groups.php` | `list` `edit` `delete` `sort` `sort_batch` `visible` |
| GET / POST | `/api/items.php` | `list` `edit` `delete` `sort` `sort_batch` `toggle_hidden` `favicon` `fetch_meta` |
| POST | `/api/upload.php` | `type=icon\|logo\|wallpaper`（5 MB / 5 MB / 10 MB） |
| GET / POST | `/api/gallery.php` | 列表 / `delete`（预置项只读） |
| GET / POST | `/api/backup.php` | `export` `import` `reset` `create` `restore` `delete`（仅 `admin`） |
| GET / POST | `/api/user.php` | 用户管理（`change_password` 本人可用，其余仅 `admin`） |
| GET / POST | `/api/audit.php` | `list` / `clear`（仅 `admin`） |
| GET / POST | `/api/feeds.php` | `list` `save` `delete` `toggle` |
| POST | `/api/import.php` | 浏览器书签导入（`merge` / `overwrite`）/ JSON 导入 |

## 页面与静态资源

| 路径 | 说明 |
|---|---|
| `GET /` | 主页 |
| `GET /login.html` · `GET /admin.html` | 登录页 / 控制台，按登录态互相重定向 |
| `GET /clip` | 网页快速添加（需登录） |
| `GET /clips` | 剪藏库（需登录） |
| `GET /clip-share` | Android PWA 分享目标 |
| `GET /read/{id}` | 正文快照阅读页（需登录） |
| `/uploads/*` | 用户上传目录（响应头带 CSP `sandbox`） |

## 错误码

| 状态码 | 含义 |
|---|---|
| 401 | 未登录 / Token 无效 |
| 403 | 权限不足 / 功能未开启 / CSRF 校验失败 |
| 404 | 资源不存在 |
| 413 | 请求体超限 |
| 429 | 触发限流 |
| 500 | 服务端错误，先看容器日志 |

## 示例

```bash
# 登录并保存 Cookie
curl -c cookie.txt -X POST https://nav.example.com/api/auth.php \
  -H "Content-Type: application/json" \
  -d '{"action":"login","username":"admin","password":"***"}'

# 版本检查（跳过 6 小时缓存）
curl "https://nav.example.com/api/version.php?refresh=1"
```
