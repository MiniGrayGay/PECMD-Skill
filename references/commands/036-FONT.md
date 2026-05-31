# FONT

- Raw heading: `'FONT'`
- Category: `gui-controls`
- Source lines: `1266-1278` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FONT`

## Help Text

```text
命令: 'FONT'
格式: FONT [-] <字体路径>[,起始分区]
功能: (反)注册字体或外挂字体
FONT: 参数 ■字体文件路径和起始分区。
示例: FONT %CurDrv%\外置程序\FONT 或 FONT \WINDOWS 或 FONT \WINDOWS,C:
备注: ※命令第1个字符是"\"时，将从指定的起始分区开始搜索机子所有分区 Windows\Fonts目录下的字体，并
安装注册,定义起始分区可避免搜索机子中存在的软驱，省略起始分区将搜索机子所有分区(含软驱)。
```

## Related Examples

- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\TABL多行.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\TABL多行_多列VAL-图片-关联-勾选图标.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnITEM1,OnT1
- `示例\TREE.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnQSel,OnTEST
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\捕捉TABL滚动条鼠标左键.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=A
- `示例\滚动条对应为一列表.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EENEKEY
- `示例\表格.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnB4,OnLButton,OnLButton2
- `示例\超长List.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\限高List.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN3
- `示例\颜色.无焦点.进度-按钮.wcs` - themes=gui-controls,flow-functions,variables-strings,visual-media; subs=WIN1
