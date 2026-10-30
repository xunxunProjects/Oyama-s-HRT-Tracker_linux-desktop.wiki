# Oyama's HRT Tracker — Linux / BSD Desktop

一个本地运行的 Qt 6 桌面应用，用于记录 HRT 剂量、查看模型估算的 E2 曲线，并管理本地 PostgreSQL 数据。没有账号、没有云端同步、没有遥测。

当前状态：M2。已完成药代动力学核心、存储层、CLI、备份导入导出，以及概览 / 记录剂量 / 历史 / 设置四个界面。Labs、Plan、Supplies、Forecast 和完整的上游 UI 对齐仍在后续里程碑。

## 快速开始

已安装 Qt 6 与 PostgreSQL 的 x86_64 Linux 用户：

```sh
# 1. 初始化本地数据库（首次运行）
./bin/oyama-hrt-cli db setup

# 2. 启动桌面应用
./bin/oyama-hrt-app
```

如果迁移文件不在默认位置，设置：

```sh
export OYAMA_MIGRATIONS_DIR=/path/to/share/oyama-hrt/migrations
```

## 文档

- [安装与运行](Installation)
- [使用指南](User-Guide)
- [从源码构建](Building)
- [发布说明](Release-Notes)
- [常见问题](Troubleshooting)

## 设计原则

- **本地优先**：数据只写入本机 PostgreSQL，应用不开放 TCP 端口。
- **可移植**：Linux 与 FreeBSD 共用同一套 C++/QML 代码。
- **可访问**：English、简体中文、Русский、فارسی 四种界面语言；波斯语完整 RTL。
- **可核对**：核心模型有 C 测试，并与上游 TypeScript 模型做机器精度对比。

## 医学声明

应用中的浓度曲线和读数来自本地药代动力学模型，仅用于记录与趋势参考，不构成医疗建议、诊断或处方。请以医生意见和正式化验结果为准。

## 链接

- [GitHub 仓库](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop)
- [上游项目](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker)
- [设计文档](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/docs/superpowers/specs/2026-10-29-linux-desktop-design.md)
