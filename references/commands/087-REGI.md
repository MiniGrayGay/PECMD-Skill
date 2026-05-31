# REGI

- Raw heading: `'REGI'`
- Category: `files-registry-shortcuts`
- Source lines: `2606-2645` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `REGI`

## Help Text

```text
命令: 'REGI'
格式: REGI [--a[v|k]] [前导]<HKLM|HKCU|HKCR|HKU|HKCC><\子项\\><键名,变量名>[,类型变量名]
REGI [--0] [--16] [前导]<HKLM|HKCU|HKCR|HKU|HKCC><\子项\\>[[键名][操作符][[类型符]数据值]]
功能: 读取或设置、删除注册表数据。--name 数据变量名 --k只创建key --byte字节流 --v[-]不保存 --qk快
--init 读取失败为空  --a[v|k]列出全部[变量|子键]  --r10十进制输出   -su提权
参数: ■前导符  "$"、"#"、"@"、"*"或"**"或"*$"、"~" 或"~~"分别表示读取注册表中的REG_SZ、REG_DWORD
、REG_BINARY 、REG_MULTI_SZ、REG_EXPAND_SZ类型数据。写入时可表示数据类型。~~表示再解释注册
表数据中的环境变量。**表示读时子串"\0"解释为"\\0"， *$为多行串；写时，子串"\\0"存储为"\0"
，*$则将多行串存储为\0间隔的各个部分。
读时2个类型：.为任意类型,可以接 类型变量名； ? 为查询类型(NI为未设定的空白值名)；
"^"、"+"、"b"、"u"、"n"、为REG_LINK、REG_QWORD、REG_QWORD_BIG_ENDIAN、REG_MUI_SZ、REG_NONE
类型，智能前置。 --t:数字类型，直接指定其它任意类型，数据同REG_BINARY。
■子项名  所选 ROOTKEY 下注册表项的完整名。也可以直接用HKEY_LOCAL_MACHINE等
■键值名  要操作的键值名。省略则操作默认键值；如果操作符为"!"且没有"="，则用于删除整个子项。
■变量名  变量名用于保存返回值。有逗号但没有名字则为RegDat。无逗号设置、删除注册表数据。
■操作符  操作符"!"为删除整个子项；操作符"="且没有数据为删除；操作符"="且有数据为设置数据。
■类型符  数据类型。省略为字符串；"#"为REG_DWORD类型数据，如"#0x20"；"@"为REG_BINARY类数据，
如"@23 34 90 255"。"*"为REG_MULTI_SZ，如"*string1\0str2\0\0" 。"~"为REG_EXPAND_SZ
如"~%SystemRoot%\System32"。强烈建议用前导符表示数据类型，以避免和字符串混淆。前导符优先。
■数据值  字符串空值用""表示、REG_DWORD类型数据、REG_BINARY类型数据支持16进制数值。
--16  配合@#数据为16进制。--0配合=为建立空项；配合\!清空该项下的子项、值和默认值；
可以分成子项--0:数字N, 1清默认值 2删所有子项 4删所有值。可以多个--0:N，数字可合并(如5)。
示例: REGI HKCU\SOFTWARE\PECMD\Version=#1200 、REGI $HKCR\lnkfile\IsShortcut=
REGI $HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders\Cache,IECache
TEAM SET Val=" cdcsd ,| SET PT=Software\"a ,| REGI $HKLM\%&PT%\\%&Val%=1\\2 ,"   //超级模式
备注: ※此命令比较复杂，请仔细看说明，示例3为读取IE缓存的位置。
删除> REGI HKCU\abc=   或 TEAM REGI HKCU\abc=|
空串> REGI HKCU\abc="" 或 TEAM REGI HKCU\abc= | 或 REGI $HKCU\abc= //可其它串前导(* ** ~ ~~)
或 REGI HKCU\abc=%&NOTHING%  //%&NOTHING%为一置空的变量
如果需要写入『""』本身，或前导字符，或纯粹的一串空字符可以变量传入或用前导
写入前置空字符1> REGI $HKCU\abc=    123
写入前置后置空字符2> TEAM REGI $HKCU\abc=    123     |
写入前置后置空字符3> REGI $HKCU\abc=%VAL%   //  %VAL%含有任意空字符组合
REGI --0 $HKCU\abc\! //清空 REGI --0 $HKCU\abc= //建空项 REGI --16 @HKCU\abc=313233 //16进制
```

## Related Examples

- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\StartKBD破解.wcs.wcs` - themes=process-dll,files-registry-shortcuts
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\复杂_长REG.reg.ini` - themes=variables-strings,files-registry-shortcuts
- `示例\环境变量同步-精准.wcs` - themes=variables-strings,process-dll,files-registry-shortcuts,messages-events-hotkeys
- `示例\禁用金山独霸服务.系统根目录下.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FIX
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\运行一次实例.WCS` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys; subs=CHECK,CHECKEx,WIN1
- `示例\进程同步.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
