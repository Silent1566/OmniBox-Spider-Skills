# OmniBox-Spider 脚本仓库实战索引

> 基于 f1161291/OmniBox-Spider 仓库（207+ 源，230 JS / 11 PY）精读提炼。
> 本地克隆：`/workspace/OmniBox-Spider`。本文件是"写新源时的实战地图"，与 SKILL.md 规则配套。
> 生成日期：2026-11-25。

## 0. 仓库体检结论（来自仓库自带《体检报告》）
- 代码层面整体干净：221 JS 全部 `node --check` 通过，mock 宿主加载 0 崩溃，五函数契约 0 缺陷，stdout 0 污染。
- 真正问题在站点侧：47 个源目标域名不可达（6 个硬编码死域名，41 个支持 `SITE_API`/`XXX_HOST` 覆盖即可救活）。
- **结论：写新源时优先照抄已验证脚本的代码结构，不要为"报错"改结构；站点过期靠环境变量覆盖。**

## 1. 全局统计（写新源必须对标的形态）
- 导出形态：`module.exports = { home, category, detail, search, play }` + `runner.run(module.exports)`（220 个，**全仓无 class extends Spider 写法**）。
- 注解覆盖：`@version` 176 / `@downloadURL` 173 / `@dependencies` 138 —— 新源三项必填。
- SDK require：`spider_runner` 181 + `omnibox_sdk` 179（双引号），另有单引号写法共约 220。常用第三方：`cheerio` 72、`axios` 68、`crypto-js` 11。
- 高频环境变量（复用优先，勿造新名）：
  `DANMU_API`(92)、`SITE_API`(72)、`SOURCE_NAMES_CONFIG`(26)、`DRIVE_TYPE_CONFIG`(25)、`DRIVE_ORDER`(23)、`EXTERNAL_SERVER_PROXY_ENABLED`(15)、`SITE_HOST`(11)、`FLARESOLVERR_URL`(9)、`SITE_HOSTS`(8)、`SITE_COOKIE`(8)、`PANCHECK_API/PLATFORMS/ENABLED`、`UPSTREAM_HTTP_PROXY_URL`、`WEB_SITE_*`（站点专用）、`DDDDOCR_API`。
  Python 用 `os.environ.get("KEY")`，JS 用 `process.env.KEY`。

## 2. 可直接套用的最小骨架（新源起手）
```js
/** @name XXX @version 1.0.0 @downloadURL <最终落地路径> @dependencies [] */
let OmniBox;try{OmniBox=require('omnibox_sdk')}catch(_){OmniBox={log(l,m){console.log(`[${l}] ${m}`)}}}
let runner;try{runner=require('spider_runner')}catch(_){runner={run(){}}}
const P='[XXX]',log=(l,m)=>{try{OmniBox.log(l,`${P} ${m}`)}catch(_){}}
async function home(p,c){try{return{class:[],list:[]}}catch(e){log('error',e.message);return{class:[],list:[]}}}
async function category(p,c){try{return{page:1,pagecount:0,total:0,list:[]}}catch(e){log('error',e.message);return{page:1,pagecount:0,total:0,list:[]}}}
async function detail(p,c){try{return{list:[]}}catch(e){log('error',e.message);return{list:[]}}}
async function search(p,c){try{return{page:1,pagecount:0,total:0,list:[]}}catch(e){log('error',e.message);return{page:1,pagecount:0,total:0,list:[]}}}
async function play(p,c){const f=p.flag||'play';try{return{urls:[],flag:f,header:{},parse:0}}catch(e){log('error',e.message);return{urls:[],flag:f,header:{}}}}
module.exports={home,category,detail,search,play};runner.run(module.exports);
```
- 推送源：只留 `detail,play`，头注释加 `@push 1`，videoId=`shareURL|keyword|note`。
- 拦截器：导出 `beforeHome/afterHome/.../beforePlay/afterPlay` 十钩子 + `runner.run`，头注释加 `@filter-stages`/`@filter-config-schema`。
- 改脚本必升 `@version`（patch/minor/major）+ `node --check` + 关键路径回归。

