# CODE

- Raw heading: `'CODE'`
- Category: `flow-functions`
- Source lines: `470-488` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `CODE`

## Help Text

```text
命令: 'CODE'
格式: CODE [*nobom] [*transonly] [*[*]]-srcFmt,srcfile,[*[*]]-dstFmt,dstFile
CODE *jm   PeVar,+|-|^|#|>|.,数据或源偏移,粒度,偏移,字节数[,StepS,Loops[,StepD]]
//^异或#交换>循环右移.设置&与|或?返名位[±Of]查询 Σ名累和 Π名累积 Ω名计数 粒度1/2/4/8
CODE: 功能 编码转换
参数: ■*nobom 不输出BOM；*transonly  -GBK -BIG5 之间转换，但不转换编码，只翻译；
■srcFmt：源格式；-dstFmt：目标格式 。有 -UNICODE -UNI -UNICODEB -UNIB -ANSI -UTF8 -UTF7
-GBK -BIG5 -数字 - ，其中-为自然显示格式，数字为标准代码号。-srcFmt前的*/***表示 srcfile
是一个待转换的HEX串/PE名；*-时srcfile前后的空格都转。-dstFmt前的*表示转换成HEX串存入变量。
dstFile和PUTF/GETF兼容无*号则为文件名。特殊字符可用变量传入，输入时可以十进制。有*时-可省
略；源格式可以-BOM，为根据BOM自动判断。
-srcFmt -dstFmt前的 **表示后面内容部分是一个ＰＥ变量名。
示例: CODE  -ANSI,src.txt,-UNICODE,dst.txt        CODE **-GBK,&V1,**-UNI,&DST
CODE  *,你好,*UNICODE,UNI_HEX_NIHAO         CODE *,你好吗,**-GBK,&DST
```

## Related Examples

- `示例\ANSI-HEX.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CONTINUE_BREAK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\DEVI列出ID.wcs` - themes=variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\MENU_测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=MyMenu1
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\PECMD2012读取整个文件.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PE对象制作和提取.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\StartKBD破解.wcs.wcs` - themes=process-dll,files-registry-shortcuts
- `示例\SWIN_dpi.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1,GetDpiPercent
- `示例\swinbar-color.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1
- `示例\TREE.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnQSel,OnTEST
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\不同透明度窗口.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnPOS,WIN1,WIN2
- `示例\不同透明度窗口2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,W_LABE,W_EDIT
- `示例\信号量演示.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1
- `示例\共享内存.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=TESTSHM
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\批处理形式的WCS脚本.cmd` - themes=startup-shell,flow-functions,variables-strings,files-registry-shortcuts
- `示例\拖动控件.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnMOUSEBegin,OnMOUSEMOVE
- `示例\插件TEST.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\文件数据加密.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=JiaMi,JieMi,WIN1,OnJiaMi
- `示例\杀死祖母.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=S,page1,测试
- `示例\滚动条对应为一列表.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EENEKEY
- `示例\画布演示-画线.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnPaint
- `示例\画布演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnPaint
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\繁体测试.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\自动脚本2.WCS` - themes=flow-functions,variables-strings,process-dll
- `示例\获取文件位置.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\软键盘\软键盘v3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,UpdateCase,PinPong
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\运行一次实例.WCS` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys; subs=CHECK,CHECKEx,WIN1
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
