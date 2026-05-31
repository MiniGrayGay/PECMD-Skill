# TEAM

- Raw heading: `'TEAM'`
- Category: `flow-functions`
- Source lines: `3156-3168` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TEAM`

## Help Text

```text
命令: 'TEAM'
格式: TEAM[^#~+-@$%*?/\;,."'<] 命令1|命令2|命令3|命令4|命令5|......|命令n
功能: 按顺预执行指定命令群组中的各条命令。   ^#~+-为|的替代定界词。 <为反向
TEAM: 参数 ■一条或多条命令，多条命令之间用"|"分开。
示例: TEAM TEXT 载入桌面|LOGO|HIDE|SHEL %SystemRoot%\EXPLORER.EXE|WAIT 3000
备注: ※本命令与IFEX或FIND命令不能嵌套使用。
※TEAM 嵌套： 最外层用 | 分断。里面一层用 || 分断。再里面一层用 ||| 分断。。。
```

## Related Examples

- `示例\0体积截图.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BigTabl2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\bingbing.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,Test1,Test2
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\CursorTest.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\EDIT修改并定位.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,SetPos
- `示例\Edit内容改变2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\edit加解密.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\EDIT更新显示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\envi-env.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\ENVI-sys.wcs` - themes=flow-functions,variables-strings,process-dll
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\HKEY注销.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,RemoveHKEY,OnITEM1
- `示例\HKEY注销2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnITEM1
- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\ISO加载卸载.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\LIST_UDISK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys,tables-lists
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\LIST的isel用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\Pecmd数组.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组2.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组3.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\RADI_CHEK_TRANS_6法.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinTest
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RICHEDIT-EN_CHANGE--新版不用了.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SHEL切换到Explorer.wcs` - themes=startup-shell,flow-functions,process-dll
- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\ShuZu数组.WCS` - themes=flow-functions,variables-strings
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- ... 141 more examples; see `../examples-by-command.md`.
