# 维护者发布流程

开发者自行构建与 CI 产物使用自己的调试签名。官方 Release 应持续使用维护者同一签名，密钥存放在仓库之外，不能上传 Git 或作为公开构建物。

## 准备版本

1. 更新 `mobile/AndroidManifest.xml` 中的 `versionName` / `versionCode`，关于页面、安装说明、CHANGELOG 和版本更新说明保持一致。
2. 运行 [测试](TESTING.md)，实机验证登录、同步、选课、考试、本地提醒、后台及覆盖升级。
3. 配置签名。已有维护者的旧工具缓存密钥会继续复用；其他密钥通过环境变量指定：

```powershell
$env:KEQI_KEYSTORE = 'C:\KeqiKeys\release.keystore'
$env:KEQI_KEY_ALIAS = 'keqi'
# 通过终端或 CI 秘密变量注入 KEQI_KEYSTORE_PASSWORD。
# 如密钥密码与 keystore 不同，还需 KEQI_KEY_PASSWORD。
.\.venv\Scripts\python.exe mobile\build.py
.\.venv\Scripts\python.exe mobile\package_release.py --previous-apk 'C:\KeqiReleases\previous.apk'
```

不要把密码写在提交的命令、脚本或日志中。打包会检查 APK 与当前源码/资源、依赖模块、签名及 SDK 元数据是否匹配；提供上一版本 APK 时还会确认签名相同。没有上一版时报告明确标为未核对升级签名。

## 0.11 系列发布检查清单

适用于 Android 0.11.1（`versionCode` 12）和 Windows 0.11.2。使用最终候选安装包逐项核对，记录源码提交、包的 SHA-256、验证环境和结果。未验证的项目明确标注，不用旧构建或匿名用例代替实机结果。

- [ ] **Android 安装与升级：** 将最终候选 APK 与 GitHub 正式发布的 0.10.0 APK 比对签名，校验源码及资源指纹、ZIP 对齐及非调试标志。实机从 0.10.0 覆盖安装，核对历史待办、课程选择及会话保留。已有实测见[安卓验证记录](../mobile/验证记录.md)。
- [ ] **Android 平台与提醒：** 用测试账号抽查学习通与 MOOC 作业、考试范围和截止时间；在兼容的真实设备上验证锁屏提醒及后台调度。核对与 Windows 的配对、双向修改和断网重连，确认任务不丢失、不重复。
- [ ] **Windows 安装与平台：** 校验安装 EXE 与便携 ZIP 的内容、版本和哈希，核对升级后数据保留。0.11.2 已实测安装升级和 MOOC 读取；用学习通官方登录流程重新登录后，复验课程与任务读取。见[桌面验证记录](DESKTOP_VERIFICATION.md)。
- [ ] **回归与发布资料：** 按[测试说明](TESTING.md)记录仓库、安卓、共享及桌面检查的实际结果。只有 GitHub Actions 跑过才标成 CI 通过；检查版本说明、附件和校验值，确认没有签名密钥、账号数据或本地诊断文件。

签名不一致、候选包含调试标志或覆盖升级丢失数据时应停止发布。其余未验证项在发布前复核并记录，不宣称已通过。

## 发布

提交版本更新，创建对应标签；通过 GitHub Release 上传经检查的 APK 和安装 ZIP。附件建议使用 ASCII 文件名，例如 `keqi-android-v0.10.0.apk`、`keqi-install-v0.10.0.zip`。记录上传后的字节数和 SHA-256，再更新 README 下载入口。

安装 ZIP 包含版本 APK、安装说明、项目 LICENSE 和 THIRD_PARTY；APK 中保留所有使用的许可声明。打包产物、生成报告及签名不进入 Git。

仓库中的 [0.10.0 原始构建信息](releases/v0.10.0-build.json) 对应标签 `v0.10.0`，不代表后续 `main` 的自编译字节。开源整理没有替换已有 Release 附件，许可证等未发布变化见 [CHANGELOG](../CHANGELOG.md)。后续版本应归档对应构建信息。
