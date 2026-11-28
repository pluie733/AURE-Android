AURE Android 工程

当前环境没有安装 Android SDK / Android Gradle 构建环境，因此这里提供可由 Android Studio 打开的完整工程，尚未生成 APK。

生成 APK：
1. 在电脑安装 Android Studio（建议最新版）。
2. 解压 AURE-Android.zip。
3. Android Studio 选择 Open，打开解压后的 AURE-Android 文件夹。
4. 等待 Gradle 同步完成；如提示安装 Android SDK 35，请按提示安装。
5. 菜单 Build > Build Bundle(s) / APK(s) > Build APK(s)。
6. 成功后 APK 位于 app/build/outputs/apk/debug/app-debug.apk。

说明：
- 已将本次上传的 AURE HTML 原样放入应用 assets。
- 应用名：AURE；包名：com.aure.app；最低 Android 版本：Android 6.0。
- 已启用 JavaScript、DOM Storage、本地存储与网络访问，使用 HTTPS 本地资源域名加载页面，以支持 Web Crypto 等安全上下文能力。
- 页面调用的外部 API 仍需要有效的 API 配置及网络连接。
- 这是 Debug APK 的工程配置；正式发布建议在 Android Studio 中生成签名密钥并构建 Signed APK。
