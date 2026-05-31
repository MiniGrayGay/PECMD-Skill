# HOME

- Raw heading: `'HOME'`
- Category: `startup-session`
- Source lines: `1471-1486` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HOME`

## Help Text

```text
命令: 'HOME'
格式: HOME [IE主页],[数值1],[数值2]
功能: 设置IE主页、锁定IE主页及禁用注册表编辑器。
参数: ■IE主页: 支持各种类型网址和本地网页文件，如"http:\\www.mssb.com"
当网址为本地网页文件时要使用文件全名(可带环境变量)，如 "%SystemRoot%\ReadME.htm"
■数值1 : 非0时锁定IE主页，即禁止修改IE主页，该参数省略时默认为0，可修改IE主页。
■数值2 : 非0时禁用注册表编辑器，该参数省略时默认为0，可使用注册表编辑器。
示例: HOME http:\\www.sbms.com,1,1 或 HOME %SystemRoot%\ReadME.htm
备注: ※本命令在脚本或CMD批处理中均可使用；IE主页或注册表编辑器被恶意工具锁定时可用该命令解锁。
※示例1表示将 "http://www.sbms.com" 设置为主页，同时禁止修改主页，禁止使用注册表编辑器。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
