# OmniBox Spider 实战经验沉淀

## 1. 最小改动原则
- 优先复制副本修改，不动源文件。
- 一次只解决一个明确目标，避免顺手重构。
- patch 前先确认锚点存在，避免错插到 search/catch 等错误位置。

## 2. 静态检查只是最低标准
- JavaScript 修改后必须执行 `node --check`。
- Python 修改后必须执行 `python3 -m py_compile`。
- 语法通过不等于运行正确，关键路径仍要额外核对。

## 3. 关键路径回归检查
改完后至少核对：
- `detail()` 能正常返回 `list: [vodDetail]`
- `vod_play_sources` 在有数据时不为空
- `play()` 能返回 `urls`
- 关键环境变量没有被误删（如 `SOURCE_NAMES_CONFIG`）

## 4. const / let 风险检查
- 可能被重新赋值的变量必须用 `let`，不要误用 `const`。
- 尤其注意：`playSources`、`vodName`、`vodPic` 这类后续可能会改写的变量。

## 5. 排序逻辑规则
- 排序只放在 `detail()` 最终返回前。
- 只改 `playSources` 顺序，不改 `episodes` 结构。
- `DRIVE_ORDER` 只用于详情页线路排序，不用于搜索结果排序。

## 6. 并发策略
- `play()` 可把 `getDriveVideoPlayInfo` 与元数据/弹幕链路并行。
- `detail()` 不要全量 `Promise.all` 打满，默认改为限并发（建议 4）。
- 元数据/弹幕失败不应阻塞播放主链路。

## 7. 交付说明模板
每次交付至少说明：
1. 修改的文件路径
2. 版本号变更（旧 -> 新）
3. 静态检查结果
4. 本次核心改动点

## 8. Web 播放链路优先保 URL 完整性
- 对 OmniBox 网页端（`context.from === "web"`）的播放链路，优先保证 URL 在 `detail -> play -> 前端` 全链路中完整透传。
- 如果播放页 / 直链自带 `&token`、`&time`、`sign` 等查询参数，不要裸传到 `playId`；优先先编码（如 `encodeURIComponent`），到 `play()` 再解码。
- 网页端很多时候不会可靠消费返回的 `header`；因此不要把 `Referer` / `UA` / `Origin` 当成 web 端成功播放的唯一前提。
- 若站点强依赖 header，优先考虑：
  1. 在 `play()` 内提前解出最终可播直链
  2. 或走代理层，而不是假设网页端一定会带你返回的 header

## 9. GitHub PR 正文排版
- 用 `gh pr create` / `gh pr edit` 传正文时，必须使用真实换行，不要把字面 `\n` 当成换行提交。
- 稳妥做法：优先写入临时 `.md` 文件，再用 `--body-file` 传给 GitHub CLI。
- PR 标题、正文、交付说明默认优先中文，除非上游仓库明确偏好英文。
- 如果是修 OmniBox 播放链路问题，PR 描述里要明确写清：问题出现在哪一段链路（如 `playId` 透传 / web header / 嗅探兜底），避免 reviewer 只看到“修播放”这种过于笼统的表述。

## 10. 新站分类 code 不要靠猜
- 新写 OmniBox 站点源时，首页 `class.type_id` 与分类请求里的 `topCode`，优先从站点前端真实菜单 / 路由 / hydration 数据里抠出真实 code，不要凭经验猜 `tv`、`anime` 这类通用名字。
- 真实站点经常使用自己的 code，例如这次乌云影视实际用了 `tv_series` 与 `animation`；如果误写成 `tv` / `anime`，分类接口会直接 500。
- 遇到分类报错时，先排查：`class.type_id` 是否与站点前端真实 code 一致，其次再看 filters 和分页参数。

## 11. filters 返回结构要贴 OmniBox 前端预期
- 当前 OmniBox 前端里，首页 `filters` 更稳妥的返回格式仍是：`分类ID -> 筛选项数组`。
- 每个筛选项对象优先按常见形状返回：`{ key, name, init, value: [{ name, value }] }`。
- 如果误返回成自定义对象嵌套（例如 `movie: { sort: [...] }` 这种 object-of-objects），前端可能在点击分类时直接报错。

## 12. 新增采集源后别忘了补更新注解
- 参考 OmniBox-Spider 现有采集源头注释，新源落仓时除 `@name` / `@version` 外，通常还应补齐：`@author`、`@description`、`@downloadURL`。
- 若该脚本准备走远程更新链路，`@downloadURL` 应直接指向仓库主分支可访问的原始文件地址。
- 这类注释补齐后，记得同步升级 `@version`，并重新做一次静态检查。

## 13. filters 结构必须贴前端实际字段名
- OmniBox 首页 `filters` 默认不要再返回旧习惯的 `{ n, v }` 子项；前端更稳妥的结构是：
  - `[{ key, name, init?, value: [{ name, value }] }]`
- 如果筛选项子项仍返回 `{ n, v }`，前端可能只渲染骨架屏、点击后不生效，表面看像“接口错了”，本质是字段名不匹配。
- 写新源或改旧源时，筛选结构至少检查：
  1. 顶层是 `分类ID -> 筛选项数组`
  2. 每个筛选项有 `key / name / value`
  3. `value` 内每项优先用 `name / value`
  4. 需要默认值时补 `init`

## 14. play 日志要把入参、页面地址、嗅探地址、出参打全
- 只记“播放失败”没用，排查 OmniBox 播放链路时，日志至少应覆盖：
  1. `play()` 原始入参
  2. 解析后的 `playId`
  3. 实际回读的播放页 URL
  4. 参与 `sniffVideo` 的 URL 与 headers
  5. `sniffVideo` 返回值
  6. 最终返回给宿主的出参（成功 / 回退）
- 对这类前端混淆站，如果短期还没解出直链，至少先把日志打全，方便后续继续抠真实播放链路。

## 15. 页面型站点首页解析不要误抓 SEO 区和轮播区
- 像 `dyrsok.com` 这种页面型站点，首页往往同时存在：
  1. `sr-only` / `webseo` 之类给搜索引擎看的链接区
  2. 轮播 `swiper` 推荐区
  3. 真正的列表卡片区
- 如果首页抓取条件写得太宽（例如只按 `a[href*="/dyrscom-"][title]` 抓），就很容易出现：
  - 标题对了，但图片抓成轮播图
  - 描述抓成整块轮播文案
  - 首页卡片信息串台
- 更稳妥的做法：优先锁定真实卡片容器（如带 `data-url/data-cover` 的卡片锚点），不要把 SEO 链接和轮播推荐混进普通列表。

## 16. 详情页线路必须逐线路抓，不能只看当前默认线路
- 页面型站点详情页经常同时展示：
  - 线路 tab（如 `originTabs`）
  - 当前线路对应的选集列表
- 只解析当前页面默认线路，会导致：
  - `vod_play_sources` 实际只有 1 条
  - 但备注或 tab 看起来有很多线路
  - 用户体感就是“线路不对 / 线路缺失”
- 正确做法：先解析所有线路入口，再逐个进入各 `?origin=...` 页面分别提取选集，最后按真实线路构造 `vod_play_sources`。

## 17. 播放链要返回“最终可播地址”，不是中转第一跳
- 对一些页面型站点，详情页里提取到的 `/api/m3u8?...` 可能只是第一跳，不是最终可播地址。
- 例如 `dyrsok.com` 的实际链路是：
  1. 页面内 `/api/m3u8?origin=...&url=...`
  2. 302 到 `box.dyrs.com.de/api/super?id=...`
  3. 主清单里再给出 `/api/m3u8?id=...&raw=1`
  4. `raw=1` 子清单才更接近最终可播 m3u8
- 经验：`play()` 里不要满足于“拿到第一跳就返回”，应继续探测到更稳定、更终态的清单地址。

## 18. URL 放进请求头前必须先编码，尤其是中文参数
- 如果 `playId.page` 里包含中文查询参数（如 `?origin=超级线路`），直接把原始 URL 放进请求头 `Referer`，Node/宿主可能报：
  - `Invalid character in header content ["Referer"]`
- 经验：任何会写进 header 的 URL，先做 `encodeURI(...)` 再使用；否则排查时会误以为是站点接口失效，实际是 header 非 ASCII 崩了。

## 19. SDK 播放记录要异步写，并把图片一起带上
- 使用 `OmniBox.addPlayHistory()` 时，默认不要阻塞主播放链；更稳妥的做法是：
  - 主链先返回播放地址
  - 后台异步 `getVideoMediaInfo()` + `addPlayHistory()`
- 如果希望“播放记录”卡片显示正确封面，不能只写 `title/playUrl`，还要把：
  - `pic`
  - 更准确的 `title`
  - `episodeName`
  一起传入。
- 否则用户侧会看到：记录写进去了，但封面是灰底空图，标题也不够准确。

