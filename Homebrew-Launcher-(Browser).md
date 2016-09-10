Homebrew Launcher（自制程序启动器，HBL）有很多进入或运行方法。最常用的是browserhax（浏览器漏洞），只需使用系统内置的浏览器就能启动HBL。这可以进一步被用来安装menuhax（菜单漏洞），这可以让你在开机的时候按住某个按键，就能在系统的其余部分启动之前进入HBL。

**9.0.0 - 9.8.0**: 跳过一开始调整日期和时间、初始化浏览器数据的部分。

**9.9.0 - 10.6.0**: 请按照教程进行。

**10.7.0 - 11.0.0**: 跳过一开始调整日期和时间、初始化浏览器数据的部分。

<!---
This isn't needed yet since 10.7 and 11.0 already use the latest browser version and will pass the check

**10.7.0 - 11.0.0**: Start on "Part 1 - Decrypt9"
  + **Set your primary DNS to `107.211.140.065` before launching the browser so as not to trigger the browser version check.**
  + If on this browser version, you ever receive a message to update your browser, it is because your browser has detected it is not running the latest version.
  + Once this message appears for the first time, it is impossible to get rid of it so you must use a [non-browser entrypoint](Homebrew-Launcher-(No-Browser)).
-->

**11.0.0: 你必须已经完成[系统降级](Firmware-Downgrade)**

如果你因为浏览器的版本不匹配，而需要使用游戏进行破解，那你需要先用游戏进入到HBL，然后安装menuhax。当你安装了menuhax之后，你就不会再需要使用游戏来完成教程接下来的部分。

#### 你需要的

+ 自制程序[新手包](http://smealum.github.io/ninjhax2/starter.zip)
+ 3DS已设置好Internet连接

#### 操作指南

1. 将`starter.zip`压缩包中的`starter`文件夹下的所有文件拷贝到你SD卡的根目录，并将SD卡插回你的3DS
2. 打开主题菜单，将你的主题更换到任意一个其它主题，然后再改回来。这将初始化需要用到的主题数据
3. 打开`Settings`（设置）程序
4. 将日期改到`January 1, 2000`（2000年1月1日）
5. 将时间改到`00:00`
6. 运行浏览器，以最快的速度开启`browser settings`（浏览器设置）
7. 以最快的速度将右边滑块移到最下方，并点击Initialize Savedata（初始化缓存）（也可能叫Clear All Save Data，清除所有缓存）
8. 访问`http://yls8.mtheall.com/3dsbrowserhax_auto.php`
    + 你可以通过扫描二维码的方式进入(在桌面菜单按(L + R)，然后点击下屏幕上的二维码图标)     
![browserhax_auto](https://yls8.mtheall.com/3dsbrowserhax_auto_qrcode.png)
    + 遇过遇到错误，[参见这个问题排查](Troubleshooting#ts_browser)
9. 你的3DS应该开始加载HBL了
10. 打开 menuhax_manager 应用
11. 按A键开始安装，可能会有一些错误信息，不过只要最后出现了"Install finished successfully"就没有问题。
    + 如果弹出了"override the detected system version," 按(B)取消
12. 返回 menuhax_manager 主菜单，然后选择"Configure menuhax"
13. 按A键继续，然后选择"Type1"
14. 按住十字下键 ，然后点击触摸屏；这是推荐的运行 menuhax 的按键，因为不会和接下来教程用到的任何软件或功能相冲突
15. 返回menuhax_manager主菜单，然后按B键，接着按(Start)键退回到HBL
16. 按 (Start) 键，然后按 (A) 重启

现在你可以在系统启动时通过按十字下键来进入HBL

### 所有9.2.0以上版本需要进行[9.2.0 降级](9.2.0-Downgrade).

___

### 如果在9.0.0和9.2.0之间，按下面所示操作：

#### 你需要的

* Homebrew Launcher和一个已经安装了的入口点(比如menuhax)
* 最新版本的[Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/latest)

#### 操作指南

1. 在SD卡根目录下创建`files9`文件夹如果没有的话
3.复制Decrypt9WIP压缩包的`Decrypt9WIP`文件夹到你SD卡的`/3ds/`目录
6. 将SD卡重新插入你的3DS
1. 检查你的系统版本必须是 9.2.0
2. 使用你的入口点(比如menuhax)运行Homebrew Launcher
3. 打开Decrypt9WIP **(如果失败请多试几次)**
    + 如果你尝试多次后依旧无法运行Decrypt9WIP，你有可能遇到了部分降级，你必须重做章节II的相关步骤

译者注：这里的章节II是指[9.2.0-系统降级](9.2.0-Downgrade)的章节II

现在你可以继续[第二部分 - 2.1.0 ctr迁移](Part-2-(2.1.0-ctrtransfer))。
