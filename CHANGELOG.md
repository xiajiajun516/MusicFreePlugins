# 更新日志

记录 `musicfree-aggregate-plugin.js` 的对外行为变更。
版本号写在该脚本的 `version` 字段，遵循语义化版本：**主版本** = 来源集合或用户变量的破坏性变更，**次版本** = 新增来源 / 新能力，**修订号** = 修复。

## [4.1.6] - 2026-12-29

### 修复

- **修复 Audius 歌单详情真实拉取**：`getMusicSheetInfo` 现改为直接请求 `/v1/playlists/{id}/tracks`（复用 `sheetDetailGet` 缓存/重试与 `mapAudiusToMusicItem` 映射，自动过滤 `is_streamable === false` 的曲目），不再错误地用歌单名走关键词搜索兜底；请求失败时显式返回空列表，避免混入无关搜索结果。

## [4.1.5] - 2026-12-29

### 修复

- **替换持续 HTTP 503 的 `music-api.gdstudio.xyz`**：
  - 播放解析引擎改为 `api.injahow.cn/meting`、`api.qijieya.cn/meting`、`v.iarc.top` 三路 Meting 并发竞速。
  - 歌词回退接口改为 `api.injahow.cn/meting/?type=lrc`（支持纯文本 LRC，同时过滤「暂无歌词」占位文本）。
  - 移除已失效的网易云搜索 `gdstudio` 回退，避免主接口异常时白等超时。
- **修复 Meting `302 Location` 解析 Bug**：`axios.get` 默认自动跟随 302 下载整首音频二进制导致解析必然失败；现改为 `maxRedirects: 0` + `validateStatus(200..399)`，优先读取响应头 `Location` 作为播放直链（兼容 JSON `{ url }` 形态）。
- **修复酷我歌单搜索标题过长导致详情 0 首**：优先使用 `item.name` 短标题，不再用数百字 `item.intro` 覆盖标题并作为检索词。

## [4.1.4] - 2026-11-04

### 修复

- **修复听歌时偶发「卡住不切下一首」（播放在解析阶段永久挂起）**。根因是 `getMediaSource` 没有任何总超时，而解析瀑布链（自定义接口 → 酷我直链 → 两个解析引擎 → 跨源同曲记录 → 跨源检索回退）全程串行、逐级叠加超时，最坏可达数十秒；宿主对单个插件方法的执行上限约 10 秒，超限后既拿不到直链也拿不到失败，播放器就停在当前曲目不再前进。
  - `getMediaSource` 增加**总预算**（`PLAYBACK_DEADLINE_MS = 8500`，为宿主 10s 上限预留余量），超预算必定以 `ETIMEDOUT` 明确失败，让播放器立刻跳过该曲而不是卡死。
  - 解析链每一阶段前用 `hasTimeForStage` 检查剩余预算（自定义接口 2500ms / 酷我直链 1200ms / 解析引擎 1200ms / 每条跨源记录 1200ms / 跨源检索 2500ms），预算不足直接跳过，不再发起注定超时的请求。
  - 两个解析引擎（gdstudio、injahow）由**串行改为并发竞速**，首个拿到直链即返回；竞速用的 in-flight key 带引擎序号，避免被 `mediaCoalesceGet` 的并发合并压成一路。
  - 跨源回退**封顶**：同曲记录最多尝试 `MAX_CROSS_SOURCE_RECORDS = 2` 条，跨源检索回退最多 `MAX_CROSS_SOURCE_SEARCH_SOURCES = 1` 个来源，且全部共享同一条预算。
- **Bilibili 首次播放必超预算**：cookie（`x/frontend/finger/spi`）与 wbi mixinKey（`x/web-interface/nav`）原先串行请求，各自 2.5s 超时叠加 pagelist 3.5s + playurl 4s，首播理论耗时 12.5s。现改为并行预取（各自失败独立兜底为空串），并在 pagelist / playurl 前做预算守门。

