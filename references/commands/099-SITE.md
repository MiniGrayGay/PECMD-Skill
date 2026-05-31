# SITE

- Raw heading: `'SITE'`
- Category: `other`
- Source lines: `2863-2881` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SITE`

## Help Text

```text
命令: 'SITE'
格式: SITE <文件目录路径>,<文件目录属性>
SITE *touch[:[cr][*local:|*local0:|*sys:|*sys0:|*utc:]时间],<文件>[,返名]    ※更新文件时间
SITE ?文件版本变量名[,产品版本变量名]=FVER,文件名                            ※查文件版本
SITE ?[-local -ws -link] [[*]创时名[,[*]写时名][,[*]访时名]=FTIME,文件名     ※查文件时间
SITE ?[A名][,H名][,R名][,S名][,完整名]=FATTR,文件名                          ※查文件属性
功能: 设置或清除文件目录的属性,SITE命令支持A、H、R、S 四种属性。FTIME和DATE兼容，默认*local0。
SITE: 参数 ■设置属性用"+"，清除属性用"-"，(A=文档; H=隐藏; R=只读; S=系统)
示例: SITE %SystemDrive%\BOOT.INI,+H+R
备注: ※SITE命令既可设置文件属性，也可设置目录属性。时间变量名前*则返回UTC时间整数，可直接比较运算
；否则字符串，各个段等宽，为年月日时分秒微秒星期。  FVER/FVER/FATTR 映射到ENVI/SET命令。
AHRS变量返回0或1；完整变量返回全部(不只4个)属性16进制；失败为空。
※-local则返回本地时间，默认返回世界时间。   -ws则后面加一年的第几周, -ws1周日为周末。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
