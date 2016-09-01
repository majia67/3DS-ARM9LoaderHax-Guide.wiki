本章节是关于变更arm9loaderhax自制系统SysNAND区域的附加章节。我们通过安装希望变更的区域的9.2.0ctr迁移镜像（ctrtransfer image）并修改SecureInfo_A文件来完成这项工作。

**在进行本章节之前，你必须完成第三部分并且安装arm9loaderhax和Luma3DS。**

*本过程将解绑你的NNID和你的系统，应为它们不再兼容。NNID会在创建后锁定当前机器的区域而且不能被跨区迁移除非使用[一个非常复杂和高深的过程](https://gist.githubusercontent.com/yifanlu/e80db121d38aceb8cca0e03cefd5853b/raw/3c4dd89869156ca0f945a2791e699acfdb32b510/gistfile1.txt).*

在本过程之后，只有老3DS再创建NNID后可以访问eShop，区域变更的新3DS将无法使用eShop！

**Luma3DS已经支持跨区游戏和独立[区域模拟](https://github.com/AuroraWright/Luma3DS/wiki/Options-and-usage)，区域变更已经变得几乎没有必要。**

#### 你需要的文件

* 最新版本的 [GodMode9](https://github.com/d0k3/GodMode9/releases/)
* 最新版本的 [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/latest)
* 你想更换区域的9.2.0 ctr迁移文件
  +    <a href="https://plailect.github.io/Guide/9.2.0-20E_ctrtransfer_n3ds.torrent" target="_blank">新3DS 9.2.0 - 欧版 - ctrtransfer</a> ([镜像](https://mega.nz/#!lxcWTTCJ!AP8xIzlwdqsGOHRDHpVGhOR-grpPmjFVTTdocpUtt3w)) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDYU5OSUg2NS1zajQ))  
  +    <a href="https://plailect.github.io/Guide/9.2.0-20J_ctrtransfer_n3ds.torrent" target="_blank">新3DS 9.2.0 - 日版 - ctrtransfer</a> ([镜像](https://mega.nz/#!llUzGZCK!D_e8RfhzUnBFX9sBv-bQXXBJ1ARftMyrLxPCZsCNvrY)) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDcWF2dFNNeERPTFk))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20U_ctrtransfer_n3ds.torrent" target="_blank">新3DS 9.2.0 - 美版 - ctrtransfer</a> ([镜像](https://mega.nz/#!d40QDS7S!OqBnsseshkzyDFNJRtHFm4Xh1J7Tmtggn73kY2jdncM)) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDd2FMN181aS1NaVE))   
~
  +    <a href="https://plailect.github.io/Guide/9.2.0-20E_ctrtransfer_o3ds.torrent" target="_blank">老3DS 或 2DS 9.2.0 - EUR - ctrtransfer</a> ([镜像](https://mega.nz/#!dt1j1abR!-DXxty0Ca9ERXMM_5WPIu9bOkdy3DP1A96VrIxW0FjQ)) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDblQ1ZXNZcXkzLWM))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20J_ctrtransfer_o3ds.torrent" target="_blank">老3DS 或 2DS 9.2.0 - JPN - ctrtransfer</a> ([镜像](https://mega.nz/#!4p1xVDyZ!VITvzSRRdUfdsgg_t00LSut9ItAB_mEqxeTqk8NgBPM)) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDdEQ5NmNUclFsdTQ))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20U_ctrtransfer_o3ds.torrent" target="_blank">老3DS 或 2DS 9.2.0 - USA - ctrtransfer</a> ([镜像](https://mega.nz/#!k8lkjYIR!Bf2CMM4iP1VuNwWaCMnl8WvJFNkX2pQ3H4J_5P_tDDA)) ([镜像](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDYW1tbUhtblBBdVU))

#### 操作指南

**一些设备只有 `SecureInfo_B` 而不是 `SecureInfo_A`；这是正常现象，使用`SecureInfo_B` 来完成相关的步骤。**    

##### 章节 I - 准备工作
1. 将GodMode9 zip中的 `GodMode9.bin` 文件解压到SD卡的 `/luma/payloads` 目录下并将`/luma/payloads` 目录下的 `GodMode9.bin` 重命名成 `up_GodMode9.bin`
2. 复制`Decrypt9WIP.bin`到SD卡的`/luma/payloads/`文件夹然后重命名`Decrypt9WIP.bin`为`x_Decrypt9WIP.bin`
3. 从ctrtransfer压缩包中复制9.2.0 ctrtransfer 文件 `.bin` 和 `.bin.sha`到SD卡的`/files9/` 目录
4. 重新将你的SD卡插入3DS
5. 按住（X）开机打开Decrypt9
6. 选择 "SysNAND Options" 然后 "CTRNAND Transfer" 最后 "Auto CTRNAND Transfer"
7. 按(A)，选择9.2.0 ctrtransfer 文件
8. **按（A），备份SysNAND到`NANDmin.bin`**
9. 让迁移过程自动完成，这将耗费一些时间
10. 当迁移过程完成，按select弹出你的SD卡
11. 把SD卡插入电脑，从SD卡的`/files9/`目录复制 `NANDmin.bin` 和 `NANDmin.bin.sha` 到一个安全的地方；在不同的文件夹做好这个备份的拷贝；如果你以后由于误操作导致机器变砖，可以通过这个备份恢复 **(你的备份大小必须匹配[这个](NAND-Size)页面中的其中一个数值；否则，删除备份，按照上述步骤重新制作一个新的！**
12. 在上述步骤的复制完成后，将SD卡`/files9/`目录下9.2.0 ctrtransfer的 `.bin` 和 `.bin.sha` 文件删除
13. 将SD卡插入3DS

##### 章节 II - 编辑SecureInfo

1. 按 (Start) 然后按住 (Up) 重新进入arm9loaderhax GodMode9
**（使用这个工具时需特别小心，如果使用不当，会让你的3DS变砖，即便你已安装arm9loaderhax！）**
2. 依次选择 `SYSNAND CTRNAND` -> `rw` -> `sys`
3. 找到 `SecureInfo_A` 按 （Y） 复制
4. 再次按 （Y） 粘贴 `SecureInfo_A` 的副本
5. 选择 "Copy path（s）"
6. 按 （A） 来解锁 SysNAND写入权限，接着输入屏幕提示的组合键
7. 选择 "Choose new name"
8. 使用十字键重命名粘贴的文件，将其修改成 `SecureInfo_C`，然后按 （A） 完成 （覆盖任何已经存在的 `SecureInfo_C`）
9. 向下选中你刚刚粘贴的 `SecureInfo_C`
10. 在 `SecureInfo_C` 上 按 （A） 然后选择 "Show in Hexeditor"
11. 按 （A） 继续
12. 按 （A） 进入 编辑模式（edit mode）
13. 将光标移至 00000100 行的开头并按 （A）
14. 按住 （A） 的同时按十字键的上或下来更改数字
15. *根据下面的对照表* 更改 00000100 行前两个数字:
    - "00" : 变更日版
    - "01" : 变更美版
    - "02" : 变更欧版
16. 按 （B） 退出编辑模式，接着保存更改，然后再按 （B） 回到目录
17. 完成所有操作后，你必须确认目录同时存在 `SecureInfo_A` 和 `SecureInfo_C` （Luma3DS在启动时如果检测到`SecureInfo_C` 存在，会优先读取 `SecureInfo_C`，而不读取 `SecureInfo_A`）
18. 按 Start 重启

#####  章节 III - 区域设置

1. 打开系统设置（System Settings）
2. 依次选择 "Other Settings", "Profile", 然后 "Region Settings"
3. 选择你变更区域的国家
4. 如果出现提示，就并不需要设置地区
5. 将变更区域后的自制系统SysNAND升级到最新版本