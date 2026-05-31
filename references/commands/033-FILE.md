# FILE

- Raw heading: `'FILE'`
- Category: `files-registry-shortcuts`
- Source lines: `1166-1191` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FILE`

## Help Text

```text
命令: 'FILE'
格式: FILE [-simpleprogress|-progress -force[q] -file -m -q] [-] 文件路径[<操作符>目标路径]
FILE 文件路径>>不带父目录的新名称                       //模仿CMD的 Ren,只改名，不改所在目录
功能: 删除、复制、移动或重命名文件目录。-m多文件“;”间隔。 -开关结束 -rd删除空目录 -delay延迟
■-simpleprogress显示进度条，-progress显示进度条和文件名。--file只操作文件 -su提权 -force[q]
强制删除(尽可能)[自己先] -q 不出警告(如IE缓存目录) -delme 删除自己锁定的文件/目录
参数: ■文件路径: 被操作的源文件目录名，删除、复制和移动文件目录时支持DOS通配符"?"或"*"；
■操作符号: 用"->"、"=>"、">>"分别表示移动、复制、重命名文件目录，省略操作符号表示删除操作。
FILE: ">>"重命名时，文件路径、新名称不要带DOS通配符，且都只有一个，新名称必须不
存在，目录不变。其实"->"也有改名功能，而且更强大。
■目标名称: 将源文件目录移动、复制到的目标路径名，不能含DOS通配符，要用确定的文件目录名。
示例: FILE %SystemRoot%\INF\*.INF=>%TEMP%或FILE pphk->pphk22或FILE -delme %CurDir%
备注: ※如果以RAMDISK启动系统，可删除启动后无用文件(如2MB的NTOSKRNL.EXE)来增加RAMDISK的可写空间；
※移动与复制时，如只指定了目录，则仅复制或移动一个指定名称的目录到目的地，如例2；如果是操作
文件但所指定的目的地并不存在所指定的目录，也不会进行操作，如例3；
※所指定的目标目录或文件不存在，将终止操作；如例2与3中的“pphk”“top.bmp”目标不存在的话；
※要移动文件夹到一个新的文件夹，请看范例： FILE pphk=>pphk22
※除重命名，源和目标可以是“;”分隔的多个。多目标时，目标和源一样多，对应着操作；目标为目标
本名，不能是所在目录。如：FILE --m x.log;x3.log=>FOLDER\x11.log;HELP\x33.log
※-file 支持  \\?\Harddisk0Partition2\A.TXT  \\?\HarddiskVolume5\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\TEST_FILE_PATH.wcs` - themes=variables-strings,process-dll,files-registry-shortcuts,messages-events-hotkeys
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\可以调用内部命令的内部脚本示例.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- `示例\可以调用内部命令的内部脚本示例2.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\恢复MBROS_MBR.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts; subs=RestoreMBROS_MBR,RestoreMBROS_MBR_ALL
- `示例\批处理形式的WCS脚本.cmd` - themes=startup-shell,flow-functions,variables-strings,files-registry-shortcuts
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\测试BROW.wcs` - themes=gui-controls,flow-functions,process-dll,files-registry-shortcuts; subs=WIN5,OnButton1,OnButton2,OnButton3
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\运行一次实例.WCS` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys; subs=CHECK,CHECKEx,WIN1
- `示例\进程同步.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts
- `示例\默认颜色内置脚本.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts
