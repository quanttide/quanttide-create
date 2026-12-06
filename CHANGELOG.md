## [Unreleased]

- `docs/essay` 移出《先预演后渲染》提案至新建 quanttide-essay-of-drama-production（挂 drama 领域 `docs/essay`）——短剧生产工作流归影视制作领域
- 卸载 `assets/fiction` 子模块：小说原文已由 fiction 领域 `assets/founder` 同仓挂载，本仓不再重复挂；挂载侧独有的一篇《台下听众》已先补进原仓
- `data/insight` 移出 `qtgame-love.md` 至 quanttide-insight-of-game-development 的 `qtgame-love/创意设计.md`——游戏创意归游戏领域
- `data/profile` 移出 `plays/`、`scripts/`、`images/`、`shots/` 至新仓 quanttide-profile-of-drama-production（挂 drama 领域 data/profile）——影视制作档案归 drama 领域，`images/` 更名 `concepts/`
- `data/profile` 移出 `panels/` 至 quanttide-comic-of-founder——漫画分格归创始人漫画作品仓，仓内改按 作品 > 章节 > 格子 组织
- bump `apps/qtcloud-create`：lite 漫画事实源改指 quanttide-comic-of-founder 的 `职场言情/` 章节目录
- bump `apps/qtcloud-create`：许可证改为 Apache 2.0（原 CC BY 4.0）

### Added

- 注册全套标准资产子模块（quanttide-*-of-creative-work）：`data/` 补 archive、history、intention、report、roadmap；`docs/` 补 bylaw、specification，并将 essay、handbook、tutorial 由普通目录转为子模块——内容随迁入对应新仓，来源侧不留副本
- 注册子模块：`data/insight`（quanttide-insight-of-creative-work，洞察）、`data/brochure`（quanttide-brochure-of-creative-work，宣传册）
- 编号命名规则定稿：`章_场_镜_名字` 对齐剧本——images 三张改号、拍卡按镜拆档（场 2-镜 5~8）、镜号表入剧本、租户约定入规则（data/profile）；lab 的 vace-beat 记录同步指向新镜卡
- docs：新增提案《先预演后渲染：本地低保真生成与云端高保真重绘的两段式视频工作流提案》（docs/essay/local-preview-cloud-redraw.md）——60 集 AI 短剧作战地图：三层分工（元宝创意层 / 本地 VACE 预演层 / 云端分级重绘 🔴🟡🟢）、四步操作、成本账（云端算力约 50 元/分钟、总 3000-7000 元，预测口径）、风险三硬规矩、五阶段里程碑（Phase 2 实测闸门）、甜区雷区与双层验证计划

### Changed

- 子模块改名：`assets/fictions/founder` → `assets/fiction`（quanttide-fiction-of-founder），README 与剧本改编来源路径同步

- docs：《先预演后渲染》时间账去机器绑定——耗时改「换机器先标定再外推」通用口径，8 分钟/成片秒降为参考点（带档位与分辨率条件）；经验按一般情况写，不假设特定机器
- docs：《先预演后渲染》按生产档下限再修正——1.3B/5B 判无生产价值，生产最低档 14B Q4（12G 显存级、VACE FLF2V、576×320 起），精细动作逐镜验证、不默认能做（据 `data/context/journal/2026-11-24.md`）；同步 `data/context` 指针
- docs：《先预演后渲染》按预演形态改判再修正——好看/节奏交「关键帧 + 动态分镜」，本地视频退成动作探针（只验动作不验画质），云端闸门改关键帧抽测，Phase 3 的 490-730 机器小时取消；本地实验收口（四条，首帧对照通过）
- docs：《先预演后渲染》验证计划更新——首帧模式同 seed 对比完成且验收通过（`experiments/vace-firstframe`）：参考图模式关系塌、首帧模式两人交互成立，硬规矩 4 实证
- docs：《先预演后渲染》提案按 1.3B 首轮实测重写——操作流程入「模式按病选」与失败分型（物证丢/关系塌），新增本地时间账（约 8 分钟/成片秒，Phase 3 约 490-730 机器小时），硬规矩加第 4 条（关系镜头先首帧），雷区补实测证据，验证计划记进度
- docs：《AI 生图逼近脑中那一帧》从 `docs/essay/` 移入 `docs/tutorial/`，README 目录说明同步

# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

---

- 自 quanttide-founder 迁入内容：`docs/handbook/`（index）、`docs/essay/`（ai-image-to-frame）、`docs/tutorial/`（creative-work-intro、ai-native-creative-work）

- 自 quanttide-founder context 迁入创作草稿：`data/journal/2026-11-17.md`

- 撤回：`data/journal/2026-11-17.md` 归位错误，移回 quanttide-founder `data/journal/fiction/`

- 挂载 `data/journal` → quanttide-journal-of-creative-work、`data/profile` → quanttide-profile-of-creative-work；迁入 context 的 create/ 内容（日志入 journal `default/`，素材入 profile `quanttide-founder/` 租户目录）

- 挂载 `data/context` → quanttide-context-of-creative-work（待归位记忆仓骨架）

- 修订定位：用 AI 做内容的作坊（方法、半成品、未成形的项目）；立项成剧的整套迁 drama

- 补定位理由：高频迭代与中间过程记录；与 fiction（原文，人维护）、drama（立项后成片）的分工

- 挂载 `apps/qtcloud-create` → qtcloud-create（工作台）、`apps/qtcloud-studio` → qtcloud-studio（生成工作室）

- 更正：studio 为 qtcloud-create 仓内 `src/studio`（对齐 qtcloud-media 惯例），撤销独立仓 qtcloud-studio 注册

- 挂载 `docs/gallery` → quanttide-gallery-of-creative-work（案例集：工具与创意配合的元方法探究）

## [Unreleased]

- 更新 `data/profile`：新增第一章剧本 `urban-romance/scripts/1_咖啡厅重逢.md`（影视行业编号：场号连续、场次头、角色名对白），拍卡镜号改「场-镜」互链，租户约定补 `scripts/`
- 注册子模块：`assets/fictions/founder`（quanttide-fiction-of-founder，量潮创始人网络文学）：小说原文（校园言情、职场言情、重生言情），供剧本改写
- 更新 `data/profile`：`videos/1_毛巾.md` 改名 `1_2_越界的毛巾.md`（与 images 对齐），按拍卡重写（四拍，各带时长帧数、在场清单、验收句）
- 更新 `data/library`：`tools/vace.md` 现状改「已跑通首条」，记风格漂移与负词教训
- 更新 `examples/quanttide-create-lab`：VACE 第二跑落档 `experiments/vace-second`（单变量：参考图取景裁到动作核心 9:16，同 seed 对比）
- 更新 `examples/quanttide-create-lab`：VACE 首实验落档 `experiments/vace-first`（参考图生视频，288x512/17 帧，540s）
- 注册子模块：`data/library`（quanttide-library-of-creative-work，创意工作图书馆）：工具介绍四篇（EchoShot、Phantom、VACE、FlowEdit/FlowAlign），Wan2.1-1.3B 生态查证带出处
- 更新 `examples/quanttide-create-lab`：1.3B 查证补「对到 profile 素材」逐条对照（同人三镜、9:16 画幅、VACE 参考图路线）；新增 `docs/wan21-13b-community.md`
- 更新 `examples/quanttide-create-lab`：新增 `src/cli`（run-shot，Rust）——跑一镜视频生成实验，产物与 run.md 自动落档 experiments/
- 注册子模块：`examples/quanttide-create-lab`（quanttide-create-lab，创意工作实验室），仓库初始化为骨架，实验室元仓双登记
- 初始化：量潮创意工作 领域第二大脑骨架（README、AGENTS、CHANGELOG、LICENSE）
