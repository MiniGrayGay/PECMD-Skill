# LOGO

- Raw heading: `'LOGO'`
- Category: `startup-session`
- Source lines: `1851-1870` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LOGO`

## Help Text

```text
命令: 'LOGO'
格式: LOGO [-] [-enable] [-wait] [-trans:透明度] [文件路径][,颜色]
LOGO [-] [-enable] [-top] [-trans:N] --[,透明颜色] //为TEXT命令准备一块画布,默认背景色
功能: 设置或关闭登录画面。-为快速退出，无渐变。-top为置顶。-enable ESC按键退出.-wait 等待动画结束
参数: ※文件路径为图片文件名(含路径)，支持BMP/JPG/PNG/GIF等各式(需要GDI+支持)。
※颜色为背景颜色，支持16进制数值。当同时设置了LOGO图和背景颜色时优先显示LOGO图。
※若LOGO图无效，将使用背景颜色；若设置的背景颜色无效将使用注册表内定的背景颜色。
※若无参数，则关闭启动画面(渐隐淡出)。 透明度:0-255 //不要用透明色写字
LOGO├──┼──────────────────────────────────────────────┨
示例: LOGO %SystemRoot%\XCMD.JPG
备注: ※此命令为非阻塞模式执行。执行本命令后，将立即执行下一条命令。因此，如果在命令行中使用，需要
WAIT，否则程序马上退出，将不能看到效果。
※此命令可多次使用。如果你愿意的话，启动过程共可以更换多个不同的图片。
※配置文件结束之前，必须调用一次不带参数的"LOGO"命令，以关闭启动画面。
※使用LOGO图要求的LOGO内存会大些。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
