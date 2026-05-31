# DATE

- Raw heading: `'DATE'`
- Category: `variables-strings-data`
- Source lines: `512-532` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DATE`

## Help Text

```text
命令: 'DATE'
格式: DATE 【-h】【-r】 [-space[0]] [-bsys] [-utc:UTC时间] [-gmt:GMT时间] [-local:LOCAL时间] [-us]
[-sys:国际时间]                       [变量名]  [子项]
功能: 返回系统当前日期和时间
-h高精度 -r同步高精度计时器，在参数表最前面。-space输出空格间隔,带0则0补齐；-bsys 输出国际时
间；其它为时间转换而不是取当前时间。-local -sys后加0则为-space0格式输入。-us毫秒带4位小数
参数: ■变量名: 用于保存系统当前日期和时间的变量名称。默认为CurDate。
■子项:   y Mon d w h min s ms ws[1] ds Freq Counter 分别指 年 月 日 星期 时 分 秒 毫秒 周数
年内第几天 计数频率 计数器。也可直接用中文年 月 日 星期 时 分 秒 毫秒 周[1] 天。不指定子项
则为全部。子项gmt为GMT秒数（1970.1.1计时），uptime为开机毫秒数，utc为UTC时间，以100纳秒为
单位，从1601.1.1计时。uptimens为开机纳秒数。Counter为高精定时器计数。可以多个子项。
DATE├──┼──────────────────────────────────────────────┨
示例: DATE -us SysDate
备注: ※返回结果以"年-月-日|星期|时:分:秒"的形式保存在指定的变量中，取出"日期"或"时间"，用MSTR
※若省略"变量名"时，结果保存在环境变量%CurDate%中，示例的结果可能是"2008-8-8|5|20:8:8"。
※国际时间 LOCAL时间可用一对双/单引号,各子项间一个任意非数字字符间隔。
```

## Related Examples

- `示例\BigTabl2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\时间转换.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=UTC2System,UTC2Local
- `示例\测计时精度.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=Tutc,Tuptime,Tuptimens
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\空闲休眠.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\空闲关机.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\获得指针中的内容01.wcs` - themes=variables-strings
- `示例\计算耗时.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
