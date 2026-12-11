# 交接总结：Simple Live 仓库同步机制（写给下一个会话）

> 最后更新：2026-12-11。读完本文即可接手，**不需要**重读本仓库之前的会话历史。
> 仓库：`D:\project\simple_live\repo`（git 仓库根；Flutter 代码在 `repo/simple_live_app` 等子目录）

---

## 1. 仓库身份与分支模型（最重要，先懂这个）

- **GitHub 仓库**：`https://github.com/lg152-git/dart_simple_live`（`origin`，可读写）
- **上游仓库**：`https://github.com/June6699/dart_simple_live`（已配置为 `upstream` 远端；
  注意：早期会话里 origin 的 master 也是从 June6699 同步的，现在同步一律走 `upstream/master`）
- **分支模型**：
  | 分支 | 角色 |
  |------|------|
  | `master` | 本地跟踪 `upstream/master` 的"上游同步线"，只快进、不直接开发 |
  | `main` | **开发主线**（GitHub 默认分支），= 上游全部历史 + 本仓库 16 个原始定制提交 + 后续 CI/修复提交 |
  | `main-backup` | 首次合并前的 main 快照（`b9c7705`），安全网，本地 + origin 都有 |

- **关键特性**：`main` 与 `master` 历史上**没有共同祖先**（main 的根 `1a021a5` 是孤儿树），
  首次合并（`a00d7b3`）用了 `--allow-unrelated-histories`。现在两条线已有共同祖先，
  之后正常 `git merge master` 即可（`sync-upstream.ps1` 会自动检测兜底）。

- **远端状态（2026-12-11 核实）**：
  ```
  main = master = origin/main = origin/master = upstream/master = 2b910c8（main）/ fd5e669（master）
  main 与 origin/main 完全同步（ahead 0 / behind 0）
  upstream 无未同步提交（master..upstream/master = 0）
  ```
  即：**当前没有待同步的上游更新**。

## 2. 同步上游的标准流程（日常就这一条命令）

```powershell
cd D:\project\simple_live\repo

# 0. 网络：本机 github.com 直连不通，必须走代理（phantom 进程，端口 65533）
#    git 代理已配置好（本仓库级）：http.proxy / https.proxy = http://127.0.0.1:65533
#    若端口变了（看 phantom 是否还在 65533 监听），改：
#      git config http.proxy http://127.0.0.1:<新端口>
#      git config https.proxy http://127.0.0.1:<新端口>

# 1. 工作区干净（构建产物 dirty 可先 git checkout -- 或 git stash）
git status -s

# 2. 一键同步（fetch + 快进本地 master + merge 进 main + 白名单冲突解决 + 刷新清单 + 推送）
powershell -ExecutionPolicy Bypass -File .\sync-upstream.ps1

# 变体：
#   -DryRun   只看计划不动仓库
#   -NoPush   只本地合并不推送
```

### 同步后必做（纪律，详见 `FIX_LOG.md` 的"冲突解决纪律"）

1. **编译验证**：`cd simple_live_app; flutter pub get; flutter build windows --debug`
   （白名单机制的副作用：上游对 page 用的新 API 不会自动带进保留的 controller，
   必须靠编译暴露；上次 `totalViewers` 就是这么发现并修的）
2. **白名单里被上游改过的文件**（脚本输出里 `[ours]` 的那些）需要手工挑拣上游的新改动：
   方法 = 三方合并：
   ```powershell
   # base = 合并前 main 的上游基线；ours = 当前 main 文件；theirs = 上游 master 文件
   git show <base>:<file> > base.txt; git show main:<file> > ours.txt; git show master:<file> > theirs.txt
   git merge-file -L ours -L base -L theirs ours.txt base.txt theirs.txt
   # 逐个冲突块判断：白名单定制保留 ours，上游新功能取 theirs（通常取 theirs + 确认定制还在）
   ```