### 测试

- 新增 5 个离线回归用例（`test-aggregate.js`，共 46 个）：
  - `p5-playback-deadline`：所有阶段永久悬挂时，`getMediaSource` 必须在 9.5s 内以 `ETIMEDOUT` settle。
  - `p5-playback-engine-race`：慢引擎悬挂时快引擎必须直接胜出，两个引擎同时发起。
  - `p5-playback-cross-source-cap`：跨源记录封顶 2 条，第 3 条不得再发请求。
  - `p5-playback-bilibili-parallel`：cookie 与 mixinKey 必须并行预取（发起间隔 < 120ms），直链仍带 Referer。
  - `p5-playback-cross-search`：跨源检索回退在封顶后仍对「非自身来源」生效（候选源先排除自身再截断）。

## [4.1.3] - 2026-09-30

### 变更

- 新增 `LICENSE`（`MIT License`，Copyright (c) 2026 xiajiajun516），把上一版的「无许可证」状态替换为明确授权。
- README 的「发布内容」列表加回 `LICENSE`，末尾段落改回「许可证与声明」。
- 插件代码未改动，仅 `version` 递增以保证发布物自洽。

### 修复

- 修复发版脚本导致的 **Release 备注乱码**：`release.ps1` 用 `Get-Content` 读中文 `CHANGELOG.md` 时未指定编码，PowerShell 5.1 按系统 ANSI 解码后把乱码写进了 Release 备注（`v4.1.1` / `v4.1.2` 中招，现已用正确 UTF-8 重写这两条备注；脚本改为 `-Encoding UTF8` 读、`.NET UTF8Encoding($false)` 写无 BOM）。

## [4.1.2] - 2026-09-30

### 变更

- **移除 `NOTICE` 与 `LICENSE` 两个文件**：仓库不再附带上游署名与 Apache-2.0 许可证文本。
- README 的「发布内容」列表与末尾声明段同步调整；仓库现**不含开源许可证文件**，默认保留所有权利。
- 插件代码未改动，仅 `version` 递增以保证发布物自洽。

## [4.1.1] - 2026-09-30

### 文档与发布流程

- **README 重写**：改为面向使用者的独立结构 —— 安装（URL / 手动）→ 功能 → 来源状态表与各来源实现要点 → 用户变量 → 播放解析链 → 故障排查 → 来源可用性判定（四条门槛）→ 版本与发布 → 许可与声明。
- 移除 README 中关于「基于上游项目改编」的表述与「非官方项目」声明。相关**署名与声明仍完整保留在 `NOTICE` 中**（该文件按项目约定不可修改，同时满足 Apache-2.0 §4(d) 对 NOTICE 的保留要求）。
- **发布流程新增固定步骤：每次发版除推送注解标签外，必须创建对应的 GitHub Release。** 到此为止 `v3.1.0` / `v3.1.1` / `v4.0.0` / `v4.1.0` 都只有标签没有 Release（Releases 页停留在 v3.0.0），本次一并补齐。
- 插件**代码未改动**，仅 `version` 递增以保证发布物自洽。

## [4.1.0] - 2026-09-30

### 新增

- 新增 **Bilibili（视频区）**来源（键 `bilibili`）：无需登录，搜索走 `x/web-interface/search/type`（需 `x/frontend/finger/spi` 匿名下发的 `buvid3`/`buvid4`），播放走 `x/player/pagelist`（取 cid，无需签名）→ `x/player/wbi/playurl`（**wbi 签名**），取 `dash.audio` 中码率最高的音轨直链。
- 插件内置**纯 JS MD5**（RFC 1321）用于 wbi 签名，维持「运行时只允许 `require("axios")`」约束；实现已与 node `crypto` 对拍 **55/55** 一致，wbi 算法本身已用抓包值对拍 **2/2 MATCH**。
- **直链必须带 `Referer: https://www.bilibili.com/`**（实测无 Referer 一律 403），因此 `getMediaSource` 现在支持按来源随直链下发请求头。
- 来源开关 `enableBilibili`（`true` 默认 / `false` 关闭）；`searchSource` 新增取值 `bilibili`。
- 结果过滤：剔除标题含教程 / 鼓谱 / 伴奏 / KTV / 讲解 / 合集等关键词，以及时长 < 30 秒或 > 15 分钟的非歌曲条目。
- 实测：搜索 0.5–1.0s、播放解析 0.3–1.1s，**播放成功率 12/12**（4 查询 × 3 条，全部 206 + 全长 1.6–6.7MB）。

