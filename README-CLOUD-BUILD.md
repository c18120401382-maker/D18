# 如何生成可直装 APK（无需 Android Studio）

1. 在 GitHub 创建一个空仓库，名字例如 `D18AudioBridge`。
2. 将本 ZIP 解压后，把里面所有文件和 `.github` 文件夹上传到仓库根目录。
   - GitHub 网页端可用 Add file -> Upload files。
   - 确保 `.github/workflows/build-apk.yml` 一并上传。
3. 打开仓库的 Actions 页面，选择 `Build D18 Audio Bridge APK`。
4. 点击 `Run workflow`（如果上传到 main 后自动触发，也可直接打开最近一次运行）。
5. 等待绿色成功标记。打开该次运行页面底部的 Artifacts，下载 `D18-Audio-Bridge-debug`。
6. 解压后得到 `app-debug.apk`，发送到 OPPO Pad 4 Pro 并安装。

这是诊断版 APK，不会控制 Apple Music 或修改系统音频。它只读取 Android 可公开访问的 USB DAC 和 Mixer 能力。
