# 栖光 Qiguang

在 Android 手机上同时控制 Vont 双灯和屏幕挂灯。点一下桌面组件，就能让两组灯切换到各自保存的办公、睡前或床上场景。手机通过蓝牙和局域网直接连接灯具，无需额外网关。

**0.8.3 预发布版** · Android 8.0 及以上 · 原生 Java 与 Android Views

[快速开始](docs/GETTING_STARTED.md) · [构建与测试](docs/BUILD.md) · [架构](docs/ARCHITECTURE.md) · [更新记录](CHANGELOG.md)

<img src="docs/images/widget-two-row.png" alt="栖光两排桌面组件，包含四个场景入口和办公提醒" width="720">

## 日常使用

- **场景联动**　分别保存两组灯的参数，切换办公、睡前、床上或全关。床上场景支持两组灯各自的原生延时关灯。
- **办公提醒**　自定义工作与休息时长、休息亮度和色温。开始前确认，单独结束提醒会保持当前灯光。切换场景或全关会结束提醒。
- **桌面组件**　4×2 两排布局，底板透明度可调。文字和按钮保持清晰。
- **单灯控制**　调节 Vont 的颜色、亮度、分段、两路暖光和内置效果，保存静态场景。挂灯支持亮度、色温、模式及本地设置。

## 连接设备

| 已适配型号 | 连接方式 | 首次使用 |
| --- | --- | --- |
| Vont TLB01（产品代码 300029） | 蓝牙 BLE | 在设备页扫描并选择自己的灯 |
| 屏幕挂灯 1S（`yeelink.light.lamp22`） | 同一局域网 | 通过授权 ADB 导入设备所有者的本地配置 |

挂灯配置需要设备所有者持有的 Token。请先阅读[配置与升级说明](docs/GETTING_STARTED.md)和[隐私说明](docs/PRIVACY.md)。原厂应用、米家规则和遥控器可继续使用，外部自动化也可能改变灯光状态。

当前 APK 保留调试能力。0.8.3 已完成[模拟器验收](docs/VALIDATION.md)，调整设备地址配置后的实灯回归、真实桌面显示和省电策略仍待验证。

## 从源码运行

安装 Python 3.10+、JDK 21、Android SDK Platform 35 和 Build Tools 35.0.0，按[构建指南](docs/BUILD.md)设置路径。在仓库根目录运行以下命令。

```sh
python tools/build.py --unit
python tools/build.py
```

安装包位于 `dist/qiguang-0.8.3.apk`。覆盖安装前请核对签名，避免丢失现有设备配置。

## 仓库导航

| 目录 | 内容 |
| --- | --- |
| [app](app/) | 原生 Java、Android 资源与 Manifest |
| [config](config/) | 不含真实设备信息的配置模板 |
| [docs](docs/) | 使用、构建、架构、隐私和验收说明 |
| [tests](tests/) | 策略测试及独立的 Android 验收工具 |
| [tools](tools/) | 构建、模拟器验收与隐私扫描脚本 |

原厂 APK、反编译产物、个人授权资料及历史实灯导出不在仓库中。

## 开发协作

请从[开发规范](CONTRIBUTING.md)开始，代理协作请先读 [AGENTS.md](AGENTS.md)。每项改动使用独立分支，完成验证后提交 PR，收到维护者对本次变更的明确确认后再合并。
