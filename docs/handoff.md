> **归档 / 已过时：** 本文仅保留早期决策记录，不是 1.1.0 需求。当前方向只支持浅色/深色；不得恢复系统模式、可见对比度警告或旧工具栏/省略号菜单要求。请先阅读 `docs/README.md` 与根目录发布文档。

# LINUX SB 外观主题插件接力说明

## 目标

为 `linux.sb` / `bbs1org` 开发一个原生外观主题插件。插件借鉴成熟主题编辑器的交互方式，但界面、名称、代码和文案均不使用 Codex 品牌。

最终交互原型：`linux-sb-theme-plugin-prototype.html`

## 已确认的产品决策

- 使用论坛原生插件，不做油猴脚本。
- 配置保存到论坛账号，登录后跨设备同步。
- 插件在用户菜单新增“外观主题”，不覆盖论坛原有的“我的主题”。原有“我的主题”指用户发布的帖子。
- 页面沿用论坛顶部导航、主内容区和右侧用户卡片的原生双栏布局。
- 支持 `跟随系统 / 浅色 / 深色` 三种模式。
- 浅色和深色共用一个编辑面板。点击模式按钮后原位切换配置，不上下堆叠两个面板。
- 修改时即时预览，只有点击“保存并同步”才写入账号。
- “撤销未保存修改”恢复进入页面时的已保存配置。
- 不支持壁纸、背景图片、角色主题或外链图片。
- 不显示任何 Codex 名称、图标、徽章或品牌标签。

## 信息架构

默认打开“常用设置”，旁边是“高级设置”。

### 常用设置

只显示 7 个高频选项：

1. 强调色
2. 背景
3. 前景
4. UI 字体
5. 代码字体
6. 半透明侧栏
7. 对比度

### 高级设置

进入高级设置后显示六个分类，共 54 个细项：

- 基础配色：强调色、强调悬停、强调柔和色、页面/面板背景、文字层级、焦点环。
- 页面与卡片：导航栏、输入区、边框、侧栏透明、圆角、阴影、界面密度。
- 帖子列表：悬停背景、分隔线、标题、元信息、头像占位、版块/置顶/高亮标签。
- 阅读内容：正文、链接、引用、行内代码、代码块、表格表头、图片圆角。
- 状态标签：成功、危险、警告、信息及各自柔和背景。
- 排版细节：UI/代码字体、字号、正文行高、代码字号、动画、遮罩和反色层。

常用设置和高级设置编辑同一份主题数据。常用字段改变时，应更新对应高级字段或重新推导关联值。

## 操作层级

常驻操作只保留：

- 模式：跟随系统、浅色、深色
- 编辑层级：常用设置、高级设置
- 主操作：导入主题
- 底部：撤销未保存修改、保存并同步

低频操作收进预设旁的 `...` 菜单：

- 导出主题
- 复制浅色配置到深色，或根据当前模式显示对应复制方向
- 恢复当前主题默认值

“导入主题”是高频操作，必须直接显示，不能藏进更多菜单。

## 实时预览

- 桌面端右侧显示论坛缩略预览。
- 预览不提供“列表 / 阅读 / 表单”手动按钮。
- 预览根据当前高级分类自动切换：帖子列表类显示列表，阅读内容/排版显示阅读页，页面与卡片显示表单。
- 常用设置默认显示帖子列表预览。
- 移动端将预览折叠到设置项下方，或提供可展开的“查看预览”，避免挤压编辑区。

## 推荐插件架构

暂定插件 ID：`appearance_theme`。可调整，但所有 PHP、CSS、JavaScript、数据库表、存储键和自定义属性必须使用同一前缀。

插件保持为官方要求的单文件：

```text
app/plugins/appearance_theme/plugin.php
```

建议 manifest：

```php
return [
    'id' => 'appearance_theme',
    'name' => '外观主题',
    'version' => '1.0.0',
    'description' => '自定义论坛浅色和深色外观，并同步到账号。',
    'author' => 'your-name',
    'assets' => [
        'css' => 'appearance_theme_css',
        'js' => 'appearance_theme_js',
    ],
    'hooks' => [
        'user.menu_links' => 'appearance_theme_menu_links',
        'page.head' => 'appearance_theme_page_head',
    ],
    'routes' => [
        'appearance_theme' => 'appearance_theme_page',
    ],
    'install' => 'appearance_theme_install',
    'uninstall' => 'appearance_theme_uninstall',
];
```

