# MSTR

- Raw heading: `'MSTR'`
- Category: `variables-strings-data`
- Source lines: `2160-2205` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `MSTR`

## Help Text

```text
命令: 'MSTR'
格式: MSTR [*] 变量名=位置,长度,字符串
2: MSTR[*$] [*] [-xq] [-left] 变量名1,变量名2...,变量名n=<[~]串号1[-]>...<[~]串号n[-]>字符串
3: MSTR[*$] [*] [-xq] [-left] 变量名1,变量名2...,变量名n=<[~]串号1*>字符串
4: MSTR[*$] [*] [-rq[1]] [-trim[p][left|right]] 变量名=字符串 //去掉[前置]前后的空字符 $仅空格
后缀*仅TAB -delims:UNICODE分割符 指定特别的分割符  -xq串内可含\"  -rq脱"" -rq1含单个"
-term 留分割符 串号#返回总串数  -1 如果含空格，-trim -trimleft -trimright -rq -rq1 加引号
-trim*+[+] -rq*+[+] 则为[后]附加操作   -trimp预先处理  开关*则后面是变量名
功能: 从指定"字符串"的指定位置向右截取指定长度的字符，并将结果返回给指定名称的变量.
参数: ■变量名: 用于保存命令结果的变量名；
■字符串: 源字符串，长度不限；
■位  置: 数值，指定源字符串的起始位置；
■长  度: 数值，指定截取的长度。
■字串号: 数值>=1，返回第几个字串。字串由空格或"确定。一对<>必须输入。有~则去掉最外的一对"。
MSTR后的*以TAB键为分段;$以连续的空格为分段。-left:保留字符串最开始的空字符(TAB方式默认）。
示例: MSTR aStr=2,4,1234567890 或 MSTR aStr=<~2>1 "a b c" 3 或 MSTR aStr=-2,4,1234567890
MSTR a,b,c,d=<4><3><5><2>1111  222 333  444  555 666
MSTR a,b,c,d=<2*>1111  222 333  444  555 666  或 MSTR a=<1>"PROG \"%L%\" "  1234
MSTR V_3=<-3>5555 66 uuty 00 pp ww             //00
MSTR Q1,Q5,Q6,Q6x=<1><5-><6><6->%vSTR%      MSTR Q1,Q5,Q6=<1-><5-><6>%vSTR%  //混合
相关：LAMBDA 也将 参数 分段   //范例的LAMBDA代码模式
[]5555 66 uuty   00 pp ww{  ENVI &V3=%3}
[]5555 66 uuty   00 pp ww{  TEAM ENVI &V3=%3|  }   ///4, }前可以有空字符，|为 &V3终止
相关：_SUB 函数 也将 参数 分段   //范例的_SUB代码模式
_SUB  GETV3
ENVI &V3=%3
_END
GETV3 5555 66 uuty 00 pp ww      ///uuty
MESS V3=[%&V3%]@#OK
备注: ※当"位置"<0从尾部开始反向处理；"长度"<=0则 实际长度 = 实际剩余总长度 -  该数的绝对值
※当"位置"=0时作1处理，当"长度"小于1或超出源字符串长度时，返回起始位置后的所有字符；
※该命令按 Unicode 字符串处理，示例1的返回值为2345，示例2的返回值为a b c。
※格式2按后面的位置表，依次给前面的名字表赋值。
※格式3为格式2的简化形式，获得连续字串号列表。
※格式4为从字串号开始的所有部分。
※格式234也支持反向取词。-1为最后一个。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPhyPt.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetPhyPt
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\ISO加载卸载.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SwapDrv.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SwapDrv,GetDev
- `示例\system_fstype.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GETSYSTYPE
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\VHD_Query.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\windows版本.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\关于多线程5.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=SHOWFIRST,F_FIND_TXT,OnMsg1,F_FIND_JPG
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\可以调用内部命令的内部脚本示例.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\备份恢复分区.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\子目录级数FORX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\定位MESS.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=MESSXY
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\时间转换.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=UTC2System,UTC2Local
- `示例\格式化分区信息.wcs` - themes=gui-controls,tables-lists,variables-strings,disk-partition
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\滚动条对应为一列表.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EENEKEY
- `示例\物理磁盘列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\物理磁盘列表详细.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList
- `示例\物理磁盘列表详细_可过滤.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList,GetAllDisk
- `示例\特别执行PENetwork.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=MYRUN
- `示例\生日快乐歌.wcs` - themes=flow-functions,variables-strings,process-dll; subs=PlayMusic
- `示例\自制MESS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MYMESS
- `示例\自动脚本支持函数.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WAIT_FIND_WIND,HelloWindow,SetAcative,SetWindowText
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\读键盘灯_ 状态.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\软键盘\软键盘v3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,UpdateCase,PinPong
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- ... 4 more examples; see `../examples-by-command.md`.
