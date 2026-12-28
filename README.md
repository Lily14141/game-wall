# 游戏墙 · GAME WALL

**把你所有平台的游戏，挂满一面墙。** Steam / Switch / Xbox / Epic /
PlayStation / 手机，一个库、一面墙、跨设备同步。

👉 在线：**https://game-wall.pages.dev**（Lily 的个人专属墙，打开就是她的库；可添加到主屏幕像 App 一样用）

## 功能亮点

- **海报墙**：平台原生大封面，拖动排序像手机桌面自动补位，整理模式四方向滑动清待确认
- **实体书架**：Switch / PS / Xbox / Steam 盒子按真实比例陈列，全部 / 已通关一键切换
- **全画幅 + 排行榜 + 个人 TOP 10**：按时长拼贴、五维评分（剧情/玩法/美术/音乐/沉浸感）
- **导入不用手敲**：Steam 账号导入（带时长）、截图识别游戏名单
- **搜得到**：别称搜索（gta6、大表哥、老头环、王泪…），封面多源自动补全（含已下架游戏）
- **个人专属**：无账号、无同步码，打开就是墙主的库；数据在墙主自己的 Cloudflare KV 里
- 中英文切换、iOS 风格动画、磨砂玻璃、TGA 荣誉徽章、全成就金标

## 截图

| 海报墙 | 实体书架 | 详情 |
| --- | --- | --- |
| `docs/screenshot-wall.png` | `docs/screenshot-shelf.png` | `docs/screenshot-detail.png` |

> 发布到 GitHub 前，把三张截图放进 `docs/` 即可（手机截图竖版最佳）。

## 自部署（免费，5 分钟）

见下方「部署到 Cloudflare Pages」：拖拽上传或 Wrangler 一条命令，
绑定免费 KV 后数据存入固定专属库。仓库里不要放个人库数据和任何凭证。

---

# Game Wall (English)

**Hang every game you own on one wall.** Steam, Switch, Xbox, Epic,
PlayStation and mobile — one library, one wall, synced across devices.

👉 Live: **https://game-wall.pages.dev** — Lily's personal wall; opening it shows her library. Add to home screen for an app-like experience.

- **Poster wall** with native platform covers, drag-to-arrange, swipe-to-tidy
- **Physical shelf** with true-to-life Switch/PS/Xbox/Steam cases, All / Completed toggle
- **Full-frame collage, leaderboards, personal TOP 10**, five-dimension ratings
- **Import without typing**: Steam library (with playtime), screenshot OCR
- **Alias search** (gta6, rdr2, …) and multi-source cover backfill, even for delisted games
- **Personal edition**: no account, no sync code; data lives in the owner's Cloudflare KV
- EN/中文 UI, iOS-style motion, frosted glass, TGA honors, 100% achievement badges

Self-host free on Cloudflare Pages — see deployment steps below (Chinese).
MIT licensed.

---

## 目录

```
game-wall-site/
├── index.html                  # 入口（引用 assets/ 里的原版前端包）
├── manifest.webmanifest        # 添加到主屏幕（像 App 一样打开）
├── icon.svg                    # 主屏幕图标
├── assets/                     # 原版前端 JS/CSS + 平台原生封面与图标（带 hash，可长缓存）
├── _worker.js                  # 同步后端（高级模式，拖拽上传必须带上它，见下）
├── functions/api/[[path]].js   # 同一份后端的 Functions 版（Wrangler/Git 部署用）
├── wrangler.toml               # Pages / KV 配置
├── _headers                    # 安全与缓存头
└── README.md
```

重新打包（改了原版后同步到网站）：在 Muse 里让游戏墙网站版重新构建，
或运行 `~/workspace/game-wall-site-src/build.mjs`（bun），产物直接写回本目录。
构建带自检：资源引用齐全、平台图标内嵌、无裸路径引用，不合格直接失败——
2026-12-25 图标/封面曾因资源路径少了 assets/ 前缀在根目录解析而全挂，自检防复发。

## 部署到 Cloudflare Pages（免费域名）

### 方式一：控制台拖拽上传（最简单）

