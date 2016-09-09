**请不要使用其它设备的OTP，否则你的设备一定会变砖！**

本教程的最后一步是安装arm9loaderhax和Luma3DS，以便启动机器的数毫秒内就能进入CFW。这要用到[AuroraWright](https://github.com/AuroraWright/)编写的SafeA9LHInstaller。

这将安装[AuroraWright版](https://github.com/AuroraWright/arm9loaderhax)arm9loaderhax.

我们还会配置通过arm9loaderhax启动payloads（小程序）的能力，使我们能通过恢复备份，将通常情况下变砖的设备解砖。

#### 步骤概述

本节我们将完成之前所有工作的最终目的：安装arm9loaderhax。

这几乎是所有设备破解中最好的一种，因为它能被永久安装到NAND固件分区中，并在大多数系统文件启动前运行，使得它不仅可以在*任何*版本上生效，而且能保护其自身，并可以从大多数使非a9lhax的3DS变砖的情况恢复，如一个损坏的桌面菜单（home menu）或者安装了一个错误的title（条目，如系统文件、游戏、软件等等）。

在加载完NAND之后，arm9loaderhax会启动`arm9loaderhax.bin`文件，它可以是任何有效的arm9 payload。你可以随时替换该文件，尽管Luma3DS允许在启动时按下按键来启动对应的arm9 payloads。

本教程中，我们使用[AuroraWright](https://github.com/AuroraWright/)提供的Luma3DS来直接启动一个破解过的SysNAND，使我们能完全避免使用RedNAND，从而极大地简化使用破解的3DS系统的步骤，并节省SD卡的空间。

当arm9loaderhax安装好，并且Luma3DS正确配置之后，我们会将之前的备份恢复。

在这个过程当中，我们还会安装像下面所示的几个工具：
+  **FBI** *(安装CIA格式的游戏和应用)*
+  **Luma3DS Updater** *(轻松升级我们安装的CFW)*
+  **Hourglass9** *(可以进行NAND和卡带操作的多功能工具)*

#### 你需要的

* [`Nintendo DS Cart Whitelist - v11264.cia`](https://plailect.github.io/Guide/Nintendo%20DS%20Cart%20Whitelist%20-%20v11264.torrent) ([备用链接](https://mega.nz/#!IxsnkTgT!bJ25Ne23-U5YX02gjQflKXTcKmffLLxuz0r4yQO7lrI)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDVTc3cW9QRmIxRDQ))
* <a href="https://plailect.github.io/Guide/data_input_v2.torrent" target="_blank">data_input_v2.zip</a> ([备用链接](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* <a href="https://plailect.github.io/Guide/aeskeydb.torrent" target="_blank">aeskeydb.bin</a> ([备用链接](https://mega.nz/#!Y5UEyIJb!_FLHUUqjtfLaez8FNEM3tG7NHWrkkwmyj93ZNUeOUxI)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDTm5VZW1ZcHZ1NzQ))
* 最新版的 [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases/latest) *(noscreeninit版本)*   
* 最新版的 [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases/latest) *(普通版本, __不用__ "dev"版本)*
* 最新版的 [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases/latest)
* 最新版的 [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* 最新版的 [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases/latest)
* 最新版的 [Hourglass9](https://github.com/d0k3/Hourglass9/releases/latest)
* 最新版的 [Luma3DS Updater](https://github.com/Hamcha/lumaupdate/releases/latest)
* 最新版的 [DspDump](https://github.com/Cruel/DspDump/releases/latest)
* 最新版的 [FBI](https://github.com/Steveice10/FBI/releases/)
* Homebrew [Starter Kit（新手包）](http://smealum.github.io/ninjhax2/starter.zip)

#### 操作指南

##### 章节 I - 准备工作

1. **复制你SD卡上的`/files9/`目录到你电脑上一个安全的地方，并进行多位置备份（比如放到网盘里面）；当你把系统搞挂时，这里面的文件可以将你从所有数据丢失中挽救回来**
2. 在SD卡创建 `cias` 文件夹，如果已经存在，则不用创建
3. 删除SD卡的 `3ds` 文件夹，如果存在的话
4. 解压`starter.zip` 并复制`starter`文件夹下的所有内容到你SD卡的根目录    
5. 确保 `NANDmin.bin` 和 `NANDmin.bin.sha` 在SD卡的 `/files9/` 文件夹下。如果你没有这个备份，继续阅读，在章节 IV 中会告诉你该如何去做。
6. 从`data_input_v2.zip`压缩包中解压并复制`a9lh`文件夹到SD卡的根目录
7. 复制arm9loaderhax压缩包中的 `payload_stage1.bin` 和 `payload_stage2.bin` 到你SD卡的 `a9lh` 目录
8. 复制SafeA9LHInstaller压缩包的 `arm11.bin` 和 `arm9.bin` 到SD卡的根目录
9. 从hblauncher\_loader压缩包复制 `hblauncher_loader.cia` 到你SD卡的 `/cias/` 目录
10. 从Luma3DS Updater压缩包复制 `lumaupdater.cia` 到你SD卡 `/cias/` 目录
11. 从FBI压缩包复制`FBI.cia` 到你SD卡的 `/cias/` 目录
12. 复制 `Nintendo DS Cart Whitelist - v11264.cia` 到你SD卡的 `/cias/` 目录
12. 复制Luma3DS压缩包的 `arm9loaderhax.bin` 到你SD卡的根目录
13. 在你SD卡的根目录创建一个叫 `luma` 的文件夹
14. 在SD卡的`luma` 文件夹里创建 `payloads` 文件夹
15. 将Hourglass9压缩包的 `Hourglass9.bin` 复制到你SD卡的 `/luma/payloads/` 目录并重命名 `Hourglass9.bin` 为 `start_Hourglass9.bin`
16. 复制 `aeskeydb.bin` 到你SD卡的 `/files9/` 目录
17. 复制 `DspDump.3dsx` 到你SD卡的 `/3ds/` 目录

##### 章节 II - 安装 arm9loaderhax

1. 重新插入你的SD卡到你的2.1.0 3DS
2. 在3DS的浏览器里打开 `http://dukesrg.github.io/2xrsa.html?arm11.bin` 网址
    + 如果出现错误，[参见这个问题排查](Troubleshooting#ts_browser)
    + 如果出现花屏，[参见这个问题排查](Troubleshooting#ts_safe_a9lh_screen)
3. 按（Select）选择Full Install
4. 安装程序将在你的设备上安装arm9loaderhax（速度很快）
5. 之后启动进入黑屏或出现提示"An old unsupported NAND has been detected"是正常的（Luma3DS不能加载2.1.0的NAND），继续按照教程
6. 关机，有必要的话长按电源按钮强制关机
7. 从你SD卡的`/a9lh/`目录将你设备专属的`otp.bin`文件拷贝到你计算机上一个安全的位置，并备份到多个地方（例如在线文件存储），然后重新插入SD卡到你的2.1.0 3DS上

##### 章节 III - 设置 Luma3DS

1. 在启动时按下select键，进入Luma3DS的菜单
    + 请确保按电源键之前按住select
    + 如果黑屏，[参见这个问题排查](Troubleshooting#ts_sys_a9lh)   
    + 如果你进入了SafeA9LHInstaller，[参见这个问题排查](Troubleshooting#ts_safe_a9lh)
2. 通过方向键和A键来启用以下设置： 
    + "Autoboot SysNAND"
    + "Use SysNAND FIRM if booting with R (A9LH)"
    + "Show current NAND in System Settings"
    + "Show GBA boot screen in patched AGB_FIRM"
3. 如果你正在使用新3DS，你*还*应该启用如下设置：
    + 移动"New 3DS CPU"设置栏的光标到"Clock+L2(x)"，以提升游戏性能
4. 按下Start键保存设置并重启
    + 如果卡机，长按电源关机，并继续本教程
5. 之后启动进入黑屏或出现提示"An old unsupported NAND has been detected"是正常的（Luma3DS不能加载2.1.0的NAND），继续按照教程

##### 章节 IV - 恢复系统

**如果你在看本教程之前已经破解并安装了EmuNAND或RedNAND ，并且想把你原来的EmuNAND或RedNAND移动到新的SysNAND自制固件中，[请参考RedNAND](Move-RedNAND).**

**如果你没有可以使用的NAND备份，请按照[9.2.0 ctrtransfer](9.2.0-ctrtransfer) 的操作指南的第四步**

1. 按住Start开机进入Hourglass9
2. 选择 "SysNAND Backup/Restore..."
3. 选择 "SysNAND Restore (keep a9lh)"
4. 确认并从`NANDmin.bin`恢复
5. 回到主菜单，按(Select)弹出你的SD卡，并插入电脑
6. 定位到你SD卡的`/Nintendo 3DS/(32 字符ID)/(32 字符ID)/extdata/00000000/`目录
    + 欧版: 删除 `00000098`
    + 日版: 删除 `00000082`
    + 美版: 删除 `0000008f`
    + 神游: 删除 `000000A1`
    + 韩版: 删除 `000000A9`
    + 台版: 删除 `000000B1`
7. 如果你在第一部分使用了4.0.0 and 4.5.0的NAND，请确保你把`firmware.bin`文件复制到了`/luma/`文件夹下
    + New 3DS: [`firmware.bin`](https://plailect.github.io/Guide/n3ds_firmware.torrent) ([备用链接](https://mega.nz/#!N1cjRRqI!Et3l_IGe8rjCaBu6IXbfC4WhQkZqTNPMYW7f173mY8E)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDN3N4alpDTmFCV00))
    + Old 3DS: [`firmware.bin`](https://plailect.github.io/Guide/o3ds_firmware.torrent) ([备用链接](https://mega.nz/#!x10nBDYD!1vtMEQw_1R5-1ezzETAqJGoSVXtROldh-809RE9-zR4)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDeU1NbWtlUURLWGs))
8. 将SD卡重新插入你的3DS
9. 你的设备将再次可以启动
    + 如果遇到黑屏, [参见这个问题排查](Troubleshooting#ts_sys_a9lh)
1. 使用system settings（系统设置）升级你的CFW SysNAND到最新版本（如果不是最新版本的话）
    + **是的，这很安全，别在Github上面开issues讨论它**
    + 如果你之前复制过 `firmware.bin` 到 `/luma/` 文件夹，请删除，否则系统无法启动

##### Section V - 注入 FBI

**如果你恢复的EmuNAND或RedNAND已经有了入最后一章那样的FBI，你可以跳过本章节**

1. 按住（Start）并开机进入Hourglass9
2. 选择 "SysNAND Backup/Restore"，然后选择"Health&Safety Dump" 选项来导出Health & Safety 到 `hs.app` **(你可以按十字键上下/所有来改名字)**
3. 按 (Select) 弹出你的SD卡，然后插入你的电脑
4. 解压Universal Inject Generator，然后复制SD卡的`hs.app`和FBI压缩包的`FBI.cia`到Universal Inject Generator的`input`文件夹
5. 双击 `go.bat` *(或者 用终端执行 `go.sh` 如果你使用Linux，或则双击`Mac_inject_launcher.app`如果你用mac)*
6. 复制生成的 `FBI_inject_with_banner.app` 到你SD卡的 `/files9/` 目录，然后将SD卡插入你的3DS
7. 按 (B), 然后选择 "SysNAND Backup/Restore"，然后选择"Health&Safety Inject"选项
8. 按一下`下`方向键，选择 `FBI_inject_with_banner.app`，然后按 (A) 确认注入
9. 回到主菜单，按 (Start) 重启

##### 章节 VI - 最终设置

2. 打开Health and Safety（现在是FBI）
3. 选择"SD"
4. 选择"cias"
5. 选择`FBI.cia`文件，按A键安装
6. 选择`hblauncher_loader.cia`文件，按A键安装
7. 选择`lumaupdater.cia`文件，按A键安装N
8. 选择`Nintendo DS Cart Whitelist - v11264.cia`文件，按A键安装
    + 这个文件特别重要，没有安装这个，一些情况下将无法正常使用DSi/DS
8. 按home键退出
9. 运行桌面菜单上的Homebrew Launcher
10. 选择 "DSP Dump"
11. 按 (Start) 退出
12. 关机并按住Start开机以运行Hourglass9
13. 选择"SysNAND Backup/Restore"，然后选择"Health&Safety Inject"
14. 选择 `hs.app` (原来那个并不包含FBI)，然后按（A）确认注入
15. 在主界面按 (Start) 重启!

你现在可以使用Luma3DS Updater来更新你的Luma3DS到最新版，只需运行该程序并按下A键。*（这和系统升级不是一回事；它只会下载并解压最新的Luma3DS文件）*

如果设备中没有插入SD卡，你将没法启动系统。这是正常的。    
你将默认启动到一个自制的SysNAND系统。    
你可以在启动时按下Select键，进入Luma3DS的设置菜单。    
你可以在启动时按下Start键运行Hourglass9，它是一个在arm9loaderhax环境下安全的NAND和卡带管理工具。  

你可以参照[升级arm9loaderhax](Updating-arm9loaderhax/)页面的指南，升级你的arm9loaderhax

如果要使用[NTR CFW](https://github.com/44670/BootNTR/)，从[这里](https://github.com/44670/BootNTR/releases/latest)下载最新版本的压缩包，获取`ntr.bin`文件，将其拷贝到SD卡的根目录，然后从[这里](https://github.com/astronautlevel2/BootNTR/releases/)下载安装`BootNTR.cia`。

保留好你的`NANDmin.bin`文件，以便以后使用Hourglass9恢复NAND救砖。

只要你在其他安全的地方有备份，你就可以从`/files9/`文件夹删除NAND备份文件。

#### 你可以将下图中没有的文件和文件夹从SD卡中删除：

| **在你SD卡上的文件和文件夹:** |
|:----------------------------------------------:|
| `3ds` |
| `files9` |
| `hblauncher` |
| `luma` |
| `Nintendo 3DS` |
| `arm9loaderhax.bin` |
| `boot.3dsx` |
