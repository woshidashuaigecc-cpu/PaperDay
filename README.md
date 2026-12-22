# 拾日手账 1.2

Android 8.0 及以上。原生 Java 和 Android View，无第三方运行库。需要网络权限，安装更新时需要系统授权。

## 检查更新

在首页底部点击“检查更新”。默认读取 woshidashuaigecc-cpu/PaperDay 的 GitHub 最新正式版，长按可修改更新源。手动确认下载后，校验 SHA-256、应用包名、签名证书和版本号，再调用安卓安装器。请保留原应用，直接覆盖安装。此操作不会同步日程数据。

发布者请使用递增的 versionCode，标签用 v1.2 这样的版本号。将本地签名后的 PaperDay-1.2.apk 作为同版本正式 Release 的附件。禁止提交签名文件及个人 API Key。ReleaseTest 可用 org.json:json:20240303 在 JVM 运行。

## 一句话创建日程

在首页点“一句话创建日程 · AI”。输入例如“明天早上八点查房，下午两点半到四点做实验，晚上七点读文献半小时，买牛奶”。点“本地识别”可离线处理常见中文时间，无需密钥。
如需 DeepSeek，点“AI 设置”填入自己的 API Key，默认模型 deepseek-flash。点“DeepSeek AI 识别”才会向 https://api.deepseek.com/chat/completions 提交输入、所选日期和设备当地时间。不会读取已有日程作为模型上下文。调用可能计费，勿提交患者隐私等敏感信息。密钥由 Android Keystore 管理的 AES 密钥加密保存，可在设置中清除。未内置共享密钥。
无明确时间的内容作为待办，只有起始时间时默认一小时，最晚到 23:59。日期和任务可能误识别，逐条核对后点击“确认创建”。点卡片可改，点 × 可移除。重复或跨天事项请拆开输入。
测试位于 tests，SmartTest 可直接用 JDK 17 运行，ApiTest 在 JVM 下使用 org.json:json:20240303 模拟返回，无网络调用。

## 使用
点顶部日期打开日历，周栏左右切换周次，日期下的小圆点表示当天有安排。
点时间安排或待办清单旁的添加按钮。定时日程支持当天起止时间，普通待办没有时间限制。
点击卡片编辑、改期或删除，勾选框可切换完成状态。分类、备注和完成状态均保存在本机。
未包含通知提醒、跨午夜日程、重复日程或云同步。清除应用数据或卸载会删除记录。

## 开发
在 Android Studio 中打开 PaperDay。使用 JDK 17，Gradle 8.9，Android Gradle Plugin 8.7.3 和 Android SDK Platform 35。未附带 Gradle Wrapper，可使用本地 Gradle 8.9 执行 gradle :app:assembleDebug。
随附的试用 APK 通过 Android Build Tools 35 和 JDK 17 直接编译，并使用本地测试证书签名。源码包不含签名密钥。重新签名的构建无法覆盖安装原版，卸载前请先自行记录重要日程。