## 数据结构

推荐独立表 `plugin_appearance_theme_users`，每个用户一条记录：

```text
id          主键
user_id     用户 ID，唯一索引
mode        system | light | dark
light_json  浅色完整配置 JSON
dark_json   深色完整配置 JSON
updated_at  更新时间
```

- 使用 `app_db_create_table()` 和 `app_db_create_index()`。
- 保存使用 `app_db_upsert()`。
- 配置读取时集中补默认值并严格归一化。
- 卸载默认保留用户主题数据更稳妥；若实现删除数据选项，只能删除插件自有表。

## 页面加载流程

1. 用户访问任意页面。
2. `page.head` 查询当前登录用户的主题配置，单请求内缓存。
3. 固定模式直接输出对应 CSS 变量。
4. 跟随系统模式输出浅色变量，并在 `prefers-color-scheme: dark` 中输出深色变量。
5. 未登录、无配置或配置无效时，不输出覆盖样式，使用论坛默认主题。
6. 插件停用后自动回到论坛默认外观。

避免普通请求使用外部资源、文件写入或多次数据库查询。

## CSS 映射

论坛核心变量包括：

```text
--bg --panel --line --line-soft
--text --text-muted --text-subtle --text-disabled
--brand --brand-hover --brand-soft --focus-ring
--success --success-soft --danger --danger-soft
--warning --warning-soft --info --info-soft
--inverse --inverse-border --inverse-text
--backdrop --shadow-base --shadow-medium
--font-size-xs --font-size-sm --font-size-md
--font-size-lg --font-size-xl --font-mono
--radius --radius-sm --transition-normal
```

高级设置还需要插件前缀变量，以覆盖论坛组件的细节，例如：

```text
--appearance-theme-nav-bg
--appearance-theme-input-bg
--appearance-theme-post-hover
--appearance-theme-post-divider
--appearance-theme-post-title
--appearance-theme-post-meta
--appearance-theme-quote-border
--appearance-theme-code-bg
--appearance-theme-code-text
--appearance-theme-table-head
--appearance-theme-sidebar-opacity
```

通过插件固定 CSS 将这些变量应用到具体核心选择器。避免使用无范围的通用覆盖，除非该变量本身就是全站主题变量。

## 导入导出

- 建议使用带版本号的 JSON：`schema_version`、`name`、`light`、`dark`。
- 导入必须验证 JSON 类型、字段白名单、颜色格式、数字上下限、字体白名单和最大文件大小。
- 不接受 CSS 字符串、HTML、JavaScript、远程 URL 或任意选择器。
- 导入先进入草稿并实时预览，用户点击保存后才写入账号。
- 导出不得包含用户 ID、用户名、Token 或其他账号信息。

## 安全与可访问性

- 保存路由只接受 POST，调用 `require_post()`，表单包含 `form_token()`。
- 页面先调用 `need_login()`。
- 所有输出使用 `h()`。
- 文字与背景在保存前执行 WCAG 对比度检查。主要正文建议至少 4.5:1，大字号至少 3:1。
- 不合格时阻止保存并明确指出字段，不静默修正用户颜色。
- 所有数值设置必须有上下限，字体使用白名单，不允许任意 CSS 注入。
- 支持键盘操作、焦点可见状态以及 `prefers-reduced-motion`。

## 验证重点

- PHP 8.1 语法与 SQLite、MySQL、PostgreSQL 兼容。
- 安装、重复安装、启用、停用和卸载。
- 新用户默认配置、旧配置缺字段、非法 JSON、颜色边界和数值边界。
- 三种模式在刷新、跨页、重新登录和跨设备后的行为。
- 首页、帖子页、个人页、表单页、弹窗、通知、代码块、表格和移动端。
- 不增加无必要的循环查询，普通页面最多一次主题配置查询。
- 完成后运行 `php -l app/plugins/appearance_theme/plugin.php` 和 `git diff --check`。