## 20. 仓库 openclaw 分支是正式真源，工作区副本只是调试镜像
- 当一个脚本同时存在：
  - 仓库正式文件（如 `OmniBox-Spider/影视/采集/xxx.js`）
  - 工作区调试副本（如 `workspace/xxx.omnibox.js`）
- 一旦已经决定“后续以 openclaw 分支继续开发”，就必须明确：
  - `openclaw` 仓库文件 = 最新正式真源
  - 工作区副本 = 临时镜像 / 调试稿
- 否则很容易出现：
  - 先在工作区改了一轮
  - 又在仓库里改了一轮
  - 两边逻辑逐渐分叉
  - 最后连自己都分不清哪份才该提交 PR
- 经验：如果要保留工作区镜像，也应始终从仓库正式文件反向同步出去，而不是反过来用调试稿覆盖正式文件。

## 21. 磁力详情响应优先贴近传统 `vod_play_url` 思路，不要过度包装
- 这次木卡库 / 不太灵磁力调试里，一个关键教训是：用户给的参考爬虫（`粉妹自用磁力版.磁力 种子 电驴.php`、`四合一磁力.php`、`磁力.py`）真正值得对齐的是**详情接口磁力响应格式**，不是先入为主地改播放逻辑。
- 对磁力 / 电驴 / 种子类详情分集，优先保持：
  1. `episodes[].name` 用短标题（如 `第05集` / `第01-04集`）
  2. `episodes[].playId` 尽量直接放 magnet / ed2k / torrent 链接本身，或极轻量 payload
  3. 不要一上来就在 `playId` 里塞大段 JSON 元数据
- 原因：某些 OmniBox / TVBox 前端对详情选集按钮渲染很脆弱；`playId` 过重、字段过花时，可能出现：
  - 按钮空白
  - 详情能显示但点不动
  - 播放阶段取值异常
- 如果用户明确给了“可用参考爬虫”，先对齐参考爬虫的**详情分集表达方式**，再决定要不要在 `play()` 里额外增强。

## 22. 新建脚本落仓时，`@downloadURL` 和最终仓库路径必须一起收尾确认
- 新建 OmniBox-Spider 脚本时，不能只顾着功能通了就发 PR；落仓前至少再检查一轮：
  1. 最终目录是否正确（如 `影视/磁力`）
  2. 最终文件名是否符合用户要求（例如不带 `.omnibox`）
  3. 头注释是否已补 `@downloadURL`
  4. `@downloadURL` 是否指向 **main 分支最终文件路径**，而不是工作区调试名或旧路径
- 这一步应视为新建源交付清单的一部分，不要等用户提醒后再补。

## 23. 解析源配置优先做成“全局环境变量 + 默认补足 + 按地址去重”
- 如果多个解析型脚本都可能复用同一批解析接口，优先抽成全局环境变量（如 `PARSE_APIS`），不要每个脚本都单独造一套 `MOVIE360_PARSE_APIS`、`XXX_PARSE_APIS`。
- 更稳妥的合并策略是：
  1. 先读环境变量里的解析源
  2. 再补默认内置解析源
  3. 按“解析地址 URL”去重
  4. 若环境变量与默认项重复，优先保留环境变量项（包括其自定义名称）
- 这样既能保留默认可用性，又能让用户在全局层覆盖优先级与线路名称。

## 24. 解析接口返回 HTML 时，不要直接判失败；先嗅探，再回退原生地址交给播放器兜底
- 解析型接口不一定都返回 JSON；很多 `...?url=` / `...?jx=` 接口实际返回的是 HTML 播放页。
- 更稳的处理顺序应是：
  1. 若返回 JSON，且状态成功且有 `url`，按 JSON 结果处理
  2. 若不是 JSON，则对“解析页地址本身”调用 `sniffVideo`
  3. 若嗅探无结果，或 JSON 缺 `url` / 状态失败，则回退原生目标地址，并设置为交给播放器继续解析的模式（如 `parse=1`）
- 这样能避免日志里大量出现 `Unexpected token '<'` 后直接把整条线路判死，同时保留前端/播放器自己的兜底能力。

## 25. 吃瓜/图文站的详情必须返回 `{ list: [...] }`，扁平对象宿主不认
- 症状：本地数据解析全通（列表/详情字段都对），但宿主里"没有详情页、不能播放"。
- 根因：图文/吃瓜站（如 51吃瓜/黑料网/17吃瓜）的 `detail()` 返回的是 `{ list: [ { vod_id, vod_name, vod_play_sources } ] }`，
  而如果按普通影视采集源返回扁平 `{ vod_id, vod_play_sources }`，宿主解析不出详情项，点播链路也走不到。
- 交付这类源时，detail 一律按 list 包裹返回；play 返回 `urls/flag/header/parse` 四件套，header 带 User-Agent/Referer/Origin。

## 26. 带 auth 签名的封面图在 OK影视 显示标题首字：走稳定图床 + AES 解密内联，而不是直抓原 URL
- 症状：OK影视 封面显示"标题第一个字"占位图，UZN 显示正常。
- 判别：OK影视 对带 `?auth=`/查询串的图片 URL 处理有缺陷（URL 解析失败→用标题首字生成占位图）。
- 两级坑：
  1. 直接把原图 URL 交给宿主 → OK影视 不认查询串。
  2. 脚本抓原图转 data URI → 若脚本运行 IP 被图床 CDN（Cloudflare）挡（HTTP 200 但 content-length:0），抓图失败回退原 URL，等于没修。
- 正解（同源图床三类 URL 的选用）：以 91探花/51吃瓜/黑料网 的 `*.qnlycc.cn` / `expose.eisees.com` 体系为例：
  - `expose.eisees.com/...?auth=短期签名`：给前端用的，OK影视 不认、脚本 IP 可能取不到空图。
  - **`new2.qnlycc.cn/<同路径>.webp`：无签名稳定图源，但 AES-128-CBC 加密**（key/iv 与 51吃瓜/黑料网同源：`f5d965df75336270` / `97b60394abc2fbe1`，可用环境变量覆盖）。
  - `pic.qnlycc.cn/...`：gif 图，同样 AES 加密。
  - 路径映射：`expose.eisees.com/upload_01/x.jpeg?auth=...` → `new2.qnlycc.cn/upload_01/x.jpeg.webp`；详情图 `expose.../upload/xiao/x.png?auth=...` → `new2.qnlycc.cn/upload/xiao/x.png.webp`（取 expose 域名之后的完整 path + `.webp`，不要限制只匹配 `/upload_01/`）。
- 标准处理链路（封装 `resolveCover`，限并发 4 + Map 缓存）：
  1. `exposeToNew2(url)`：expose URL 转 new2 稳定图（去 auth 查询串、加 `.webp`）。
  2. axios 抓 new2 图（responseType arraybuffer，带站点 Referer）。
  3. `decryptCoverBytes`：先 sniff 明文（JPEG/PNG/GIF/WebP）；若非明文则 AES-128-CBC 解密后再次 sniff（解密结果常是 RIFF/WebP）。
  4. 成功则 `data:${mime};base64,${body.toString('base64')}` 内联；失败回退原 URL（不阻塞主链路）。
- 验证要点：必须**用真实图床图片**跑一遍，确认能抓到非空字节、AES 解密出正确 magic（RIFF/JPEG）、转出 `data:image/...`；只测"抓不到图时回退原 URL"是假通过。
- 相关变量：`TANHUA_COVER_INLINE`（默认开）、`TANHUA_COVER_KEY/IV/HOST` 可覆盖。

## 27. 逆向 SPA 数据接口的标准流程（17吃瓜/91探花 实战）
- 站点是"停放页/Loading 页"时，不要急着判定无数据；按链路跟到底：
  1. Loading 页的 `/js/common.js` → 动态加载 `/js/index.js`（带随机参数）。
  2. `index.js` 常是 packed/eval 混淆：用 `vm.runInNewContext(code,{ eval:s=>unpacked=s })` 拦截 eval 直接拿解包后源码。
  3. 源码里会暴露真实域名数组、fallback、图片探测逻辑（如 `yes.png` onload 才跳转）。
  4. 真正的 SPA（Vite）再抓 `/assets/index-*.js`，从中找 API base（如 `/wp-json/wp/v2`）、API 域名数组、签名函数。
- 自定义签名常见形态：`session_id = base64(XOR("秒|HTTP方法|路径", 循环密钥))`（秘钥常量直接在 JS 里，如 `TESTLBSA`）。用 Node Buffer 逐字节 XOR+base64 即可复现，无需 crypto-js。
- 找具体端点：主 JS 只需确认 export 映射（如 `aP=GET封装, aQ=base路径, aR=POST封装`），各业务端点在异步 chunk（如 `pages-*.js`）里，用 `grep concat(base,"/xxx")` 提取。
- WordPress REST 变形站点端点不一定是标准 `posts`，常见自定义：`metaList`(分类)、`postList`(列表/搜索)、`postSingle?id=`(详情)、`optionsSetting`(无鉴权探活，先测它确认域名可用)。

