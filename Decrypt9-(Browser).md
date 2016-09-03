本教程要做的第一件事就是让你运行Decrypt9，它是一个多用途的工具，可以允许我们安装包含漏洞的2.1.0版本的固件。我们需要这样的漏洞以便完成后续的破解。

如果你的3DS之前已经破解并按照自制系统步骤做了RedNAND, 你必须按照教程内的步骤或者照搬制作RedNAND的方法到SysNAND中，因为本教程只有SysNAND操作教程。注意EmuNAND和RedNAND是[同一概念](http://3dbrew.org/wiki/NAND_Redirection)的两种略微不同的实现。

#### 你需要的

* 最新版本的[Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/)

#### 操作指南

1. 在SD卡根目录下创建`files9`文件夹如果没有的话
2. 复制Decrypt9WIP压缩包的`Launcher.dat`和`Decrypt9WIP.dat`到你SD卡的根目录
3. 将SD卡重新插入你的3DS
4. 在3DS上打开浏览器然后进入到下面任意一个连接
    + `https://dukesrg.github.io/?Decrypt9WIP.dat`
    + `http://go.gateway-3ds.com/`
    + `http://www.reboot.ms/3ds/load.html?Launcher.dat`
    + `http://dukesrg.dynu.net/3ds/rop?GW17567.dat&Launcher.dat`
    + 如果出现错误，[参见这个问题排查](Troubleshooting#ts_browser)
5. 如果漏洞使用成功，Decrypt9将会启动

现在你可以继续[第二部分 - 2.1.0 ctr迁移](Part-2-(2.1.0-ctrtransfer)).