## 3. 三类源的代码模式

### A. 普通采集站 / API 源（模板级参考：`影视/采集/光速资源.js`、`卧龙资源.js`）
- 请求封装：`URL`+`searchParams.append`（跳过空值）→ `OmniBox.request(url,{method,headers})` → 校验 `statusCode===200` → `JSON.parse(body)`；异常 `OmniBox.log("error")` 后返回空结构。
- 字段映射：大小写双兼容 `item.vod_name || item.VodName`，`toInt()` 安全取整，`filter(item=>item.vod_id)` 去空。
- `vod_play_sources` 构建：解析 `vod_play_from`(`$$$` 分线路)、`vod_play_url`(`$$$` 分线 / `#` 分集 / `$` 名+址) → `{name, episodes:[{name,playId}]}`；线路名常拼 `-vodId`，play 端再剥离。
- play 三段式：① 明确 `m3u8/mp4` 直链 → `parse:0`；② 播放页/解析页 → `OmniBox.sniffVideo(url,headers)`；③ 失败 → `parse:1` 兜底 `{parse:1,url,urls:[{name,url}],header}`（`Referer/Origin/User-Agent` 齐全）。
- 进阶：detail 一次 `processScraping` + `getScrapeMetadata` 回填；play 用 `Promise.allSettled([主链路, 元数据/弹幕])`；`addPlayHistory(...).then().catch()` 异步不阻塞。

### B. 网盘 / 分组源（参考：`影视/网盘/木偶.js`、`玩偶.js`、`影巢.js`、`七味分组.js`）
- detail 调用链：`getDriveInfoByShareURL` → `getDriveFileList(shareURL,"0")` → `getAllVideoFiles` 递归展开目录 → `processScraping + getScrapeMetadata`。
- play 调用链：拆 playId 得 `shareURL|fileId|sid` → `getDriveVideoPlayInfo` 与 `getScrapeMetadata→getDanmakuByFileName` 用 `Promise.allSettled` 并行。
- 刮削匹配键统一 **`{shareURL}|{fileId}`**（禁混 `#`）：`scrapeCandidates.file_id`、play 的 `formattedFileId`、`videoMappings[].fileId` 三处必须完全同构；candidate 至少带 `fid/file_id/file_name/name/format_type:"video"`。
- 弹幕文件名：电影=`title`；剧集=`${title}.${seasonAirYear}.S${SS}E${EE}`。
- folder 语义：分组项 `vod_tag:"folder"`，具体分享/单条磁力线路 `"video"`（点击直达 detail）；双层 folder 编码 `sourcefolder/sourceline`。
- PanCheck：`normalizeShareUrl`+`Set` 去重，只在缓存构建阶段过滤一次，后续复用缓存。
- 缓存：进程内 Map + SDK 双层；key `前缀:值`（≤256B）否则 `前缀:sha1:digest`；TTL 详情/文件 12h、resources 24h、unlock 30 天（按 slug）。

