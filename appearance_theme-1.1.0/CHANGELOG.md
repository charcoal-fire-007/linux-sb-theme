# 更新日志

本项目遵循语义化版本。最终本地制品已经完成；未执行的外部发布操作不会写成已完成。

## [1.1.0] - 待发布

> 开发、最终发布前验证、16 文件发布包重建与完整性核验均已完成；当前候选停在外部发布之前。

### 候选身份与产品边界

- plugin ID 为 `appearance_theme`，manifest 版本为 `1.1.0`，原生单文件 PHP 形态不变。
- 内部主题数据保持 schema `2`；浅色和深色每种模式均恰好包含 27 个字段。
- 后台插件卡片为 2 个 hooks、4 个 routes；已移除 `content.before_delete`。
- 只提供浅色和深色，不提供系统模式。
- 固定 6 套内置预设及其顺序不变：`default`、`slate`、`paper`、`blackout`、`typora_docsify`、`mist_blue`。
- 内置预设与“我的配色”、每账号最多 20 套个人配色、主保存草稿语义和严格 schema 1 → schema 2 兼容迁移保持不变。
- 继续拒绝任意 CSS、HTML、JavaScript、选择器、URL、路径、图片、壁纸和背景资源能力。
- portable JSON 顶层字段仍必须恰好为 `schema_version`、`name`、`light`、`dark`，保持纯配色格式，不具有任何字体能力。

### 账号级自定义 UI 字体

- 新增账号级自定义 UI 字体：每个账号最多保存一个字体，再次上传使用替换语义。
- 只接受 WOFF2，单个原始文件最大 2 MiB（2097152 字节）。
- 服务端执行严格 WOFF2 结构校验，拒绝损坏、不完整、伪装或超限文件，而不是只信任扩展名、MIME 或简单文件头。
- 自定义字体只作用于基础 UI 字体，不作用于“帖子代码字体”；代码字体能力和字段保持独立。
- 字体字节以 Base64 保存在数据库中，可随账号数据库同步、备份和恢复。
- 新增私有、会话绑定的字体内容路由；字体不作为公共静态资源发布，并支持已验证的私有 `200` 与条件请求 `304`。
- 新增 `plugin_appearance_theme_fonts` 表，每个账号最多一条字体记录。
- `plugin_appearance_theme_users` 和 `plugin_appearance_theme_schemes` 均新增 `light_custom_font`、`dark_custom_font` 引用列。
- schema 2 的每模式 27 个主题字段不变；字体字节、字体引用和重建标记均不扩展主题 JSON 字段集。
- portable JSON 永远不包含字体字节、字体文件名、字体名称、哈希、内部 ID、私有路由 URL、`@font-face`、字体引用或 `stream_length`。
- `stream_length` 是上传时保存的严格重建标记。缺少有效 `stream_length` 的旧字体行会 fail closed，必须重新上传。
- 上传字体的用户必须拥有在目标站点使用和托管该字体的权利；插件不授予字体权利，也不替用户取得许可证。
- 用户上传字体只属于账号数据库数据，禁止进入源码、分享正文、发布目录、截图素材或其他公开发布制品。

### WOFF2 解码器与进程边界

- 严格校验和重建使用受信任的外部 WOFF2 解码器或 FontTools；PHP 必须可使用 `proc_open`。
- `APPEARANCE_THEME_WOFF2_DECODER` 必须指向绝对可执行文件。
- Unix 自动候选仅限 `/usr/bin/woff2_decompress`、`/usr/local/bin/woff2_decompress`、`/usr/bin/fonttools`、`/usr/local/bin/fonttools`；不执行 `PATH` 查找。
- Windows 没有自动候选。环境变量必须设置在实际 IIS/Apache/PHP 服务环境中，修改后必须重启服务。
- Windows 只接受本地盘符限定的绝对 `.exe`，例如 `C:\Program Files\woff2\woff2_decompress.exe` 和 `C:\Python313\Scripts\fonttools.exe`。
- 相对路径、仅依赖 `PATH` 的名称、UNC 路径、`.bat` 和 `.cmd` 均不支持。
- 服务身份必须拥有解码器执行权限和临时目录创建/删除权限；Windows `sys_temp_dir` ACL 应保持私有。
- `proc_open` 使用参数数组，不经过 shell；每次使用随机私有临时目录，输入文件在平台支持时设为 `0600`。
- 解码时限为 8 秒，SFNT 输出上限为 32 MiB；任何配置、执行、超时、超限或结构错误都 fail closed。
- 普通页面加载不调用解码器。插件发布包不捆绑解码器或 FontTools。