3. 确认 `git diff master main --stat` 里白名单文件的定制差异还在。
4. 提交挑拣结果（`chore: cherry-pick upstream fixes into whitelisted files (xxx sync)`）+ 推送。

## 3. 白名单机制（定制保护）

- **权威清单**：`main_customizations.md`（仓库根目录，已入库，.gitignore 已豁免）
  - "## 清单" 表 = 源码定制；"## 永久定制" 表 = 离线/构建文件（vendor CMakeLists、7z、脚本、CI 工作流等）
  - 两张表并集 = `sync-upstream.ps1` 的冲突白名单（当前 27 个文件）
- **冲突解决策略**：白名单内 → 取 main（--ours，保留定制）；白名单外 → 取 master（上游权威）
- **维护规则**：
  - 新增定制文件 → 提交后把路径加进对应表，否则下次同步它的冲突会被取 master、定制丢失
  - 放弃某定制（接受上游版）→ 删掉对应行
  - 脚本每次同步自动刷新"清单"表的差异行数，手工维护的是"定制说明"列与"永久定制"表

### 当前白名单核心内容（节选）

| 文件 | 定制说明 |
|------|------|
| `simple_live_app/lib/modules/follow_user/follow_user_controller.dart` | 关注页自动刷新性能优化 |
| `simple_live_app/lib/modules/follow_user/follow_user_page.dart` | 关注页精简状态/平台分组与进度提示 |
| `simple_live_app/lib/modules/live_room/live_room_controller.dart` | 火花数值只保留 HTTP 轮询观看人数；直播间关注列表仅显示开播中 |
| `simple_live_app/windows/runner/flutter_window.cpp/.h` | 窗口创建后首帧渲染再显示（白闪修复）+ 启动尺寸基线（配合 bb67a6b） |
| `simple_live_core/lib/src/huya_site.dart` | 虎牙断流修复 |
| `simple_live_app/pubspec.yaml` | 钉 dynamic_color 1.8.1（1.9.0+ 有 Android 编译 bug） |
| `third_party/media_kit_libs_windows_video/windows/CMakeLists.txt` | **vendor 模式**：跳过 GitHub 下载，用本地预取的 7z（离线构建核心） |
| `third_party/media_kit_libs_windows_video/*.7z` | 本地预取的 ANGLE / libmpv 资源 |
| `.github/workflows/*.yml` | 自定义 CI（build-windows 等，仅手动触发省配额） |

## 4. 构建与验证

### 前置要求
- Flutter（含 Windows desktop）、VS 2022 Build Tools（C++ 工作负载 + CMake）、Git
- **网络受限**：构建全程用本地 vendor 的 7z，无需 GitHub；但 `flutter pub get` 需要
  pub.dev（国内可走 pub 镜像或代理）
- 白屏问题（Low Mandatory Level 完整性标签）：跑 `powershell -File .\fix-integrity.ps1` 修复

### 构建命令
```powershell
cd D:\project\simple_live\repo\simple_live_app
flutter pub get
flutter build windows --debug     # 或 --release
# 产物：build\windows\x64\runner\Debug\simple_live_app.exe（必须和同目录 dll 一起运行）
```

### 测试基线（既有失败，非合并引入，2026-12-11 确认仍存在）
- app：`test/account_page_test.dart` 失败（上游自己的 ListTile/ColoredBox 警告被测试框架当异常）
- core：`test/douyin_game_artwork_test.dart` 4 个 + `simple_live_core_test.dart` 的 douyin searchRooms 失败
  （期望 png 资产、实际 webp，上游 24 个同步提交没动过这些文件）
- 其他 93+54 个测试通过。跑 core 测试前若遇 `meta-1.19.0` 包损坏（乱码），删
  `C:\Users\Lg152\AppData\Local\Pub\Cache\hosted\pub.dev\meta-1.19.0` 再 `flutter pub get`

## 5. 环境要点（本机特有，换机器全要重配）

