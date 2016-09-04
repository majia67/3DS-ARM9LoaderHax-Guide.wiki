### 最后更新：2016年9月4日
### 英文原版教程已经完全重写，此处将更新新教程。老教程请参见[这里](https://github.com/majia67/3DS-ARM9LoaderHax-Guide-RedNAND/wiki)。
### 转载必须遵守[[致谢|Credits]]部分的版权约定。

目前的更新工作由EasyWorld负责，如果想承包某个板块请邮件联系[我](mailto:majiadomain@gmail.com)，防止重复劳动

[Click here to visit the original English version of this tutorial (written by Plailect).](https://github.com/Plailect/Guide/wiki)       

#### 本教程需要*你*帮助做[种](https://github.com/Plailect/Guide/archive/gh-pages.zip) *([rss](https://plailect.github.io/Guide/rss.xml))* ！

#### 想要使用本教程的[种子](https://en.wikipedia.org/wiki/Torrent_file)，你需要一个像是[这样]的bt客户端(https://sourceforge.net/projects/trqtw/)

#### 请先阅读完整个教程，然后再开始操作。

___

**在开始之前，你要想清楚，破解3DS是有风险的: 每次你修改系统的时候，都有可能会使你的3DS不可恢复的变砖。这种情况很少见，但是仍然存在这种可能性，所以请确保你操作的时候完全按照本教程的步骤。**

本教程可以帮助你将一个完全没有修改过的装有完整系统软件的3DS变成一个arm9loaderhax破解过的自制系统（你将获得对机器的完全控制，包括往主界面安装软件）。

**有些用户会弄不清他们用的是什么设备。你可以在[设备信息](Device-Info)页面找到各种3DS的照片。**

本教程适用于所有区域的新3DS，老3DS和2DS，固件版本在11.0.0及以下*(除了韩版/神游/台版新3DS)*。

本教程利用arm9loaderhax，一种最新最棒的引导自制固件的方法，只需启动时的几毫秒就能让你获得系统几乎全部权限，类似于Wii上面BootMii的作用。这么做的好处非常多，所以建议使用本教程来破解你的3DS，而不是其它那些依赖已经过时的软件（例如menuhax或rxTools）的教程。

因为本教程大部分时间都是在进行NAND导出和降级，多亏了3DS缓慢的处理器速度，整个破解过程会耗时 *好几个* 小时。

**多亏了新的安装方法，所有区域的设备都可以兼容**

本教程由Plailect原创，依赖在#Cakey on Freenode上优化的流程和开发的软件。没有他们本教程不会存在。

**你的SD卡的分区表必须是[MBR，而不是GPT](http://www.howtogeek.com/245610/)**.

如果你需要格式化你的新SD卡，你可以使用[这个](http://www.ridgecrop.demon.co.uk/index.htm?guiformat.htm)工具，然后设置分配单元大小为32K。