### 精确外键迁移与生命周期

三张插件表无论既有还是全新创建，都必须各自拥有且只拥有一个单列外键：

```text
user_id -> app_users(id) ON DELETE CASCADE
```

- 无外键约束的既有表会迁移到该精确形状。
- 孤儿行只在无约束既有表迁移期间删除。
- 复合外键、重复外键、错误删除动作、错误父表、错误父列或额外外键形状一律 fail closed。
- SQLite 按精确列清单执行事务性重建；PostgreSQL 使用事务；MySQL 按表实现可安全重试的迁移。
- 账号删除由数据库级联完成，插件停用时仍有效，因此删除 `content.before_delete` hook。
- 当前本地宿主在同版本 sync 时不会运行插件 `install`；新增表、列和外键迁移需要停用并重新启用插件，并在升级后显式检查精确结构。

### 当前验证结果

- PHP 单元测试：`OK 268 checks`。
- SQLite：`SQLITE OK 89 checks`。
- MySQL 8.4：`MYSQL OK 89 checks`。
- PostgreSQL 17：`PGSQL OK 89 checks`。
- 提取 JavaScript 的 `node --check`：通过。
- 后台插件卡片确认 2 个 hooks、4 个 routes，且无 `content.before_delete`。
- 完整生命周期验证在当前源码哈希 `9b29ab63…` 下通过。
- 最近一次前端变更：（1）高级设置不再默认展开首个分组，点击后四组全部收起、可分别展开/收起；（2）移除页面底部“有未保存修改 / 尚未保存到账号 / 需要保存以升级账号配色”状态文字及元素，未保存状态改由保存按钮可用性与离开页面时的 `beforeunload` 确认弹窗承担；（3）“我的配色”的“重命名 / 删除”不再固定在网格左下角，改为内联渲染在被选中的个人配色卡片正下方，未选中不显示、随所选卡片显示，重命名编辑器也在同一卡片下方替换这两个按钮；（4）删除代码/行内代码/引用字段上误导性的“启用 Markdown 渲染后显示…”提示（对 linux.sb 只读核实其引擎会渲染 <pre><code>/<code>/<blockquote> 且无语法高亮库，这些字段本就生效）；（5）统一基础设置右列控件对齐：数字单位（px）移入输入框内右侧、字体行下拉填满且按钮右对齐，颜色/字体/字号/密度各行控件右边缘一致。
- 上述变更通过针对性前端回归 `disclosure-regression-report.json`、`footer-check-report.json` 与 `inline-actions-report.json`（均为 Playwright chromium、外部请求全部中止）：高级设置四组默认收起且逐组独立展开；底部无状态文字，编辑后保存启用、放弃修改后禁用、`beforeunload` 仅在有未保存修改时触发；重命名/删除内联渲染于选中卡片正下方、随选择切换、重命名编辑器就地替换；1280/960/375/320 px 无横向溢出、控制台错误 0，且不修改已保存账号状态。
- 真实 HTTP 服务器字体生命周期（紧邻前一候选后端证据，本次前端变更未改动后端逻辑）：有效上传与重建、私有 `200`/`304`、匿名/错误哈希/旧哈希/已删除字体路由 `404`、损坏 Brotli `422`、无效或超限上传 `422`、替换、删除，以及完整数据库基线恢复。

