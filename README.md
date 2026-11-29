# Obsidian Installer Mirror

本仓库是 [Obsidian](https://obsidian.md) 桌面版 **Windows 安装包的文件镜像**，内容为官方原版、未做任何修改，仅用于加速/备用下载。

## 关于 Obsidian

Obsidian 是一款**本地优先（local-first）**的 Markdown 笔记与个人知识库应用：

- 所有笔记以纯 `.md` 文件保存在你自己的磁盘上，不锁定格式、不依赖云端
- 支持双向链接（`[[笔记]]`）、关系图谱、Canvas 白板、分屏与标签
- 插件与主题生态丰富（社区插件市场），可按需扩展
- 支持端到端加密同步（Obsidian Sync，付费）与本地/第三方同步方案（如 Git、网盘）
- 跨平台：Windows / macOS / Linux，以及 iOS / Android 移动端

软件本体对个人使用免费，**闭源商业软件**；同步、发布等附加服务需付费。

## 请优先使用官方渠道

| 用途 | 链接 |
| --- | --- |
| 官网 | https://obsidian.md |
| 官方下载（推荐） | https://obsidian.md/download |
| 帮助文档 | https://help.obsidian.md |
| 更新日志 | https://obsidian.md/changelog |
| 价格与商业授权 | https://obsidian.md/pricing |

> 本仓库只是镜像，版本可能落后于官方。请始终以官网下载为准。

## 镜像文件

| 项 | 值 |
| --- | --- |
| 文件 | `Obsidian-1.15.1.exe`（Windows x64 安装包） |
| 大小 | 339,406,872 字节（323.68 MB） |
| SHA256 | `218C7D30ACC065355CE94719DD996D5E2A2347CDE3811EA5DC29380583F02B58` |
| 下载 | [Releases → v1.15.1](https://github.com/noctide/obsidian-installer/releases/latest) |

校验方法（PowerShell）：

```powershell
Get-FileHash .\Obsidian-1.15.1.exe -Algorithm SHA256
# 应得到 218C7D30ACC065355CE94719DD996D5E2A2347CDE3811EA5DC29380583F02B58
```

## 版权与免责声明

- Obsidian 的著作权归 **Dynalist Inc.** 所有，本仓库**不提供**任何授权、破解或修改版本，也不代表官方。
- 若用于商业用途，请购买官方商业授权：https://obsidian.md/pricing
- 若权利人认为本镜像不当，请通过 Issue 联系，将立即删除。