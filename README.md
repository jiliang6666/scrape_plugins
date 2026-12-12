# AV Scrape 插件源

默认插件源地址：`https://github.com/jiliang6666/scrape_plugins`

在 AV Scrape 的「设置 → 连接与管理 → 插件管理 → 插件源」中导入此地址。
App 默认添加此源，首次刮削前会自动加载并安装 6 个刮削源插件；黄果工作区插件
不默认安装，可在加载插件源后手动安装。App 安装包不再内置这些插件。

## 插件包

- `JavBus 刮削源` 1.0.3 — `packages/javbus-1.0.3.avplugin`
- `JPHoo 刮削源` 1.0.4 — `packages/jphoo-1.0.4.avplugin`
- `JavBooks 刮削源` 1.0.5 — `packages/javbooks-1.0.5.avplugin`
- `JavDay 刮削源` 1.0.4 — `packages/javday-1.0.4.avplugin`
- `JavRate 刮削源` 1.0.3 — `packages/javrate-1.0.3.avplugin`
- `JavDB 刮削源` 1.0.0 — `packages/javdb-1.0.0.avplugin`
- `黄果` 2.0.11 — `packages/huangguo-2.0.11.avplugin`
- `SubtitleCat 字幕` 1.0.1 — `packages/subtitlecat-1.0.1.avplugin`

## 索引兼容

`index-api-2.json` 提供包含站点实现代码的 API 2 刮削插件和工作区插件。
旧客户端继续使用 `index.json`，其中六个刮削源保持 schema 1 清单和 1.0.2 包。
两种索引都提供 `.avplugin` 的 SHA-256、文件大小、完整清单和包内 PNG 预览图。