## 28. GitHub 推送隧道：gh-proxy.com 偶发 commit_refs_rules 拒绝，改用 js.* 加速地址
- 本会话仓库 `f1161291/OmniBox-Spider` 的直接 GitHub 地址不稳定（GnuTLS/HTTP2/443 连接问题），推送需走加速隧道。
- 旧隧道 `https://gh-proxy.com/https://github.com/...` 可用，但偶发返回 `fatal error in commit_refs_rules` 拒绝推送；重试有时能成功，不稳定。
- 用户提供的加速地址（2026-11-26 实测 4 个全部可用，读 `ls-remote` 与写 `push` 都正常）：
  - `https://js.xiray.cc.cd`   ← 首选，实测第一个即推送成功
  - `https://js.crash.cc.cd`
  - `https://js.fizz.de5.net`
  - `https://js.xiray.de5.net`
- 推送格式（与 gh-proxy 一致，域名 + 原始 GitHub URL）：
  ```
  git remote set-url origin "https://js.xiray.cc.cd/https://github.com/f1161291/OmniBox-Spider.git"
  git push origin main
  git remote set-url origin "https://github.com/f1161291/OmniBox-Spider.git"   # 还原
  ```
- 流程：默认用 `js.xiray.cc.cd`；失败再依次试其余 3 个；gh-proxy 降为最后兜底。
- 注意：推送前确认 `git status` 干净，避免把测试提交留在远端；若做了测试提交需 `git reset --hard HEAD~1` + `git push --force` 撤销。

## 29. 纯前端 SPA 站：接口域名与展示域名完全分离，且「菜单里一半是广告位」（91西瓜 91xg.tv 实战）

91xg.tv 这类站是**同一套 CMS 模板批量开站**的产物（本站落到 www.xigua662.com），特征非常稳定：

- 首页 HTML 只有骨架（`<div id="homeWrap"></div>` + `getHomeV()`），数据全靠 `xhr.open("POST", ...)`。
- **数据接口在完全不同的域名上**：展示站是 `www.xigua662.com`，真实网关是 `https://xmjk.kphm88.com/forward`。不要试图从展示站抓 HTML，直接看 JS 里的 `xhr.open`。
- 用 `grep -o 'command:"[A-Z_]*"'` 一次性列出全部 command，比逐个读函数快得多。本站只有 3 个：`WEB_GET_ALL` / `WEB_GET_INFO` / `WEB_GET_INFO_DETAIL`。
- **一定要抓 `getDataInit`**：它返回 `menu0ListMap`（真实分类树）和 `macVodLinkMap`（播放线路服务器表）。详情接口给的 `vod_url` 只是相对路径 `/video/m3u8/xxx/playlist.m3u8`，必须拼 `macVodLinkMap[vod_server_id].LINK_N` 才是完整地址；封面同理拼 `PIC_LINK_1 + vod_pic`。漏掉这一步会得到一堆 404。
- **分类菜单要过滤**：`menu0ListMap` 里前 5 组是真实内容（传媒/视频/电影/图片/小说），其余 20 组 href 全指向 `123adpda.com/*.html` 博彩广告位。判据：`href` 以 `http` 开头 或 `type_jumpurl` 非空 → 剔除。
- **`typeMid` 决定详情结构**：`typeMid=1` 是视频（`vod_url` 是 m3u8 路径），`typeMid=2` 是图文（`art_url` 是 HTML 片段，含 `<img>` 是图片集、不含是小说正文）。**但本仓成人向采集源默认只做视频**——用户明确要求不收图片/小说分类，所以 `mapItem` 里遇到 `art_name != null || href === "imageShow.html"` 直接 `return null` 过滤掉，`typeMid` 固定 1。若确实要收图文，务必先判 `<img>`，否则会把 `<img onclick="if(this.width>=1024) window.open(...)">` 的 JS 片段当成播放地址（本站实测踩过）。
- 列表里 `art_pic` 可能是 `[db:图片]` 这种数据库占位串，不是 URL，必须显式判空，否则宿主渲染破图。
- 搜索复用 `WEB_GET_INFO`：`typeId=0, typeMid=1, content=关键词, type=1`，不需要单独接口。
- 分页用 `data.pageAllNumber` 作 `pagecount`（实测 typeId=6 有 148 页），比「本页满即 page+1」准。

## 30. AES-128 HLS 落地前先验三件套的 CORS，别急着写代理

判断「要不要自建分段代理」只需一次 `curl -I -H 'Origin: ...'`：

- `playlist.m3u8` → `access-control-allow-origin: *`
- `encrypt.key` → `Access-Control-Allow-Origin: *`（这个最容易挂，很多站 key 不给 CORS）
- `encrypt0000.ts` → `access-control-allow-origin: *`

三者都带 `*` 就直接 `parse: 0` 返回 m3u8，浏览器端原生 HLS 自行取 key 解密，零代理零 CPU。91西瓜三者全开（key 16 字节、ts `video/mp2t`），PPnix 那种 key 无 CORS 的才需要同源代理。

## 31. 播放响应 "json: cannot unmarshal string into Go value of type map[string]interface {}" 与自动下一集偶发失败
- 宿主 Go 端解析 play 响应时要求顶层是 JSON 对象（map[string]interface{}）。报这个错说明 stdout 上多出了一行字符串（异常字符串 / 日志字符串），被当成播放响应。
- 排查顺序：①脚本里所有 console.log/process.stdout.write/OmniBox.log —— 必须全走 stderr（红果短剧已用 `function log(){process.stderr.write(...)}`）；②play() 是否有 try 外的取值/throw（如 `const flag = bodyOf(params)?.flag` 在 try 外），异常会逃逸到 runner 变成 stdout 字符串；③runner 是否把 reject 结果序列化成字符串。
- 稳妥修复：导出层用 `playSafe()` 包一层——`try { const r = await play(...); if (r && typeof r==='object' && !Array.isArray(r) && Array.isArray(r.urls)) return r; throw ... } catch { return {urls:[],flag,header:{},parse:0} }`，`module.exports` 导出 `play: playSafe`。同时把 play 入口所有取值移进 try。这样任何逃逸异常都不会变成 stdout 字符串。
- 验证：vm 加载脚本，hook process.stdout.write/console.log 收集所有顶层输出，连续调用 play 30 次（含有毒 getter、undefined、null、字符串参数），断言每次返回对象、urls 是数组、stdout 输出为 0。
- 注意：空 `urls: []` 是合法 JSON 对象，不会触发这个错；不要往 urls 里塞空 URL 占位，那会让播放器异常。

## 32. 采集站换域且前台模板全换（旧解析器全废）时，别打补丁，直接按新模板重写五方法
修罗影视旧域 xlys02.com SSL 失效，新域 www.xlysw.ggff.net 从 Bootstrap（`.row-cards .card-link` + `/{id}.htm` + AES `/lines` 接口）换成 MacCMS **myui** 模板。这种「域名+模板一起换」的场景，旧解析器（选择器/URL 形态/播放协议）没有任何一处能复用，逐个打补丁只会留一堆死代码，正确做法是摸清新站五种页面结构后整体重写。
- 新 myui 模板识别特征：卡片 `.myui-vodlist__box`（封面在 `<a style="background:url(...)">` 而非 img）；详情 `#playlist1 .myui-content__list li a`；分页 `.myui-page` 文本「1/835」；详情路径 `/detail/?{id}.html`、播放 `/video/?{id}-{from}-{part}.html`、分类 `/list/?{typeId}-{page}.html`（第 1 页无 -N 后缀，第 N 页 `-N`）。
- 播放明文化：新站播放页内 `<script>var now="https://.../index.m3u8";...>`，master 里 `#EXT-X-STREAM-INF` 后跟相对子流 `2000k/hls/index.m3u8`，需 resolve 成绝对 URL 再 `parse:0`（子流 VOD 无 AES）。旧站的 AES pid+/lines 整套 CryptoJS 逻辑可删干净（连带 @dependencies 里的 crypto-js）。
- 封面坑：myui 列表封面在 style `background:url()`，详情封面在 `img[data-original]`（src 是 load.png 占位），别只取 img src。
- 分页验证：置顶推荐会让前若干条 ID 在多页重复，判断分页是否生效要看**整页内容 hash 或后段 ID**，不能只看第一条——实测 `/list/?1-2.html` 与 `/list/?1.html` 前 5 条相同但 hash/后段不同，分页其实是好的。
- 搜索模板同样换血：新站 `search.php` + POST `scheckAC=check` + 验证码图 `/include/vdimgck.php`（需带 PHPSESSID），旧 `/search/{kw}?code=X` GET 全废；本机无 OCR 时保留环境变量 OCR + ymck 聚合兜底即可，筛选路由 `search.php?searchtype=5&tid=1` 也需验证码，category 不必接筛选。
- filters 的 key 要跟着分类 ID 改（新站 `1`/`2` 而非旧 `movie`/`tv`），否则前端筛选按钮对不上类型。