### 变更

- `resilientGet` / `mediaCoalesceGet` 新增可选 `maxAttempts`（缺省仍为 2 次，行为不变）；B 站的取流两步串行流程用 `maxAttempts: 1` 显式关掉重试，避免顶穿单方法 10 秒沙箱上限。

### 真机验证

- **真机解码已确认可用**：最初只验证到 HTTP 层（206 + 全长 + `Referer`），对「无扩展名的 MP4 容器 AAC 音轨」能否解码存疑；经在 MusicFree 客户端内实际安装 v4.1.0 播放，**Bilibili 来源可正常使用**。
- 若在个别设备上遇到无法播放的情况，把 `enableBilibili` 填 `false` 即可关闭该来源。

### 已否决

- **YouTube**（含 YouTube Music）已定论为否决：ANDROID_VR 客户端对搜索结果 **0/20** 返回 `LOGIN_REQUIRED`，WEB = UNPLAYABLE、IOS = 400；仅个别视频可播（视频级差异，非 IP 限制）。详见技能库 `platforms.md` 第 8 节。

## [4.0.0] - 2026-09-30

### 破坏性变更

- **移除 Internet Archive（`archive`）来源**。该来源只在 v3.1.0–v3.1.1 存在过。
  移除理由：它**取流合格但检索不合格** —— 官方检索是条目级（一个条目 = 一整场演出，索引不含单曲名），实测 `周杰伦` / `晴天` / `告白气球` 均 0 条，`Shape of You` 召回的是名为 "Strange Shape" 的乐队的 18 分钟 jam，`Taylor Swift` 召回的是描述里提到她的别人的录音；另有 "Tuning"（92 分钟）等非歌曲条目与音轨标题缺失（回落文件名）。完整数据见技能库 `platforms.md` 第 8 节。
- 用户变量 `enableArchive` 随之下线；`searchSource` 的 `archive` 取值一并移除。若此前把 `searchSource` 设为 `archive`，插件会自动回退到全部已启用来源，**不会报错**。
- 来源集合回到三个：`netease` / `kuwo` / `audius`，播放解析链与跨源回退行为与 v3.0.0 完全一致。

## [3.1.1] - 2026-09-30

### 修复

- **Internet Archive 由默认启用改为默认关闭（`enableArchive` 缺省 `false`，需手动填 `true`）。**
  v3.1.0 只验证了「匿名 + 全长 + 可播放」（12/12），但漏掉了「检索结果是否与用户要找的歌相关」这一条。
  补测显示该来源的官方检索是**条目级**（一个条目 = 一整场演出），索引不含单曲名：`周杰伦` / `晴天` / `告白气球` 均返回 **0 条**；`Shape of You` 返回的 5 条全是名为 "Strange Shape" 的乐队的 18 分钟 jam；`Taylor Swift` 返回的 11 条全是描述里提到她的别人的录音。默认开启会污染整页聚合结果。
- 「全部开关填 false」的兜底现在只回退到**默认启用**的来源，不会再顺带打开 `archive`。

> 该来源仍保留（可按现场乐队名检索、音频确为匿名全长），如需彻底移除见下一条建议。

## [3.1.0] - 2026-09-30

### 新增

