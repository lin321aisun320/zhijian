<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.jpg">
  <img src="assets/hero-light.jpg" alt="纸间 — 本地优先的 Android 小说与漫画阅读器" width="100%">
</picture>

<br>

[![最新版本](https://img.shields.io/github/v/release/linsunai/zhijian?style=flat-square&label=最新版本&color=d98a9e)](https://github.com/linsunai/zhijian/releases/latest)
[![下载](https://img.shields.io/github/downloads/linsunai/zhijian/total?style=flat-square&label=下载)](https://github.com/linsunai/zhijian/releases)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white)](#下载安装)
[![Kotlin](https://img.shields.io/badge/Kotlin-Compose-7f52ff?style=flat-square&logo=kotlin&logoColor=white)](#技术栈)
[![更新日志](https://img.shields.io/badge/更新日志-132%20个版本-d98a9e?style=flat-square)](#更新与发布)

<br>

[![下载最新版本](https://img.shields.io/badge/下载-最新版本%20APK-d98a9e?style=for-the-badge&logo=android&logoColor=white)](https://github.com/linsunai/zhijian/releases/latest)
[![更新日志](https://img.shields.io/badge/更新日志-全部版本-5b5560?style=for-the-badge)](https://github.com/linsunai/zhijian/releases)
[![问题反馈](https://img.shields.io/badge/问题反馈-Issues-6b7280?style=for-the-badge&logo=github&logoColor=white)](https://github.com/linsunai/zhijian/issues)

<br>

[关于纸间](#关于纸间) · [为什么是纸间](#为什么是纸间) · [界面一览](#界面一览) · [功能](#功能) · [支持格式](#支持格式) · [下载安装](#下载安装) · [技术栈](#技术栈) · [未来计划](#未来计划) · [致谢](#致谢)

</div>

---

## 关于纸间

<img src="assets/icon.png" width="112" align="right" hspace="18" vspace="6" alt="纸间图标">

「纸间」是一款本地优先的 Android 小说与漫画阅读器。EPUB、TXT、FB2、PDF、CBZ、Markdown、HTML 与漫画图片文件夹都被收进同一个书架，由同一个阅读器在文字页与图片页之间自然切换——它有纸质书的翻页节奏与纸面质感，也保留了数字阅读该有的便利。

书库、阅读进度、书签、笔记与阅读统计都留在这台设备上：不需要注册账号，没有广告、埋点或第三方追踪 SDK。只有你主动使用的 Bangumi 追书、豆瓣 / Bangumi 资料匹配、WebDAV 备份与同步、云端书库才会联网。

<br clear="right">

- **平台**：Android 8.0 及以上（minSdk 26 / targetSdk 35）
- **技术栈**：Kotlin · Jetpack Compose · Material 3 · Room · Coil · OkHttp
- **当前版本**：[v0.16.16](https://github.com/linsunai/zhijian/releases/latest)
- **安装包**：单个 APK，约 38 MB

## 为什么是纸间

| 把书留在本机 | 文字与漫画，同一个书架 | 安静而细致的阅读 |
| --- | --- | --- |
| 书库、进度、书签、笔记、统计全部存在本机。没有账号体系，也没有需要登录才能用的功能；备份、同步与联网全由你主动触发。 | EPUB、TXT、FB2、PDF、CBZ、Markdown、HTML 与图片文件夹统一入库；详情、书堆、切换书、朗读与阅读进度对文字和漫画一视同仁。导入 PDF 会逐页渲染成图片，直接按漫画阅读。 | 四种翻页模式、字号行距边距字体纸色可调、正文简繁转换、目录与全文搜索、书签自动摘录、句级高亮朗读与点句起读、自动阅读，每一处都为了让「读下去」这件事更顺。 |

## 界面一览

<table>
<tr>
<td align="center" width="33%"><img src="assets/screens/shelf.jpg" width="230" alt="书架"><br><b>书架</b><br><sub>继续阅读、分类筛选、在读进度与书脊布局</sub></td>
<td align="center" width="33%"><img src="assets/screens/reader.jpg" width="230" alt="文字阅读"><br><b>文字阅读</b><br><sub>纸面质感、翻页模式、目录与进度</sub></td>
<td align="center" width="33%"><img src="assets/screens/manga.jpg" width="230" alt="漫画阅读"><br><b>漫画阅读</b><br><sub>日漫 / 漫画 / 条漫方向，画面自适应</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/screens/drawer.jpg" width="230" alt="个人主页"><br><b>个人主页</b><br><sub>最近在读、阅读统计与书库速览</sub></td>
<td align="center"><img src="assets/screens/tts.jpg" width="230" alt="朗读跟随"><br><b>朗读跟随</b><br><sub>逐句高亮、点句起读、A-B 复读与定时</sub></td>
<td align="center"><img src="assets/screens/reader-settings.jpg" width="230" alt="阅读设置"><br><b>阅读设置</b><br><sub>字号、行距、边距、字体与背景纸色</sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" width="26%"><img src="assets/screens/manga-settings.jpg" width="200" alt="漫画设置"><br><b>漫画设置</b><br><sub>阅读方向、适应屏幕、画面增强、双页跨页、长按放大、横屏</sub></td>
<td align="center" width="74%"><img src="assets/screens/manga-spread.jpg" width="640" alt="双页跨页"><br><b>双页跨页</b><br><sub>日漫方向右起第一页，整格翻页并同步页码定位</sub></td>
</tr>
</table>

> 截图中的《纸上星河》《小城书店》《山河旧梦》《夜航》《夏夜》为本项目原创示例内容，仅作界面展示；《古文观止·选》为公版古文。

## 功能

### 文字阅读

| 能力 | 说明 |
| --- | --- |
| 翻页模式 | 上下滚动、分页、覆盖、仿真四种；翻页动画与手势可调 |
| 排版 | 字号、行距、左右边距、字体（文楷 / 等宽）、背景纸色与阅读页压暗 |
| 正文处理 | 原文 / 繁→简 / 简→繁三种正文繁简模式 |
| 目录与搜索 | 章节目录、正文全文搜索、书签与笔记面板 |
| 书签与笔记 | 书签自动摘录所在段落前 80 字，可在书签面板里回看与跳转 |
| 进度 | 进度条拖动预览、页眉页脚信息、上下章切换、跨会话续读 |
| 阅读手势 | 点击区域可自定义（上下 / 左右 / 自定义分区）、音量键翻页、点击翻页动画 |
| 自动阅读 | 按固定间隔自动翻页，或按速度档位连续滚动 |

### 朗读

| 能力 | 说明 |
| --- | --- |
| 系统朗读 | 调用系统 TTS，支持语速、音色与按角色分配语音 |
| 句级高亮 | 逐句高亮并自动跟随（滚动、分页、覆盖 / 仿真都支持） |
| 点句起读 | 朗读过程中点击任意句子，从该句继续往下读 |
| A-B 复读 | 任意两句之间循环复读，可随时设起点与停止 |
| 睡眠定时 | 定时停止朗读，适合睡前收听 |
| 后台续读 | 退出阅读页后通过前台服务继续朗读，回到应用即可继续跟随 |

### 漫画阅读

| 能力 | 说明 |
| --- | --- |
| 阅读方向 | 日漫（右起）、漫画（左起）、条漫（上下滚动）；横屏阅读可按书或全局开启 |
| 画面适配 | 适合整页 / 适合宽度；画面增强（关 / 清晰 / 柔和）；画面压暗 |
| 智能处理 | 智能去边、自动补页、自动拆分横页（横向跨页第一次点击先看右半） |
| 双页跨页 | 关 / 自动（屏宽 ≥ 600dp）/ 开；整格翻页并保持页码定位一致 |
| 缩放交互 | 双击缩放、双指缩放、长按临时放大 1.75 倍（松手还原） |
| 上下栏 | 按当前页画面亮度自动切换深浅文字与遮罩，浅色页面不再压灰 |
| 状态浮层 | 页脚参数条（页码、比例、时间、电量、可选实时帧率）与 30–100% 透明度 |
| 条漫自动滚动 | 可调滚动距离，触摸后自动暂停并在设定时间后恢复 |
| 加载与预取 | 相邻页提前预取；图片 15 秒超时并自动重试 |
| 翻页动画 | 无 / 淡入 / 滑动；点击任意位置翻页与点击区域可配置 |

### 书架、书堆与详情

| 能力 | 说明 |
| --- | --- |
| 书架 | 全部 / 在读 / 清单 / 未读 / 已读完筛选；继续阅读卡片；封面网格、列表、书脊三种布局；排序与多选 |
| 书堆 | 把多本书归为一个书堆，牌堆式滑动换书、风扇形书堆条与切换书面板，文字与漫画混排 |
| 个人主页 | 抽屉内的最近在读、阅读统计（本周阅读、连续天数、每日目标、7 日趋势）、书库速览与快速入口 |
| 书籍详情 | 简介 / 目录 / 书评 / 系列四个标签页，显示格式、进度与统计 |
| 追书与匹配 | 豆瓣 / Bangumi 资料匹配，匹配后展示动画化、改编、平台、话数等；Bangumi 登录后同步收藏与进度 |
| 回收站 | 删除的书、封面与插图进入回收站，可恢复 |

### 导入、存储与 EPUB 工具

| 能力 | 说明 |
| --- | --- |
| 多格式导入 | EPUB、TXT、FB2、PDF、CBZ / ZIP、Markdown、HTML、图片文件夹；重复导入先判重再跳过 |
| TXT 编码 | 自动识别 GBK / UTF-8 / UTF-16 |
| PDF 导入 | 逐页渲染为图片按漫画书入库，上限 1500 页 / 1.5 GB；渲染进度可取消，加密或损坏会明确提示 |
| EPUB 工具 | 内置 EPUB 编辑器与制作工具，可改写资料、正文与插图并导出新的 EPUB |
| 备份 | 流式导出 JSON 备份；导入支持合并或覆盖恢复；Android 11+ 使用待发布写入，失败可回滚 |
| 系统集成 | 从文件管理器直接「打开方式」导入；返回键行为、保持亮屏、朗读前台服务 |

### 同步与联网

| 能力 | 说明 |
| --- | --- |
| WebDAV 备份 | 上传 / 下载备份文件，支持网络要求与自定义路径 |
| 阅读进度同步 | 云端 `zhijian-sync.json` 按最后阅读时间合并；ETag 冲突自动重试，拉取后同步本机进度 |
| 云端书库 | 通过 PROPFIND 列目录，按需下载 EPUB / TXT / CBZ / PDF / FB2 / MD / HTML 并导入 |
| 联网边界 | 仅资料匹配、追书、WebDAV 与更新检查会访问网络，全部由你主动使用 |

## 支持格式

| 格式 | 扩展名 | 阅读方式 | 说明 |
| --- | --- | --- | --- |
| EPUB | `.epub` | 文字 / 漫画 | 读取封面、目录与插图；支持内置编辑器 |
| TXT | `.txt` | 文字 | 自动识别 GBK / UTF-8 / UTF-16 |
| FB2 | `.fb2` | 文字 | 支持嵌套章节 |
| Markdown / HTML | `.md` `.markdown` `.html` `.htm` `.xhtml` | 文字 | 作为章节书导入 |
| PDF | `.pdf` | 漫画（逐页渲染） | 每页渲染为图片阅读，保留翻页、条漫与去边能力 |
| CBZ / ZIP | `.cbz` `.zip` | 漫画 | 漫画图片包，按文件名自然排序 |
| 图片文件夹 | 文件夹 | 漫画 | 从文件夹导入，可重新导入更新 |

MOBI、AZW3、CBR 暂不支持，请先转换为 EPUB 或 CBZ。

## 下载安装

1. 在 [Releases](https://github.com/linsunai/zhijian/releases/latest) 下载最新的 `zhijian-<版本>.apk`。
2. 安装到 Android 8.0 及以上设备；首次安装需在系统设置里允许安装未知来源应用。
3. 首次启动后，点书架右上角的导入按钮选择书籍，或从文件管理器里用「打开方式」选择纸间。

## 更新与发布

- 本仓库发布 Android 安装包与自动更新清单 `update.json`（见每个 Release 的附件）。
- 应用内「设置 → 关于与更新日志 → 检查更新」会读取最新 Release 的 `update.json`，下载完成后调起安装。
- 应用内更新日志收录 132 个版本（0.2.0–0.16.16，含 0.15 全系列）；每个版本的改动也附在对应的 GitHub Release 页。
- 卸载前请先在「设置 → 阅读行为 → 数据 → 导出备份」导出备份。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 语言 | Kotlin（Java 17 目标） |
| 界面 | Jetpack Compose · Material 3 · Compose Pager / Lazy 列表 |
| 存储 | Room 2.6.1（KSP）· 本地文件与设置存储 |
| 图片 | Coil 2.7.0（内存 / 磁盘缓存与相邻页预取） |
| 网络与序列化 | OkHttp 4.12.0 · kotlinx.serialization 1.7.3 · 手动重定向与可信域名校验 |
| 系统 | Android 8.0+（minSdk 26 / targetSdk 35）· TTS · 前台服务 · 系统文件打开 |

```mermaid
flowchart LR
    A["EPUB / TXT / PDF / CBZ / 图片"] --> B["导入与解析"]
    B --> C[("Room 本地书库")]
    C --> D["书架 / 书堆 / 详情"]
    C --> E["文字阅读器"]
    C --> F["漫画阅读器"]
    E --> G["朗读 / 自动阅读 / 书签笔记"]
    F --> H["双页跨页 / 缩放 / 亮度自适应"]
    C <--> I["WebDAV 备份 · 进度同步 · 云端书库"]
```

## 未来计划

> 下面这些方向来自星标阅读类应用的功能与更新日志调研（详见 `docs/align/STARRED-READERS.md`），会在后续版本里陆续挑选合适的实现。

- **减少动态效果联动**：接入系统「移除动画」开关，与现有 E-Ink 静态退化统一。
- **标记与批注**：我的标记高亮按颜色筛选、批量改色、批注 JSON 导入导出。
- **书架**：多选「移动到书堆」、系列分组编辑；书架排序支持多字段优先级。
- **阅读器**：正文搜索改底部面板、进度条章节刻度、标记定位后章节短暂高亮、翻页动画（卷曲 / 卡片）可选项。
- **漫画**：翻页灵敏度档位、图像插值算法选项、E-Ink 全量静态化。
- **朗读 / 听书**：本地离线 TTS、逐句时间轴、多提供商配置。
- **个性化**：自定义 TTF 字体、实时繁简转换。
- **统计与诊断**：阅读报告与桌面小组件、网络回退链、错误诊断日志导出。
- **适配**：平板与横屏专项（详情页长简介、侧栏与手势冲突）。
- **小项**：页码 / 总页数角标、书内图片查看器快捷键。

## 项目现状与限制

- 目前仅提供 Android 版；书籍、进度与设置保存在本机，卸载应用前请先导出备份。
- 本仓库用于发布安装包与自动更新清单；源码、研究文档与开发记录在开发仓库中维护。
- MOBI、AZW3、CBR 等格式暂不支持。
- 界面截图中的示例书籍与漫画为原创演示内容，不代表任何在售出版物。

## 致谢

阅读页的翻页与朗读跟随、漫画设置项、跨页与缩放等交互，参考了以下开源阅读项目的研究与实现：

- HomuraReader（Vue + Tauri 阅读页：翻页、朗读跟随、控件对比度）
- MangaShelf、Copycopy（本地漫画库与 Compose 漫画阅读器）
- kira、slim 等项目的漫画阅读交互与设置项

同时也感谢这些开源项目与社区：

- Kotlin · Jetpack Compose · Material Design · Room · Coil · OkHttp · kotlinx.serialization

---

<div align="center">

<sub>纸间 · 把书留在自己的设备里</sub>

<a href="https://github.com/linsunai/zhijian/releases/latest">下载最新版本</a> · <a href="https://github.com/linsunai/zhijian/releases">全部版本</a> · <a href="https://github.com/linsunai/zhijian/issues">问题反馈</a>

如果「纸间」对你有帮助，欢迎在仓库点一个 Star。

</div>
