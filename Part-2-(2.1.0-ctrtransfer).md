**如果你在2.1.0系统的新3DS上使用系统自带的系统更新，你的设备将会变砖。按照下面的步骤操作!**

如果你在是**新3DS**或者**2DS**上降级到了2.1.0系统，并且**无线连接是关闭的**，你可以通过拔掉电池等几秒再开机的方法重新开启无线连接。

**永远不要在<6.0.0版本的2DS上格式化，否则你将无法完成初始化步骤并且机器会变砖**

___

#### 步骤概述

OTP是设备中一块特殊的区域，从中可以计算出每个设备独一无二的秘钥，尽管我们还不知道是怎么计算出的。

要想使用arm9loaderhax，就必须要用到OTP。它带给你的好处很多，至少你可以获得100%的启动成功率，可以在启动的很早阶段就获得Arm9的访问权限让你修复变砖的设备，而不是通过拆机硬刷或者其它可（niu）怕（bi）的工具。

从系统版本3.0开始，OTP就在sysNAND启动的很早阶段被锁定了。有一个新3DS专属的破解，能在9.6版本的系统上使用，但是需要用到额外的硬件设施。我们的解决办法是向设备刷入一个2.1.0的[CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition)分区和固件，从而使得我们可以获取OTP信息。

想了解更多信息，请参见[这里](OTP-Info)和[这里](https://3dbrew.org/wiki/OTP_Registers).

本节中我们将你的设备的[CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition)分区刷入2.1.0版本以便利用2.1.0中的一个漏洞来提取你设备独一无二的[OTP](OTP-Info)。这个OTP文件将被用来安装arm9loaderhax，并且**不能**和其它设备共享。

这样的操作由安装一个[预处理过的包含2.1.0版本的镜像文件](https://www.reddit.com/r/3dshacks/comments/4zhe4a/)，拷贝你的机器特有的文件（像是`moveable.sed`和`SecureInfo_A`），然后修复title数据库这几个步骤组成。对于新3DS，CTRNAND的加密方式会被替换并加上老3DS的NCSD文件头，让新3DS可以使用只有老3DS才能用的2.1.0固件。

#### 你需要

* 你必须通过[第一部分 - Decrypt9](Part-1-(Decrypt9))中的一个入口点启动Decrypt9 
* 对应你设备和区域的 2.1.0 ctrtransfer文件     
*（如果你的设备不在下面的区域中，请随便选一个）*:
  +    <a href="https://plailect.github.io/Guide/2.1.0-4E_ctrtransfer_o3ds.torrent" target="_blank">新3DS或老3DS或2DS 2.1.0 - 欧版 - ctrtransfer</a> ([备用链接](https://mega.nz/#!Z8tRWayJ!10NZ5XMLSnxZGbCoWJV_gpIFijGqoTGVypxZhnD5jwI)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDTXA2NnhJam5rek0))    
  +    <a href="https://plailect.github.io/Guide/2.1.0-4J_ctrtransfer_o3ds.torrent" target="_blank">新3DS或老3DS或2DS 2.1.0 - 日版 - ctrtransfer</a> ([备用链接](https://mega.nz/#!Qg8hDI4A!UYWnbirgP8s1rOHhNvYRxNeg1o2GiWQwXqDlZU5ujEo)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDMW45Z3dSZE1EazQ))    
  +    <a href="https://plailect.github.io/Guide/2.1.0-4U_ctrtransfer_o3ds.torrent" target="_blank">新3DS或老3DS或2DS 2.1.0 - 美版 - ctrtransfer</a> ([备用链接](https://mega.nz/#!V1ETXBbQ!FkHKgyYChauQmkwLb3Y8QpjHKbDJBl8sxj_EtGjEEos)) ([备用链接](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDQ3dNdFRYTE53RnM))

#### 操作指南

你必须在Decrypt9下完成下面的步骤。如果不是，请参照[第一部分 - Decrypt9](Part-1-(Decrypt9))

1. 在主界面按 (Select) 弹出你的SD卡，然后将其插入电脑。
2. 从ctrtransfer压缩包中复制 2.1.0 的`.bin`和`.bin.sha` 到SD卡的`/files9/`目录
3. 重新将SD卡插入你的3DS
4. 选择"SysNAND Options"，然后"CTRNAND Transfer"，最后"Auto CTRNAND Transfer"
5. 选择对应的2.1.0 ctrtransfer镜像文件然后按（A）
6. **按（A）备份SysNAND到`NANDmin.bin`**
     + 如果你的设备没有足够的空间，本操作将会跳过，继续按照下面的操作进行；本教程的第三部分将解释这个情况
7. 让传输过程自动跑一会儿，这将需要花费一些时间
8. 当传输完成，按(Select) 弹出你的SD卡
9. 将你SD卡`/files9/`目录的2.1.0 ctrtransfer镜像文件`.bin`和`.bin.sha`删除
10. 把你的SD卡放在一边，离你的3DS远一点
11. 确保SD卡没有插上3DS后，按 (Start) 重启
    + 在进入2.1系统桌面菜单后，你可以重新插入SD卡，如果你在此之前插入，系统将无法启动

*(2DS在2.1.0系统版本下屏幕显示会出现拉伸，这属于正常现象，它们都将会在你备份恢复之后消失)*

**将2.1.0版本的新3DS留在睡眠模式下很长一段时间会导致不可恢复的变砖！因此你应该避免合上盖子，并尽快完成[第三部分 - arm9loaderhax](Part-3-(arm9loaderhax))来预防**

好了，你现在可以进行[第三部分 - arm9loaderhax](Part-3-(arm9loaderhax)).
