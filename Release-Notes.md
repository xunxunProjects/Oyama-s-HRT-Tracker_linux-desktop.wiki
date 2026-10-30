# 发布说明

## v0.1.0 — 2026-10-30

首个带完整桌面界面的里程碑版本。

### 亮点

- **暖色桌面界面**：侧栏导航、概览、记录剂量、历史、设置五个页面统一重做。
- **四种语言**：English、简体中文、Русский、فارسی。
- **波斯语 RTL**：侧栏与页面布局整体镜像，图表保持从左到右。
- **内置字体**：Inter（英/俄）与 Vazirmatn（波斯语）；中文使用系统 Noto Sans CJK。
- **概览图表**：本地 C99 模型 E2 曲线，含网格、时间轴、渐变填充与空状态。
- **本地化状态**：C++ 继续保留英文 `status`，QML 使用 `statusKey` / `statusArgs` 显示翻译。
- **无障碍基础**：导航与按钮提供可访问名称、键盘焦点框与足够对比度。
- **测试增强**：新增 `ui_preferences_test`、`qml_components` 以及六种界面冒烟测试。

### 验证结果

| 平台 | 构建 | 测试 |
|------|------|------|
| Linux x86_64，GCC 16.2.1，Qt 6.11.2 | 76/76 | CTest **19/19** |
| FreeBSD 15.1，Clang 19.1.7，Qt 6.11.2 | 118/118 | CTest **19/19** |

FreeBSD 上额外进行了 Plasma X11 手动走查：路线下拉六个选项全部可见；鼠标移出侧栏后没有悬停残影；中文与波斯文字形正常。

### 发布文件

```text
bin/oyama-hrt-app                  Linux x86_64
bin/oyama-hrt-cli                  Linux x86_64
bin/freebsd/oyama-hrt-app          FreeBSD 15.1 x86_64
bin/freebsd/oyama-hrt-cli          FreeBSD 15.1 x86_64
share/oyama-hrt/migrations/0001_initial_schema.sql
share/oyama-hrt/migrations/0002_settings_timestamps.sql
SHA512SUMS
MD5SUMS
```

四个程序均为动态链接的 ELF 64 位 x86-64 可执行文件，不是自包含 AppImage；Linux 与 FreeBSD 的构建不能互换。

### 校验和

SHA512：

```text
e58990d99c81038a483811ff6646c50d9d4144100334b20124094bfda0628552c351e680796431f3b895f212eff4918f17037774095d5cc86cc5a43d01e7862e  bin/freebsd/oyama-hrt-app
4ae4b1ef26a08423a38c5d4edcef9fa361a52a9b7f7c07ed07be0404f71530622a09e17a827cee131520a648ba4341bb6af0d71d2ff6bb24736e10f9c59d69da  bin/freebsd/oyama-hrt-cli
90c46c62250eb5821e7bb918a319688742347115ce7327ce2c2b0a8718e4184790f5043e48e5a920e25d35c90c2660f1d529c25b22b1cb52b85dcd344fe86e8a  bin/oyama-hrt-app
a0aad3a046a069551382f3cd7906e0e1e2726462d9bf3015e06bff91429dd99db51e6f02359a962246684c14dcef9e585089ad45b4b5ff6ec902e74f58007b2a  bin/oyama-hrt-cli
```

MD5：

```text
291a1df223a25d3fc7d73b3879da7726  bin/freebsd/oyama-hrt-app
94c6206a164dff7cc5f4a3c843af6eab  bin/freebsd/oyama-hrt-cli
48b6d3eb1cb3346737d8d5cc1f6f36df  bin/oyama-hrt-app
6778a4ce97e4b6a1534e1d7a581c44c6  bin/oyama-hrt-cli
```

在发布目录根下校验：

```sh
sha512sum -c SHA512SUMS
md5sum -c MD5SUMS
```

签名由维护者使用自己的密钥完成；仓库不提供预生成签名。

### 运行

Linux：

```sh
cd /path/to/Oyama-s-HRT-Tracker_linux-desktop
chmod +x bin/oyama-hrt-app bin/oyama-hrt-cli

OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations" \
  ./bin/oyama-hrt-app
```

FreeBSD：

```sh
cd /path/to/Oyama-s-HRT-Tracker_linux-desktop
chmod +x bin/freebsd/oyama-hrt-app bin/freebsd/oyama-hrt-cli

OYAMA_MIGRATIONS_DIR="$PWD/share/oyama-hrt/migrations" \
  ./bin/freebsd/oyama-hrt-app
```

CLI：

```sh
# Linux
./bin/oyama-hrt-cli version
./bin/oyama-hrt-cli db setup
./bin/oyama-hrt-cli db ping

# FreeBSD
./bin/freebsd/oyama-hrt-cli version
./bin/freebsd/oyama-hrt-cli db setup
./bin/freebsd/oyama-hrt-cli db ping
```

### 系统要求

- Linux x86-64 或 FreeBSD 15.x
- Qt 6.11.2 运行时：Core、Qml、Quick、QuickControls2、Network、OpenGL
- libpq 18.6（兼容 14+）
- PostgreSQL 服务端 14+
- 中文界面需要系统安装 Noto Sans CJK（FreeBSD 包名 `noto-sc`）

### 已知限制

- 当前只构建 Linux 与 FreeBSD；其他 BSD 发行版延后到 2.0.0。
- 发布物为动态链接二进制，需目标机具备匹配的 Qt / libpq 运行库。
- 波斯语与俄语为维护者初译，欢迎母语者提交修正。
- 模型结果是估算，不构成医疗建议。
- 应用完全本地运行：无账号、无遥测、无网络同步。

### 链接

- PR：https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/pull/9
- Wiki：https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/wiki
- 上游算法：https://github.com/Laozhong-2020/HRT-Tracker
