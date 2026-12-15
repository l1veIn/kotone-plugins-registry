# 社区插件投稿指南（Contributing）

欢迎将你的开源 [Kotone（琴音）](https://github.com/l1veIn/kotone) 0.2 插件投稿到官方插件市场索引！

如果还未开始编写插件，建议先使用起步模板仓库 [`l1veIn/kotone-plugin-starter`](https://github.com/l1veIn/kotone-plugin-starter)（内置 Python / TypeScript / Rust 模板、AI Agent Skill 与打包自检工具）。

---

## 一、审核红线（必须全部满足）

1. **开源可审计**
   - 插件源码托管在公开的 Git 仓库（推荐使用 MIT、Apache-2.0 等宽松开源协议）。
   - GitHub Release 中的可执行文件必须与仓库源码对应，便于社区审计与复现构建。
2. **100% 纯用户态，零内核驱动**
   - 严禁携带或加载任何内核驱动（例如 WinRing0、InpOut32 等）。
3. **严禁破坏游戏公平性**
   - 严禁读取网游进程内存、进程注入、篡改网游客户端或绕过反作弊系统。
   - 若插件涉及联网请求、读写数据目录外文件、启动外部程序或修改外部配置，必须在 `plugin.toml` 的 `[declares]` 和 `[[notices]]` 如实声明。
4. **通过 Kotone 0.2 校验**
   - `kotone.exe plugin validate <插件目录> --strict` 通过（0 ✗、0 !）。
   - `kotone.exe plugin validate --run --command ...` 真机握手与工具核对通过。
5. **标准发布包（推荐单文件 `.exe`）**
   - 在 GitHub Release 上传**根目录扁平结构、正斜杠路径**的 `<id>-<version>.zip`（根目录直接放 `plugin.toml`，不要多套一层文件夹）及对应的 `<id>-<version>.zip.sha256`。
   - 面向普通游戏玩家分发的插件，强烈建议编译为免运行环境的单文件 `.exe`（如 `kotone-plugin-<id>.exe`），避免玩家因缺少 Python / Node.js 环境无法运行。
6. **边界约定**
   - **仅修改 `registry.json` 中的 `plugins` 数组**，严禁改动 `officialPlugins` 或其他作者的插件条目。
   - 社区插件无需（也不应）填写 `@kotone-plugins/*` 的 `npm` 包名；市场引擎将自动通过 `latestZipUrl` 拉取并核验 `sha256`。
   - 不得占用 Kotone 保留 ID 或已有插件 ID，压缩包内不得夹带 `kotone-signature.json`。

---

## 二、投稿步骤

### 1. Fork 并编辑 `registry.json`

在 `registry.json` 顶部的 `"updated"` 更新为当前 UTC RFC3339 时间（例如 `"2026-12-16T08:00:00Z"`），并在 `"plugins"` 数组末尾追加你的条目：

```json
{
  "id": "your-plugin-id",
  "name": "你的插件名",
  "description": "一句话说明核心功能与边界",
  "author": "your-github-handle",
  "repo": "https://github.com/your-handle/kotone-plugin-your-plugin-id",
  "homepage": "https://github.com/your-handle/kotone-plugin-your-plugin-id",
  "latestZipUrl": "https://github.com/your-handle/kotone-plugin-your-plugin-id/releases/download/v0.1.0/your-plugin-id-0.1.0.zip",
  "sha256": "<64 位小写十六进制 SHA-256>",
  "version": "0.1.0",
  "kotone": ">=0.2",
  "tags": [
    "utility"
  ],
  "icon": "data:image/svg+xml;base64,..."
}
```

字段说明：
- `id`：须与压缩包内 `plugin.toml` 的 `id` 完全一致（1~32 位小写字母、数字、连字符）。
- `version`：须与 `plugin.toml` 的 `version` 完全一致（semver，例如 `0.1.0`）。
- `latestZipUrl`：公开可直连下载的 HTTPS `.zip` 链接（推荐使用 GitHub Release 附件链接）。
- `sha256`：该 `.zip` 文件的 64 位小写十六进制 SHA-256。
- `icon`（可选但推荐）：48×48 原创圆角 SVG 的 `data:image/svg+xml;base64,...`。

### 2. 提交 Pull Request

1. 按 PR 模板逐项勾选完成检查。
2. 等待 `.github/workflows/validate-pr.yml` 自动校验变绿：
   - 校验 `registry.json` 格式与必填字段；
   - 校验未改动 `officialPlugins`；
   - 自动下载新增/变更条目的 `latestZipUrl`，核对 `sha256`；
   - 校验压缩包根目录直接存在 `plugin.toml`、无反斜杠或嵌套父目录，且 `id` / `version` 与索引一致。
3. 维护者复审源码与安全性后合并 PR，并在下一个索引版本发布后生效。

---

## 三、后续版本更新

发布新版本时，同样只需提一个 PR 更新你在 `registry.json` 中对应条目的 `version`、`latestZipUrl`、`sha256` 与顶部 `updated` 即可。
