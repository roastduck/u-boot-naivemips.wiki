## U-Boot编译方法

1. 编辑`configs/mipsel-linux-gnu`配置：`CONFIG_BAUDRATE` 置为串口波特率（9600），`CONFIG_DEBUG_UART_CLOCK` 置为串口时钟频率（25000000）。目前以太网驱动中的内存映射地址已改成u-boot要求的地址，如果原来写了软件用了旧的地址，请记得更改。
2. 使用`mipsel-linux-gnu`工具链编译，如下

```
export CROSS_COMPILE=mipsel-linux-gnu-
make naivemips_thinpad_defconfig
make all
```

`u-boot`为产生的ELF文件。

## 使用TFTP boot μCore

以下介绍实验版与Windows笔记本电脑直连的方法，如果是其他情况，也可以参考下面的做法。

1. 将电脑与实验版用双绞线相连。现在大部分笔记本电脑的网卡可以自动识别直连线和交叉线，如果你的笔记本不能，你需要用一根交叉线。
2. 运行u-boot。有一些默认设置需要注意，这些设置在u-boot中称为环境变量，可以通过`printenv 环境变量名`命令查看，或通过`setenv 环境变量名 环境变量值`修改。这些设置包括：`ipaddr`表示实验板的IP地址，默认是192.168.1.60；`serverip`表示TFTP服务器的IP地址，默认是192.168.1.30，**请将笔记本电脑与实验板相连的网卡设为此IP，或将此环境变量设为笔记本电脑该网卡的IP**；`bootfile`表示需要被boot的镜像文件名，没有默认值，**需要手动设置**。
3. 下载并安装[Windows下的TFTP服务端](https://bitbucket.org/phjounin/tftpd64/downloads/Tftpd64-4.62-setup.exe)，设置好你要用于文件共享的文件夹。
4. 编译μCore。将**专用于u-boot的镜像**`obj/ucore.ub`复制到共享文件夹下。**注意：为了编译`ucore.ub`，μCore的Makefile已做了修改，请使用更改后的版本。此外，编译此版本需要安装依赖`mkimage`，安装方法：`sudo apt-get install u-boot-tools`。**
5. 在u-boot中运行`tftpboot`，此命令会下载镜像，并将其加载到内存。
6. 在u-boot中运行`bootm`，进行boot。

## U-Boot需要的指令

- add
- addiu
- addu
- and
- andi
- b
- bal
- beq
- beqz
- bgez
- bgtz
- blez
- bltz
- bne
- bnez
- break
- cache
- div
- divu
- jalr
- jr
- lb
- lbu
- lh
- lhu
- li
- lui
- lw
- lwl
- lwr
- madd
- mfc0
- mfhi
- mflo
- move
- movn
- movz
- mtc0
- mul
- mult
- multu
- nop
- nor
- or
- ori
- sb
- sdbbp
- sh
- sll
- sllv
- slt
- slti
- sltiu
- sltu
- sra
- srav
- srl
- srlv
- sub
- subu
- sw
- sync
- wait
- xor
- xori