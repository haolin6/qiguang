# 构建与测试

[返回首页](../README.md) · [使用与升级](GETTING_STARTED.md) · [验收记录](VALIDATION.md)

在仓库根目录执行命令。构建脚本直接调用 JDK 和 Android SDK 工具，无需下载 Gradle 依赖。

| 任务 | 需要的工具 |
| --- | --- |
| 策略单测 | Python 3.10+、JDK 21 |
| 生成 APK | 另需 Android SDK Platform 35、Build Tools 35.0.0 |
| 模拟器验收 | 另需 Platform Tools 和已启动的 Android 模拟器 |
| 源码隐私扫描 | Python 3.10+、Git 工作树 |

设置 `JAVA_HOME` 和 `ANDROID_HOME`，或复制 [local.properties.example](../local.properties.example) 为仓库根目录的 `local.properties` 并填入路径。若两种方式都设置了，脚本优先使用本地文件中的对应配置。

## 策略测试

```sh
python tools/build.py --unit
```

运行场景联动、挂灯和办公提醒的 Java 策略测试，无需 Android SDK 或连接设备。

## 编译与签名

```sh
python tools/build.py
```

中间文件写入 `build/`，安装包写入 `dist/qiguang-0.8.3.apk`。默认使用本机 Android debug keystore，缺失时生成。可通过 `--keystore`、`QIGUANG_KEY_ALIAS` 和 `QIGUANG_KEYSTORE_PASSWORD` 指定签名。保管好原签名文件和口令，避免提交到 Git。

当前 APK 保留调试能力，便于本机授权导入配置及验收。构建不会安装到手机，也不会创建 GitHub Release。

## 模拟器验收

先启动专用测试模拟器，再运行以下命令。将示例序列号换成目标模拟器的实际序列号。验收会安装应用和测试工具，并写入测试状态。

```sh
python tools/build.py --acceptance
python tools/verify_emulator.py --serial emulator-5680
```

验收脚本拒绝物理手机，使用合成设备和无效 Token。独立测试 APK 位于 `build/acceptance/acceptance.apk`，验收结果写入 `build/validation/`。模拟器结果不涵盖真实灯光和厂商省电策略。

## 提交前检查

```sh
python tools/privacy_scan.py
git diff --check
git diff --cached --check
```

检查已生成的安装包时运行 `python tools/privacy_scan.py --artifact dist/qiguang-0.8.3.apk`。额外的本机阻止列表和敏感信息处理方法见[隐私说明](PRIVACY.md)。

[持续集成](../.github/workflows/checks.yml)运行源码隐私扫描和策略单测。编译、模拟器或实机验证根据[开发规范](../CONTRIBUTING.md)和变更范围另行执行。
