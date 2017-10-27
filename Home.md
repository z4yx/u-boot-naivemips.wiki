##  背景

U-Boot是一个启动引导程序，常见于嵌入式系统中，用于引导Linux等操作系统。在Thinpad教学实验板上，设计MIPS处理器运行U-Boot引导程序，可以支持从Flash、U盘、网络等来源加载Linux、uCore系统镜像并引导。

在实践中，U-Boot通常作为二级引导程序，放置在外部存储设备中。CPU复位后首先执行一级引导程序（BIOS），一级引导程序将U-Boot复制到内存后，跳转到U-Boot入口地址，U-Boot开始运行。


## 开发环境
U-Boot主要开发工具为GCC交叉编译工具链，包括GCC及Binutls。在开发时我们使用了Ubuntu 16.04操作系统提供的软件包“gcc-mipsel-linux-gnu”和“binutils-mipsel-linux-gnu”。其他版本的Linux发行版提供的MIPS工具链，或者自行编译的工具链原则上也可以使用。

## 移植过程

我们选用U-Boot 2017.7版本作为基础，以NaiveMIPS为例添加芯片和板级支持代码。移植选用的源代码来源于U-Boot主线 https://github.com/u-boot/u-boot 。主要的移植步骤如下：

### 添加SoC平台
在源码树的`arch/mips`目录下面是整个MIPS平台的支持代码，我们需要向其中添加一款新的芯片，即NaiveMIPS。这主要涉及到修改或添加几个文件。

- **arch/mips/Kconfig** 添加MACH\_NAIVEMIPS选项，描述平台的基本特征
- **arch/mips/Makefile** 针对NaiveMIPS平台的特定编译选项
- **arch/mips/mach-naivemips/Kconfig** NaiveMIPS支持的电路板列表

NaiveMIPS处理器与MIPS32 Release1 规范最接近，因此我们在MACH\_NAIVEMIPS选项中select SUPPORTS\_CPU\_MIPS32\_R1，从而复用U-Boot中对于该规范已有的实现代码。

同时由于指令实现上的差异，在编译选项中，针对本平台添加`-mno-branch-likely`和`-mdivide-breaks`，这是为了避免产生未实现的Branch Likely和TEQ指令。

### 添加板级描述

在新的SoC平台基础上进一步增加使用该平台的电路板描述和外设驱动描述。以大赛实验箱平台为例，该步骤主要涉及到修改或添加几个文件。

\item[arch/mips/mach-naivemips/Kconfig] 平台支持的电路板列表中添加TARGET\_NAIVEMIPS\_NSCSCC
\item[board/nscscc/Kconfig] 实验板的基本信息描述
\item[board/nscscc/FPGA-A7/] 新建实验板的代码目录
\item[board/nscscc/FPGA-A7/Makefile] 实验板的代码编译控制文件
\item[board/nscscc/FPGA-A7/naivemips\_nscscc.c] 实验板初始化代码
\item[arch/mips/dts/naivemips\_nscscc.dts] 实验板设备树文件
\item[include/configs/naivemips\_nscscc.h] 实验板配置类宏定义
\item[configs/naivemips\_nscscc\_defconfig] 实验板默认配置

