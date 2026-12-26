<div align="center">

# 纸间

**本地优先的 Android 小说与漫画阅读器**

[![最新版本](https://img.shields.io/github/v/release/lin321aisun320/zhijian?label=最新版本&color=d98a9e)](https://github.com/lin321aisun320/zhijian/releases/latest)
[![下载次数](https://img.shields.io/github/downloads/lin321aisun320/zhijian/total?label=下载)](https://github.com/lin321aisun320/zhijian/releases)
[![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android%208.0%2B-3ddc84?logo=android&logoColor=white)](#)
[![技术栈](https://img.shields.io/badge/%E6%8A%80%E6%9C%AF%E6%A0%88-Kotlin%20%C2%B7%20Jetpack%20Compose-7f52ff?logo=kotlin&logoColor=white)](#)

[下载最新版](https://github.com/lin321aisun320/zhijian/releases/latest) · [更新日志](https://github.com/lin321aisun320/zhijian/releases) · [问题反馈](https://github.com/lin321aisun320/zhijian/issues)

</div>

---

## 关于项目

「纸间」是一款本地优先的 Android 小说与漫画阅读器：把 EPUB、TXT、FB2、PDF、CBZ、Markdown、HTML 以及漫画图片文件夹收进同一个书架，用同一个阅读器在文字阅读页和图片阅读页之间切换，并保留纸质书的翻页与纸面感。

所有书库数据、阅读进度、书签、笔记和阅读统计都保存在本机，不需要登录账号，也没有统计、广告或第三方追踪 SDK。只有你主动配置的 Bangumi 资料与追书详情、豆瓣 / Bangumi 资料匹配、WebDAV 备份与同步、云端书库会访问网络。

- **平台**：Android 8.0 及以上（minSdk 26 / targetSdk 35）
- **技术栈**：Kotlin · Jetpack Compose · Material 3 · Room · Coil · OkHttp
- **当前版本**：v0.15.66

## 下载安装

在 [Releases](https://github.com/lin321aisun320/zhijian/releases/latest) 下载最新的 `zhijian-<版本>.apk` 安装即可。

- 首次安装需要在系统里允许安装未知来源应用。
- 应用内「设置 → 关于与更新日志 → 检查更新」会读取本仓库最新 Release 的 `update.json`，下载完成后调起安装。
- 应用内「设置 → 关于与更新日志 → 更新日志」可以查看全部历史版本的改动；本仓库的 Release 页也附有每个版本的说明。

## 界面展示

<p align="center">
  <img src="screenshots/home.jpg" width="23%" alt="书架" />
  <img src="screenshots/drawer.jpg" width="23%" alt="个人主页与快速入口" />
  <img src="screenshots/reader.jpg" width="23%" alt="小说阅读" />
  <img src="screenshots/tts.jpg" width="23%" alt="朗读跟随与句级高亮" />
</p>
<p align="center">
  <img src="screenshots/manga-spread.jpg" width="48%" alt="漫画双页跨页" />
  <img src="screenshots/manga-settings.jpg" width="48%" alt="漫画阅读设置" />
</p>

## 特性速览

- **书架与书堆**：全部 / 在读 / 清单 / 未读 / 已读完筛选与继续阅读卡片；列表、书脊、封面布局与搜索；把多本书归入书堆，在书堆卡片间左右切换，也可以从书堆条快速切书。
- **多格式导入**：EPUB、TXT（自动识别 GBK / UTF-8 / UTF-16）、FB2、PDF、CBZ / ZIP、Markdown、HTML 以及漫画图片文件夹；EPUB 读取封面与目录；重复导入时会先判重再跳过。
- **PDF 导入**：导入时把每页渲染成图片按漫画书入库（封面取第 1 页），翻页、条漫、白边检测、阅读进度全部复用；加密或损坏的 PDF 会明确提示，单本上限 1500 页 / 1.5GB。
- **文字阅读**：上下滚动、分页、覆盖、仿真四种翻页模式；字号、行距、边距、字体、背景纸色可调；正文简繁转换、页眉页脚信息、目录与正文搜索、书签（自动摘录所在段落前 80 字）与笔记、进度条拖动预览。
- **朗读与自动阅读**：系统 TTS 与角色语音；逐句高亮并随翻页自动跟随（滚动、分页、覆盖 / 仿真都支持）；朗读中点任意句子从该句起读；语速与系统音色、后台续读、A-B 复读、睡眠定时；按固定间隔或速度档位的自动阅读。
- **漫画阅读**：日漫 / 漫画 / 条漫三种方向；适合整页 / 适合宽度；翻页动画；智能去边、自动补页、自动拆分横页、画面增强与画面压暗；上下栏配色按当前画面亮度自动切换深浅；双页跨页（关 / 自动 / 开）；状态浮层（透明度、实时帧率）；长按临时放大 1.75 倍；横屏阅读；长条漫画自动滚动（滚动距离、触摸后自动恢复）；图片加载 15 秒超时自动重试。
- **个人主页与统计**：书架抽屉里有个人主页、最近在读、阅读统计（本周阅读、连续天数、每日目标）与书库速览；书架顶部有统计行。
- **追书与资料匹配**：追书详情与资料匹配（豆瓣、Bangumi）；匹配后展示动画化、改编类型、平台、话数等资料，也可以导出匹配结果。
- **EPUB 工具**：编辑 EPUB 资料、改写正文与插图，并导出新的 EPUB。
- **备份、回收站与同步**：导出 / 导入 JSON 备份（合并导入或恢复并覆盖；Android 11 及以上使用待发布写入）；删除的书与封面、插图进入回收站，可恢复；WebDAV 支持备份上传 / 下载、阅读进度同步（按最后阅读时间合并，带 ETag 冲突重试）以及云端书库按需下载导入。
- **外观与操作**：浅色 / 深色主题与多种纸色；阅读手势、音量键翻页、点击区域可自定义；支持从文件管理器直接打开书、系统返回键与朗读前台服务。

## 支持格式

| 格式 | 扩展名 | 说明 |
| --- | --- | --- |
| EPUB | `.epub` | 小说或漫画；读取封面、目录与插图；内置编辑器 |
| TXT | `.txt` | 自动识别 GBK / UTF-8 / UTF-16 编码 |
| PDF | `.pdf` | 每页渲染成图片按漫画阅读；加密或损坏会提示 |
| FB2 | `.fb2` | 小说，支持嵌套章节 |
| Markdown / HTML | `.md` `.markdown` `.html` `.htm` `.xhtml` | 作为文字书导入 |
| CBZ / ZIP | `.cbz` `.zip` | 漫画图片包，按文件名自然排序 |
| 图片文件夹 | 文件夹 | 漫画阅读，支持从文件夹重新导入 |

MOBI、AZW3、CBR 暂不支持，请先转换成 EPUB 或 CBZ 再导入。

## 项目现状与限制

- 目前只有 Android 版；书籍、进度与设置都保存在本机，卸载前请先在「设置 → 阅读行为 → 数据 → 导出备份」导出备份。
- 本仓库用于发布 Android 安装包与自动更新清单（`update.json`）；源码、研究文档与开发记录在开发仓库中维护。
- 应用内更新日志收录 0.15 系列的全部版本记录，每个版本在 GitHub Release 页也有对应说明。

## 致谢

阅读页的翻页与朗读跟随、漫画阅读的设置项、跨页与缩放等设计，参考了以下开源阅读项目的实现与文档：

- HomuraReader（Vue + Tauri 阅读页）
- MangaShelf、Copycopy（漫画阅读器）
- kira、slim 等项目的漫画阅读交互

研究结论与已落地的对应改动记录在开发文档中。

---

如果「纸间」对你有帮助，欢迎在仓库点一个 Star。
