# BROW

- Raw heading: `'BROW'`
- Category: `gui-controls`
- Source lines: `318-344` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `BROW`

## Help Text

```text
命令: 'BROW'
格式: BROW [-fix] <变量名称[;flgnm]>,[[*|&]初始路径],[提示文字],[扩展名],[标志][,hookfun[,参数]]
功能: 浏览磁盘文件和目录。  -fix:破解系统目录屏蔽(不一定成)
参数: ■变量名称: 用于保存浏览结果的变量名。
■初始路径: 为浏览窗口默认选中的文件或目录，省略该参数时定位到系统默认的路径；前导符"*"为浏
览目录对话框，前导符"&"为保存文件对话框，省略前导符为打开文件对话框。
■提示文字: 可以省略，省略时默认的文字为系统默认的文字提示。
■扩展名称: 浏览指定扩展名的文件，省略表示所有文件。
也可为多种选择串：【说明1|*.后缀1|说明2|*.后缀2|】如：INI文件|*.INI|All|*.*|
■附加标志: 浏览目录对话框界面风格：默认为"无[编辑框]，有[新建文件夹]按钮，不显示文件"，
0x10为有编辑框标志，0x200为无新建文件夹按钮，0x4000为混合选择文件和目录
■选择文件: 0x200为可多选，0x80000为浏览器风格0x2000为新建警告，0x02000000排除最近访问快捷方
式，0x800000为可变大小，0x1000为文件必须存在，0x40000短文件名，0x2为覆盖警告，
0x1为勾选只读，0x800为无效路径警告，0x8000为排除只读文件，0x4去掉只读勾选器。
0x10000000可选择只读或隐藏文件
示例: BROW Boot_Ini,C:\BOOT.INI,请选择一个文件,INI 或 BROW Tag,*C:\Windows,请选择一个目录
备注: ※目录浏览框"有编辑框、无新建文件夹按钮、显示文件"三项标志之和的16进制值为0x4210。
※本命令会打开一个文件目录浏览对话窗，让用户浏览磁盘文件目录，用户可选择某个文件或目录。
※选择结果将保存在指定的进程环境变量中。示例2可通过环境变量 %Tag% 来引用。
※BROW命令一般在INIT命令之后或在桌面执行。
※本PECMD和旧版不同，BROW不再影响当前工作目录，因而也不再赖上目标目录。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
- `示例\测试BROW.wcs` - themes=gui-controls,flow-functions,process-dll,files-registry-shortcuts; subs=WIN5,OnButton1,OnButton2,OnButton3
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