### C. 解析站 / 自定义前台（参考：`影视/采集/歪比巴卜.js`、`毒舌03.js`、`片库.js`、`LIBVIO.js`）
- 伪静态路由：片库/zanpian 风格 `/class/{type}-{page}.html`、`/intro/{id}.html`、`/dplay/{id}-{sid}-{nid}.html`、`/query.html?wd=`；先探真实路由再写，别套 `/vod/*`。
- 自定义前台筛选：`/show/{tid}-{type}-{area}-{lang}-{year}-{by}-{page}.html`，兼容 `params.filters||extend||ext||filter`，白名单归一化 + 中文 `encodeURIComponent`。LIBVIO 用 live filter href chaining。
- 懒加载图：`pickImage()` 跳过 `#noneCoverImg`/占位图，从 `img[data-original|data-src]` 及 `parent('a')/closest('a')` 取真图。
- JS cookie challenge（毒舌03）：HTTP 850 → 从 challenge HTML 动态提取 40 位前缀（不写死）→ `sha1(prefix+i)` 命中条件生成 `cdndefend_js_cookie` → 重试。
- 解析站解密（歪比巴卜，难点）：仓库是简化版——md5(url)+salt+秒级 t 经 RC4 生成 `key/vkey/ckey` POST `api.php`，payload.url 用**固定** key=`OddfJktEbGu7gCv9`/iv=`okjutU3RjGpWqB8Z` AES-CBC 解真址。SKILL 文档推荐更稳的是复用解析页 `setting.js` 的 `decrypt()/deplay()`（vm 沙箱挂出），遇动态 key 时必须这么做。
- **resolved 后不要二次 sniff**：解析成功且是 m3u8/mp4 或明显直链 → 直接 `{parse:0,jx:0,url,header}`；否则会报 `sdk sniff on resolved failed`。只有仍像网页才 sniff→parse:1。
- CF 盾：仅 `FLARESOLVERR_URL` 有值启用，缓存**完整页面**（solution.response）而非只缓存 cookie；cookie 与 UA/IP/路径绑定，自建重试会 403。

## 4. 关键脚本速查表
| 需求 | 参考脚本 |
|---|---|
| 标准 API 源最小模板 | `影视/采集/光速资源.js`、`卧龙资源.js` |
| 大站 live 筛选 + 刮削弹幕播放记录 | `影视/采集/LIBVIO.js`(88KB) |
| 解析站运行时解密 | `影视/采集/歪比巴卜.js` |
| JS cookie challenge + 自定义路由 | `影视/采集/毒舌03.js` |
| MacCMS/伪静态 + CF盾 + 滑块 | `影视/采集/片库.js` |
| 统一刮削（多线路只刮一次） | `影视/网盘/木偶.js` |
| FlareSolverr 页面级缓存 | `影视/网盘/玩偶.js` |
| 资源列表+unlock 双阶段 | `影视/网盘/影巢.js`、`至臻.js` |
| 大型分组源 folder 体系 | `影视/网盘/七味分组.js`(172KB) |
| 推送源 | `模板/JavaScript/推送脚本.js` |
| 拦截器 | `模板/JavaScript/拦截器模板.js`、`模板/Python/拦截器模板.py` |
| 本地测试 mock 方式 | `tests/*.test.js`（node:test + node:vm，localRequire 拦截 omnibox_sdk/spider_runner，fixtures 模拟 850 挑战） |
| 吃瓜图文站 + auth 封面内联 | `影视/采集/91探花.js`、`影视/颜色/51吃瓜.js`、`影视/颜色/黑料网.js`（detail 返回 list 包裹；expose auth 图 -> new2 .webp -> AES 解密 -> data URI，详见 lessons-learned #25/#26） |
| SPA/Loading 跳转站逆向（JS解混淆+签名） | `影视/采集/17吃瓜.js`（vm 拦截 eval 解 packed JS；session_id=base64(XOR(秒\|方法\|路径,密钥))；WP REST 自定义端点 metaList/postList，详见 lessons-learned #27） |

## 5. 本地验证方式（无宿主）
`tests/*.test.js` 用 `vm.runInNewContext(source,{module,exports,require:localRequire,process:{env},URL,Buffer})`；localRequire 把 `omnibox_sdk` 换成假 sdk（log/getCache/setCache/deleteCache/sniffVideo）、`spider_runner` 换成 `{run(){}}`、`http/https` 换成按 fixtures 命中的 fakeRequest。断言先查注解与 OM 格式（`assert.match` 五方法、`doesNotMatch` `app.get`/`opt.sites.push`），再直接 `await spider.home({}, {from:'web'})` 校验结构。