## 33. 站点域名没变但 SNI 被 RST：axios 自定义 httpsAgent 覆盖 SNI，且必须处理反代 URL 与封面域

现象：域名 DNS 正常、TCP 443 通，但所有 HTTPS 请求 `curl exit 35 / Recv failure: Connection reset by peer`，HTTP000。宿主 `OmniBox.request` 无法设置 SNI/证书校验，换域名/加 Host 头都无效。

判定是否 SNI 封锁（决定性实验，openssl 直连源站 IP）：
- `openssl s_client -connect <IP>:443 -servername 真域名` → `SSL handshake has read 0 bytes`（被 RST）。
- 同 IP 换 `-servername example.com` 或 `-noservername` → 握手成功，看证书 `subject/CN`（常见 CloudFlare Origin CA）。
- 结论：针对该 SNI 的封锁，不是站点下线。乌云影视 wooyun.tv→52.221.32.86 就是这种（证书 SAN 是 `api.oztui.com`，非 wooyun.tv）。

修复三件事（缺一不可，光换请求层照样播不了/没封面）：
1. **请求层换 axios + 自定义 agent**：`const agent = new https.Agent({ rejectUnauthorized:false, servername:"example.com" }); axios.get(url,{httpsAgent:agent,...})`。保留原域名做 DNS 解析（不写死 IP，避免 IP 变更失效），只用 agent.servername 覆盖 SNI；servername 填任意非封锁域名即可（example.com/api.oztui.com/cloudflare.com 实测都通）；证书不匹配必须 `rejectUnauthorized:false`。仓库先例：短剧/河马短剧.js、网盘/木偶.js。@dependencies 补 axios。
2. **play 返回 URL 去反代前缀**：API 返回的 playUrl 常是 `https://wooyun.tv/gen_domestic/<真实CDN>/index.m3u8` 反代路径——宿主播放器无法覆盖 SNI，走 wooyun.tv 必被 RST。用 `url.match(/^https?:\/\/[^/]+\/(gen_[a-z0-9_]+\/)(https?:\/\/.+)$/i)` 剥掉前缀返回真实 CDN 直链（裸请求实测 HTTP200）。否则脚本自己能拿到、用户却播不了。
3. **封面避开被封锁的子域**：API 常给两套封面字段（`posterUrlS3`=static.wooyun.tv 被封 / `posterUrl`=真实图床 ynztctv.com、img.dytt-tupian.com 可用）。pickPoster 优先级要真实图床在前、显式跳过 `wooyun.tv` 域，否则封面全灭。先统计字段覆盖率（实测 54/54 都有真实 posterUrl）再定。

验证：vm 加载 + 假 SNI agent 打真实网络跑五方法，断言 stdout 污染 0、error 日志 0；另外单独用 curl 裸请求（不带任何 SNI 绕过）测 play 真实 CDN 直链与封面真实图床是否 HTTP200——因为宿主浏览器/播放器没有 agent 兜底，这一步才是用户实际体验。

**宿主落地修正（重要）**：axios 的 `httpsAgent.servername` 在**本地 Node vm 实测能通，但宿主 adapter 不一定生效**——用户反馈「主页加载不出来」即此（乌云影视 v1.1.5）。宿主环境里 axios 可能用自定义 adapter 完全忽略 `agent.servername`，SNI 仍发真域被 RST。稳妥做法：**直接用 Node 原生 `https.request`** 自己掌控 agent，不依赖 axios adapter：`https.request({hostname,port,path,method,agent:new https.Agent({rejectUnauthorized:false,servername:"example.com"}),headers}, cb)`，用 `new URL(url)` 拆 hostname/path，收集响应体，setTimeout destroy。乌云影视 v1.1.6 改成这个后宿主正常。结论：SNI 绕过场景优先原生 https.request，别押宝 axios agent 在宿主生效。

## 34. 网盘资源导航站（aipan.win）适配：列表/搜索走 JSON API，详情走 raw SSR HTML，播放照搬 4K指南 模板

站点是 Next.js App Router 网盘索引站，**本身不播放**，只索引夸克/百度/光鸭/迅雷分享链接。适配要点：

1. **列表和搜索优先找客户端 API，别解析 RSC flight**：搜索页 `/search?q=` 是 CSR（`BAILOUT_TO_CLIENT_SIDE_RENDERING`，raw HTML 无卡片），从搜索页专属 JS chunk 里挖到 `fetch('/api/movies/search?q=')`。列表 API `/api/movies/list?page=N&pageSize=30`，实测 `sort=rating/genre=动画/region=华语/res=quark/imdbMin=8` 筛选参数全部真实生效，`total` 真实（4067/336/1001…）。找法：对比首页与搜索页的 `<script src>`，搜索页独有 chunk 里就有 fetch 端点。
2. **详情用 raw SSR HTML + cheerio，不用 flight**：`/movie/{id}` 的资源行 `.v2d-rrow a[data-pan-kind]` 直接含真实网盘链接；封面 `meta[og:image]`、标题 `meta[og:title]`（去掉" - 爱盼"）、简介 `meta[name=description]`。卡片 `.v2-cd`（封面在 img src，不是 background）。curl 必须加 `--compressed`（站点返回 zstd/gzip）。
3. **网盘展开/播放直接照搬 影视/网盘/4K指南.js（784 行精简模板）**：detail 用 `getDriveInfoByShareURL` → `getDriveFileList(shareURL,"0")` + `getAllVideoFiles` 递归 → episodes（playId=`shareURL|fid|base64({sid,t,p,e})`）+ `processScraping`/`getScrapeMetadata`；play 用 `getDriveVideoPlayInfo(shareURL,fileId,routeType)` + 弹幕/观看记录。`page|||`/`share|||` 前缀走 parse:1 兜底。这样宿主侧网盘 SDK 链路完全复用，零风险。
4. filters 用官网筛选表单的真实值（res/genre/year/region/sort），`category()` 把 type_id 当 query string 解析后与 filters 合并传给 list API。

**SDK 返回结构坑（爱盼网盘 v1.0.2）**：`OmniBox.getDriveVideoPlayInfo` 的 `url` 字段在文档里是 **string**，但很多脚本按 `Array.isArray(playInfo.url)` 处理——宿主实际返回 string 时 `urls=[]`，宿主报「未获取到播放地址」。稳妥写法同时兼容三种：`playInfo.url` 为 string / `playInfo.url` 为 `{name,url}[]` / `playInfo.urls` 数组。参考 影视/网盘/影搜.js:360 与 剧迷115.js:993。

**「已拿到直链却报未获取到播放地址」真凶 = 可选 API 无能力检测（爱盼 v1.0.3，重要）**：v1.0.2 曾以为根因是 url 类型 + parse:1 fallback，用户实测**仍报错**。用户日志给出决定性证据：`[爱盼][play] SDK返回 url类型=object 数组=true`（说明 `getDriveVideoPlayInfo` 已成功返回直链！）紧接着 `[ERROR] OmniBox.addPlayHistory is not a function`。根因是 play 在拿到直链后调用 `OmniBox.addPlayHistory(...)`，**宿主没有这个 API，同步抛 TypeError 冒泡到外层 catch → 返回空 urls → 宿主报「未获取到播放地址」**。排查口诀：宿主报「未获取到播放地址」时，先看日志里 SDK 是否已返回 url——若 url 已到手却报空，必是拿到直链之后的代码（观看记录/弹幕/日志）抛异常。修复：
1. **所有可选宿主 API 必须能力检测**：`if (typeof OmniBox.addPlayHistory === "function") {...}`，并用 `Promise.resolve(fn(...)).then().catch()` 包住，整个块再套 try/catch，绝不让增强功能的异常冒泡到 play 主流程。getDanmakuByFileName/getScrapeMetadata 同理（已用 allSettled）。
2. **parse:1 兜底对多数宿主无效**：skill 规则明说 parse=1 仅 ok影视 app 有效，其他客户端通常忽略。用户实测 v1.0.2 的 parse:1 fallback 照样报错。fallback 统一 **parse:0**（对齐人人电影.py）：`{urls:[{name:'打开网盘',url:shareURL}],parse:0}`。
3. **playId 对齐人人电影.py 的 JSON 格式**：`{kind:"drive-file",shareURL,fid,name,routeType,...}`（JSON.stringify），`routeType` 在 detail 阶段按线路编码进去（多线路 `${displayName}-${routeType}`），play 用 `parsePlayId()` 解析、`routeType = meta.routeType || resolveRouteType(flag)`；兼容旧 pipe+base64 与 share|||/page|||。人人电影.py detail:811-845 / play:885-951 是权威参考。
4. 注意 `DRIVE_TYPE_CONFIG`/`SOURCE_NAMES_CONFIG` 是 `splitConfigList()` 返回的**数组**，判断用 `.includes()`，别用 `.split(";")`（曾报 `DRIVE_TYPE_CONFIG.split is not a function`）。
验证：vm 注入「宿主无 addPlayHistory」场景必须仍拿到直链——这是决定性回归测试（/tmp/test_aipan_v103.js）。

