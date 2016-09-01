如果你启动不了你的3DS，请参阅本页面中的相关章节，并按照教程执行。问题解决后，便可回到主教程继续进行。

（本页面内容较多，请尝试使用Ctrl+F查找与你相关的内容）

**如果尝试了本页面的指导后问题仍未解决，请将SD卡上生成的所有.log文件复制到[Gist](https://gist.github.com/)，然后向我们求助，并附上你对问题的详细描述以及你尝试过的解决方案。**

## <a name="ts_browser" />基于浏览器的漏洞利用失效
基于浏览器的漏洞利用（例如browserhax和2xrsa）通常不够稳定并经常崩溃，但有时也可以尝试按照下面的步骤修复：

1. 打开浏览器，进入浏览器设置页面
   1. 移动到页面最底端，选择Initialize Savedata（初始化缓存）（有时也会叫做Clear All Save Data，清除所有缓存） 
   2. 再次尝试漏洞利用

## <a name="ts_safe_a9lh" />系统启动进入了SafeA9LHInstaller
你将错误的`arm9loaderhax.bin`文件拷贝到SD卡中了（你应该仅将SafeA9LHInstaller压缩包中的`3ds`文件夹和`SafeA9LHInstaller.dat`文件拷贝到SD卡中）

1. 使用正确的`arm9loaderhax.bin`
   1. 将Luma3DS压缩包中的`arm9loaderhax.bin`文件拷贝到你的SD卡根目录
   2. 按Select键重启机器，并继续按照教程进行

## <a name="ts_safe_a9lh_screen" />SafeA9LHInstaller中屏幕闪烁
这种情况偶尔会发生，但原因未知。按键仍能正常工作，但屏幕会一直闪烁。 

1. 按照教程正常执行
   1. 按下Select键安装arm9loaderhax
   2. 机器会重启
      + 如果机器没有重启，等10秒，然后长按电源键关机。

## <a name="ts_dsiware" />在DSiWare降级后，我修改后的存档没有了

1. 如果你一个游戏都没有，将你买游戏的NNID与**3DS #2**关联然后使用**3DS #2**下载
2. 在**3DS #1**上做[DSiWare 降级 - 第三节 - 安装存档](DSiWare-Downgrade#section-iii---installing-the-save)
3. 在**3DS #1**上打开“系统设置”，“数据管理”（"Data Management"），“DSi软件”（"DSiWare"），然后复制你的DS游戏到你的SD卡上
4. 把**3DS #1**的SD卡插上**3DS #2**或者重命名**3DS #2**SD卡上的`Nintendo 3DS`并从**3DS #1**上复制`Nintendo 3DS`文件夹到**3DS #2**的SD卡
5. 在**3DS #2**上打开“系统设置”，“数据管理”（"Data Management"），“DSi软件”（"DSiWare"），然后复制你的DS游戏到你的系统上
6. 换回普通的SD卡，然后按照DSiWare降级继续操作

## <a name="ts_d9_backup" />Decrypt9或Hourglass9不能恢复/找不到我的NAND备份

1. 确保你的SD卡**根目录**没有名叫"Decrypt9"的文件夹
3. 尝试使用类似`fsck.vfat <sd partition path>` (*nix系统)或`CHKDSK <sd drive letter> /F` (Windows系统)的命令检查你的SD卡是否有错误
4. 尝试备份你的SD卡文件，格式化SD卡并把文件拷贝回去
5. 换一张SD卡

## <a name="ts_sys_down" />启动到SysNAND黑屏

1. 尝试将SD卡拿出后启动系统，启动完成后将SD卡插回。
   1. 长按电源键关闭你的3DS。
   2. 拔出你的SD卡。
   3. 启动3DS。
   4. 桌面菜单出现后，插回SD卡。
2. 如果你可以hardmod（硬改），并且有NAND备份，尝试将NAND备份写入SysNAND。
3. 尝试启动到恢复模式并升级你的系统 
   *老3DS降级到2.1.0的系统后，该方法很可能会失效。*    
   **新3DS降级到2.1.0后，尝试该方法会变砖。**
   1. 长按电源键关闭你的3DS。
   2. 按住L+R+A+Up键的同时，按下电源键开机。
   4. 如果进入安全模式，*仅当你有最新固件版本进入HBL的方法，并且能进行降级的情况下*，才升级你的3DS，并再次尝试降级。
4. 你的3DS可能变砖了。如要获取帮助，请到[#3dshacks on Rizon IRC](https://gate.omicron.pw/)提问。

## <a name="ts_sys_a9lh" />安装完arm9loaderhax后启动到SysNAND黑屏

1. 确保你有一个正常工作的payload
   1. 检查你的SD卡根目录有`arm9loaderhax.bin`文件。
2. 尝试重置Luma3DS的设置
   1. 删除SD卡上的`/luma/config.bin`文件
   2. 启动Luma3DS后重新设置
3. 尝试启动Hourglass9
   1. 在启动到Luma3DS时按住Start键
4. 尝试删除桌面菜单的extdata
    1. 定位到sd卡的`/Nintendo 3DS/(32 字符ID)/(32 字符ID)/extdata/00000000/`
        + 欧版: 删除 `00000098`
        + 日版: 删除 `00000082`
        + 美版: 删除 `0000008f`
        + 神游: 删除 `000000A1`
        + 韩版: 删除 `000000A9`
        + 台版: 删除 `000000B1`
5. 如果你**没有**从第一部分开始，并且你的NAND版本在4.0.0和4.5.0之间，请确保`/luma/`文件夹下没有`firmware.bin`文件
6. 如果你从第一部分开始，并且你的NAND版本在4.0.0和4.5.0之间，请将`firmware.bin`文件复制到`/luma/`文件夹下
    + 新3DS: [`firmware.bin`](https://plailect.github.io/Guide/n3ds_firmware.torrent) ([镜像1](https://mega.nz/#!N1cjRRqI!Et3l_IGe8rjCaBu6IXbfC4WhQkZqTNPMYW7f173mY8E)) ([镜像2](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDN3N4alpDTmFCV00))
    + 老3DS: [`firmware.bin`](https://plailect.github.io/Guide/o3ds_firmware.torrent) ([镜像1](https://mega.nz/#!x10nBDYD!1vtMEQw_1R5-1ezzETAqJGoSVXtROldh-809RE9-zR4)) ([镜像2](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDeU1NbWtlUURLWGs))
7. 尝试[这个测试版payload](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDanVaR3FTUTFqNFU))。
   1. 将SD卡根目录的`arm9loaderhax.bin`文件重命名（如果有该文件的话）。
   2. 将新下载的`arm9loaderhax.bin`拷贝到你的SD卡根目录。
   3. 将SD卡插回3DS，按下电源键开机。
   4. 按A键。你的3DS应该会关机。这表示arm9loaderhax能正常工作，其它文件有损坏。你的机器**没有**变砖。
8. 如果你以前用Gateway降级, 请看[这个](https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-Troubleshooting#i-get-a-black-screen-on-boot-with-an-old-3ds-which-has-been-downgraded-from-the-gateway-menu-in-the-past)
9. 尝试按照[9.2.0 ctr迁移](9.2.0-ctrtransfer)，从第四步开始。
10. 如需获取帮助，请到[#3dshacks on Rizon IRC](https://gate.omicron.pw/)提问。

## <a name="ts_sys_blue" />启动时蓝屏（bootrom错误）

1. 你的3DS已变砖。
2. 你需要[硬改](https://gbatemp.net/threads/414498/)或维修/更换你的机器。