# LOGS

- Raw heading: `'LOGS'`
- Category: `startup-session`
- Source lines: `1871-1893` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LOGS`

## Help Text

```text
命令: 'LOGS'
格式: LOGS [--thread[@+]] [--lock:锁码 --RAW=0/1 --ON=0/1 --p[-]] [--2[-]] [--t=0/1] [--ln=1/0]
[--rt=1/0] [--a] [--abak]  [--tmp] [--vol[+]] [--part] [--rt[?]] [[*?文件路径][,数值]]
LOGS *   //立即刷到磁盘,不关闭LOG，并释放内存
功能: 启用日志以便记录每条命令的执行结果，帮助用户验证配置文件的正确性。
参数: ※文件路径: 指日志文件名,含路径。--rt或*为实时模式,立即刷到磁盘。--rt=1/0设置实时模式。
--p为执行前打印；--2为前后都打印，后缀-为取消，--t=打印时间线程 --a继续追加LOG --ln行号
--np[-]禁止"执行前自动LOG" --ON=开关(局部) --RAW=原始(局部) --rt?恢复模式(无文件名仅关闭)
--abak子LOGS超出范围是自动恢复本LOGS  --tmp本LOGS超出范围是自动恢复原来  锁码:校验
--part &__LOGS为\\?\\Harddisk#Partition#    --vol &__LOGS为volume格式 --vol+两者
--thread  本线程LOGS  @:公共  3:两者都  关闭时且没后缀:关闭两者
LOGS --ln=0/1 LOGS --np[-] 可用 ENVI^ logs_ln=0/1 ENVI^ logs_np=0/1
※数值: 实际不限,日志记录多，所需磁盘空间也大。命令以@引导则不写入LOG。*?等于--rt --rt?
示例: LOGS X:\PECMD.LOG 或 LOGS * CONOUT$ //调试终端 LOGS --a --rt --rt? %&OldLOGS% //恢复LOG
备注: ※配置文件结束之前，必须调用一次不带参数的"LOGS"命令，以关闭日志文件，程序退出是自动执行。
※此命令不能在命令行中使用(必须在配置文件中使用)。
※公开发布的 WinPE 中建议不要启用日志文件。仅用于调试。 消息处理中受到限制。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DEVI列出ID.wcs` - themes=variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\LIST的isel用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\pecmd.exe.autoapp.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\PECMD4不能运行的代码.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\struct结构体.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\创建混合MBR.wcs` - themes=startup-shell,variables-strings,disk-partition
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\命令数组.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=INIT_ARRAY_CMD_RET
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多信号等待.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,MF,SF
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\定时关机脚本.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetLastInputMs,GetCurMs,GuanJi
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\实时调试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\悄悄操作鼠标.wcs` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,Demo,戳
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
- `示例\正常系统系统热键.wcs` - themes=flow-functions,messages-events-hotkeys
- `示例\正常系统系统热键2.wcs` - themes=startup-shell,flow-functions,messages-events-hotkeys
- `示例\测试内存不足.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\生日快乐歌.wcs` - themes=flow-functions,variables-strings,process-dll; subs=PlayMusic
- `示例\画布演示-画线.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnPaint
- `示例\画布演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnPaint
- `示例\禁用金山独霸服务.系统根目录下.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FIX
- `示例\窗口热键.wcs` - themes=gui-controls,flow-functions,process-dll,messages-events-hotkeys; subs=WIN1
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\表格.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnB4,OnLButton,OnLButton2
- `示例\表格选择单元格并记录.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,PUSHPOS,POPPOS,OneAdd
- `示例\设定背景色.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\超长命令行.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- ... 8 more examples; see `../examples-by-command.md`.
