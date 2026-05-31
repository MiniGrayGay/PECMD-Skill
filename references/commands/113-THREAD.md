# THREAD

- Raw heading: `'THREAD'     'THRD'`
- Category: `flow-functions`
- Source lines: `3202-3218` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `THREAD`, `THRD`

## Help Text

```text
命令: 'THREAD'     'THRD'
格式: THREAD[&][*][+][$][#] 【-exp】 【-wait[x][ -here]】 [-link] [--st:堆栈字节数] 命令组
T  ├──┼──────────────────────────────────────────────┨
H T: 功能 启动一个线程，运行一命令(组)。 命令组中不要用%n的命令行参数,需要的先用ENVI转一下。
R H├──┼──────────────────────────────────────────────┨
E R: 参数 ■任何合法命令或命令组。&表示强制变为ＰＥ变量，能最简单变多线程。&*+$无顺序。*/-link为保持父
A D: 子关系，包括窗口，等子线程结束，只有这样才能操作父线程(本程序已有线程安全)。默认为独立模式
D: ，彼此没有关系。+为弃儿线程。程序到结尾是不等待该弃儿线程退出。$/-exp则提前先解释一次后面
的命令组。-wait等待线程结束(x:不阻塞消息) -here:当前栈的孩子(只有这样才可以修改执行栈的临
时PE变量)。-tid:TID名 -htid:TID句柄名。-waitp 进程结束前等待该线程
※创建线程后%&&__LastTID%为刚创建线程的唯一ID。%&__TID% 为本线程ID。CALL @~ CALL @^ MESS-
示例: THREAD  CALL Hello  a1 a2 a3
TEAM THREAD*  CALL @菜单01|  CALL @WIN1    //同时开两个窗口
WAIT *syscmd THREAD#  MESS  bbbb    //#：代理方式开一线程，这些线程结束后代理退出。
```

## Related Examples

- `示例\0体积截图.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\LOCK_测试.wcs` - themes=flow-functions; subs=MyMESS,FUN
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\信号量演示.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1
- `示例\关于多线程5.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=SHOWFIRST,F_FIND_TXT,OnMsg1,F_FIND_JPG
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多信号等待.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,MF,SF
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\多线程后台等待某键.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=FlashK,FlashK0,MoniKEY
- `示例\多线程示例.WCS` - themes=flow-functions,process-dll,messages-events-hotkeys; subs=ThreadFun1,ThreadFun2,ThreadFun3
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\杀死祖母.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=S,page1,测试
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\线程测试.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnTest
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
