# NezhaLatency v2 —— 延迟 / 丢包面板

Nezha v2 的延迟 / 丢包展示面板，单文件自定义代码（`NezhaLatency.html`），
直接粘贴进 Nezha v2 后台的自定义代码即可用；也可以一行 script 引用
jsdelivr 上的 `NezhaLatency.js`。

> **适配目标：Nezha v2（实测版本 2.6.2；官方用户前端 nezha-dash-v2 v2.7.0）。**
> 仪表盘版本号在构建时注入，源码里默认是 `"debug"`；这里说的 v2.7.0 是
> 前端清单 `service/singleton/frontend-templates.yaml` 锁定的用户前端版本，
> 不是仪表盘 release 号。仅适配 Nezha v2。

## 功能

| # | 功能 | 说明 |
|---|---|---|
| 1 | 首页卡片延迟条 | 每张服务器卡片底部，按后端服务前缀动态分组，每组两行：名称（SCCM-v4 等）独占一行在上，下方左半延迟、右半丢包并排（两半等宽，线左边缘与上方流量进度条左边缘对齐；每半数值在上、4px 渐变直线在下，颜色按 24 小时历史渐变）。延迟区上方无分隔横线，组间保留浅虚线。横向卡片模式下整条左缩进对齐上方「系统」列左边缘（实测统计区位置自适应）。行名取后端服务的实际 service_name（如 SCCM-v4，不写死名字）。渐变直线是最近 24 小时的历史：12 个两小时桶的颜色作色标平滑渐变。颜色：延迟绿 <200ms、黄 <300ms、红 ≥300ms；丢包青 <1%、黄 <5%、红 ≥5%。实时延迟取组内最近一个有效数据点，丢包取最近 1 小时；桶内无有效数据时该处为灰色，不编数值。条只作展示、不可点（点条会落到卡片本身，进官方服务器详情页）。卡片是 React 渲染、DOM 会重建，用 5 秒轮询 + MutationObserver 补挂，条始终在卡片最底部。 |
| 2 | 离线处理 | 服务器离线显示 `--`；探针不可达但服务器在线时丢包 100.0%；无数据时显示 `--`，不编造数字。 |
| 3 | 自动刷新 | 延迟数据刷新频率跟随系统服务监控的检测间隔 `duration`（如系统设 30 秒，前端就 30 秒更新一次；口径与游客限制见「刷新频率口径」）；页面隐藏时跳过本轮；WebSocket 断线 5 秒后重连。 |
| 4 | 延迟开关 | 官方工具栏的柱状图按钮（3 个无名图标按钮中的第 2 个，蓝色方块内 4 根升高的竖条）：点一下开关卡片条的显隐。它原来是展开/收起 6 张延迟柱状图（3×2：SCCM/SCCT/SCCU 的 v4/v6），接管后该功能不再生效，点它只开关卡片条。开时按钮高亮（绿描边）、关时变暗，title 提示当前状态；状态存 localStorage（`nl-strips-enabled`），刷新后保持。React 重建 DOM 后自动重新接管。 |
| 5 | 卡片内流量进度条 | 每张服务器卡片内、延迟条之前，整行显示本周期流量（横向卡片模式下与延迟条一样左缩进对齐上方「系统」列左边缘，实测统计区位置自适应；纵向卡片不缩进）：已用 / 总量（KiB/MiB/GiB/TiB，1024 进制）+ 进度条 + 周期时间信息（周期起止、百分比、下次更新、「N 天后，流量重置」，轮换显示）；每 60 秒刷新一次。开关见 `window.TrafficScriptConfig`（把流量显示开关设为 `false` 即可关闭，默认开启）。 |

## 安装（Nezha v2）

### 方式一：script 引用（推荐，一行搞定）

在 Nezha v2 后台（`/dashboard/`）→ **设置** → **自定义代码**
（`custom_code`）里只粘贴这一行，保存即可：

```html
<script src="https://cdn.jsdelivr.net/gh/gugetang/NezhaLatency-v2@main/NezhaLatency.js"></script>
```

`NezhaLatency.js` 是由 `NezhaLatency.html` 用 `build-js.py` 生成的
同款单文件 JS：它自己注入样式和节点，再执行同样的逻辑，
和直接粘贴 HTML 效果一样。改配置时，在这行前面再加一行：

```html
<script>window.NezhaLatencyConfig = { refreshSec: 30 };</script>
<script src="https://cdn.jsdelivr.net/gh/gugetang/NezhaLatency-v2@main/NezhaLatency.js"></script>
```

