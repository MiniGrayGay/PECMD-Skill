# TEXT

- Raw heading: `'TEXT'`
- Category: `startup-session`
- Source lines: `3185-3201` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TEXT`

## Help Text

```text
命令: 'TEXT'
格式: TEXT[.] [文字][#颜色][L左][T上][R右][B下][=+-][$字体大小[:字体名]][*]
功能: 在登录画面中或桌面窗口显示文字。\n换行，后缀.为原始模式不转换换行。
参数: ■文字为空则清除最近定义的矩形区内的文字；默认颜色为白色，默认坐标大致在左上角；结尾"*"表示
显示新文字前不清除原来已显示的文字。 #LTRB=+-必须大写,顺序不能变 =右对齐+/-水平/垂直居中
TEXT├──┼──────────────────────────────────────────────┨
示例: TEXT 正在注册组件……#0xFFDDDD L4 T720 R300 B768 $20
备注: ※本命令为多行显示文字。
※字体大小默认为16(相当宋体小5号)。
※指定的位置[左，上，右，下]与文字的长度和字体的大小有关。
※本命令在登录期间(配置文件)中使用时将在登录画面显示文字，在Windows中(登录后)使用将在桌面窗
口显示文字；当参数为空时会清除上一次显示的文字。文本有#LTRB但后面没有则可变量传入。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\分辨率变化时自动调整.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=OnDisplayCh