## 35. 「自动选线」= 直链优先 + 实测延时，且必须给探测设整体预算与宽限期

采集站一集常有 10+ 条线路，画质/速度差异极大，用户想要「打开就自动挑最优」。两个易错点：

**不要用「按序容灾」冒充「自动选线」**。movie360.js 的「智能线路」是 `|||` 串行试，第一个成功即返回——它省时间但挑的是「最先成功」而非「最好」，慢线路排前面就吃亏。真正的自动选线必须**并发探测 + 打分排序**。

**探测必须有整体预算，且攒够就收尾**，否则首帧被最慢线路拖死（实测 4 并发 × 2s 超时，全量探测要 4s+，用户体感就是「点了半天不出画面」）：

```js
// 攒够 PICK_MIN_HITS 条直链 → 立刻返回
// 首个直链出现后再等 PICK_GRACE 毫秒 → 收尾（给并发中快完成的留机会）
// 到 PICK_BUDGET 硬截止 → 用已有结果排序
const check = () => {
  const hits = results.filter(r => r && r.ok && Number(r.parse) === 0 && r.url).length;
  if (hits >= PICK_MIN_HITS) return finish();
  if (firstHitAt && Date.now() - firstHitAt >= PICK_GRACE) return finish();
  if (Date.now() >= deadline) return finish();
  if (results.length >= candidates.length) return finish();
  pollTimer = setTimeout(check, 60);
};
await Promise.race([donePromise, Promise.all(workers).then(() => finish())]);
```
配套 `withDeadline(promise, ms, fallback)` 单请求兜底，避免一个卡死请求拖住整个 worker。

**打分口径**（实测可用）：
- m3u8 成功且首个 ts 分片可下：`10000 - min(ms, 8000) + 1200`
- m3u8 manifest 可下但分片失败：`200`（几乎等于不可用）
- mp4/mkv 直链 Range 头部可下：`9000 - min(ms, 8000)`
- 页面型兜底（只能 parse:1 交播放器嗅探）：`900` / `50`
- 排序键：`parse=0 优先` → `score 降序` → `routeOrder` → `sid`（后两者保证同分时结果稳定可复现）

**返回结构**：`url`/`flag` 给最优，`urls` 给全部可用备选（已排序），这样最优线路临时挂掉时播放器还能手动切。注意 `parse` 要按最终 URL 是否直链媒体重新判定（`isDirectMedia(finalUrl) ? 0 : probe.parse`），不能沿用页面型候选的 1。

**缓存按候选粒度**（`cacheKey("pick", url|from)`），不要按整集缓存：同一集换集号时 URL 变，按 URL 缓存能跨集复用同一线路的测速结果。实测首次 1.7s、重复播放 0.5s（全命中缓存）。失败结果缓存要短（60s），否则一次网络抖动会把线路长期判死。

**开关与调参**：`AUTO_PICK` 默认开、线路数/并发/超时/预算/宽限/命中阈值全部走 env，单线路时不必探测（`sources.length > 1` 才加）。用户明确说「删除自动选线」时，连带删掉所有探测常量和死代码，别留半套。

## 36. Next.js App Router 站点的加密 API 逆向：先扒 chunk 里的 clientConfig，再自己发请求

实战样本：`fktv.me`（FKTV / 凡客TV），2026-11 站点整体改版，旧脚本的 HTML 解析（`let movieId` / `var links` / `.meta-wrap`）全部失效，页面里搜不到任何数据，只剩 RSC flight。

### 判定信号
- 页面无 `__NEXT_DATA__`，HTML 里出现 `self.__next_f.push(...)` 大段转义字符串 → App Router flight。
- 接口响应是密文（`Content-Type: application/octet-stream`，body 不是 JSON 也不是 HTML）。
- 站点静态资源里能搜到 `apiBaseUrl` / `apiKey` / `clientConfig` 字样。

### 逆向路径（按序执行，不要跳）
1. 抓首页 raw HTML，提取所有 `/_next/static/chunks/*.js` 地址，批量下载。
2. `grep -l 'apiBaseUrl\|apiKey\|encrypt\|CryptoJS' chunks/*.js` 定位 API 客户端模块。
3. 该模块里通常硬编码 `{apiBaseUrl:"/ysapi", apiKey:"<16位>"}`，并且同时包含 routes manifest（真实前端路由表）与 URL 拼装函数（筛选/分页段的固定顺序）。
4. 请求体是 `AES-128-ECB(PKCS7).encrypt(JSON.stringify(payload), apiKey)` 的 base64；响应同理，先看首字符是不是 `{`/`[`，不是就解密。
5. payload 里的设备标识往往有服务端校验（字符集 + 长度）。字符集从 chunk 里那段 `B(len)` 随机函数原样抄，长度照抄；随便凑一串 hex 会返回 `errorCode 2001 设备信息错误`。

### Node 侧落地
```js
const crypto = require("crypto");
function aesEncrypt(text, key) {
    const c = crypto.createCipheriv("aes-128-ecb", Buffer.from(key, "utf8"), null);
    return Buffer.concat([c.update(String(text), "utf8"), c.final()]).toString("base64");
}
```
`iv` 传 `null` 即可，Node 会自动做 PKCS7 填充；不要引 crypto-js，仓库里没必要为这一个算法加依赖。

### 请求层必须用原生 https，不要用宿主 `OmniBox.request`
这类接口要求精确的自定义头（`version` / `deviceType` / `time` / `shareCode` / `channel` / `ip`）和 `application/octet-stream` 的二进制语义。宿主 `OmniBox.request` 对自定义头的透传不保证（同 SNI 那次教训一样），稳妥做法是：
- 写一个 `rawRequest(url, {method, headers, body, timeout})` 用 `https.request` 自己发；
- `fetchJson` 里先走 `rawRequest`，catch 后再回退 `OmniBox.request`（双通道，宿主环境异常也能跑）。
- 验证方式：vm 里把 `OmniBox.request` 改成 `throw new Error('不可用')`，五方法仍然全通 → 证明原生通道独立可用。

### 播放地址的取值顺序
1. 优先 `playback_v2.video_lines[].h264.url`（`/m3c`、`/m3v` 等签名路径），拼站点前缀即为可直接播的 m3u8；签名带 `time/rand/sign/uid` 且约 3 小时过期 → **play 不能缓存**。
2. `m3u8_url_source` 是 CDN 裸路径，**缺签名参数直接 403**，不能当兜底。
3. `play_links[].m3u8_url` 是同源另一套入口，可作兜底。
4. 落地前必须实测 m3u8 / key / ts 三件套的 CORS 与状态码；本例 `access-control-allow-origin: *` 全开、AES-128 客户端可解 → `parse=0` 直返，不需要写代理。注意测 CORS 时要带 `Origin` 头，否则 CloudFront 不返回该响应头，会误判成「没开 CORS」。

### 换集方式
这类站常没有独立 play 接口（`movie/play`、`movie/playInfo` 全返回「接口未实现」）。正确做法是**同一个详情接口带分集 id 再请求一次**：`movie/detail {id, link_id}` 就返回该集的 `playback_v2`。所以 `detail()` 一次性给全部集，`playId` 只编码 `movieId + linkId + line`，`play()` 再请求一次即可。

### 封面坑
详情/列表里同时有 `img_x`（`.bnc`，加密格式，`Content-Type: application/octet-stream`，magic `f3 b4 5f db`，浏览器渲染不出来）和 `img_x_source`（正常 `.png`/`.jpg`）。**必须优先取 `*_source`**，并对 `.bnc` 后缀做显式排除，否则整站封面全白。

### 搜索与分类共用一个接口时的参数陷阱
本例 `movie/search` 同时承担分类列表、筛选、关键词搜索。关键词搜索时**不能带 `position`**（带上直接 0 条）；而分类列表必须带 `position`。`cat_id` 与 `position` 同时传不冲突。这类「一个接口多种语义」的情况，写 `category()` / `search()` 时要把参数集分开构造，不要图省事复用同一个 body 拼装函数。

### 筛选值以官网 filter 页为准
官网分类页 `/channel/{position}` 只有板块标题 + 「更多」链接，真正的筛选面板在 `/channel/filter/position/{position}`。年份、语言、排序的可选值要从这个页面抓 `href` 与锚文本配对，不要自己猜（本例语言是 `language/1..8` 数字编码，直接传中文也能命中，但数字更稳）。

## 37. 「官网有 4K、脚本没有」= 画质不在采集接口里，而在站点的解析链路上

实战样本：`tv.lxyy.club`（洛雪TV），用户反馈「为什么没有 4K 线路？官网是有的」。

