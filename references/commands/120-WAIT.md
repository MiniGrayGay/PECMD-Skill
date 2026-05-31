# WAIT

- Raw heading: `'WAIT'`
- Category: `startup-session`
- Source lines: `3339-3367` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `WAIT`

## Help Text

```text
命令: 'WAIT'
格式: WAIT [-sys[0]] [-pad] [-cont] [-ncd] [-freemem] [-][时间1(毫秒)][,量变名称]
[*[pid|=tid]] [延时2(毫秒)] [-delms: ms] [-del 文件目录1]  [-del ...] ... [-cmd cmd]
WAIT -scanall|-scan:键值 [量变名称]    //返回全部/制定256键值 的扫描表
WAIT -sys[0] [开关/参数]  -cmd 系统代理执行任务的命令  //并行任务方式
WAIT -sys[0]cmd  系统直接代理执行的命令     //命令方式     0:只能系统级
☆-cont : 不遗漏两次调用之间的按键。此时一般先wait -0并丢弃结果。-pad:区分小键盘数字
☆-ncd: 等待进程、执行命令时不转移当前目录。（多线程）
☆前导"-": 在指定的等待时间1内遇到任何按键即中止等待，否则直至等待时间结束；
功能: 1.等待指定时间1后再继续执行命令。freemem:释放内存，可单用
2.*指等待进程号为 pid 的进程 时间1 结束(无数字，*为父进程，**为祖父进程依次类推；有数字，
*为该进程，**为其父进程依次类推)，*-或*0或无该项为无被等待进程。然后依次删除指定文件目录
，还可执行一条PECMD命令。-sys为系统(间接)代理模式，此时文件名需要绝对路径。=tid为线程号
。$handle为句柄  -thread:等待所有子线程。
参数: ■指定时间，单位为毫秒。pid可以16进制
WAIT├──┼──────────────────────────────────────────────┨
示例: WAIT 5000  或 WAIT 0,PKey  或  EXEC "%MyName%" WAIT * -del  . 或  WAIT 0 *123 检测进程123
备注: ※如，可在执行SHELL后等一段时间，然后执行"LOGO"命令关闭登录画面；或者执行其它操作。另外，如
确实需在登录后运行某程序，可在启动组或"HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
中创建快捷方式。WAIT 不阻塞图形界面。-del模式用于清理临时文件(夹)，会定期重试直到删除成功
※时间1为0则暂停，任意键继续，可连续反复使用；WAIT 0/-N可检测用户按键。'A'～'Z'或'0'～'9',
直接返回，否则以0xNN的形式返回。变量名默认为PressKey。&&PressKey.Hex返回0xNN按键或-1
※时间1大于0小于1：时间1*100000表示处理完积压的消息个数
※WAIT -sys0cmd  ENVI &::__PECMD.ONSHELL.LOG=D:\DEBUG.OnShell.LOG //设置SHELL监视LOG
```

## Related Examples

- `示例\0体积截图.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\IPAD清空.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1,OnITEM1,OnITEM2
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\StartKBD破解.wcs.wcs` - themes=process-dll,files-registry-shortcuts
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\TEST_消息参数.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=窗口1
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\使窗口最小使化.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnDO
- `示例\信号量演示.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1
- `示例\共享内存.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=TESTSHM
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\多信号等待.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,MF,SF
- `示例\多线程后台等待某键.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=FlashK,FlashK0,MoniKEY
- `示例\定时关机脚本.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetLastInputMs,GetCurMs,GuanJi
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\悄悄操作鼠标.wcs` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,Demo,戳
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
- `示例\抓屏.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\按键检测.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,GetKey
- `示例\控件上AltMove1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,ForAltMove,RegAltMove
- `示例\控件上AltMove2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,WinIn,ForAltMove,RegAltMove1
- `示例\桌面守护者.wcs` - themes=flow-functions,variables-strings,process-dll
- `示例\正常系统系统热键.wcs` - themes=flow-functions,messages-events-hotkeys
- `示例\测试窗口抖动.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTEST
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\特别执行PENetwork.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=MYRUN
- `示例\眼睛护士.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DOLOOP,WIN_CAP,OnTimer1
- `示例\空闲休眠.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\空闲关机.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\窗口查询.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\线程测试.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnTest
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
- `示例\自动脚本2.WCS` - themes=flow-functions,variables-strings,process-dll
- `示例\自动脚本支持函数.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WAIT_FIND_WIND,HelloWindow,SetAcative,SetWindowText
- `示例\解答集\_SUB内延时.wcs` - themes=gui-controls,flow-functions,variables-strings,disk-partition; subs=__,WIN1
- `示例\读键盘灯_ 状态.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\调试终端.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\软键盘\软键盘.旧.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoIt,ReleaseFocus
- `示例\软键盘\软键盘v3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,UpdateCase,PinPong
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\运行一次实例.WCS` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys; subs=CHECK,CHECKEx,WIN1
- `示例\进程同步.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts
- `示例\非窗口控件操作.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\鼠标模拟.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