注意：jsdelivr 对 `@main` 分支有缓存（最长约 12 小时），刚推上去的新版
可能不会立刻生效；等缓存过期，或改用固定提交号引用，或用 jsdelivr 的
purge 链接清缓存：
`https://purge.jsdelivr.net/gh/gugetang/NezhaLatency-v2@main/NezhaLatency.js`。

### 方式二：直接粘贴 HTML

1. 登录 Nezha v2 后台（`/dashboard/`）→ **设置** → 找到**自定义代码**
   （`custom_code`，用户前台用）。
2. 把 `NezhaLatency.html` 的**全部内容**复制粘贴进去，保存。
3. 刷新用户前台首页，每张服务器卡片底部会出现延迟条（当前延迟 +
   丢包率 + 两条分段历史柱）。工具栏的柱状图按钮（第 2 个图标按钮）是延迟
   开关，默认开启；点一下关闭、卡片条全部隐藏，再点恢复，状态刷新后保持。

> 注入机制（已验证）：`custom_code` / `custom_code_dashboard` 字段仍在 v2
> 里（`model/config.go:43-44`，属于 `ConfigForGuests`，游客也能通过
> `GET /api/v1/setting` 读到）。服务端**不改** `index.html`；用户前端
> （nezha-dash-v2 v2.7.0，`src/App.tsx:133-145,193`）先拉取设置，再用
> `InjectContext(customCode)` 按文档顺序注入：样式进 `head`，脚本按序执行，
> 其它节点进 `body`，节点带 `data-injected="true"`，变更时可卸载。
> 所以本文件必须是“样式 + 节点 + 脚本”一体的单文件。
> 另：v2 **没有**独立的服务监控页（官方前端只有首页可折叠的服务面板和
> 服务器详情页的 Network 图）。

## 配置（只改文件顶部 `CONFIG`）

```js
var NezhaLatencyConfig = {
  apiBase: '',                 // '' = 与当前页面同源（注入时请保持 ''）；独立测试可填 https://nezha.example.com（需服务端允许 CORS）
  wsServerUrl: '/api/v1/ws/server',
  serviceApi: '/api/v1/service',
  profileApi: '/api/v1/profile',
  refreshSec: 30,              // 兜底刷新间隔（秒）：拿不到系统检测间隔时用它；0 = 不自动刷新
  followDuration: true,        // 延迟刷新跟随系统服务监控的检测间隔 duration；false = 固定用 refreshSec
  avgPingCount: 2,             // 游客态推断用：历史落库间隔 = duration × avg_ping_count（面板 config.yaml 同名项，默认 2）
  refreshMinSec: 5,            // 刷新间隔下限（秒），防检测间隔过小打爆接口
  refreshMaxSec: 3600,         // 刷新间隔上限（秒）
  thresholds: { latencyGreen: 200, latencyAmber: 300, lossGreen: 1, lossAmber: 5 }, // 延迟绿 <200ms · 黄 <300ms；丢包绿 <1% · 黄 <5%
  attachCards: true,           // 尽力而为：给官方前端的服务器卡片底部加延迟条（按后端服务前缀动态分组，每行一组：组内最新有效点延迟 + 最近 1 小时丢包 + 最近 24 小时分段柱（12 段横线）；条只作展示不可点；失败不影响页面）
  wsStaleSec: 90               // last_active 超过这么多秒未更新视为离线
};
```

也可以在页面里先定义 `window.NezhaLatencyConfig` 再加载本文件，会与默认配置合并。
调试用：`window.NezhaLatency = { refresh, toggleStrips, config, state }`
（`state.refreshSec` / `state.refreshSource` 是当前生效的刷新间隔与来源）。

## 刷新频率口径

延迟卡片条的刷新频率跟随系统服务监控的检测间隔 `duration`：系统里设
30 秒，前端就 30 秒更新一次；系统里改了间隔，下一轮加载后自动按新间隔
调度。分三层获取，拿到哪层用哪层：

1. **登录态（精确）**：`GET /api/v1/service/list`（仅登录）返回完整服务
   配置行，含每项的 `duration`（秒）；多个服务取最小值，刷新不慢于最快
   的那个检测。
2. **游客态（推断）**：公开接口不给 `duration`（`GET /api/v1/service`
   无此字段，游客版 `GET /api/v1/setting` 也没有），游客态拿不到真实
   `duration`，只能推断：历史 `data_points` 的落库间隔 =
   `duration × avg_ping_count`（面板 `config.yaml` 的 `avg_ping_count`，
   默认 2；TCP/ICMP 探针攒够这么多次取平均才落库一次）。前端取最近
   3 小时相邻点间隔的中位数作为落库间隔，除以配置 `avgPingCount`
   还原 `duration`——例如落库间隔 60 秒、默认 `avgPingCount=2`，还原为
   30 秒刷新，不会把 60 秒误当成检测间隔。若面板改过 `avg_ping_count`，
   把配置里的 `avgPingCount` 改成同值推断才准。注意启用 TSDB 时 1d
   历史有降采样（约 30 秒/点），推断可能偏小；这种面板建议把
   `avgPingCount` 设为 1，或 `followDuration: false` 固定用 `refreshSec`。
   间隔样本不足或太散（离线缺口等）时不推断，走下一层。
