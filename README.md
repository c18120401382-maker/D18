# D18 Audio Bridge - Diagnostic 0.1

这是一个 Android Studio 工程，不是已编译 APK。

## 本版做什么
- 枚举 Android 当前可见的 USB 音频输出设备。
- 读取 USB DAC 公布的采样率、编码格式、声道信息。
- 在 Android 14/API 34 及以上，查询 `AudioManager.getSupportedMixerAttributes()`。
- 生成可复制的诊断报告。

## 本版明确不做什么
- 不接管 Apple Music。
- 不修改 Apple Music 的 UID 音频配置。
- 不直接 claim USB 接口或独占 DAC。
- 不伪称已经实现全局采样率自动切换。

## 构建
1. 用 Android Studio 打开本目录。
2. 使用 JDK 17。
3. 安装 Android SDK Platform 36。
4. 等待 Gradle Sync 完成。
5. Build > Build Bundle(s) / APK(s) > Build APK(s)。
6. APK 通常位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 测试
1. 连接 iBasso D18，保持 USB 输出已连接。
2. 打开本 App，点“重新检测 USB DAC”。
3. 复制完整报告发回。

## 技术依据
Android 官方文档说明，preferred mixer attributes 从 Android 14/API 34 提供；配置按调用应用 UID 归属，并且播放流必须使用相同的 AudioAttributes 与 AudioFormat。第三方 App 不能借此替另一个 App（例如 Apple Music）配置其输出。
