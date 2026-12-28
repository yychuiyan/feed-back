# Task Plan: GitHub 静态反馈站点

## Goal
实现并验证静态反馈站点，支持需求/问题、只读处理结果和最新排序，部署 GitHub Pages。

## Next Step
本地实现站点/类型两列下拉、新增其他、博客更名并验证；不发布。

## Current Phase
Phase 9

## Phases

### Phase 1: Requirements & Discovery
- [x] Understand user intent
- [x] Identify constraints
- [x] Document in findings.md
- **Status:** complete

### Phase 2: Planning & Structure
- [x] Define approach
- [x] Create project structure
- **Status:** complete

### Phase 3: Implementation
- [x] Execute the plan
- [x] Write to files before executing
- **Status:** complete

### Phase 4: Testing & Verification
- [x] Verify requirements met
- [x] Document test results
- **Status:** complete

### Phase 5: Delivery
- [x] Review outputs
- [x] Configure dedicated GitHub token and verify production submission
- [x] Deliver to user
- **Status:** complete

### Phase 6: Mobile and visitor identity
- [x] Improve narrow-screen form, upload, filters and feedback cards
- [x] Add optional remembered nickname, browser visitor UUID and visible feedback ID
- [x] Verify compatibility, browser persistence and deploy
- **Status:** complete

### Phase 7: Compact introduction and attachment preview
- [x] Replace tall introduction with one line and rename site
- [x] Add attachment previews for selected and submitted files
- [x] Add site selector below nickname and persist it in Markdown
- [x] Verify desktop/mobile locally; do not publish
- **Status:** complete

### Phase 8: Site picker with icons
- [x] Use existing app/site icons and a network glyph
- [x] Replace native select with accessible custom menu
- [x] Verify selection, keyboard and mobile locally; do not publish
- **Status:** complete

### Phase 9: Two-column site and type
- [ ] Place site and type dropdowns in one row
- [ ] Add Other type and rename blog with legacy compatibility
- [ ] Verify narrow screens, picker resets and persistence locally
- **Status:** in_progress

## Decisions Made
| Decision | Rationale |
|----------|-----------|

## Errors Encountered
| Error | Resolution |
|-------|------------|

- 用户最新修正：站点与类型改为上下两行，类型在站点下方；保留类型下拉、其他选项及炊烟小站命名。

- 用户要求反馈卡片底部编号省略显示，点击气泡查看完整编号，与复制按钮保持一行。气泡支持再次点击、外部点击、Esc和焦点移出关闭。保持未发布。

- 站点和类型标题不再作为按钮的 `<label for>`，点击文字不会激活下拉；按钮本身仍保留完整展开、键鼠和读屏行为。

- 反馈查询在浏览器本地对已加载记录匹配，支持多关键词跨字段查询；查询与处理状态筛选可组合使用，空白查询保持全部记录。

- 超过 1 MB 的截图和照片在浏览器 Canvas 中自动缩放至长边 2000px，优先编码为质量 0.82 的 WebP；小图、GIF、PDF、TXT、LOG 和 ZIP 不上传前改写。

- 无附件提交在 Worker 自有链路实测约 3.8–5.8 秒；页面改为同域 `/feedback` 后，浏览器不再依赖 `workers.dev` 域名。诊断记录已清理。

## 2026-12-02 待处理核对
- 已同步 origin/main 至 8c5c74d，正式站与仓库均有 4 条拾萤待处理：连播两集后片头片尾失效、播放控件自动隐藏、右侧音量手势无效、自动广告跳过误跳正片。

- 拾萤当前 main=e9fc867；仅已有未跟踪 plans/，保持不动。发现同 URL 切集分支未清理过渡/片头状态，控件缓冲时取消隐藏任务后缺少重排、系统音量滑块未发送 valueChanged，HLS 结构启发式可能把正片当广告。已做定向修复并开始 Swift 测试及 iOS 模拟器编译。

## 2026-12-11 待处理核对
- 正式站及仓库有 2 条拾萤反馈：电影/恐怖/全部地区年份/最新时间筛选无结果；《光阴之外》第42集红牛源显示188ms但流量仅52KB/s，检测不能找出更好站点。main 与 origin/main 同步，已有未跟踪 plans/ 保持不动。

- 新增回归用例在旧版均失败：恐怖分类返回空列表；完整搜索虽前四站有匹配却漏掉第五站。已修改按类型选择叶分类、非快速搜索覆盖完整活跃池；原生检测改为完整活跃池、不截前三个、实测后选较快候选，未发现候选不再声明当前最优。

## 2026-12-26 点播历史与采集源刷新
- 新增拾萤反馈要求进入点播页自动刷新采集站源，同时保留上一次源接口加载的列表；首次没有历史才使用占位。用户明确修正为：只有手动下拉刷新才把新采集源接口数据替换到点播列表，搜索始终立即使用新采集源。

- 实现将历史缓存改为长期可用的 stale-while-revalidate 快照；点播页进入时先恢复历史并后台刷新采集站，不自动发起首页重载。首次无历史时自动刷新源后加载首屏，并用海报网格骨架占位。搜索与手动下拉会等待正在进行的采集源刷新，再使用更新后的站点 Provider。

- 模拟器实测：清除历史后启动出现海报网格占位，随后接口列表出现；二次启动历史海报立即显示，等待自动采集源刷新后列表和缓存时间戳均未改变。0.1.53 已发布，正式反馈站待处理为0。

## 2026-12-28 收藏元数据与跨线路续播
- 两条新增拾萤反馈及用户补充均指向媒体库：源已更新至54集但收藏仍显示50集；收藏显示观看到第51集03:20，进入详情却选中旧线路第42集。收藏表保存的是加入收藏时的 `remarks` 快照，详情加载没有回写；详情恢复又优先取收藏旧 `sourceKey + vodId` 的记录，而收藏页按片名取全局最新记录，两个口径不一致。

- 修复为：收藏页进入后先显示本机数据，再串行请求当前详情并合并最新元数据，保留稳定的 `sourceKey/vodId`，空字段不覆盖已有值；详情加载同样回写收藏与历史快照。首次恢复统一按片名选择最新观看记录，并从该记录同时恢复集数和播放位置。139项Swift测试、3项新增策略回归测试和iOS模拟器构建通过；0.1.54已发布并回写两条生产反馈。
