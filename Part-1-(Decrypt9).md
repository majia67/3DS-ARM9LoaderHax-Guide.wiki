本教程要做的第一件事就是让你运行Decrypt9，它是一个多用途的工具，可以允许我们安装包含漏洞的2.1.0版本的固件。我们需要这样的漏洞以便完成后续的破解。

**如果你已经破解并安装了EmuNAND或RedNAND ，并且想把你原来的EmuNAND或RedNAND移动到新的SysNAND自制固件中，那么当你看到[第三部分 - arm9loaderhax](Part-3-(arm9loaderhax))时，你需要按照全部步骤并且还原你现存的RedNAND**

下面表格的后两列对应着你机器版本的最后一位（代表着安装在系统中浏览器的版本）。如果版本号以0结尾，则说明没有浏览器，如果大于0则表示浏览器已经安装。

**“从”和“到”两列分别包含各自对应的版本号。也就是说，举个例子“从9.0.0到9.2.0”这一行表示9.0.0，9.1.0，和9.2.0。**

对于“5.0.0-0U”这样的版本，你需要定位到“无浏览器”这一列和“从5.0.0到5.1.0”这一行，因为系统版本在那个范围内并且无浏览器 。

##### 对于所有可以[卡带升级](Cart-Update)到更高版本的按照其所在列进行操作。

选择你机器版本对应的方式：

| 从 | 到 | 无浏览器 | 有浏览器 |
|:-:|:-:|:-:|:-:|
| 1.0.0 | 1.1.0 | + [(4.X.X 或者 6.X.X) 卡带升级](Cart-Update) 然后 [Decrypt9 (系统设置)](Decrypt9-(MSET)) | - |
| 2.1.0 | 2.2.0 | + [(4.X.X 或者 6.X.X) 卡带升级](Cart-Update) 然后 [Decrypt9 (系统设置)](Decrypt9-(MSET)) | + *2.1.0-4:* [9.2.0 ctr迁移](9.2.0-ctrtransfer)<br>**或者**<br> + [(4.X.X to 8.X.X) 卡带升级](Cart-Update) 然后 [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 3.0.0 | 3.0.0 | + [(4.X.X 或者 6.X.X) 卡带升级](Cart-Update) 然后 [Decrypt9 (系统设置)](Decrypt9-(MSET)) | + [(4.X.X to 8.X.X) 卡带升级](Cart-Update) 然后 [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 4.0.0 | 4.5.0 | + [Decrypt9 (系统设置)](Decrypt9-(MSET)) | + [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 5.0.0 | 5.1.0 | + [(6.X.X) 卡带升级](Cart-Update) 然后 [Decrypt9 (系统设置)](Decrypt9-(MSET)) | + [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 6.0.0 | 6.3.0 | + [Decrypt9 (系统设置)](Decrypt9-(MSET)) | + [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 7.0.0 | 7.2.0 | + [(9.0.0 to 10.7.0) 卡带升级](Cart-Update) | + [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 8.0.0 | 8.1.0 | + [(9.0.0 to 10.7.0) 卡带升级](Cart-Update) <br>**或者**<br>+ *新3DS日版限定:* [NTR and 立体忍者](NTR-and-Cubic-Ninja) | + [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 9.0.0 | 9.2.0 | + [Homebrew Launcher (无浏览器)](Homebrew-Launcher-(No-Browser)) | + [Homebrew Launcher (浏览器)](Homebrew-Launcher-(Browser)) <br>**或者**<br>+ *老3DS限定:* [Decrypt9 (浏览器)](Decrypt9-(Browser)) |
| 9.3.0 | 10.7.0 | + [Homebrew Launcher (无浏览器)](Homebrew-Launcher-(No-Browser)) 然后 [9.2.0 降级](9.2.0-Downgrade) | + [Homebrew Launcher (浏览器)](Homebrew-Launcher-(Browser)) 然后 [9.2.0 降级](9.2.0-Downgrade) |
| 11.0.0 | 11.0.0 | + [系统降级](Firmware-Downgrade/) 然后 [Homebrew Launcher (无浏览器)](Homebrew-Launcher-(No-Browser)) 然后 [9.2.0 降级](9.2.0-Downgrade) | + [系统降级](Firmware-Downgrade/) 然后 [Homebrew Launcher (浏览器)](Homebrew-Launcher-(Browser)) 然后 [9.2.0 降级](9.2.0-Downgrade) |
