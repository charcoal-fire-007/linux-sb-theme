# 第三方来源说明

## 用户上传的账号字体不属于随插件分发的第三方内容

`appearance_theme` 1.1.0 支持每个账号上传一个自定义 UI 字体。用户上传字体与下述随插件源码嵌入的第三方字体严格分离：

- 只接受 WOFF2，最大 2 MiB；
- 字体以 Base64 保存在站点数据库中；
- 字体通过当前登录会话授权的私有路由提供；
- 再次上传替换该账号旧字体；
- 只作用于基础 UI 字体，不作用于帖子代码字体；
- 不进入 portable JSON；
- 不进入 `plugin.php`、bbs1org 分享正文、发布目录、安装包或发布截图素材。

上传者必须拥有在目标站点使用和托管相应字体的权利。插件不向上传者授予字体权利，不替上传者取得许可证，也不把用户上传字体再分发为插件随附内容。站点运营者应自行制定并执行上传字体的使用权确认、投诉和删除流程。

因此，本文件下述归属只覆盖插件实际随源码提供或作为内置预设研究来源的第三方内容，不覆盖任何用户上传字体。

## 外部 WOFF2 decoder / FontTools 不属于随插件分发的第三方内容

账号字体上传的安全重建检查依赖站点服务器上由管理员独立提供、可信的外部 WOFF2 decoder（例如 `woff2_decompress`）或 FontTools。`appearance_theme` 插件源码、分享正文和发布包不再分发、捆绑或安装任何 decoder、FontTools/Python package、可执行文件、二进制文件或命令包装器。

站点管理员必须自行选择和安装相应工具，并独立负责该工具及其依赖的许可证合规、安全更新、来源验证、服务账号执行权限和运行环境配置。这里对外部工具的兼容性说明不构成对其许可证的授予，也不把外部工具变成插件随附内容。

插件采用 fail closed 边界：服务器缺少可用 decoder 时，新字体上传不会被接受；数据库旧行若缺少或具有无效的 `stream_length` 重建标记，其字体不会被提供或启用，必须由有权用户在 decoder 正确配置后重新上传。这个外部部署前置条件与下文 Fontsource 字体不同：Poppins 和 JetBrains Mono 的指定 WOFF2 是插件源码中实际内嵌、随插件提供并由本文件保留完整 OFL-1.1 归属和许可证正文的字体资产。

## Blackout Theme

`appearance_theme` 的只读内置预设 `Blackout` 参考并重新映射了 Blackout Theme 的配色关系。

- 原作者：obscurefreeman（晦涩弗里曼）
- 主题页面：https://theme.typoraio.cn/theme/Blackout/
- 源仓库：https://github.com/obscurefreeman/typora_theme_blackout
- 上游许可证：MIT License
- 上游许可证文件：https://github.com/obscurefreeman/typora_theme_blackout/blob/main/LICENSE

本插件只把橙色强调、暖灰文字和炭黑表面映射到固定的 bbs1org 主题字段，没有捆绑上游完整 CSS、Typora 专用选择器、布局、截图或下载压缩包。

Blackout 使用插件的系统 UI 字体和系统等宽字体回退，没有专属字体依赖。本说明只记录 Blackout 上游来源及其 MIT 许可证，不自动决定 `appearance_theme` 插件整体许可证。

## Typora Docsify

`appearance_theme` 的第五套只读内置预设 ID 为 `typora_docsify`，显示名称为 `Typora Docsify`。

- 官方上游主题作者：Erimus-Koo
- 主题页面：https://theme.typoraio.cn/theme/Typora-Docsify/
- 源仓库：https://github.com/Erimus-Koo/theme_typora_docsify
- 上游模式：仅浅色
- 上游许可证状态：仓库及其 release 未声明许可证

本插件独立研究并映射公开可观察的配色事实到固定的 bbs1org 论坛语义字段。插件没有复制或再分发上游 CSS、LESS、Typora 选择器、截图、release 压缩包或其他主题源码。

插件中的 Typora Docsify 浅色是上述公开配色事实的论坛字段映射。插件作者制作的 Typora Docsify 深色是**非官方论坛适配**，不是 Erimus-Koo 或上游项目发布的深色主题。

由于上游未声明许可证，本说明不授予上游主题源码的额外权利，也不把上游主题许可证推定为任何开源许可证。

## Mist Blue

`appearance_theme` 的第六套只读内置预设 ID 为 `mist_blue`，显示名称为 `Mist Blue`。

- 官方上游主题作者：itworksig
- 主题页面：https://theme.typoraio.cn/theme/Mist-Blue/
- 源仓库：https://github.com/itworksig/typora-mist-blue
- 研究提交：`e640dbc91362f906be3f1ad7d5aeeb02f767f123`
- 上游模式：仅浅色，没有官方深色版本
- 上游许可证：MIT License
- 上游字体边界：没有捆绑字体二进制文件

本插件只研究并映射上游配色关系到固定的 bbs1org 论坛语义字段，没有复制或再分发上游 CSS、选择器、截图或下载归档。插件中的 Mist Blue 深色是独立制作的论坛适配，不是 itworksig 或上游项目发布的深色主题。

Mist Blue 复用本地可用的 `LXGW WenKai` 字体回退和插件已有的嵌入 JetBrains Mono；没有随该预设新增字体文件或远程请求。JetBrains Mono 的 OFL-1.1 归属及完整许可证正文使用下述现有内容。

本说明记录 Mist Blue 上游 MIT 来源边界，不重复粘贴第二份完整 MIT License。Mist Blue 的上游许可证不自动决定 `appearance_theme` 插件整体许可证。

## Fontsource 5.3.0 随插件嵌入字体

Typora Docsify 等内置体验使用以下来自 Fontsource `5.3.0`、作为 data URL 嵌入原生单文件 `plugin.php` 的字体。这些字体与账号数据库中的用户上传字体不是同一类资产。

### Poppins

- Fontsource 页面：https://fontsource.org/fonts/poppins
- 嵌入子集：Latin WOFF2
- 嵌入字重/样式：400 normal、600 normal
- Copyright 2020 The Poppins Project Authors
- 项目来源：https://github.com/itfoundry/Poppins
- 许可证：SIL Open Font License 1.1

### JetBrains Mono

- Fontsource 页面：https://fontsource.org/fonts/jetbrains-mono
- 嵌入子集：Latin WOFF2
- 嵌入字重/样式：400 normal
- Copyright 2020 The JetBrains Mono Project Authors
- 项目来源：https://github.com/JetBrains/JetBrainsMono
- 许可证：SIL Open Font License 1.1

三个随插件提供的 WOFF2 以 data URL 嵌入单文件 `plugin.php`，因此不需要独立字体二进制文件。插件不使用 Google Fonts，也不会为这些内置字体发起运行时远程字体请求。

完整 Source Han Sans 因体积超过 5.4 MB 未嵌入；中文、日文、韩文使用系统 CJK 字体回退。

Poppins 和 JetBrains Mono 共享的完整 SIL Open Font License 1.1 正文如下。

```text
This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

本字体许可证只适用于相应随插件嵌入的字体软件，不自动决定 `appearance_theme` 插件其余代码或整体的许可证，也不为用户上传字体提供授权。