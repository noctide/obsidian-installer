# Obsidian Windows 安装与校验指南

这是一个非官方指南，记录 Obsidian 的官方下载渠道和 Windows 安装包的 SHA-256 校验方法。

## 官方下载

- **安装最新版（推荐）：** 前往 [Obsidian 官方下载页](https://obsidian.md/download)，选择 Windows。
- **需要 v1.15.1：** 前往 [Obsidian 官方 GitHub Release](https://github.com/obsidianmd/obsidian-releases/releases/tag/v1.15.1)，在 Assets 中下载 `Obsidian-1.15.1.exe`。请不要从本仓库的旧镜像下载。

## 校验 v1.15.1 安装包

在安装包所在目录打开 PowerShell，运行：

```powershell
Get-FileHash -LiteralPath '.\Obsidian-1.15.1.exe' -Algorithm SHA256
```

`Obsidian-1.15.1.exe` 的预期 SHA-256（不区分大小写）：

```text
218C7D30ACC065355CE94719DD996D5E2A2347CDE3811EA5DC29380583F02B58
```

此值只适用于上述文件，不适用于其他版本或同一版本的其他安装包。如果结果不一致，请不要运行该文件，先确认文件名和版本，再从官方渠道重新下载。

## 使用许可

Obsidian 应用可免费用于个人和工作场景，商业许可证可自愿购买。Obsidian Sync 和 Obsidian Publish 是独立的付费服务。详见 [官方公告](https://obsidian.md/zh/blog/free-for-work/)和[价格页](https://obsidian.md/pricing)。

本仓库不代表 Obsidian 官方，也不授予软件的再分发权限。软件使用和分发以 [Obsidian 官方条款](https://obsidian.md/terms#restrictions)为准。
