# 草地扫雷 / Realistic Minesweeper

[English](README.md)

全屏 3D 草地上的经典扫雷游戏，支持 Web、Windows（Tauri 2）和 Android（Capacitor）。无需账户；没有排行榜、后端、云端成绩或 iOS 工程。


## 第一次游戏与本地开发路线

1. 按下文 pnpm 指令启动 Web 版，打开终端显示的本地地址，选择初级（9×9、10 雷）。
2. 翻开第一格：相邻格受首次点击保护，计时开始。用右键或长按标记有把握的雷；手机不便长按时切换顶部翻开/标记模式。只有相邻旗子数量与数字匹配时，才尝试点击数字联动翻开。
3. 踩雷后重开。翻完安全格可在本地成绩中查看记录；刷新页面会开始新局，设置与完成记录仍留在设备上。
4. 在设置中降低图形质量、关闭可选动效/声音或切换语言；棋盘移出视野时使用重置视角。开发时先验证 Web 游戏，再按 Windows/Android 独立构建说明生成原生外壳。

**排查：** 渲染缓慢时调整画质并使用可用 WebGL 的浏览器；浏览器倾斜输入需支持的传感器及 HTTPS/localhost 安全环境。首次离线游玩前必须完成 service worker 缓存安装，开发服务已运行不等于离线包已就绪。

## 游戏操作

| 操作 | 鼠标 / 键盘 / 手机 |
| --- | --- |
| 揭开 | 左键 / Enter 或空格 / 点击 |
| 标旗 | 右键 / F / 长按 450 ms，或顶部揭开/标旗切换 |
| 和弦 | 点击满足相邻旗数的已揭开数字 / C |
| 重开 | R；回到中央：Home |
| 移动 / 缩放 | 拖动；滚轮或双指缩放 |

初级 9×9/10 雷，中级 16×16/40 雷，高级 30×16/99 雷（手机 16×30）。自定义棋盘每边至少 5，长边最多 40、短边最多 30；雷数为 1 至格数减 9。首次揭开及相邻格安全；雷由种子洗牌生成。所有布局保持正方形格子。手机自动使用竖屏布局。

首次揭开时开始计时，胜负后冻结；后台时间计入计时。失败播放连锁土壤、烟雾、火花与闪光；重开可停止特效，减少动态效果模式显示静态状态。设置可切换系统/中文/英文、倾斜光照、画质、音效和震动。成绩记录包含模式、尺寸、雷数、准确用时及完成日期，本地按新到旧保存。页面刷新会开始新游戏。

## 开发

需要 Node.js 22+ 和 pnpm 11：

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm test
pnpm build
pnpm preview
pnpm test:e2e
```

浏览器测试使用本机 Chrome，可在 `playwright.config.ts` 中配置其他 Chromium。CI 使用 Node.js 24。

## 架构

- [packages/game-core](packages/game-core) — 无平台依赖的 TypeScript 游戏规则。
- [packages/renderer](packages/renderer) — Babylon、PBR 地形、HDR 光照、程序化植被、GPU 风场、相机与输入。
- [apps/web](apps/web) — React HUD、双语设置、触觉反馈、离线 Service Worker。
- [apps/desktop](apps/desktop) — Tauri 2 / Rust Windows 外壳。
- [apps/mobile](apps/mobile) — Capacitor Android 外壳。

渲染循环与 React 状态分离；自动画质按实际帧率选择；优先 WebGPU，兼容 WebGL。倾斜仅影响场景光照并需要 HTTPS/localhost、传感器及校准，不会旋转画板或相机。音量默认总音量 90%、音效 85%，保存过的用户设置保留，原生限制器用于重叠音效峰值。图标生成：`python assets-source/icons.py`（需要 Pillow）。

## 部署和离线

`pnpm build` 将全部资源和版本化离线缓存写入 `dist/`；HTTPS/localhost 下首次成功完整缓存后可离线游玩。原生应用直接内置资源；Android 不需要网络权限。可用自己的 Cloudflare 账户，经 Wrangler 认证后运行 `pnpm deploy` 手动发布静态资源；没有 Worker API。

### Windows

需稳定版 Rust MSVC、Visual Studio C++ Build Tools、Windows SDK 和 WebView2。

```sh
pnpm desktop:dev
pnpm desktop:build
```

生成 NSIS 安装包及可执行文件，尚未签名；发布请使用自己的证书。

### Android

需 JDK 21、Android SDK platform 36、Gradle 8.14+。

```sh
pnpm mobile:sync
pnpm --dir apps/mobile android
```

在 Android Studio 编译，或配置 `ANDROID_HOME` 后执行 `apps/mobile/android/gradlew assembleDebug`。调试 APK 使用调试密钥，正式发布请保护自己的发布密钥。

## 验证与素材

自动化测试覆盖规则、桌面/模拟触摸、视口、语言设置和离线刷新；原生构建不代表真机帧率、传感器、GPU 兼容性或发行签名已验证。视觉实现为可工作基线，不宣称完成最终照片级艺术效果。

纹理、HDR、几何模型和源素材说明见 [ASSETS.md](ASSETS.md)；第三方许可见 [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)。详细渲染与美术说明见 [英文 README](README.md#validation-boundary)。
