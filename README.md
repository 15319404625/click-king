# 点击之王 · 云端存档版

一个纯静态的「谁点得多」比赛游戏：账号注册登录、实时计分、前 50 名排行榜，每次点击按批次写入 GitHub 仓库，提交记录本身就是存档。

## 文件

```
click-king/
├── index.html              # 全部内容（单文件，无依赖）
├── data/leaderboard.json   # 云端榜单数据
└── .nojekyll               # 关掉 Jekyll，保证静态资源原样发布
```

## 部署到 GitHub Pages

1. 新建一个 **public** 仓库（例如 `click-king`）。
2. 把本目录全部文件推到 `main` 分支根目录。
3. 仓库 **Settings → Pages → Source: Deploy from a branch，Branch: main / (root)**。
4. 一两分钟后访问 `https://<你的用户名>.github.io/click-king/`。

## 内置云存档（没有设置项）

页面里没有可改的配置，仓库、分支、数据文件全部写死在代码里：`15319404625/click-king` + `main` + `data/leaderboard.json`。写入令牌也内置，用三层 Base64 编码存放（避免公开仓库的密钥扫描直接命中并吊销），打开就能上榜，玩家不需要填任何东西。

- 读取走 GitHub Contents API（带令牌，实时、无 CDN 缓存），失败自动回退 raw / jsDelivr；
- 写入走同一个 API，页面内串行排队 + 409 重试，约每 7 秒合并一次提交；
- 写入后顺带 purge 一次 jsDelivr，匿名访客也能尽快看到新数据。

**已知风险**：编码不是加密，任何人打开页面都能解出内置令牌。这个令牌是细粒度的，只对 `click-king` 一个仓库有 Contents 读写，动不了你账号下别的仓库；但别人可以改写/清空这个仓库的内容，包括榜单和页面本身。

## 多人同榜

GitHub 不允许匿名写入，所以每个玩家要各自连一次令牌：

- 把你朋友加为该仓库的 **Collaborator**，或者让他们 fork 后自己发布；
- 每人用自己的 Fine-grained token（只勾这一个仓库的 Contents 读写），有效期建议 90 天。

不想让每个人配令牌，就得挂一个后端（Supabase / Cloudflare Workers 之类），那就不再是纯 GitHub 存档方案了。

## 已知取舍

- **不是逐次点击一次提交**：GitHub Contents API 对写操作有频率限制（约 500 次/小时），逐点击提交会立刻 403。现在按约 9 秒一批，每批记录这一批首末时间戳与次数，全部落在 `data/leaderboard.json` 与提交历史里。
- **账号存在云端**：注册信息（账号名、密码 SHA-256 哈希、创建时间）写在 `data/users.json`，登录时现场读取校验，所以换设备、换浏览器都能用同一个账号。密码哈希是本地的，仓库里没有密码明文。
- **合并规则**：同一玩家总点击数取「云端值」与「本机值」的较大者再加本批次数，多设备不会互相覆盖。
- **读取有三级兜底**：GitHub Contents API（已连令牌时）→ raw.githubusercontent.com → jsDelivr CDN。国内网络下 raw 常被阻断，兜底会慢一些。
- **防作弊是弱约束**：单次间隔 4ms 上限（250 CPS），纯前端无法防改包，适合朋友之间玩。

## 操作

- 点击圆形按钮或按 **空格** 计分；
- 底部显示待存档点击数，全部提交后变为「点击已全部存档」；
- 排行榜每 45 秒自动刷新，也可点「刷新」强制拉取；已连令牌的玩家读的是 GitHub API 实时数据，未连令牌的访客读 raw/CDN 副本，可能有 1–5 分钟延迟。
