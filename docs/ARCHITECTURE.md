# 栖光架构

[返回首页](../README.md) · [构建与测试](BUILD.md)

应用使用原生 Android Views，包名为 `com.haolin.vontlocal`。下表从用户操作出发，列出排查问题时最先需要看的代码。

| 操作 | 入口 | 主要职责 |
| --- | --- | --- |
| 切换场景 | [HomeActivity](../app/src/com/haolin/vontlocal/HomeActivity.java)、[LinkWidget](../app/src/com/haolin/vontlocal/LinkWidget.java) | 接收应用内或桌面操作 |
| 执行联动 | [LinkService](../app/src/com/haolin/vontlocal/LinkService.java)、[LinkPolicy](../app/src/com/haolin/vontlocal/LinkPolicy.java) | 检查请求，调度两路控制，分开记录结果 |
| 连接 Vont | [DeviceTargets](../app/src/com/haolin/vontlocal/DeviceTargets.java)、[LocalHub](../app/src/com/haolin/vontlocal/LocalHub.java)、[BleController](../app/src/com/haolin/vontlocal/BleController.java) | 解析本机选择，管理蓝牙连接 |
| 控制挂灯 | [ScreenbarClient](../app/src/com/haolin/vontlocal/ScreenbarClient.java)、[ScreenbarPolicy](../app/src/com/haolin/vontlocal/ScreenbarPolicy.java) | 处理加密配置、设备校验和局域网请求 |
| 办公提醒 | [FocusService](../app/src/com/haolin/vontlocal/FocusService.java)、[FocusPolicy](../app/src/com/haolin/vontlocal/FocusPolicy.java)、[FocusTransition](../app/src/com/haolin/vontlocal/FocusTransition.java) | 管理工作与休息阶段、切换和停止 |
| 调整组件 | [WidgetSettingsActivity](../app/src/com/haolin/vontlocal/WidgetSettingsActivity.java)、[WidgetAppearance](../app/src/com/haolin/vontlocal/WidgetAppearance.java) | 保存外观并更新组件 |

## 一次场景切换

1. 用户从主页或桌面组件发起操作。联动服务检查操作类型，手动切换场景或全关会结束办公提醒。
2. 服务为本次请求建立任务和状态记录，读取场景参数。Vont 通过 BLE 通信，屏幕挂灯通过局域网通信。
3. 两组灯分别记录执行结果。只有一路失败时，先检查对应的目标选择、权限或局域网连接。不要根据另一组灯的响应推断两路都成功。

## 数据与验证边界

Vont 选择来自手机上的设备档案。挂灯凭据通过 Android Keystore 管理的密钥加密，保存在应用私有目录。公开仓库只提供[配置占位模板](../config/screenbar-import.example.json)。

策略测试位于 [tests](../tests/)，独立验收应用位于 [tests/android](../tests/android/)。构建脚本分别打包应用和验收工具。修改设备选择或配置逻辑时，还需核查旧选择兼容、升级后的凭据读取及[隐私边界](PRIVACY.md)。
