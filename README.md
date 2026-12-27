# 游戏墙 · Game Wall

**在线逛逛：https://game-wall.pages.dev**

游戏买了一堆，散在 Steam、Switch、Xbox、Epic、PS 和手机里，想回头看看自己到底玩过什么，还得一个个平台去翻。游戏墙就是把它们全收进同一面墙，打开就能逛。

![游戏墙](docs/game-wall-promo-v3.gif)

## 玩法

- **六个平台一面墙**：Steam / Switch / Xbox / Epic / PS / 手机，不用再挨个打开客户端找游戏。
- **海报墙**：封面铺满，拖着排顺序，看着就爽。
- **书架**：实体盒子一本本立着，像真的有一架子游戏。买不起实体版的，这个过过瘾。
- **五维评分**：通关了别只留一句“还行”，五个维度打分，以后回看知道自己当时为什么喜欢。
- **个人 TOP 10**：自己排，不看媒体分。排第几你说了算。
- **截图识别导入**：把游戏库截图丢进去，自动认出游戏和时长，不用一格一格手填。
- **同步码**：换设备输个码，整面墙跟过去，不用注册账号。

## 上手

1. 打开 https://game-wall.pages.dev
2. 导入或手动添加你的游戏
3. 排墙、打分、定 TOP 10，记下同步码

## 动画与实现细节（方便查找 / 复用）

没有用动画库。手感主要来自一条弹簧缓动曲线 + 逐帧写 `transform`。搜关键词就能定位：`--ease-spring`、`requestAnimationFrame`、`translate3d`、`rotateY`、`preserve-3d`、`backdrop-filter`、`Tesseract`。

- **弹簧缓动 `src/theme.css`**：`--ease-spring: cubic-bezier(0.34, 1.45, 0.5, 1)`，带轻微过冲的 iOS 式曲线，全站共用——视图切换滑块、平台胶囊、弹窗升起、按钮按压、书架开盒都是它，时长 0.22–0.6 秒分档。毛玻璃是 `backdrop-filter: blur(14px) saturate(1.45)`（强档 20px / 1.5）。
- **海报墙拖动排序**：被拖的海报跟手不带过渡延迟，其他海报按目标槽位与原槽位的差用 `transform 0.38s var(--ease-spring)` 让位补位；拖到屏幕上下边缘自动滚动（`requestAnimationFrame` 循环）；松手落位并保存顺序。待评价/弃坑/待玩固定沉底，拖动只调层内顺序。键盘方向键也能移动。
- **书架 `Shelf` / `ShelfBook`**：不用原生滚动，基于索引的确定性位移。拖动带惯性、弹簧吸附到最近一本，第一本和最后一本都能精确居中。每盒按与焦点的距离算 `translate3d + rotateY`（±42° 封顶）和缩放，位移直接写 DOM transform 不走 state；只挂载聚焦 ±8 本，`memo` 让滑动时只重渲染相邻几本。盒子是真 3D：前盖铰链在左微微打开（聚焦 -13°、平时 -6°，`preserve-3d`），盒背与内衬卡槽错开，光盘/卡带从盒里探出（聚焦时探出更多并旋转），过渡 `0.5s var(--ease-spring)`。只写 transform/opacity，不写 filter，避免逐帧重绘整盒。
- **详情全画幅**：点开游戏封面放大成全屏背景，信息压在毛玻璃卡上；封面有共享元素式放大过渡（记录点击矩形再 FLIP 到全屏）。
- **截图识别导入**：浏览器本地 OCR，Tesseract.js 按需从 CDN 加载，图片不上传。预处理先放大到合适宽度 + 灰度增对比，小字识别率明显更高；识别出的游戏名和时长再去目录里匹配。
- **同步码**：数据先存 `localStorage`（离线可用），再整库同步到 Cloudflare Pages Functions 的 KV（`/api/library`，按同步码隔离），换设备输同一个码拉回整面墙，不用注册账号。只读分享链接是令牌到同步码的映射。封面走 IndexedDB 缓存 + 空闲预解码，大库打开不白闪。
- **技术栈**：React + TypeScript，部署在 Cloudflare Pages（静态站 + Functions + KV）。平台原生封面和图标，搜索别名含常用昵称（如「大表哥」搜得到荒野大镖客）。

