# kubeconform

[English version](./README.md)

A FAST Kubernetes manifests validator, with support for Custom Resources!

[![x-cmd/install — kubeconform Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/kubeconform.svg?lang=zh)](https://x-cmd.com/install/kubeconform)

## 安装

```sh
x install kubeconform
```

## 代码洞察

合计: **665,350** 行代码（覆盖前 5 种语言、共 **229** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Yaml | 607,486 | 253 | 12 | 42 |
| Go | 41,180 | 9,334 | 4,913 | 158 |
| Json | 15,118 | 0 | 0 | 5 |
| Html | 670 | 2 | 18 | 20 |
| Css | 540 | 20 | 114 | 4 |

## OpenSSF Scorecard 评分

总评分: **2.8 / 10**

评分最低的几项:

- **Code-Review** (3/10) — Found 10/30 approved changesets -- score normalized to 3
- **Maintained** (0/10) — 0 commit(s) and 0 issue activity found in the last 90 days -- score normalized to 0
- **Packaging** (-1/10) — packaging workflow not detected

## 源代码

- **上游仓库**: <https://github.com/yannh/kubeconform>
- **许可证**: Apache-2.0

## 发布

- **最新版本**: `v0.8.0` (2026-06-04)
- **最近提交**: 2026-06-13
- **Release 含资产**: 8 个

## 流行度

- **Star**: 3,285 · **Fork**: 192 · **开放 issue**: 189 · **贡献者**: 39

## 累计统计

- **发布数**: 33 · **已合并 PR**: 117 · **开放 PR**: 38 · **已关闭 issue**: 121 · **开放 issue**: 68 · **提交数**: 407

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-14 | 0 | 0 | 7 | 0 | 3 | 0 |
| last60d | 2026-10-15 | 0 | 0 | 10 | 0 | 4 | 0 |
| 90d | 2026-09-15 | 0 | 0 | 12 | 0 | 5 | 0 |
| last180d | 2026-06-17 | 0 | 0 | 17 | 0 | 8 | 0 |
| 360d | 2025-12-19 | 1 | 7 | 18 | 1 | 10 | 8 |
| last720d | 2024-12-24 | 2 | 16 | 23 | 7 | 26 | 16 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [CHECKSUMS](https://github.com/yannh/kubeconform/releases/download/v0.8.0/CHECKSUMS) | 679 B | `other` |
| [kubeconform-darwin-amd64.tar.gz](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-darwin-amd64.tar.gz) | 7.4 MiB | `native/darwin/x64` |
| [kubeconform-darwin-arm64.tar.gz](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-darwin-arm64.tar.gz) | 6.9 MiB | `native/darwin/arm64` |
| [kubeconform-linux-amd64.tar.gz](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-linux-amd64.tar.gz) | 7.2 MiB | `native/linux/x64` |
| [kubeconform-linux-arm64.tar.gz](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-linux-arm64.tar.gz) | 6.6 MiB | `native/linux/arm64` |
| [kubeconform-linux-armv6.tar.gz](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-linux-armv6.tar.gz) | 6.8 MiB | `native/linux/arm` |
| [kubeconform-windows-amd64.zip](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-windows-amd64.zip) | 7.3 MiB | `native/win/x64` |
| [kubeconform-windows-arm64.zip](https://github.com/yannh/kubeconform/releases/download/v0.8.0/kubeconform-windows-arm64.zip) | 6.6 MiB | `native/win/arm64` |

## 发行版状态

在 [repology.org](https://repology.org/project/kubeconform) 上共有 **21** 个发行版报告此项目。**9** 个 ✅ 已是最新上游版本，**10** 个 ⚠️ 使用旧版本。

| 发行版 | 版本 | 状态 |
|--------|------|------|
| Arch | `0.7.0` | ⚠️ outdated |
| Homebrew | `0.8.0` | ✅ latest |
| Nix unstable | `0.8.0` | ✅ latest |
| Alpine edge | `0.7.0` | ⚠️ outdated |
| openSUSE Tumbleweed | `0.8.0` | ✅ latest |

## 改进这些数据

kubeconform 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `kubeconform` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/kubeconform.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261214.yml` · 2026-12-14T14:55:06Z._