3. **兜底**：都拿不到时用 `refreshSec`（默认 30 秒）。

生效间隔夹在 [`refreshMinSec`, `refreshMaxSec`]（默认 5–3600 秒）内，
防检测间隔过小打爆接口。`refreshSec: 0` = 不自动刷新；
`followDuration: false` = 不跟随、固定用 `refreshSec`。
卡片 DOM 的 5 秒补挂、流量进度条的 60 秒刷新与轮换不属于延迟数据刷新，
不受此影响。

## 取数口径

### 服务探针模型（`model/service.go:246-272`）

`Service{name, type, target, duration, display_index, notify,
notification_group_id, cover, skip_servers, enable_trigger_task,
hide_for_guest, fail_trigger_tasks, recover_trigger_tasks, min_latency,
max_latency, latency_notify}`。其中 `type`：**1=HTTP GET，2=ICMP ping，
3=TCP ping**；`duration` 是探测间隔秒数（默认 30s）；`cover`：0=全部
服务器（除 `skip_servers`），1=仅列出的服务器；`min_latency` /
`max_latency` 只是**告警阈值**，不是历史数据。

### 延迟 / 丢包是怎么存的

- 主存 VictoriaMetrics TSDB：只写两个指标
  `nezha_service_delay{service_id, server_id}`（延迟毫秒）和
  `nezha_service_status{service_id, server_id}`（1=成功，0=失败），
  默认保留 30 天（`pkg/tsdb/`；`service/singleton/tsdb.go`）。
  **TSDB 只在配置了 `tsdb.data_path` 后才启用**，否则走 SQLite
  `ServiceHistory` 表（`model/service_history.go:9-19`：
  `service_id, server_id, avg_delay, up, down, data`）。
- **没有任何地方存丢包率**（`loss` 在模型、TSDB 指标、响应结构里
  全文检索为零）。丢包一律推导：`loss% = 100 - up_percent`，
  其中 `up_percent = up / (up + down) * 100`。
- 降采样（`pkg/tsdb/query.go:54-67`）：1d 约 30 秒/点；每桶只算**平均**延迟，
  不保留最小/最大延迟。卡片条只用 1d 历史。
- 探针写路径：TCP/ICMP 按 `AvgPingCount`（默认 2 次）取平均后写一次；
  HTTP 每次上报都写（`service/singleton/servicesentinel.go:860-908`）。

### 在线判断

`StreamServer.state` 是 `*HostState` 对象，不是布尔值（`model/server_api.go`），
所以本文件用 `last_active` 的新鲜度判断在线：`now - last_active ≤ 90 秒`
（`CONFIG.wsStaleSec`）视为在线；拿不到 `last_active` 时退化为“有 `state`
即在线”。WS 每 2 秒推一次，agent 约 1 秒上报一次，90 秒阈值留了足够余量。

## Nezha v2 API 实录（已从源码验证）

研究对象：`nezhahq/nezha` main，commit `ff43a43`（2026-11-20）。
**v2 没有 `/api/v2` 路由**，所有接口仍在 `api/v1` 下
（`cmd/dashboard/controller/controller.go:89`）。

| 接口 | 权限 | 用途 / 形状 |
|---|---|---|
| `GET /api/v1/ws/server` | 公开（`force_auth=false` 时游客可用；`force_auth=true` 时需 JWT/PAT） | WebSocket，每 2 秒推 `{now, online, servers: [StreamServer]}`；`StreamServer{id, name, public_note（仅首包）, display_index, host, state, country_code, last_active}`（`model/server_api.go:5-21`）。**这是游客拿服务器列表的唯一途径** |
| `GET /api/v1/service` | 公开，`nezha:service:read` | `ServiceResponse{services: map[uint64]ServiceResponseItem, cycle_transfer_stats}`；每项含 `service_name, current_up, current_down, total_up, total_down, delay[30], up[30], down[30]`（30 天日粒度）（`model/service_api.go:24-33`） |
| `GET /api/v1/service/:id/history` | 公开，`?period=1d\|7d\|30d`（默认 1d） | `ServiceHistoryResponse{service_id, service_name, servers: [{server_id, server_name, stats: {avg_delay, up_percent, total_up, total_down, data_points: [{ts, delay, status}]}}]}`（`model/service_history_api.go:12-37`）。**游客只能查 1d**，否则返回 `unauthorized: only 1d data available for guests`（`cmd/dashboard/controller/service.go:171-174`） |
| `GET /api/v1/server/:id/metrics` | 公开，`?metric=` 必填，`?period=1d\|7d\|30d` | 仅 TSDB 启用时有数据；本项目未使用 |
| `GET /api/v1/server` | **仅登录** | 游客不要用；服务器列表请走上面的 WebSocket |
| `GET /api/v1/service/list` | **仅登录** | 完整服务配置行（含 `duration`）；本文件登录态用它跟随刷新频率，游客不要用 |
| `GET /api/v1/profile` | **仅登录（JWT，PAT 被禁）** | `200 + success:true` = 已登录；游客调用会 401，这是正常的。本文件只用它判断游客/会员 |
| `GET /api/v1/setting` | 游客可读（精简版） | 游客只能看到 `ConfigForGuests`（含 `custom_code`）；`version` / `frontend_templates` 不对游客开放 |

