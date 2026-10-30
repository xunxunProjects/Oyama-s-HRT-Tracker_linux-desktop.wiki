# 从源码构建

## 环境要求

- CMake 3.21+
- Ninja 或其他 CMake 生成器
- C99 编译器
- C++20 编译器
- libpq 14+
- PostgreSQL 服务端 14+（数据库与集成测试）
- Qt 6.4+：Core、Qml、Quick、QuickControls2（桌面界面）

Qt 缺失时桌面界面会自动跳过；也可以显式关闭：

```sh
-DOYAMA_BUILD_QT_SHELL=OFF
```

## Linux

```sh
cmake -S . -B build-release -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOYAMA_BUILD_QT_SHELL=ON

cmake --build build-release -j"$(nproc)"
ctest --test-dir build-release --output-on-failure
```

安装到自定义前缀：

```sh
cmake -S . -B build-release -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOYAMA_BUILD_QT_SHELL=ON \
  -DCMAKE_INSTALL_PREFIX="$HOME/oyama-hrt-dist"

cmake --build build-release -j"$(nproc)"
cmake --install build-release
```

安装结果：

```text
$HOME/oyama-hrt-dist/bin/oyama-hrt-app
$HOME/oyama-hrt-dist/bin/oyama-hrt-cli
$HOME/oyama-hrt-dist/share/oyama-hrt/migrations/
```

## FreeBSD

已在 FreeBSD 15.1、Qt 6.11.2、CMake 3.31.12、Ninja 1.13.2、PostgreSQL 18.6 上验证：

```sh
pkg install cmake ninja git-lite libpq postgresql18-server \
  qt6-base qt6-declarative noto-sc

cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DOYAMA_BUILD_QT_SHELL=ON
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

验证结果：构建 118/118，CTest 19/19。Plasma X11 需要额外安装 `plasma6-kwin-x11`；只安装 `plasma6-kwin` 时 X11 会话没有窗口管理器。

## PostgreSQL 测试

集成测试会启动临时 PostgreSQL 集群。如果 `initdb` / `pg_ctl` 不在 `PATH`：

```sh
PG_BINDIR=/path/to/postgres/bin \
  ctest --test-dir build --output-on-failure
```

只跑某个测试：

```sh
PG_BINDIR=/path/to/postgres/bin \
  ctest --test-dir build -R storage_integration --output-on-failure
```

## Qt / QML 测试

```sh
# 无窗口启动检查
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build-release/oyama-hrt-app --self-test

# QML 组件测试
./app/tests/run_qml_tests.sh build-release /usr/lib64/qt6/bin/qmltestrunner
```

CMake 会在找到 `qmltestrunner` 时自动注册 `qml_components`，所以直接运行 CTest 也可以覆盖。

## 截图

应用内置截图参数：

```sh
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build-release/oyama-hrt-app \
  --screenshot /tmp/overview.png --page overview
```

`--page` 可取 `overview`、`add`、`history`、`settings`。

批量生成四种语言 × 两种主题：

```sh
./app/tests/capture_ui.sh build-release/oyama-hrt-app
```

输出在 `build-release/screenshots/`。

## 发布构建检查清单

- `ctest` 全绿（当前为 19/19）。
- `qmllint` 无错误；独立 lint 对单例的警告可忽略。
- 在浅色 / 深色、四种语言下抽查四个页面。
- 波斯语检查 RTL 镜像与字形。
- FreeBSD 上重新构建并跑完整 CTest。
- 用 `ldd` 确认目标机具备 Qt 与 libpq 运行时。
- 生成 `SHA512SUMS` / `MD5SUMS` 后再交给维护者签名。
