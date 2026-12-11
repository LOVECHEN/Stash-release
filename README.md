# Stash-release

**Stash 官方安装包镜像归档 (macOS → Releases).**

浏览已镜像的版本：[GitHub Releases](../../releases)。

## 覆盖内容

| 平台 | tag | 资产 |
|---|---|---|
| macOS | `v<版本>-build<build>` | `Stash-build-<build>.zip` + `SHA256SUMS.txt` |

- **正式版** 与 **预发布版（beta 通道）** 都会归档。
- 预发布版标记为 GitHub **pre-release**，不置顶。
- 最新正式版标记为仓库 **Latest**。
- 每个 Release 内附 `SHA256SUMS.txt`。

> `.zip` 为压缩的 `.app`（Sparkle 自动更新原样下载的构建）—— 解压即得 `Stash.app`。

---

> Unaffiliated with the Stash developer. Binaries are the unmodified official builds, redistributed for archival / offline use.