### 先分清两种「线路」
- **采集线路**：`/api/proxy.php?action=detail` 返回的 `episodes[].url` 是**平台播放页**（腾讯/爱奇艺/B站/优酷的网页）。清晰度由平台决定，采集站不参与，所以这类线路永远拿不到 4K。
- **解析线路**：官网右侧「解析线路」面板（洛雪4K / 蓝光 / 臻享 / 789 / 麒麟 / 蝉窨）。作用是把平台播放页交给第三方解析接口，换回带签名的 4K/HDR 直链。**4K 只存在这条链路上。**

旧脚本只有采集线路 + `sniffVideo` + 跨源 m3u8 兜底，嗅探出来的是平台自身给的清晰度（多为 720p/1080p），所以用户体感「没有 4K」。

### 四段链路（缺一段都拿不到直链）
```
1) POST /api/playback-session.php                    → { csrf } + set-cookie: sg_playback_access
2) GET  /api/proxy.php?action=detail&id=&source=      + X-CSRF-Token + Cookie  → episodes[].playback_grant
3) GET  /json-player.php?route=&url=&source=&grant=   + Cookie                  → HTML 里的 data-authorization
4) POST /api/json-parse.php {route,url,source,authorization} + Cookie           → { success, format, url }
```
关键点：
- **第 2 步不带 csrf+cookie 时 detail 正常返回，但 `playback_grant` 字段直接缺失**——不会报错，最容易误判成「站点没这个功能」。所以要先对比带/不带 cookie 的两次响应字段。
- 第 3 步无 cookie 时 `data-authorization` 为空，HTML 里 `data-authorization-error` 会写「请从本站影片播放页打开」。
- 第 4 步无 cookie 时 403 `缺少播放授权，请重新打开本站播放页`。

### 授权复用语义（决定要不要缓存、能不能重试）
- `csrf + cookie` 会话：约 24 小时，可进程内复用（20 分钟内存续期足够）。
- `playback_grant`：绑定「集」，同一会话内重复取结果稳定，**可复用**。
- `data-authorization`：**单次**。二次提交同一 authorization 返回 `播放授权已使用，请重新解析`。所以每次 play 都要重新走第 3 步，不能缓存 authorization。

### format 三种取值的真实含义（必须实测，不能只看字段名）
| format | 实测表现 | 处置 |
|---|---|---|
| `hls` | `200 application/vnd.apple.mpegURL`，`#EXTM3U`，CORS `*` | 直接 `parse=0` |
| `dash` | `200 application/octet-stream`，body 是 `<MPD ...>`（`.mpd`） | 直接 `parse=0`，但**`isDirectMedia` 必须加 `.mpd` 后缀**，否则会被当 HTML 页丢掉 |
| `native` | 302 跳转后 `402 Payment required / DEPLOYMENT_DISABLED` | **跳过**，当直链返回只会让播放器报错 |

### 线路 × 平台矩阵必须实测再决定「给谁生成线路」
本例（`official_musbpyqz` = 洛雪4K，官网 `player_codes=[qq,bilibili,rrmj,hmdj]`）：

| 平台 | 洛雪4K | 说明 |
|---|---|---|
| qq（腾讯） | hls 4K MAX ✅ | |
| bilibili | dash 4K（.mpd）✅ | |
| mgtv（芒果） | 4K·HDR ✅ | |
| youku（优酷） | **noauth** ❌ | 官网画质表也写「优酷 720P」，player_codes 不含 youku |
| qiyi（爱奇艺） | **noauth** ❌ | 同上 |

结论：**只对 `player_codes` 覆盖的平台生成官方线路**，否则详情页会刷出一堆点进去就失败的死线路。用 `OFFICIAL_GROUPS` 这类白名单控制，比全量生成再运行时失败体验好得多。

### 线路命名与排序
- 线路名用 `解析线路名·平台代码`（如 `洛雪4K·qq`、`蓝光·bilibili`），一眼能看出「这是解析线路」且知道对应的平台。
- 官方线路**排在最前**，与官网「洛雪4K > 4K60帧 > 其它官采 > 普通线路」的优先度一致。
- 统计集数时只能用采集线路算，别把官方线路（同一批集的复制品）算进去，否则「全 168 集」会变成「全 840 集」。

### play 的降级顺序
```
直链判断(isDirectMedia) → 官方解析(指定线路优先，未指定则按平台白名单顺带升级) → sniffVideo → 跨源 m3u8 兜底 → parse:1
```
- 未指定解析线路（用户点的是采集站原始线路）时，如果平台在 `OFFICIAL_GROUPS` 里，也顺带走一次解析升级画质；不在白名单就**直接跳过**，避免每次播放多打 4~5 次注定失败的请求。
- `sniffVideo` 的 Referer 必须匹配被嗅探页面本身的 origin，否则平台页 Referer 校验失败嗅探不到（旧版已有此逻辑，别改掉）。

### 排错线索
- `proxy.php` 高频调用会返回 `{"message":"未知操作","success":false}` 并进入冷却，之后连 `action=config` 都失败（其它接口正常）。已有节流（`LXYY_PROXY_MIN_INTERVAL`）+ 冷却（`LXYY_PROXY_COOLDOWN`）就别绕过它。
- `/api/proxy.php?action=detail` 直接 curl 常吃 Cloudflare 502（`lxyy.club | 502: Bad gateway`），批量探测脚本要加节流 + 重试，否则矩阵测试会大量假阴性。
- 抓路由表最快的方式：直接读站点 `/api/proxy.php?action=config`，里面有 `official_routes`（含 `type: json|iframe`、`player_codes`、`official_only`）——`type=iframe` 的没有 json 解析接口，别浪费时间。

## 38. 授权类接口的会话必须跨进程共享：宿主 detail / play 是两次独立执行

实战样本：洛雪TV（现「洛雪」）v2.2.1 → v2.2.2。本地 vm 测试 4K 全通，用户一上宿主就报：

```
[lxyy] 官方解析 会话就绪 csrf=be16ac187e cookie=有
[lxyy] 官方解析 洛雪4K 无授权: 请从本站影片播放页打开
[lxyy] play 开始嗅探 bilibili … 嗅探失败
[lxyy] play 嗅探成功 https://upos-hz-mirrorakam.akamaized.net/…
```

即**掉了 4K，退化成嗅探平台页（1080p）**。

### 根因
宿主的 `detail()` 和 `play()` 是**两次独立进程调用**，不共享模块内存。而这类站点的 `playback_grant` 是**绑会话**的：

| 场景 | 结果 |
|---|---|
| A 会话 + A 的 grant | ✅ OK |
| B 会话 + A 的 grant（宿主真实情况） | ❌ `请从本站影片播放页打开` |
| B 会话 + 空 grant | ❌ 同上 |
| B 会话 + B 的 grant | ✅ OK |

`detail()` 里拿到的 grant 被编进了 playId，`play()` 里新建会话后拿它去换 authorization，必然被拒。**本地单进程 vm 测试两个方法共享内存，所以永远是通的——这是最容易踩的假阳性。**

### 修法（两条，都要）
1. **会话落宿主缓存共享**：`OmniBox.setCache("lxyy:playback_session", {csrf, cookie, at}, 1200)`，`ensurePlaybackSession()` 先查内存 → 再查宿主缓存 → 都没有才新建。这样 detail 建的会话 play 能复用。
2. **授权缺失时自愈**：拿到 `data-authorization` 为空（或 `data-authorization-error`）时，强制 `ensurePlaybackSession(true)` 建新会话 → 用当前会话重新取 grant → **同一线路重试一次**。注意刷新后要把局部 `session` 变量也换成新对象，否则重试还在用旧 cookie。

两条叠加：有缓存走第 1 条（少一次建会话），缓存不可用/会话过期走第 2 条（多两次请求但能通）。

### 验证方法（必做）
必须模拟「两个独立 vm 实例 + 共享一个缓存后端」：

```js
const sharedCache = new Map();
function makeSpider() { /* 每次新建 vm context，getCache/setCache 指向 sharedCache */ }
const p1 = makeSpider(); await p1.detail(...);        // 进程1
const p2 = makeSpider(); await p2.play({ playId });   // 进程2
```
再跑一遍把 `getCache` 恒返回 null 的版本，验证第 2 条自愈路径也通。单进程测试通过**不能**作为交付依据。

### 顺带一条：改脚本名要连测试一起改
`git mv` 改文件名后，仓库 `tests/*.test.js` 里 `path.join(repoRoot, ..., "旧名.js")`、`{ filename: "旧名.js" }`、`@name`/`@downloadURL` 正则全部失效。改名前先 `grep -rn "旧名" tests/`，一次改完。

### 排错补记：MPD 分片 403 多半是 `&amp;` 未解码的测试误判

排查 B站 4K DASH（洛雪4K/蓝光）时，手动从 MPD 的 `<BaseURL>` 里正则提取分片 URL 去请求，得到 403 `AccessDenied`：

```xml
<Error><Code>AccessDenied</Code><EC>403005000</EC></Error>
```

