# 常见问题

## 启动时报 “Could not load the Qt platform plugin xcb”

缺少 Qt 的 X11 平台插件。按发行版安装：

```sh
# Arch
sudo pacman -S qt6-wayland qt6-base

# Debian / Ubuntu
sudo apt install qt6-qpa-plugins

# Fedora
sudo dnf install qt6-qtbase-gui
```

无图形环境时可用离屏模式验证程序本身：

```sh
QT_QPA_PLATFORM=offscreen ./bin/oyama-hrt-app --self-test
```

## 启动时报找不到 migrations

显式指定迁移目录：

```sh
OYAMA_MIGRATIONS_DIR=/path/to/share/oyama-hrt/migrations \
  ./bin/oyama-hrt-app
```

查找顺序：`OYAMA_MIGRATIONS_DIR` → 编译时源码路径 → 安装前缀下的 `share/oyama-hrt/migrations` → 相对路径 `storage/migrations`。

## 顶部提示 “Database not configured”

先初始化数据库：

```sh
./bin/oyama-hrt-cli db setup
./bin/oyama-hrt-cli db ping
./bin/oyama-hrt-cli db status
```

应用不会在未连接数据库时写入剂量；记录页的保存按钮会保持禁用。

## 配置文件在哪里

```text
$XDG_CONFIG_HOME/oyama-hrt/config
```

未设置 `XDG_CONFIG_HOME` 时通常是 `~/.config/oyama-hrt/config`，权限为 `0600`。托管集群的数据目录与 socket 也在同一配置目录下。

## FreeBSD 上中文显示为方块

安装 CJK 字体：

```sh
pkg install noto-sc
fc-cache -f
fc-list :lang=zh
```

FreeBSD ports 中没有 `font-noto-cjk` 这个包名，对应包是 `noto-sc`。

## FreeBSD 上 Plasma X11 只有黑屏和光标

`plasma6-kwin` 在 FreeBSD 上只提供 Wayland 合成器。X11 会话需要额外安装：

```sh
pkg install plasma6-kwin-x11
```

安装后注销并重新登录，确认 `kwin_x11` 已启动。

## 侧栏悬停出现残影

该问题已在 `7fcff39` 修复：导航悬停颜色改为即时切换，不再保留 150 ms 的中间帧。请使用最新构建。

如果仍然出现整窗重绘异常，可尝试软件渲染后端：

```sh
QT_QUICK_BACKEND=software ./bin/oyama-hrt-app
```

## 波斯语没有从右向左排列

确认使用 Qt 6.4+，并在首次启动页选择 فارسی。应用会把侧栏镜像到右侧、页面布局改为 RTL；图表本身保持从左到右，便于阅读时间轴。

## 测试时报找不到 initdb / pg_ctl

把 PostgreSQL 的 bin 目录传给 CTest：

```sh
PG_BINDIR=/usr/lib/postgresql/18/bin \
  ctest --test-dir build --output-on-failure
```

## 二进制在另一台机器上报缺少共享库

发布物是动态链接的，不是 AppImage。用 `ldd` 检查缺失项：

```sh
ldd bin/oyama-hrt-app | grep 'not found'
```

目标机需要 Qt 6.11.2 运行时与 libpq 14+。如果不希望处理依赖，建议从源码构建。

## 如何备份

```sh
./bin/oyama-hrt-cli backup export ~/oyama-backup.json
./bin/oyama-hrt-cli backup preview ~/oyama-backup.json
./bin/oyama-hrt-cli backup import ~/oyama-backup.json
```

导入前先预览；导入不会上传任何数据。

## 数据会联网吗

不会。应用没有账号、遥测或云同步，所有数据保存在本机 PostgreSQL 中。

## 模型结果能当作医嘱吗

不能。浓度曲线与读数只是基于本地模型的估算，不构成诊断或用药建议；请与医生讨论实际方案。
