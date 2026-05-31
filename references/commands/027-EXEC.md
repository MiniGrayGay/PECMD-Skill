# EXEC

- Raw heading: `'EXEC'`
- Category: `process-dll-ipc`
- Source lines: `963-1079` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `EXEC`

## Help Text

```text
命令: 'EXEC'
格式: EXEC[|][*[[数字^$]|N|-]] [-catch] [-cmd:[:ms:]CMD][-clone:变量名] [-[h]pid:变量名] [-no64]
[-user:[密]用户名  [-passwd:[BASE]密码|-passwd*BASE密码] [-limit] [-wd:[*]工作目录]
[-REALTIME] [-HIGH] [-ABOVENORMAL]  [-NORMAL] [-BELOWNORMAL] [-LOW] [-IDLE] [-mem]
[-min] [-max] [-show]  [-wait] [-hide] [-doc:[mode]] [-hook] [-runs] [-job] [-u2d]
[-raw] [-logs:[?][*]LOGS文件] [-nowin] [-shel:"自动命令"]
[-exe:execfilename] [-err] [-err+]  [--]   NAME[+]=[=][!][*][@][$][&]<EXE路径>[参数]
EXEC -poprmenu[:x.y]      文件名    //弹出改文件的右键菜单
EXEC -runrmenu:菜单项名   文件名    //执行该文件的指定右键菜单条目
EXEC /InstallService name 【--gui-】 [--delayservice ms] [--wait] [--nowait] [--nojob] [--1]
[--hide] [--killwin 标题] [--killwin2]  [--idle ms  [--idlewait]] [--usr] cmd_and_params
EXEC /RemoveService  name
功能: 执行 EXE 、BAT、CMD 程序。
参数: ■指定程序路径和参数。前导参数如下(可同时使用，不分先后顺序)：
※-cmd:[:[*]ms:]CMD 为超/定(*)时执行命令。默认1000ms，不混淆时后面“:”可省，须为第一开关
※-limit 表示安全方式执行，此时没有管理员权限；--job为作业方式，配合=确保子孙进程也一同死掉
/REALTIME 实时优先级，/HIGH 为HIGH优先级，/ABOVENORMAL 为ABOVENORMAL优先级，
/NORMAL 为NORMAL优先级，/BELOWNORMAL 为BELOWNORMAL优先级，/IDLE /LOW 为最低优先级；
※-- 表示“-开关”的结束，只在避免开关与命令混淆时才必须；
※-wait或前导"="表示等待执行完成；-ex1最近一级的PE变量继承为环境变量。-waiti等待界面初始化
※-exe:execfilename表示执行文件的名字，可以执行非标准后缀的执行文件，如myinstall.tmp，此时后
面的<EXE路径>只是作为命令行的一部分而已，可以任意写，甚至不存在或张冠李戴；
※-wd:[*]工作目录表示设置执行程序的工作目录，有空字符前后用引号，“*”则为文件名取其目录；
-wd:** 指本执行文件自身的目录。  -wd:* 指被执行文件的目录。      ※  -u2d unix2dos
※-code:<UTF8|ANSI|UNI|数字>  指定源编码
※-pid:varname表示将pid存入变量varname，可以用KILL准确杀掉； -hpid则为其句柄
※-hide 或前导"!"或"*"表示以隐藏方式执行； ※-show 表示显示执行；
※-min或前导"^"或前导"_"表示最小方式执行；
※-max或前导"&"表示最大方式执行；
※-doc[:mode]表示文档模式；以ShellExecute函数执行，可以打开非可执行文件(如*.TXT、.BMP 等)；
mode可以省略，可以open、edit、explore、find、print、properties、runas，也可以打开可执行文
件，runas 用于需要超级权限的安装程序等；
※-user: -passwd: -passwd* 用来以指定账户运行程序；
※-err表示捕获标准错误输出，-err+捕获标准输出和标准错误输出；
※-mem在内存执行的幽灵进程；               ※-raw 捕捉的是原始2进制数据。 EXEC*  -raw
※-nowin 没有窗口(CREATE_NO_WINDOW)。      ※-nfb 禁止等待光标。
※前导"$"表示文档模式；                    ※-io 接管子进程的输入输出
※前导"@"表示在后台桌面(WinLogon)执行，彻底隐藏，无法与用户交互，可用于注册，如：
EXEC: "EXEC @PECMD.EXE CALL $SHELL32.DLL,DllInstall,#1,U"；
※-hook修改进程中的关机代码(挂接"ExitWindowsEx"函数)，建议执行"EXEC --hook =EXPLORER.EXE，
"修改SHELL的关机函数，这样执行"开始->关闭系统"的时候就会运行"PECMD.EXE SHUT"命令来关机；
※-runs表示写入到注册表自动运行(建议用RUNS命令)，由Shell登录后运行。如果使用前导"="，将在
"HKLM\Software\Microsoft\Windows\CurrentVersion\Run"的键下，否则在
"HKCR\Software\Microsoft\Windows\CurrentVersion\Run"的键下；
※EXEC后缀 | 表示管道模式，此时支持2进制命令管道，>  >>  <  2>  >& 重定向符号
※EXEC*[[数字^$]|N|-] NAME= 表示将程序的标准输出存入指定变量NAME中，强制为等待方式。数字为只
取行数(~前$后)；N为直接去掉换行，合为一行。-为去掉最后的换行，否则保持原样。太多的数据必须
用ＰＥ变量保存(如&ABC)。NAME可以是 @控件名，这样实时显示在控件上，NAME+=为追加模式；
-catch：亦如此，将程序的标准输出存入指定变量NAME中。
▲注意EXEC*1 ... 收到一行信息后马上终止正在执行的命令。
※-clone:变量名： 克隆一个PECMD来运行变量名中的脚本。--exe:可以指定另一个PECMD.EXE。
配合--logs:[?][*]LOGS文件； 有?则当前开启LOGS是才有效
※-no64:对pecmd32, 不解除对X64文件系统的限制。-incmd 克隆执行内部命令
※-shel:"自动命令"  按照SHEL命令方式执行。
※-timeout:[#*]毫秒数[:错误码] 等待超时 #则不杀进程；*也杀子进程
※-su[a|e|c|d]:有System权限 a:激活窗口 e:继承环境变量 c:跳过UAC  d:CWD -uac: =-suc
※-svrsys[?]:服务到桌面 -svrusr[?]:以用户ID服务到桌面 ?:服务脚本中才有效 -svr-:禁止切换桌面
※/InstallService 为安装服务，服务名字为 name；/RemoveService 为卸载服务，只能用于命令行，脚
本中可以 EXEC =%MyName% /InstallService ... ；
--killwin 针对 MESS-svr的窗口；--killwin2 针对MESS-svr2的窗口；
--wait 等待进程结束(默认)，--nowait 不等待，--idle ms空闲ms毫秒后执行命令；
--nojob不杀子进程；  --gui-无界面交互   --desk[-]:[不]切换显示
--idlewait  有输入时不终止已运行程序，否则有输入即终止已运行程序；--usr:桌面用户ID运行
执行体 HERE_IS_SERVICE0：后可内置服务参数，100 字符。
※执行内嵌程序。可以--exe:[*[*]][?.临时文件后缀:][cab:]传递[:CAB子文件] 或 命令首词传递。无*
为直接在内存执行；有*为放入自动删除的临时文件执行。数字为资源EXEDATA下的号码，可以CMPS压缩
。很多程序必须用后者，即放入自动删除的临时文件执行。&PE变量名 ud:UD文件名:UD内部文件名
ex:自解压包  **则更安全的删除 ?\代替目录 ??代替文件名
资源可以写为："[文件名]""#资源名[|目录名]" 后面1对""可省。此时资源名可为非数字
示例: EXEC =!CMD.EXE /C "DEL /Q /F %TEMP%"
EXEC*1 &&LABEL=!CMD.EXE /C dir C:\......
EXEC*N &&VER=!CMD.EXE /C VER
EXEC* &&DIRT=!CMD.EXE /C DIR /S T:\xxxxx 2>&1
EXEC* @Edit1=!ping 127.0.0.1
EXEC| =!ipconfig > ip.txt
EXEC| =*ipconfig | =%Myname%  TEAM READ --,**,V|| MESS. [%%V%%]  //先ENVI^ EnviMode=1
EXEC|  !cmd /c dir  | !=gzip.exe -9 > dirs.gz
EXEC|*  &&V=!gzip.exe -d < dirs.gz
PECMD.EXE EXEC /InstallService IdlePoweroff --nowait --delayservice 20000 --hide
--idle 1200000  shutdown -f -s -t 30
EXEC* --exe:#100 &&V=cmd /c dir  //调用内嵌的cmd.exe,直接在内存执行
EXEC --clone:&MyStript   参数A  B  C
备注: SHELL 也是通过此命令来载入的；
等待模式%&&ERRORLEVEL%为程序退出码；%ERROR% %&&ERROR%也是此值。
可以如批处理文件一样，不用EXEC， 直接运行，此时为等待模式。如 NOTEPAD；
没有命令词时后缀为WC?、IN?、TX?，且文件存在，按LOAD；否则按EXEC；
开关前导有冲突时，最后的有效。前导和文件名间可以加空格分断；
文档模式，如果要带参数，文件名必须用"括起来，否则全部当一个文件名。
程序路径和参数中的文件路径如果实际有空格，也要用引号
命令行或批处理脚本程序用! * --hide就可以了，一般不要用@。@不是所有版本windows都支持。
备注: 示例2“EXEC* DIRT=!CMD.EXE /C DIR /S T:\xxxxx 2>&1 ”的详细说明：
1:“2>&1”是CMD.EXE的特别符号，表示命令的标准错误输出(2) 合并到标准输出(1) 中，EXEC 默认接受
标准输出，这样接受到的是全部内容。
命令：C:\>dir XYAXXX
驱动器 C 中的卷是 WINDOWSXP
卷的序列号是 28F0-182C
C:\ 的目录
找不到文件 //其中『找不到文件』 是标准错误输出(没有2>&1，将没有这一行)，而其它为标准输出。
EXEC*  --err   则接受标准错误输出
2：1为只取第一行
主要是有些命令输出太多，其实只需要第一行，可马上终止并返回结果。
3: 接受其它行。先全部接受到变量 &V，再从 &V 取指定行。
1>  FORX  *NL &V,&line, ....
FORX 自动拆成一行一行的,每轮循环, &line 表示一行。 //【HELP FORX】
2> 用READ   //【HELP  READ】
READ  -,-1,&LINES,%&V%         //读取行数
READ  -,0,&line,%&V%           //读取最后一行
READ  -,1,&line,%&V%           //读取第一行
READ  -,2,&line,%&V%           //读取第二行
```

