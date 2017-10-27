##  背景

U-Boot是一个启动引导程序，常见于嵌入式系统中，用于引导Linux等操作系统。在Thinpad教学实验板上，设计MIPS处理器运行U-Boot引导程序，可以支持从Flash、U盘、网络等来源加载Linux、uCore系统镜像并引导。

在实践中，U-Boot通常作为二级引导程序，放置在外部存储设备中。CPU复位后首先执行一级引导程序（BIOS），一级引导程序将U-Boot复制到内存后，跳转到U-Boot入口地址，U-Boot开始运行。