# PECMD Help Overview

Cleaned text before the first command section in `PECMD2012.1.88.05.94-CN.txt`.

```text
欢迎使用 PECMD2012 - WinPE Commander，功能强大的 WinPE 命令解释工具！
PECMD - XCMD V2.2补充完善版，在XCMD V2.2基础上增加了 CALL、HOTK、FBWF等多条命令，在此向Yonsm等表示感谢！
PECMD2012 官方网址：http://bbs.wuyou.net/forum.php?mod=viewthread&tid=205402&extra=page%3D1
PECMD2012 NonCopyRight，任何个人和组织(含商业组织)可随意免费使用，随意修改。技术支持可咨询作者。
PECMD2012 是参考PECMD2.4源码，重新设计而成。帮助文档整理排版：988668 @2012年5月10日(后面附录！)
PECMD2012 英文版翻译：ddsony @April 3,2015
版号: ☆PECMD v2012.1.88     fix
★短小精干，运行迅速；支持常规扩展设置命令；内置多条命令，功能极其强大；支持调用外部EXE和DLL函数；
特点: ★支持格式统一的命令行参数和配置文件，登录操作完全使用INI文件配置，修改INI就能完全控制登录步骤；
★支持模块化、结构化和脚本化的配置文件；配置文件支持整行注释和行后注释，同时也支持空格缩进书写。
◎使用命令行参数，例如：要设置环境变量，执行"PECMD.EXE ENVI $PPPoE=OK"即可。
◎使用配置文件，例如："PECMD.EXE LOAD %SystemRoot%\PECMD.INI"。
◎不用命令行参数，直接执行本程序，将显示本帮助信息；更多关于说明信息问题，请参阅“HELP”命令参数。
◎命令参数支持环境变量解析(如"%TEMP%\X.TXT")；命令不区分大小写；尖括号"<>"内的参数表示必须输入，方
使用: 括号"[]"内的表示可以省略。
◎命令行模式默认关闭注释（不是LOAD执行）；脚本模式默认开启注释（LOAD执行）可用 NOTE 或 COME 切换。
◎通常情况下，您只需要编辑一个配置文件 PECMD.INI 放在磁盘的某个位置，里面列出需要执行的命令。然后
在 WinPE 启动的时候执行"PECMD.EXE MAIN INI文件名(含路径，支持环境变量)"即可。
◎脚本文件格式支持WCE、WCI、WCS、WCX、INI、INF、TXT、LOG等以及任意自定的格式，为了规范，PE 的 LOAD
配置文件用 INI，驱动安装用 INF，而脚本则使用 WCE、WCI、WCS、WCX；个人测试建议用 WCI WCX 或在文件
名称前加自定义的注释字符；而压缩一般使用 WCZ、WCM、WZM 等，日志使用 LOG （默认值），内置帮助文本
用 TXT-ANSI 编码。自定脚本格式必须确保自定的脚本格式符合系统定义的文本脚本规格规范，否则会出错！
▲注意：LOAD 命令如果用的是实际路径，路径里含空格的话，""引号一定不能省略，因为 LOAD可带参数。如：
LOAD "X:\Program Files\a.ini"；而如果是变量引用且表面上看起来是连续的，可不加引号，如：
LOAD %Program%\a.ini //省略了引号；详情参见LOAD备注。
▲实验本脚本命令，请在 PECMDEDIT 或 PECMD 命令行；不要在 CMD 命令行。
▲命令词主体： A-Z a-z 0-9 _ 汉字 。而" $#@+-|^&"等都是后缀开始标志。FIND-JPG 和 THREAD* FIND-JPG
这些语法都是非法的，但可以用 CALL FIND-JPG 和 THREAD* CALL FIND-JPG 的完整方式。
▲EXEC*1 ... NAME=命令 收到一行信息后马上终止执行的命令
▲尽量用PE变量少用环境变量，以使你的函数能在多线程环境继续使用。&CurDir ... &ERRORLEVEL 用户变量。
△在 CMD 窗口或 WinGUI 程序中执行PECMD命令时，用一对百分号“%Desktop%”来使用PECMD内置的环境变量。
△在 CMD 批处理文件中执行PECMD命令时，请用双对百分号“%%Desktop%%”来使用 PECMD内置的环境变量。
△如果在命令行中使用，且参数中带有">"或"|"或"&"或"^"，则命令后的参数必须用引号包围，否则将会被认为
是重定向或管道操作符等。或在这些字符前面加个"^"。本程序支持引号参数解析。
◎注意：下级局部变量可直接引用上级局部变量的值，但不推荐用于全局变量，因为容易引起逻辑结构混乱！
◇制作PE，一定要删除 HKLM\SOFTWARE\PELOGON
◇表示%而不是变量用%%标识；
◇路径变量语法标准：盘符:\%路径变量%\%路径变量%，命令器不会自动添加“:”与“\”，请注意!
◇命令语法标准1：ABCD [磁盘分区],[盘符字母],[等待时间] //参数为空时也不能忽略参数间的逗号!
◇命令语法标准2：ABCD [磁盘分区][,盘符字母][,等待时间] //参数为空时也可逆向忽略参数前的逗号!
◇【】内的参数是有顺序的!
☆除特殊情况外，请尽可能不要用单行嵌套命令语句的写法，应使用标准分行的写法，这样方便阅读和理解。
▲PECMD.exe 退出码为最后的命令错误码。0为无错误。负数(或>0x7FFFFFFF)则为1。
▲整理盘符命令要放在PECMD.INI最前面。
▲命令前若干个^表示预先解释本命令几次。
◇-[ ]LOGS调试信息  //本行只在LOGS中打印
PECMD - 命令解释程序，支持创建窗口及以下窗口控件
ComboBox  下拉选择框 Button    按钮控件 IMAG  图像区域控件 CheckBox  复选框控件 Edit      编辑框控件
HotKey      系统热键 Menu/TRAY托盘/菜单 Radio   单选框控件 PBAR      进度条控件 Group       分组面板
LABE    文本标签控件 Timer   定时器控件 Tabl      表格控件 List        列表控件 MEMO    文本编辑控件
BROW        浏览窗口 SBAR    滚动条控件 TREE      树表控件
PECMD - Windows Commander，内置以下(环境)变量的支持
CurDir  &CurDir       配置文件目录 CurFile  &CurFile     配置文件名称 CurDrv  &CurDrv   配置文件驱动器
Favorites             收藏夹全路径 IECache               IE临时目录名 MyName  &MyName       自身文件名
Personal              我的文档目录 Programs              程序菜单目录 SendTo                发送到目录
StartMenu             开始菜单目录 Startup               启动菜单目录 QuickLaunch           快速启动栏
Desktop               桌面目录名 &&__MAIN__            主脚本中为1 &__OldDir   启动时或LOAD前的目录
&&ERROR ERROR         命令错误码 &WM_PE_BASE           PE消息起始 &PE_IDBASE          PE控件ID起始
&PeExe 1=普通 0=内置脚本 -1=初始化 &SYSCODEPAGE          系统语言代码 &WM_TaskbarRestart  桌面重启消息
&__PID &__PPID &__TID &__LastPID &__LastTID  &__HINST 进程号 父进程号 线程号 刚创建线程PID/TID 进程句柄
&&ERRORLEVEL EXEC等待程序退出码 &bX64    3=PECMD64 1=WIN64 0=WIN32 &PECMDVER &PECMDBUILD  版本
RANDOM 随机数变量(非负INT64) _CD &_CD 实时当前目录 &__WinID  &__LastWinID 当前窗口ID 刚创建窗口ID
&__NMHDR.idFrom &__NMHDR.code &__NMHDR.hwndFrom WM_NOTIFY的参数 &__LOGS            当前LOGS文件
&__wParam.wID &__wParam.wNotifyCode  WM_COMMAND的控件ID 和消息号   &PE_MENU_IDBASE 菜单起始ID %&ptrlen%
&__THIS 区别当前PE栈的唯一COOKIE   &&__RET约定函数返回变量 %PeVar?类型[@]:[~]off%  %Var:~偏移,长度%//;:
&WM_TASKBARBUTTONCREATED 任务栏按钮消息
PECMD - WinPE Commander 命令解释、示例及说明
```