### 历史浏览器与视觉证据

- 由于本次“高级设置默认收起”变更改动了 JavaScript，当前 JavaScript 与既有 Chrome 151/Edge 151 浏览器报告及视觉报告对应的候选**不再逐字节一致**（48724 对 49446 字节）。
- 因此这些报告只作为历史回归背景，不再是当前 JavaScript 的 byte-identical 证据，也没有针对当前候选重跑，不得表述为已重跑。
- 历史 Chrome 151 和 Edge 151 报告各覆盖 16 个被阻断的外部请求、0 个页面错误，以及上传、替换、自定义字体宽度、私有 `200`/`304`、损坏字体 `422`、删除和 JSON 导入/导出。
- 历史视觉报告记录 6 个被阻断的外部请求、0 个错误；1280、960、375、320 px 均无横向溢出，对应操作高度为 30、30、44、44 px。
- 7 张规范截图捕获主题视觉，本次 disclosure 变更不影响，尺寸与哈希仍未改变。

### 当前权威源指标

- 插件源码：170524 字节，SHA-256 `9b29ab6392ca50a460a50a0c1768bb59d4311a0b4451c5a847d16064e4bce0cf`，LF-only。
- fenced share body：170535 字节，`<= 200000`，剩余 29465 字节。
- 提取 CSS：48932 字节，SHA-256 `484a068f4d11b4d33fb7c9b2f3ad64674004d576d998ca84f5f7e8093047c3d7`。
- 提取 JavaScript：48724 字节，SHA-256 `0fafe685a21d4d77b7c1e8143e8c598ad7b4cf3d741eb8e468e53de3d4fe4b58`。
- 部署后的聚合资产可能因宿主包装器而有不同字节数或哈希；上述指标只针对当前权威源和直接提取资产。
- 最终 16 文件发布目录需按当前权威源哈希重建并重新生成 `SHA256SUMS.txt`，再核对四份源码逐字节一致并通过完整性审计。这些本地制品不表示已经执行 bbs1org“分享”。

### 当前账号基线

- Typora Docsify（用户自行保存，测试未覆盖）。
- 浅色模式。
- 字体行 0。
- 字体引用 0。
- 三张插件表均为精确的单列 `user_id -> app_users(id) ON DELETE CASCADE`，共 3 个精确级联。

### 内置字体与第三方边界

- 仅内嵌 Fontsource `5.3.0` 的 Poppins 400/600 normal Latin WOFF2（data URL），遵循 SIL Open Font License 1.1；为满足 bbs1.org 官方分享的体积上限，移除了原内嵌的 JetBrains Mono 代码字体，代码字体改为回退系统等宽或用户上传字体，内置预设代码字体改用 Fira Code。
- 账号上传字体与上述随插件嵌入字体严格分离：前者在站点数据库中按账号私有存储，后者属于插件自带第三方资源。
- Blackout 与 Mist Blue 上游 MIT、Typora Docsify 上游未声明许可证等既有来源、适配和许可证说明不变。
- 插件整体许可证、免费/付费、源码公开、生产部署和用户上传字体治理决定保持未决；本次功能和验证不替用户作出决定。

### 发布边界

- 尚未点击 bbs1org“分享”，未登录、发帖、上传或修改公共 Linux.SB/bbs1.org，也未执行生产安装。
- 自动化和文档工作必须停止在任何对外发布动作之前。
- 开发、最终发布前验证、发布包重建与完整性核验已经完成，外部发布继续阻断。

## [1.0.1] - 较早的本地测试里程碑

- 形成 bbs1org 原生单文件插件基础实现。
- 建立早期浅色/深色编辑、内置预设、个人配色、账号保存、严格 JSON 和实时预览流程。
- 该里程碑不等同于 1.1.0 发布验证。
