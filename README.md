# AV Scrape 插件源

默认插件源地址：`https://github.com/jiliang6666/scrape_plugins`

在 AV Scrape 的「设置 → 连接与管理 → 插件管理 → 插件源」中导入此地址。
App 默认添加此源，并默认安装 5 个刮削源插件；黄果工作区插件不默认安装，
可在加载插件源后手动安装。

## 插件包

- `JavBus 刮削源` 1.0.1 — `packages/javbus-1.0.1.avplugin`
- `JPHoo 刮削源` 1.0.1 — `packages/jphoo-1.0.1.avplugin`
- `JavBooks 刮削源` 1.0.1 — `packages/javbooks-1.0.1.avplugin`
- `JavDay 刮削源` 1.0.1 — `packages/javday-1.0.1.avplugin`
- `JavRate 刮削源` 1.0.1 — `packages/javrate-1.0.1.avplugin`
- `黄果` 1.0.1 — `packages/huangguo-1.0.1.avplugin`

## 校验

`index.json` 提供每个 `.avplugin` 的 SHA-256、文件大小、完整插件清单，
以及从安装包内提取的 `icon_base64` 预览图。
插件安装仍由 AV Scrape 校验组件、版本和包内清单；安装包不包含可执行脚本、
Python 代码或动态库。
