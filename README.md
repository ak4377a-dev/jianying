# LuminaCut Studio (Apple HIG 风格 Android APK 工程)

基于 **Apple Human Interface Guidelines (HIG)** 与 **Final Cut Pro / iOS Liquid Glass** 视觉语言设计的专业移动端视频剪辑软件，内置完整的剪映核心功能引擎，并配置了 GitHub Actions 云端自动构建工作流。

## 如何在 GitHub 上一键编译生成 APK（零本地环境配置）

1. 解压本压缩包，将 `LuminaCut-Android` 目录内的所有文件推送或上传到你的 GitHub 仓库根目录（确保 `.github/workflows/build-apk.yml` 存在）。
2. 进入 GitHub 仓库的 **Actions** 选项卡。
3. 等待约 1~2 分钟，`Build LuminaCut Android APK` 会自动完成编译（也可点击 **Run workflow** 手动触发）。
4. 编译完成后，点开对应构建记录，在底部 **Artifacts** 下载 **`LuminaCut-Android-APK`**，解压即可获得可直接在安卓手机安装的 `app-debug.apk`。

## 本地预览 UI
直接用任意浏览器打开 `app/src/main/assets/index.html`，即可在桌面或手机浏览器中实时预览完整的 Apple HIG 剪辑界面与导出引擎。
