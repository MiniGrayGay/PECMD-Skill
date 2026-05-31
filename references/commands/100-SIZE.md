# SIZE

- Raw heading: `'SIZE'`
- Category: `variables-strings-data`
- Source lines: `2882-2895` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SIZE`

## Help Text

```text
命令: 'SIZE'
格式: SIZE [-link] <变量名><=><文件目录名>
功能: 返回指定"文件目录"的所占的大小，单位为字节
参数: ■变量名: 用于保存文件目录所占的大小的变量名称； -link:追踪连接文件
■文件名: 合法的文件目录名称。
示例: SIZE iSize=C:\Windows\System32\calc.exe 或 SIZE iSize=C:\Windows\System32
备注: ※当文件目录名是相对路径时，表示相对于 PECMD.EXE 的工作目录或配置文件的工作目录；
※示例1结果是文件"calc.exe"大小，示例2结果是目录"C:\Windows\System32"的大小。
```

## Related Examples

- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\可变大小.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\自动调整大小-可变大小.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnSize_WIN1
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