一度以为 4K 直链是坏的。真相：MPD 是 XML，BaseURL 里的查询串写成 `a=1&amp;b=2`，**正则提取拿到的是原始字符串，直接请求会被服务端拒绝**；真正的 DASH 播放器用 XML 解析器，会自动把 `&amp;` 解码成 `&`，请求的是正确 URL。

```js
const dec = (s) => String(s).replace(/&amp;/g, "&").replace(/&lt;/g, "<")
  .replace(/&gt;/g, ">").replace(/&quot;/g, '"');
const url = dec(baseUrlFromMpd);
```

解码后同一分片实测 `200 video/mp4`，用 `Range: bytes=0-1023` 得 `206`（单分片 2.5GB，播放器本来就是按 Range 分段读）。

两条经验：
1. **别用 Buffer 收集 DASH 分片来测可播性**：单分片可达 GB 级，node `https.request` 攒 body 必然超时（我因此连着跑了几个 60s 超时后台任务）。正确做法是用 `curl -r 0-1023 -o /dev/null -w '%{http_code} %{content_type} %{size_download}'` 或 `HEAD`，只看状态码和头。
2. **MPD/dash 可播性判断顺序**：MPD 本身 `200` + `<MPD>` + `acao:*` → BaseURL 解码后 `Range` 请求 `206/200` + `video/mp4` → 有 `ContentProtection/cenc/pssh` 才是 DRM（本例无，真 3840×2160 / 21.76Mbps 无加密）。三步都过就是真可播，不需要给 parse=0 加任何 header 或代理。

## 39. 4K 只有 DASH(.mpd) 一种格式，但宿主可能不支持 DASH → 多备选返回

实战样本：洛雪 v2.2.2 → v2.2.3。宿主日志：
```
[lxyy] play 官方解析命中 线路=洛雪4K format=dash https://hc.fuyingapi.top/bz/4KCache/....mpd
[系统] 视频加载失败
```
4K 直链本身没问题（MPD 200、分片解码后 206、真 3840×2160 无 DRM，见 #38 补记），但宿主播放器加载不了 `.mpd`。

### 先确认这是端能力问题，不是链接问题
仓库 `影视/颜色/HStream.js:1523` 有一行现成注释：
```js
// TVBox / UZ / CatVod 端普遍不支持 DASH(manifest.mpd)，这类端只下发 mp4
const mp4Only = ["tvbox", "uz", "catvod"].indexOf(clientFrom) >= 0;
```
说明这是已知的宿主端能力差异。B站 4K 的特殊之处：**只有 DASH 一种可播格式**——
- 洛雪4K / 蓝光：`format=dash`（.mpd）
- 麒麟：`format=hls`，但 URL 是一次性签名，**5 秒后 404**（实测延迟 0s→200、5s→404）
- 臻享 / 789：`format=native`，302 后 `402 Payment required` 付费墙

所以没法简单地「换个 hls 线路顶上」。

### 修法：urls 多备选，4K 优先 + 兼容兜底
`play()` 命中 `format=dash` 时，不只返回 `.mpd` 一条，而是：
```js
const resultUrls = [{ name: official.routeName, url: official.url }];  // 4K DASH 保持第一位
if (official.format === "dash") {
  const compat = await sniffCompatible(meta, header);  // 嗅探 hls/mp4
  if (compat && compat.url && compat.url !== official.url) {
    resultUrls.push({ name: `${meta.g}·兼容`, url: compat.url });
  }
}
return { urls: resultUrls, flag: official.routeName, parse: 0, header };
```
- 支持 DASH 的端：用第一条，照常播 4K，零损失。
- 不支持 DASH 的端：第一条失败后自动降级到 hls/mp4，从「加载失败」变成「能播（可能非 4K）」。

`sniffCompatible()` 只调 `OmniBox.sniffVideo`，**不要在里面调 `findDirectFallback()`**：跨源兜底是多轮 proxy 请求、可能触发站点限流，且按剧名搜出来的资源未必是同一部，不适合当兼容备选。嗅探返回 `.mpd` 时也跳过（与官方线路重复）。

### 注意 parse 语义
`format=dash` 和 `format=hls` 都是 `parse=0`（都是可播直链，只是编码/封装不同）。不要因为宿主不支持 DASH 就把 DASH 退回 `parse=1`——`parse=1` 只有 ok影视 app 会嗅探，其它端直接忽略，那样连 4K 支持端都播不了。

### 回归要点
- 场景1：4K dash + 嗅探到 hls → `urls` 应为 2 条，第 1 条 `.mpd`，第 2 条 `.m3u8`。
- 场景2：嗅探失败 → 只返回 4K 单条（不报错、不空 urls）。
- 场景3：嗅探返回 `.mpd` → 不重复添加。

## 40. 「假 master」m3u8 交给播放器 403：session 由服务器现场签发，必须服务端展开到媒体列表

### 现象
MPV 报：
```
[ffmpeg] https: HTTP error 403 Forbidden
[stream] Failed to open https://jimaoys94.com/public/playback/<hash>/smart.m3u8
```
本地 curl 穷举（裸请求/各种 UA/Referer/Origin/ffmpeg UA/Range/Client-IP 头）**全部 200**，无法复现。

### 根因
`smart.m3u8` 是「假 master」，189B，只有一行 `#EXT-X-STREAM-INF:BANDWIDTH=1`，指向
`/public/playback/<hash>/smart.m3u8?session=<64hex>` 子列表（含绝对 ts，mujizybf04.com）。
- 这个 session 由**脚本服务器请求 master 时现场签发**，有时效、可重复用、不绑 IP/XFF。
- 用户报的 403 URL 恰好是**不带 session 的 master**——脚本把 master 原样交给了播放器，
  播放器侧拿不到有效 session → 403。
- 关键：`expandMasterM3u8()` 只在**主链路 isDirectMedia 直链分支**调用了；而
  嗅探成功分支、`findDirectFallback()` 跨源兜底分支、`sniffCompatible()` 兼容备选分支
  都直接返回原始 m3u8 不展开——不带 session 的 master 正是从这几条路径漏出去的。

### 修法（洛雪.js v2.2.4）
1. `expandMasterM3u8()` 从「展开一层」改为**深度展开**：`for depth<4` 循环 + `seen` Set 防环，
   每层 `nodeRequest` 取内容，只要还含 `#EXT-X-STREAM-INF` 就继续提取第一个变体 URL
   （绝对优先，相对用 `new URL(childRel, current)`），直到返回含 `#EXTINF` 的媒体列表。
   异常时返回当前层（不返回原始 master），保证绝不把未展开的假 master 交出去。
2. **所有返回 .m3u8 的路径统一展开**：嗅探成功分支、findDirectFallback 分支、sniffCompatible
   分支，在 `return` 前都先 `finalUrl = await expandMasterM3u8(finalUrl, header)`。

### 教训
- 排查「本地 curl 全 200、用户端 403」时，别只盯着 header——先看**返回的 URL 是不是完整终态**：
  master/清单类 URL 可能每次请求动态生成带签名的子地址，签名只在签发服务器侧有效。
- 一个「展开」辅助函数如果被多处调用，务必检查**每一条返回路径都调用了它**；只在主链路调用，
  其它 fallback 路径会把未展开的原始 URL 漏给播放器，形成「有时能播有时 403」的怪现象。

## #41 芒果TV直链拒绝 Referer/Origin（v2.2.5，洛雪.js）
- 用户 MPV 403：`https://pcvideoaliyunott.titan.mgtv.com/.../x.m3u8?pm=...&mac_id=...&uid=mgtvmac...`
- **决定性实测**：mgtv 直链裸请求 / 只带 UA / 空 Referer / 只 Origin 全 **200**（m3u8 249834B、ts 分片 1612852B）；
  带**任意 Referer**（tv.lxyy.club / www.mgtv.com / 甚至别的）或浏览器 UA + Referer 组合 → **403**（238B text/html）。
- 根因：`pm=` 签名里已含设备指纹（mac_id/uid/version/chs/vc 等），芒果把额外 Referer/Origin 视为盗链。
  脚本 play() 默认 header `{"User-Agent":UA,Referer:HOST+"/"}` 正是罪魁——和 jimaoys（session）、腾讯（无签名）都不同。
- 修法：新增 `mediaHeader(url, baseHeader)`，命中 `/(^|\.)mgtv\.com$/` 的域名就删除 header 里所有 Referer/Origin
  （大小写不敏感）。**所有返回媒体直链的路径**（isDirectMedia 直链 / 官方解析 / 嗅探成功 /
  findDirectFallback 跨源兜底 / sniffCompatible 兼容备选）统一 `mediaHeader(finalUrl, header)` 后再交给播放器。
- 教训：同一站点不同平台的 403 可能是不同机制——腾讯是 CDN 签名、jimaoys 是动态 session、芒果是**拒绝 Referer**。
  排查要先复现「带什么 header 200、带什么 403」的矩阵，别一概归为时效/IP。

