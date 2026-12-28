# Task Plan: GitHub 静态反馈站点

## Goal
实现并验证静态反馈站点，支持需求/问题、只读处理结果和最新排序，部署 GitHub Pages。

## Next Step
拾萤 0.1.54 已发布；本轮2条反馈已回写，线上待处理为0。收藏元数据自动刷新、跨线路恢复到最新观看集数与进度、收藏页同步更新集数均已完成验证。

## Current Phase
Complete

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

### Phase 9: Stacked site and type
- [x] Place type dropdown below site on a separate row
- [x] Add Other type and rename blog with legacy compatibility
- [x] Verify narrow screens, picker resets and persistence locally
- **Status:** complete

### Phase 10: Compact feedback IDs
- [x] Keep ID and copy action on one line with ellipsis
- [x] Show complete ID in a click bubble and verify locally
- **Status:** complete

### Phase 11: Review and publish
- [x] Review pending changes and run clean install, tests, build and Worker checks
- [x] Commit and publish frontend and submission API
- [x] Verify production submission, previews and cleanup test data
- **Status:** complete

### Phase 12: Picker labels and feedback query
- [x] Stop site and type titles from opening their dropdowns
- [x] Add feedback record query with a visible query button and clear action
- [x] Verify desktop/mobile layout, empty results and unchanged picker behavior
- **Status:** complete

### Phase 13: Automatic image compression
- [x] Resize large screenshots and photos in the browser before upload
- [x] Prefer WebP while preserving PDFs, text files, ZIPs and GIFs
- [x] Show before/after sizes and verify preview quality and mobile layout
- **Status:** complete

### Phase 14: Reliable submission route
- [x] Serve `/feedback` from the same Cloudflare domain as the static site
- [x] Remove browser dependency on `workers.dev`
- [x] Verify production submission latency and remove diagnostic records
- **Status:** complete

### Phase 15: Required empty selectors
- [x] Start site and type selectors empty
- [x] Require both selections in the browser and Worker
- [x] Verify mobile layout and production validation
- **Status:** complete

## Decisions Made
| Decision | Rationale |
|----------|-----------|

## Errors Encountered
| Error | Resolution |
|-------|------------|
| 独立 Swift 夹具缺少协议；GitHub 发布短 SHA 目标被拒绝 | 补齐 Equatable/Sendable 后对照验证通过；使用完整提交 SHA 成功发布 |

### Phase 16: 2026-12-02 pending Firepick feedback
- [x] Sync and identify four pending playback reports
- [x] Inspect owning project and implement verified fixes
- [x] Run relevant checks and record accurate feedback outcomes
- **Status:** complete

### Phase 17: 2026-12-11 pending Firepick feedback
- [x] Sync feedback and inspect two attached screenshots
- [x] Fix filtering and source detection with regression checks
- [x] Build, publish and update feedback outcomes accurately
- **Status:** complete

### Phase 18: 2026-12-26 browse history and source refresh
- [x] Preserve prior browse data and show it before the next source-interface refresh
- [x] Show poster placeholders only when no history exists
- [x] Refresh collection sources automatically while keeping the list until manual pull-to-refresh
- [x] Use refreshed sources for search and manual refresh
- [x] Test, publish 0.1.53 and update the production feedback record
- **Status:** complete

### Phase 19: 2026-12-27 favorites metadata and watch resume
- [x] Refresh favorite rows from their current detail metadata and persist updates
- [x] Keep favorites, detail metadata, and history snapshots synchronized
- [x] Resume from the newest programme-level watch record across provider/VOD ids
- [x] Add regression tests, build, publish 0.1.54 and resolve both production reports
- **Status:** complete