| 项 | 值 |
|----|----|
| 仓库根 | `D:\project\simple_live\repo` |
| git 代理 | 本仓库级 `http.proxy`/`https.proxy` = `http://127.0.0.1:65533`（phantom 进程提供） |
| git 身份 | 本仓库级 `user.name=Lg152`、`user.email=2075992420@qq.com`（全局未配！） |
| PowerShell 陷阱 | git 的成功输出走 stderr，PS 5.1 下 `2>&1` 会显示红字；脚本已用 `&` + 显式检查 `$LASTEXITCODE` 规避 |
| 编码陷阱 | .ps1 里含反引号（PowerShell 转义符）的正则**必须用单引号字符串**；中文正则用 `[char]0xXXXX` 拼 |

## 6. 提交历史速查（main，从旧到新）

```
1a021a5  main 孤儿树根（Simple Live 源码初始导入）
   ...    16 个定制提交（关注页/直播间/离线 vendor 等）
b9c7705  main-backup 快照点
a00d7b3  首次 --allow-unrelated-histories 合并 master
2420476  修 CMakeLists 回 vendor 模式
1e933c6  从 main-backup 找回被覆盖的 8 个定制文件
7f1700a  首用 sync-upstream.ps1
05687c8  添加 sync-upstream.ps1 + main_customizations.md
18dffdc  冲突解决纪律文档
f94eecd  钉 dynamic_color 1.8.1（会话外操作）
bb67a6b  白闪修复 + 窗口尺寸基线（会话外）
b0129c5..d6df492  CI 工作流系列（ios-ipa / android-apk / 手动触发）
8e4b95c  去关注列表"正在观看"标识 + 虎牙断流修复
5e3c466  第二次同步上游 53371e1→(含 15 提交)
f14e8a4  补 totalViewers（白名单副作用修复）
d755b04  白名单扩到 28 文件
7108074/5e3c466 第三次同步上游 fd5e669（24 提交，v1.13.3：省电模式/弹幕限帧/输入法崩溃修复等）
133fbca  白名单文件手工挑拣上游改动（controller/watchdog/flutter_window）
a8f67c4  脚本 ErrorActionPreference 修复
8f601a2..2b910c8  CI Windows 打包系列（绿色 zip 替代 MSIX/Inno，GITHUB_WORKSPACE 路径）
bee2ac9  补 _sampleAndroidVideoOutputDrops 方法定义
```

## 7. 已知坑清单（踩过才活下来的）

1. **无脑 `--theirs` 会覆盖定制** → 白名单 + 挑拣纪律（第 2、3 节）
2. **白名单副作用**：上游给 page 加新 API 时保留的 controller 缺定义 → 每次同步后必须编译（`totalViewers`、`_sampleAndroidVideoOutputDrops` 两次踩到）
3. **PS 5.1 把 git stderr 当错误** → 红字刷屏，看 `$LASTEXITCODE` 判断真实成败
4. **`Where-Object {...} -join` 语法错误** → 管道结果要先 `@(...)` 包裹再 join
5. **双引号字符串含反引号** → 变换行符炸语法；含反引号正则用单引号，中文用 `[char]` 码点
6. **`.gitignore` 的 `*.md` 通配** → 已豁免 `FIX_LOG.md`/`main_customizations.md`（第 91-93 行），新增 .md 文档记得加豁免
7. **pub 缓存损坏** → 删对应包目录重 `pub get`
8. **构建产物被 git 跟踪**（`simple_live_core/build/*` 历史遗留）→ 构建后工作区会 dirty，`git checkout --` 恢复即可，别当异常

## 8. 下一个会话最常做的几件事（按概率排序）

1. **上游又更新了** → 第 2 节流程：`sync-upstream.ps1` → 编译 → 挑拣 `[ours]` 文件 → 推 main
2. **加了新定制** → 提交 + 加进 `main_customizations.md`
3. **CI 打包** → `.github/workflows/build-*.yml` 手动触发（`workflow_dispatch`）
4. **白屏** → `fix-integrity.ps1`
5. **查状态** → 第 1 节的分支位置命令
