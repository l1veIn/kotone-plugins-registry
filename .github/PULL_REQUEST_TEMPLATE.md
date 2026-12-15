## 插件信息

- **插件 ID (`id`)**：
- **插件名称 (`name`)**：
- **提交类型**：`[ ] 新插件上架` / `[ ] 已有插件版本更新`
- **版本号 (`version`)**：
- **开源仓库 (`repo`)**：
- **Release 链接 (`latestZipUrl`)**：
- **开源协议 (License)**：

## 功能与边界简介

<!-- 简述插件做什么、是否需要联网/读取外部文件/调用外部程序 -->

## 必选核对清单

- [ ] 已在本地通过 `kotone.exe plugin validate <插件目录> --strict`（0 ✗、0 !）
- [ ] 已在本地通过 `kotone.exe plugin validate --run --command ...` 真机握手与工具核对
- [ ] 源码完全开源可审计，且 Release `.zip` 由本仓库代码构建
- [ ] **安全声明**：100% 纯用户态实现，不包含任何内核驱动（WinRing0 / InpOut32 等），不读取网游内存、不进程注入、不绕过反作弊
- [ ] 涉及的外网域名、外部文件或外部子进程均已在 `plugin.toml` 的 `[declares]` 与 `[[notices]]` 如实声明
- [ ] 发布包为根目录扁平 `.zip`（根目录直接包含 `plugin.toml`，路径使用 `/`），且 `registry.json` 中的 `sha256` 已与 `.zip` 核对一致
- [ ] 本 PR 仅修改 `registry.json` 的 `plugins` 数组与 `updated`，未改动 `officialPlugins` 或其他作者的条目
