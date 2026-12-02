# Orange Pi 5 Max 原生 Android 移植记录

## 当前状态

本仓库使用 LineageOS 22.2 官方清单，尚无 5 Max 的 Android 设备树、板级产品配置、可验证的内核及硬件适配，不能据此生成或刷写设备镜像。

Orange Pi 官方手册列出的 5 Max 原厂 Android 版本为 Android 13，其支持页面提供 Android 源码下载入口。获取完整源码或相匹配的原厂固件后，需先确定具体版本、分区布局、引导方式及固件来源，再开始移植。

## 已核查的参考

- [LineageOS 22.2 清单](https://github.com/LineageOS/android/tree/lineage-22.2)：系统源码基线。
- [Orange Pi 5 Max 厂商支持页面](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-5-Max.html)：设备资料与 Android SDK 入口。
- [Orange Pi 5 Max 用户手册](https://orangepi.net/wp-content/uploads/2024/09/OrangePi_5_Max_RK3588_User-Manual_vv1.2-1.pdf)：包含 Android 13 和对应板型的构建说明。
- [Android 15 Orange Pi 适配参考](https://github.com/dvab-sarma/android_local_manifest/tree/android-15.0)：其文档和设备配置面向 **5 Pro**。设备项目引用 `rk3588s-orangepi-5-pro-1.dtb`，不能作为 5 Max 的可启动配置。该工程还替换 build/soong、图形和 Wi-Fi 等项目，应逐项与 LineageOS 22.2 比较，不能直接覆盖系统清单。
- [官方 Linux 板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5max.conf)：指定 `rk3588-orangepi-5-max.dtb`。Linux 设备树可供核对板级硬件，不能单独证明 Android 启动兼容性。

## 后续适配顺序

1. 获取并核验 5 Max Android BSP 与目标启动介质；梳理 bootloader、DTB、内核、分区表、vendor 及固件的版本和许可证。
2. 建立 LineageOS 设备产品配置，按实际 BSP 接入内核、设备树和 vendor；核对 Android 15 的 VINTF、分区及 SELinux 要求。
3. 在 Linux 构建机同步完整源码，逐步处理编译和 HAL 兼容问题，生成适用于所选介质的镜像。
4. 用串口和 adb 进行真机调试，依次验证启动、显示、USB、存储、网络、音频和其他所需外设；记录具体镜像及已知问题。

如目标是在现有 Linux 中运行 redroid，流程不同：需要移植容器运行所需的内核、redroid 设备配置和 Android 15 框架改动，不能沿用上述原生启动配置。
