# 外观主题设计文档索引

本目录只保存设计演进材料。生产实现、1.1.0 发布文档和测试证据分别以 `app/plugins/appearance_theme/plugin.php`、根目录 `README.md`、`RELEASE-CHECKLIST.md` 和 `TEST-REPORT.md` 为准。

## 文件状态

| 文件 | 状态 | 用途 |
|---|---|---|
| `prototype-v3.html` | **当前采用的历史视觉参考** | 参考整体信息层级、浅色/深色切换、三套预设、个人配色卡片、基础/高级同页结构和吸顶预览。它记录的是历史原型，不包含发布候选后来增加的 Blackout、Typora Docsify 与 Mist Blue，也不是发布制品或测试证据。 |
| `handoff.md` | **过时归档** | 早期接力说明，包含已废弃的系统模式、对比度警告和工具栏方案。只用于追溯。 |
| `prototype.html` | **过时归档** | 第一版原型，含系统模式和旧交互。不得作为实现需求。 |
| `prototype-v2.html` | **过时归档** | 第二版原型，含系统模式、工具栏和旧信息架构。不得作为实现需求。 |

## 1.1.0 不可回退的产品约束

- bbs1org 原生插件，只支持浅色、深色；**不得恢复“跟随系统”**。
- manifest 为 `1.1.0`，主题 schema 为 `2`。
- 发布候选恰好有 6 套内置预设，顺序为 `default`、`slate`、`paper`、`blackout`、`typora_docsify`、`mist_blue`；每个账号最多 20 套个人配色。
- `prototype-v3.html` 仍保持“三套预设”的历史原型状态；评审发布行为时必须以六套预设实现和根目录发布文档为准，不应为追平发布版而改写归档原型。
- Blackout 浅色沿用论坛默认，深色按上游 Blackout 配色关系映射；上游采用 MIT License。Blackout 使用系统字体/系统等宽字体，没有专属字体依赖。
- Typora Docsify 官方上游是 Erimus-Koo 制作的仅浅色主题，仓库及 release 未声明许可证。插件只独立映射公开配色事实，不复制上游 CSS、LESS、选择器、截图或压缩包；插件作者制作的深色是非官方论坛适配。
- Typora Docsify 使用 Fontsource 5.3.0 的 Poppins 400/600 normal Latin WOFF2 和 JetBrains Mono 400 normal Latin WOFF2，均为 OFL-1.1，并已嵌入单文件源码。
- Mist Blue 上游由 itworksig 发布，来源为 https://theme.typoraio.cn/theme/Mist-Blue/ 与 https://github.com/itworksig/typora-mist-blue ，研究提交为 `e640dbc91362f906be3f1ad7d5aeeb02f767f123`，采用 MIT License，仅有浅色且没有捆绑字体；插件深色是独立论坛适配，只做固定字段映射，不复制上游 CSS、选择器、截图或归档。
- Mist Blue 复用本地 LXGW WenKai 回退和既有嵌入 JetBrains Mono，不新增字体面或远程请求；固定 CSS 仍恰好为 3 条 `@font-face`。
- 完整 Source Han Sans 因超过 5.4 MB 未嵌入，使用系统 CJK 回退；不使用 Google Fonts 或运行时远程字体请求。目标单文件制品不需要独立字体二进制文件，因为字体已嵌入；最终发布目录已确认不含独立字体二进制文件。
- “另存为新配色”先进入草稿，页面主“保存”才同步账号。
- 个人配色使用直接“重命名”“删除”控件；1.1.0 不使用省略号或更多菜单。`prototype-v3.html` 如未完整表现这些控件，以该发布要求为准。
- 基础/高级设置位于同一页面，使用吸顶实时预览。
- 预览不得恢复仅用于示意的 `未读通知` 样本；真实论坛未读/危险主题映射与“未读通知与危险操作色”设置必须保留。
- 干净持久化状态的页脚状态文字为空并隐藏空状态 `span`，主保存禁用；`有未保存修改`、`尚未保存到账号` 和迁移消息仍按状态显示。
- 严格 JSON，不允许 CSS、HTML、JavaScript、选择器、URL、图片或外部资源入口。
- **不得恢复可见对比度比值/警告 UI**。无障碍通过发布测试验证。
- **不得恢复旧工具栏要求**，也不得把导入、导出、重命名、删除重新收进省略号菜单。

历史文件顶部的归档提示是状态标记，不改写其原始设计内容。需要实现或评审时，先看根目录发布文档，再把 `prototype-v3.html` 作为历史视觉参考使用。
