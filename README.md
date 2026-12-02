# Orange Pi 5 Max / LineageOS 22.2 移植

当前仓库提供 LineageOS 22.2 的上游 repo 清单，作为适配 Orange Pi 5 Max（RK3588）的起点；尚未包含该板的产品配置、内核、驱动或可刷写镜像。`default.xml`、`snippets/lineage.xml` 和 `snippets/pixel.xml` 来自 LineageOS/android 的 `353894cd50f4ba891e387d15bc45aede32d4cca2`。清单中的上游分支随时间更新，来源提交用于记录清单版本，并非锁定所有项目的提交。

原有 `snippets/redroid*.xml` 和 `snippets/rockchip.xml` 是 Android 12 / LineageOS 19.1 的历史配置，当前清单不加载它们。不能直接在 Android 15 上启用：需要先移植并验证相应的 redroid、Rockchip HAL 和框架修改。

继续移植需要先确定是直接在板上启动 Android，还是在板载 Linux 内运行 redroid；两者所需设备配置和启动方式不同。直接启动还需要 Orange Pi 5 Max 对应的 Android BSP（设备树、内核、bootloader、分区配置、固件和 HAL），并逐项适配 Android 15。厂商资料入口：[Orange Pi 5 Max 支持页面](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-5-Max.html)。

本仓库尚未完成源码同步、构建或真机测试，请勿将当前清单当作可刷写的设备配置。