1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**。
2. 项目名填 `game-wall`（被占用就换一个，如 `game-wall-lily`），免费域名即 `https://game-wall.pages.dev`。
3. 把本目录**全部文件**（含 `assets/` 文件夹和 **`_worker.js`**）拖进去上传，点 **Deploy**。
   ⚠️ 拖拽上传不会编译 `functions/` 目录，同步接口靠 `_worker.js` 生效；
   漏传它的话 `/api/*` 会返回首页，专属库与目录搜索全挂（封面也补不上）。
4. 打开免费域名即是墙。以后更新：同一项目 **Create deployment** 重新上传，刷新网页就是新版。

### 方式二：Wrangler 命令行

```bash
cd game-wall-site
npx wrangler login
npx wrangler pages deploy . --project-name game-wall
```

### 专属库云同步（绑定 KV，免费）

未绑定 KV 时网站照常可用，数据存在浏览器本地；绑定后数据存入固定专属库，
任何设备打开都是同一面墙、自动同步。

```bash
npx wrangler kv namespace create GAME_WALL_KV
# 把输出的 id 填进 wrangler.toml 的 [[kv_namespaces]] 并取消注释，再重新 deploy
```

或在控制台：Pages 项目 → **Settings → Bindings → Add → KV namespace**，
变量名填 `GAME_WALL_KV`，选一个 KV 命名空间（没有就先在 **Storage & Databases → KV** 新建），
然后重新部署一次。

验证后端：打开 `https://你的域名/api/health`，返回 `{"ok":true,"kv":true}` 即同步已通。

### 绑定自己的域名（可选）

Pages 项目 → **Custom domains** → 添加域名，按提示在 DNS 加一条 CNAME 即可，
HTTPS 证书自动签发。

### GitHub 宣传 / 开源（可选）

可以上 GitHub：把本目录推到公开仓库，README 就是现成的项目介绍，
在 Pages 项目里 **Connect to Git** 后每次 push 自动部署；
别人 fork 后按上面步骤也能自部署一面自己的墙。
注意：仓库里**不要**放个人游戏库数据、Cloudflare 凭证。

## 本地预览

```bash
cd game-wall-site
npx wrangler pages dev .        # 带 Functions + 本地 KV，最接近线上
# 或任意静态服务器（同步接口不可用，自动本地模式）：
python3 -m http.server 8080
```

## 数据机制（个人专属版）

- 打开就是墙主的库：无官网首页、无同步码、无只读分享、无 JSON/CSV 导入导出入口。
- 数据存 KV 固定专属库（`lib:owner`）整库文档，打开/回前台/每 20 秒拉取，
  修改后防抖推送；冲突以最新修改（rev 时间戳）为准。
- 旧版同步码库首次在旧设备打开时自动迁移到专属库，之后旧码不再需要。
- 离线或 API 不可达时存浏览器 localStorage，恢复后自动同步。
- 可分享版（同步码/只读分享/JSON）代码已完整备份，需要时可恢复。

## 导入说明

- Steam 导入：填 Steam 主页链接 + 免费 API Key（steamcommunity.com/dev/apikey 申请），
  拉完整库含游玩时长；Key 只经本站代理转发给 Steam 官方接口，不保存、不记录。
- 目录搜索/批量匹配走 `/api/proxy` 白名单代理（Steam 商店、App Store、维基数据、
  Xbox 商店等官方域名），封面保留平台原生远程地址；别称搜索（gta6、老头环、王泪…）
  与独占自动归位与原版一致。
- 截图识别在浏览器本地 OCR（Tesseract.js 按需加载，多 CDN 兜底 +
  图片放大增对比预处理），图片不上传、不需要任何外部服务；
  识别名单（含游玩时长）可核对修改后再批量匹配封面。识别不理想时
  可改用批量粘贴名单。
- 封面多源补全：Steam 竖版库封面多规格依次试，NS/Xbox/手机借
  本平台目录、跨平台目录与维基盒图兜底；导入后后台自动批量补全
  并存回同步库，失败间隔重试，坏封面地址会被清掉重补。
- 自定义封面/背景上传会压缩后随库同步（整库上限 8MB，自定义图别堆太多）。

## 数据与隐私

- 不注册、不存密码、不收集邮箱；服务端只存墙主的专属游戏库。
- Lily 原版里的一次性个人库导入数据不进公开网站，功能与原版一致。