- 新增 **Internet Archive**（Live Music Archive 馆藏，`archive`）来源：站内公开 JSON 接口、无需鉴权与登录，返回**全长 MP3**。检索走 `services/search/beta/page_production`（`filter_map` 限定 `collection:etree`），再按条目拉 `/metadata/{identifier}` 展开条目内的 MP3 音轨（每条目最多 5 首、每页最多 20 首）；播放直接返回无时效签名的 `https://archive.org/download/{identifier}/{fileName}`，封面走 `https://archive.org/services/img/{identifier}`。
- 新增来源开关 `enableArchive`（`true` / `false`，缺省启用）；`searchSource` 新增可选值 `archive`。
- 实测播放成功率：4 个查询 × 3 条 = **12/12**（`Range: bytes=0-2047` 全部返回 `206` + `audio/mpeg`，`content-range` 总长均为数 MB 级全长音频）。

### 未通过门槛的候选（未接入，实测证据见项目技能库 `platforms.md` 第 8 节）

- Jamendo、KKBOX、SoundCloud、ccMixter、Free Music Archive、StreetVoice、Joox 共 7 个候选未通过「匿名 + 全长 + 稳定」三条门槛。

## [3.0.0] - 2026-09-30

### 破坏性变更

- 移除 **QQ 音乐** 与 **酷狗音乐** 两个来源。实测播放成功率分别为 1/6 与 3/12，属于「能搜到但基本播不了」的来源；移除后其余来源播放成功率均为 100%。
- 若此前把 `searchSource` 设为 `tencent` 或 `kugou`，插件会自动回退到全部已启用来源，**不会报错**。

### 新增

- 按来源开关 `enableNetease` / `enableKuwo` / `enableAudius`，取值 `true` / `false`。MusicFree 的插件变量只有文本框（协议中 `userVariables` 仅含 `key`/`name`/`hint`），没有勾选框，故用文本表达。三个开关全部填 `false` 时兜底为全部启用。
- 跨源回退：某来源解析不到直链时，用「歌名 + 歌手」在其它已启用来源重新定位同一首；必须同时满足歌名完全一致、歌手互相包含、时长差 ≤ 8 秒，否则宁可失败也不串歌。

### 修复

- 酷我：请求强制 IPv4。此前在同时返回 A/AAAA 记录的网络下，Node 走 IPv6 会固定超时，导致酷我搜索返回 0 条且无法播放。

## [2.5.0] - 2026-09-30

### 新增

- Audius 来源补齐音乐人检索（`/v1/users/search`，含官方头像与作品数）、艺人作品（按 user id 精确拉取，避免同名艺人串数据）与歌单检索 / 歌单详情。

## [2.4.0] - 2026-09-30

### 新增

- 新增 **Audius** 来源：公开 API、无需鉴权、返回**全长音频流**而非试听片段，支持曲目 / 音乐人 / 歌单。

## [2.3.5] - 2026-09-30

### 修复

- 播放解析链加入跨源回退（初版）。
- 酷我搜索与播放恢复（搜索 0 → 10 条）。
- QQ 音乐搜索端点由已下线的 `c.y.qq.com/soso/fcgi-bin/client_search_cp` 切换为 `u.y.qq.com/cgi-bin/musicu.fcg`。

## [2.3.4] - 2026-07-31

### 新增

- 酷我直接播放（官方 CDN 接口）。
- 网易云歌单全量加载（200 首）。

## [2.3.3] - 2026-07-30

### 新增

- `srcUrl` 远程安装与一键更新。

### 修复

- 歌单详情分页 `isEnd` 精度。

## [2.3.2] - 2026-07-30

### 变更

- 删除听音（Yaohud）API。

### 新增

- 歌单 / 媒体请求韧性层：TTL 缓存、并发合并、有限重试、逐源失败隔离。

> 2.3.4 及更早条目依据仓库提交记录整理；2.3.5 起为本项目维护期间的实际变更。
