# 随身 WiFi 信号映射（FakeSim2）

把随身 WiFi（插卡版 MiFi，如中兴 U30 Pro）的移动网络信号映射成手机状态栏上的第二组信号（卡 2），面向 HyperOS 4 / Android 17 的 LSPosed 模块。

- 源码与详细说明：https://github.com/QinWuse/FakeSim2
- 下载：https://github.com/QinWuse/FakeSim2/releases

## 功能

- 状态栏第二组信号（5G/4G、信号格、运营商），随随身 WiFi 信号实时变化
- 系统 API 层伪造假订阅（默认 subId=100、槽位 1），系统组件与第三方应用识别为双卡
- 运营商预设（移动 / 联通 / 电信 / 广电）与自定义（名称、简称、MCC、MNC）
- 跟随 WiFi / 设备在线状态；断连时隐藏卡 2（默认，像未插卡）或显示无服务
- 开机自启、后台保活、HyperOS 风格界面
- 多协议探测：中兴 goform（U30 Pro 实测）、华为 HiLink、通用 HTTP 接口

## 安装

1. 环境：KernelSU / Magisk + Zygisk Next + LSPosed
2. 安装 APK，在 LSPosed 管理器中启用「随身 WiFi 信号映射」，作用域勾选 **系统框架（system）** 与 **系统界面（com.android.systemui）**
3. 重启手机
4. 连接随身 WiFi 热点，打开 App 点击「开始桥接」

## 兼容性

- 仅在中兴 U30 Pro（原厂固件）+ 小米 MIX Flip 2 / HyperOS OS4.0.5.0 / Android 17 上完成实机测试
- 其它机型、系统版本与随身 WiFi 设备（华为、TP-Link 等）请自测；OpenWrt 固件不含 goform 接口，暂不支持
- 仅修改状态栏显示与系统 API 返回值，不提供真实通话、短信或蜂窝数据

## 许可

本项目保留所有权利，详见源码仓库 LICENSE。