通用信封：`{success, data, error}`（`model/api.go:21-25`），HTTP 200 也可能
`success:false`，本文件按信封判断，不只看 HTTP 状态码。

### 主题变量（nezha-dash-v2 v2.7.0，`src/index.css`）

Tailwind v4 + shadcn 风格，`:root` / `.dark` 上是 HSL 三元组变量：
`--background / --foreground / --card / --card-foreground / --primary /
--muted-foreground / --border / --destructive / --chart-1..--chart-10`，
由 `hsl(var(--background))` 这种形式消费。暗色是 `<html>` 上的
`.dark` / `.light` class（不是 data 属性），由 `localStorage["vite-ui-theme"]`
（`light|dark|system`，默认 `system`）+ `prefers-color-scheme` 决定。
本文件把它们映射成自己的 `--nl-*` 变量并带回退值。
根节点是 `<div id="root">`（React 19 + Vite 8，路由只有 `/` 和 `/server/:id`）。

## 已知限制

- **丢包是推导值**，不是实测丢包字段：卡片条的丢包取最近 1 小时内该组点
  的 `down / (up + down)`；短时丢包会被 1 小时窗口平均稀释。
- **服务器卡片延迟条是尽力而为**：本文件尝试给官方前端的服务器卡片
  底部追加延迟条，官方前端改版后可能失效；失效不影响页面其它功能。
  卡片是 React 渲染、DOM 会重建，所以用 5 秒轮询
  + MutationObserver 补挂；首屏加载时自动拉一次数据。
- **TSDB 未启用时**：历史走 SQLite `ServiceHistory`，数据点可能比 TSDB 稀疏；
  `GET /api/v1/server/:id/metrics` 在 TSDB 关闭时返回空，本项目未使用该接口。
- **仅适配 Nezha v2**：v1 的接口与注入方式不同，请勿混用。

## 待验证 / Unknowns

以下内容在源码里无法确认，需要在真实 Nezha v2 实例上验证：

1. **仪表盘版本号**：本机 clone 无 tag，`Version` 默认 `"debug"`，无法确认
   main 分支就是 v2.7.0。`v2.7.0` 是前端清单锁定的**用户前端**版本。
   建议在真实实例上看 `GET /api/v1/setting`（管理员）返回的 `version` 字段核对。
2. **SQLite 兜底的保留期**：TSDB 默认保留 30 天已确认；未启用 TSDB 时
   `ServiceHistory` 行是否会被清理、保留多久，未在源码里找到清理代码。
3. **反代 / 子路径**：WS 在反代后是否放行、子路径部署时相对路径是否正常，
   需在真实实例上验证；`CONFIG.apiBase` 可填绝对地址应急（需服务端允许 CORS）。
4. **CDN 可达性**：jsdelivr 在访客网络下是否可达（script 引用方式依赖它）。
5. **在线阈值**：`wsStaleSec: 90` 是实现选择，未在官方前端里核对同类阈值；
   若 agent 上报间隔配得很大，可能把在线判成离线，可按需调大。
6. **服务覆盖与 HideForGuest**：`HideForGuest=true` 的服务/服务器对游客不可见；
   `cover=1`（仅指定服务器）时，未列出的服务器在该服务下无数据，不会
   计入该组的卡片条统计，这是正常的。

## 文件清单

```
NezhaLatency-v2/
├── README.md           # 本文件
├── NezhaLatency.html   # 单文件交付物（样式 + 节点 + 脚本），粘贴进 custom_code 即用
├── NezhaLatency.js     # script 引用版（build-js.py 生成）
└── build-js.py         # 从 NezhaLatency.html 生成 NezhaLatency.js
```