## #42 洛雪 jimaoys 裸 master 二次 403：宿主沙箱网络差异 + 精准判定（v2.2.6）
- 现象：v2.2.4 已做深度展开，但用户宿主里 MPV 仍报 `Failed to open https://jimaoys94.com/public/playback/<hash>/smart.m3u8`（不带 session 的裸 master）。
- 根因：`expandMasterM3u8` 在宿主沙箱里 `nodeRequest`（原生 https）访问 jimaoys94 失败，异常/catch 分支 `return current`，把**未展开的裸 master** 交给了播放器。本地 curl 展开链完全正常（master→带 session 子列表→绝对 ts），是**宿主与本地的网络环境差异**，不是脚本逻辑错。
- 修法三件套：
  1. 双通道取文本：`fetchMasterText()` 先 `nodeRequest`，失败回退 `OmniBox.request`（返回 `{statusCode,headers,body}`），两通道都不通才返回 null。
  2. 精准判定 `looksLikeFakeMaster(url)`：域名 `/jimaoys\d*\.com$/` 且 search 无 `session=` 才是裸 master。
  3. 请求失败时按域名区分：**假 master 返回 null**（转嗅探/parse=1 兜底，绝不给播放器），**其它真直链返回原 URL**（我们读不到不代表播放器不能播，保留机会）。一开始图省事「请求失败一律 return null」，被 compat 测试抓到把 akamaized 真直链也毙了。
- 教训：①宿主沙箱网络与本地不同，任何依赖原生 https 的关键路径都要准备 `OmniBox.request` 兜底；②「展开失败」不能一刀切，要按域名特征区分「必须拦截的坏 URL」和「可以放行的真直链」；③单进程本地测试通 ≠ 宿主通，扩展测试要模拟宿主通道失败场景。

## #43 洛雪 qiyi 线路嗅探失败播不了：平台级解析线路要按实测白名单生成（v2.2.7）
- 现象：用户日志「唐朝诡事录 qiyi 线路 svip.qlplayer.cyou 嗅探失败 run video_sniffer: exit status 1，芒果正常」。
- 根因：`OFFICIAL_GROUPS` 默认 `qq;bilibili;rrmj;hmdj;mgtv` 不含 qiyi → detail 不给爱奇艺生成官方解析线路、play 点原始线路时 `tryOfficial` 因 group 不在白名单直接返回 null，只能靠嗅探；嗅探一失败就没有直链。芒果在列表里所以正常。
- 实测爱奇艺走官网解析接口（`json-player.php`+`json-parse.php`）各线路结果：
  - 蓝光 official_muh2fkp2 → hls `hc.fuyingapi.top/iqy/Cache/*.m3u8` **裸/带 header 都 200 可播**
  - 789 official_mwieue15 → hls `ssl.data.m3u8cache.com/m3u8.php?...` **200 可播**
  - 洛雪4K → noauth「请从本站影片播放页打开」；臻享 → 302 付费墙；麒麟 → 502；蝉窨 → `api/json-manifest.php` 中转 403。全是死线路。
- 修法：
  1. `OFFICIAL_GROUPS` 加 qiyi。
  2. 新增 `OFFICIAL_GROUP_ROUTES = { qiyi: ["official_muh2fkp2","official_mwieue15"] }` 平台→路线白名单 + `officialRouteAllowed(routeId, groupCode)`。
  3. `parseOfficial` 的 routeIds 过滤与 `buildOfficialSources` 统一改用 `officialRouteAllowed()`，只生成实测可播的线路。
- 教训：①同一套官方解析接口对不同平台可用性差异极大（洛雪4K 只覆盖 qq/bilibili/rrmj/hmdj），不能因为「某线路对 A 平台是 noauth」就把 B 平台也排除在官方解析之外——要按平台分别用实测白名单放行可播线路；②嗅探失败不是终点，先确认该平台有没有官方解析直链；③`@description` 里早期写的「优酷/爱奇艺实测洛雪4K noauth 所以不生成」是过度泛化，实际是洛雪4K 这条路线 noauth、蓝光/789 可用。

## #44 【全局强制规则】所有脚本必须出宿主面板日志（2026-11-28 用户明确要求）
- 用户要求（原话）：「后面所有的脚本我都需要它出日志，方便我诊断。」
- 执行标准（已同步写入 SKILL.md 第 6 节，所有后续脚本开发/修改都必须遵守）：
  1. 宿主面板只采集 `OmniBox.log(level,message)`，主链路日志必须调用它；只写 stderr/console.log 的脚本在面板里等于没日志。
  2. stdout 绝对不能写（runner 传 JSON 响应，见 #31）。
  3. 推荐双写：`log()` = stderr + `Promise.resolve(OmniBox.log(...)).catch()`（fire-and-forget，不 await）；handler 返回后的异步回调用纯 stderr 的 `logStderr()`。
  4. 新写/改任何脚本，交付前确认：home/category/detail/search/play 每个入口都有真实 `OmniBox.log` 调用（或等价双写 log），否则不算完成。
  5. 本地 fallback 也写 stderr，禁止 console.log 污染 stdout。

## #44b 宿主面板不显示日志：日志只写 stderr 从不调 OmniBox.log（红果短剧 v2.4.5）
- 现象：用户反馈「红果短剧.js 运行的时候不跑日志了」。
- 根因：`log()` 从 bc4dd45 起只写 `process.stderr.write`，从不调用 `OmniBox.log`。宿主调试面板只采集 `OmniBox.log`（javascript-sdk.md:75-100），stderr 只在本地终端 / 流服务日志文件可见 → 面板一条都没有。当初为规避 stdout 污染（#31，异步 `OmniBox.log` 落在 play 返回后被 Go 宿主当播放响应解析报 `json: cannot unmarshal string...`）矫枉过正把日志全挪 stderr。对比洛雪.js 用 `logInfo/logError → OmniBox.log` 所以面板正常。
- 修法：日志双写（红果短剧.js v2.4.5）：
  - 主链路 `async function log(level,msg)`：`process.stderr.write` + `Promise.resolve(OmniBox.log(level,msg)).catch(()=>{})`，**fire-and-forget 不 await**（宿主 log 卡死不拖 handler），失败静默降级；
  - 返回后才触发的异步回调（预热 / 定时清扫）继续用纯 stderr 的 `logStderr()`，绝不走 OmniBox.log，避免时序污染；
  - 任何时刻都不写 stdout。
- 关键平衡：#31 的 stdout 污染要在**主链路同步边界内**用 await log 或 playSafe 兜底解决，不能靠「全局禁用 OmniBox.log」——那会让宿主面板永久失明。v2.4.4 的 playSafe 已经兜住逃逸异常，恢复 OmniBox.log 是安全的。
- 验证：日志双写单测 8/8（宿主 log 抛错不冒泡 / 无 sdk 不崩 / logStderr 不调 OmniBox.log / stdout 零污染）+ 历史 e2e/play/v244/play_stdout 回归全 PASS，stdout=[]。commit b1421b9。

## #45 站点行为会变：假 master 修复不能一刀切丢弃地址（洛雪.js v2.2.8）
- 现象：用户反馈「洛雪.js M3U8 的线路还需要修，不能正常播放」，锁定 jlm3u8/jlplayer 主链路。
- 排查：本地 curl/node 实测 jimaoys 系 `smart.m3u8`（不带 session 裸地址）**现在直接返回可播媒体列表**（`#EXTINF` + 绝对 ts，mpv/ffmpeg/curl/无 UA 全部 200），站点行为已从历史「假 master 需 session」改变。
- 根因：v2.2.6 为修历史 403 加了「假 master 只要读不到内容就 `return null`」——宿主沙箱网络若读不到 jimaoys92，就把地址整个丢弃、一路降级到 parse=1，非 ok影视端必挂。历史补丁在站点行为变化后反成新病根。
- 修法（v2.2.8）：
  1. `expandMasterM3u8` 的 `text==null` 分支改为：只有 `isFakeMaster`（确实读到过假 master、后续半展开中断）才 `return null`；**从未读到内容**时返回原 URL 交播放器自行请求（实测裸地址已可播），保留播放机会。
  2. `parseOfficial` 增加已知死链域名过滤：`edge.tvapp.eu.org`（臻享，302→402 付费墙）、`json-manifest.php`（蝉窨，脚本侧 502）直接跳过转下一线路。
- 教训：①「假 master」这类基于站点行为的补丁要可读到内容再判，读不到时不要武断丢弃地址——播放器可能比你更行；②站点会改版，历史 403 成因（需 session）可能已消失，修复前先实测当前行为，别迷信旧注释；③一刀切 return null 和一刀切 return current 都踩过坑，正解是「读到什么阶段失败」分层处理。
- 验证：master2 12/12（含半展开中断返 null vs 从未读到返原 URL 两条决定性用例）、m3u8 4/4、仓库 12/12、4K端到端 9/9、compat 6/6、mgtv 8/8、跨进程全 PASS，node --check 通过。