## Related Examples

- `示例\0体积截图.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BigTabl2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\CAB内可执行文件直接执行.wcs` - themes=variables-strings,process-dll
- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\ENVI-sys.wcs` - themes=flow-functions,variables-strings,process-dll
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GIF动画演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Gui进度测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN1
- `示例\LOAD函数.wcs` - themes=startup-shell,flow-functions,process-dll,messages-events-hotkeys; subs=FUN2
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\PECMD4不能运行的代码.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\StartKBD破解.wcs.wcs` - themes=process-dll,files-registry-shortcuts
- `示例\system_fstype.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GETSYSTYPE
- `示例\TEST_FILE_PATH.wcs` - themes=variables-strings,process-dll,files-registry-shortcuts,messages-events-hotkeys
- `示例\test_read_cmd.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\TREE.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnQSel,OnTEST
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\UD支持.wcs` - themes=variables-strings,process-dll,disk-partition
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\WIN8任务栏.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnStart,start
- `示例\windows版本.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\以其它用户运行程序.wcs` - themes=process-dll
- `示例\使窗口最小使化.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnDO
- `示例\克隆运行变量.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\共享内存.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=TESTSHM
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\命令数组.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=INIT_ARRAY_CMD_RET
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多信号等待.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,MF,SF
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\执行自解压内子文件.wcs` - themes=variables-strings,process-dll
- `示例\抓屏.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\最近一级的PE变量继承为环境变量.wcs` - themes=variables-strings,process-dll
- `示例\桌面守护者.wcs` - themes=flow-functions,variables-strings,process-dll
- `示例\测试窗口抖动.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTEST
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\特别执行PENetwork.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=MYRUN
- `示例\特殊捕捉.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\环境变量同步-精准.wcs` - themes=variables-strings,process-dll,files-registry-shortcuts,messages-events-hotkeys
- `示例\环境变量同步.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\空闲休眠.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\空闲关机.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\窗口查询.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\线程测试.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnTest
- `示例\自动脚本2.WCS` - themes=flow-functions,variables-strings,process-dll
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\调用进程传回数据-共享内存.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\调用进程传回数据-标准错误输出.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\超长命令行.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- ... 2 more examples; see `../examples-by-command.md`.
