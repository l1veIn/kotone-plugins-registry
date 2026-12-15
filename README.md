# @kotone-plugins/registry

[Kotone（琴音）](https://github.com/l1veIn/kotone) 插件市场索引目录（插件标准 0.2）。

- 索引文件：`registry.json`
- 命令行浏览：`kotone.exe plugin market list`（开发版为 `kotone-cli plugin market list`）
- 第三方插件开发起步模板与 AI 技能：[`l1veIn/kotone-plugin-starter`](https://github.com/l1veIn/kotone-plugin-starter)
- **社区投稿上架指南**：请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## 目录分区说明：官方插件 vs 社区投稿插件

`registry.json` 包含两个独立的数组，分工明确：

| 数组 | 插件类型 | 维护与审核方式 |
| --- | --- | --- |
| `plugins` | **官方市场插件 & 社区投稿插件** | 面向所有开发者开放 PR 投稿。社区插件通过 GitHub Release 扁平 `.zip` + `sha256` 分发，经 CI 自动校验与维护者复审后合入 |
| `officialPlugins` | **官方签名独立插件**（如从桌面端迁出的 `cs2`、`genshin`） | **仅限 Kotone 官方维护者更新**，包内携带 Ed25519 官方签名；社区 PR 不得修改此数组 |

## Compatibility

Kotone 0.2.4 and newer also read `officialPlugins`. This array contains the signed CS2 and Genshin packages previously shipped with the desktop application. Keep their IDs out of `plugins` so earlier clients continue to use their built-in versions. Official entries pin both npm versions and matching GitHub Release ZIPs; community entries in `plugins` can omit `npm` and distribute directly via `latestZipUrl` + `sha256`.