---

# Game Wall

**Live demo: https://game-wall.pages.dev**

My games are scattered across Steam, Switch, Xbox, Epic, PlayStation, and my phone. Looking back at what I've actually played meant digging through six different libraries. Game Wall pulls them all onto one wall you can just open and browse.

## How it works

- **Six platforms, one wall** — Steam / Switch / Xbox / Epic / PS / mobile, no more opening every client to find a game.
- **Poster wall** — covers edge to edge, drag to reorder. It just looks good.
- **Bookshelf** — games standing as physical boxes on a shelf. For those of us who never bought the boxed editions.
- **Five-dimension ratings** — finishing a game deserves more than "it was fine". Score it across five dimensions and you'll remember why you liked it.
- **Personal TOP 10** — your ranking, not the press score. You decide what sits where.
- **Screenshot import** — drop in a screenshot of your library; it recognizes the games and playtime so you don't type everything in by hand.
- **Sync code** — type a code on another device and your whole wall comes with you. No account needed.

## Getting started

1. Open https://game-wall.pages.dev
2. Import or add your games
3. Arrange the wall, rate what you've finished, set your TOP 10, and keep your sync code somewhere safe

## Animation & implementation notes (for searching / reusing)

No animation library. The feel comes from one spring easing curve plus per-frame `transform` writes. Searchable keywords: `--ease-spring`, `requestAnimationFrame`, `translate3d`, `rotateY`, `preserve-3d`, `backdrop-filter`, `Tesseract`.

- **Spring easing — `src/theme.css`**: `--ease-spring: cubic-bezier(0.34, 1.45, 0.5, 1)`, an iOS-style curve with a slight overshoot, shared site-wide — view-switch thumb, platform pills, sheet pop-ups, button presses, shelf box opening — at 0.22–0.6s tiers. Frosted glass is `backdrop-filter: blur(14px) saturate(1.45)` (strong tier 20px / 1.5).
- **Poster-wall drag reorder**: the dragged poster follows your finger with no transition delay; the rest slide aside by slot delta with `transform 0.38s var(--ease-spring)`. Dragging to the screen edge auto-scrolls (`requestAnimationFrame` loop); releasing settles and saves the order. Unrated/dropped/backlog stay pinned at the bottom — dragging reorders within each group. Arrow keys work too.
- **Bookshelf (`Shelf` / `ShelfBook`)**: no native scrolling; deterministic index-based displacement. Dragging has inertia and spring-snaps to the nearest book, with first and last books centering exactly. Each box derives `translate3d + rotateY` (capped ±42°) and scale from its distance to the focus, written straight to DOM transforms, not state; only ±8 books around the focus mount, and `memo` keeps re-renders to neighbours. Boxes are true 3D: the front cover hinges open from the left (-13° focused, -6° at rest, `preserve-3d`), back panel and inner tray offset behind it, disc/cartridge peeking out (further and rotated when focused), all `0.5s var(--ease-spring)`. Only transform/opacity are written — never filter — to avoid repainting whole boxes per frame.
- **Full-frame detail**: opening a game blows its cover up into a full-screen backdrop with info on frosted-glass cards; the cover uses a shared-element style zoom (record the tapped rect, FLIP to full screen).
- **Screenshot import**: in-browser OCR with Tesseract.js lazy-loaded from CDN; images never upload. Preprocessing upscales and boosts grayscale contrast first, which helps small text a lot; recognized titles/playtime are then matched against the catalog.
- **Sync code**: data lives in `localStorage` first (works offline), then syncs as a whole library to Cloudflare Pages Functions KV (`/api/library`, isolated per sync code). Type the same code on another device to pull your wall back — no account. Read-only share links are token-to-code mappings. Covers cache in IndexedDB with idle pre-decoding so big libraries don't flash blank.
- **Stack**: React + TypeScript on Cloudflare Pages (static site + Functions + KV). Platform-native covers and icons; search aliases include common nicknames (e.g. "大表哥" finds Red Dead Redemption).

## License

MIT — see [LICENSE](LICENSE). Game artwork belongs to its respective owners; screenshots and the GIF are shown for demonstration only.
