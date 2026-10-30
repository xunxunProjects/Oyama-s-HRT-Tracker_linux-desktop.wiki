# 安装与运行

## 使用预编译包

发布页提供 x86_64 Linux 与 FreeBSD 15.1 构建：

```text
bin/oyama-hrt-app
bin/oyama-hrt-cli
bin/freebsd/oyama-hrt-app
bin/freebsd/oyama-hrt-cli
SHA512SUMS
MD5SUMS
share/oyama-hrt/migrations/
```

校验：

```sh
sha512sum -c SHA512SUMS
md5sum -c MD5SUMS
```

赋予执行权限：

```sh
chmod +x bin/oyama-hrt-app bin/oyama-hrt-cli
chmod +x bin/freebsd/oyama-hrt-app bin/freebsd/oyama-hrt-cli
```

### 运行时依赖

当前发布包是动态链接构建，不是自带 Qt 的 AppImage。两个平台的原生构建不能互换。

Linux：

- x86_64 Linux 与 glibc；
- Qt 6.4+ 运行时（当前构建使用 Qt 6.11.2）：Core、Qml、Quick、QuickControls2、Network、OpenGL；
- libpq 14+。

FreeBSD：

- FreeBSD 15.1 x86_64；
- Qt 6.11.2 运行时：Core、Qml、Quick、QuickControls2、Network、OpenGL；
- libpq 18.6（兼容 14+）；
- Plasma X11 会话需要 `plasma6-kwin-x11`。

首次运行需要 PostgreSQL 14+ 服务端，或已有可连接的本地 PostgreSQL。用 `ldd ./bin/oyama-hrt-app`（FreeBSD 用 `ldd ./bin/freebsd/oyama-hrt-app`）可以检查缺失的动态库。

### 迁移文件

应用按以下顺序查找迁移：

1. 环境变量 `OYAMA_MIGRATIONS_DIR`；
2. 构建时记录的源码树路径；
3. 安装前缀下的 `share/oyama-hrt/migrations`；
4. 当前目录下的 `storage/migrations`。

从发布包运行时，建议显式指定：

```sh
export OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations"
```

### 初始化数据库

```sh
# Linux
./bin/oyama-hrt-cli db setup

# FreeBSD
./bin/freebsd/oyama-hrt-cli db setup
```

向导会询问使用已有本地 PostgreSQL，还是创建由应用管理的本地集群。应用只通过 Unix socket 连接数据库，不开放 TCP 端口，也不保存数据库密码。

常用检查命令：

```sh
./bin/oyama-hrt-cli db cluster-status
./bin/oyama-hrt-cli db ping
./bin/oyama-hrt-cli db status
```

配置文件位于：

```text
$XDG_CONFIG_HOME/oyama-hrt/config
```

未设置 `XDG_CONFIG_HOME` 时使用 `~/.config/oyama-hrt/config`，权限为 `0600`。

### 启动

```sh
# Linux
./bin/oyama-hrt-app

# FreeBSD
./bin/freebsd/oyama-hrt-app
```

也可以直接指定迁移目录：

```sh
OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations" ./bin/oyama-hrt-app
OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations" ./bin/freebsd/oyama-hrt-app
```

## 从源码安装

### 依赖

通用要求：

- CMake 3.21+
- Ninja 或其他 CMake 生成器
- C99 编译器与 C++20 编译器
- libpq 14+
- PostgreSQL 服务端 14+（运行与集成测试）
- Qt 6.4+（桌面界面）

常见发行版的包名示例（以实际仓库为准）：

```sh
# Debian / Ubuntu
sudo apt install cmake ninja-build g++ libpq-dev postgresql \
  qt6-base-dev qt6-declarative-dev

# Fedora
sudo dnf install cmake ninja-build gcc-c++ libpq-devel postgresql-server \
  qt6-qtbase-devel qt6-qtdeclarative-devel

# FreeBSD（包名可用 pkg search 确认）
sudo pkg install cmake ninja git-lite libpq postgresql18-server \
  qt6-base qt6-declarative noto-sc
```

FreeBSD 上中文界面需要 `noto-sc`（Noto Sans CJK SC）。应用自带的 Vazirmatn 覆盖波斯语，Inter 覆盖英文与俄文。

### 构建与测试

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
```

如果 PostgreSQL 的 `initdb` / `pg_ctl` 不在 `PATH`：

```sh
PG_BINDIR=/path/to/postgres/bin ctest --test-dir build --output-on-failure
```

没有 Qt 时，Qt 界面会自动跳过；也可以显式关闭：

```sh
cmake -S . -B build -DOYAMA_BUILD_QT_SHELL=OFF
```

### 安装

```sh
cmake --install build --prefix "$HOME/.local"
```

安装后：

```sh
"$HOME/.local/bin/oyama-hrt-cli" db setup
"$HOME/.local/bin/oyama-hrt-app"
```

迁移文件会安装到 `$HOME/.local/share/oyama-hrt/migrations`。

## FreeBSD 备注

FreeBSD 15.1 + Qt 6.11.2 已经通过完整构建与测试（19/19）。Plasma X11 下需要 `kwin_x11`；只安装 `plasma6-kwin` 时，X11 会话没有窗口管理器，会出现只有光标的黑屏。

图形会话建议使用 X11；Wayland 会话在 FreeBSD 上仍受 Qt / KWin 版本影响。
