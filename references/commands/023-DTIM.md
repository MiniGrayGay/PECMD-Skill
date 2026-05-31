# DTIM

- Raw heading: `'DTIM'`
- Category: `gui-controls`
- Source lines: `701-724` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DTIM`

## Help Text

```text
命令: 'DTIM'
格式: DTIM [-right] [*] <名称>,<形状>,[初始值],[事件],[类型]
功能: 建立一个日期/时间器。
<名称>参数前的 * 表示退出代码块或函数时自动回收。
参数: ■名称: 字串，编辑框名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■形状: 编辑框位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■初始值: 字串，初始化编辑框时填入的文字内容。\n或原生换行。输入逗号可用变量实现（事件同）。
■事件: 在编辑框内按下回车键或双击时执行的命令，必须是 PECMD 支持的有效命令。
■类型: 数字(累加)，默认为0，正常编辑框，负号为灰色禁用，0x10位不可见。0x20位长日期格式，
0x40位时间格式，0x80位短世纪日期格式，默认短日期格式。0x100位上下键调整。0x200带勾选器。
示例: DTIM Dtim1,L32T244W240H24,2008;5;12,Mess,0x200
备注: ※该命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※"ENVI @名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @名称.VAL=数值1;数值2;数值3"来设置年月日或时分秒。
※可用"ENVI @名称.VAL=?名字1;名字2;名字3;名字4;名字5"来返回年月日周标志或时分秒标志。
标志：0=有效,1=去勾选，-1=失败。
※可用"ENVI @控件名称.*del="来删除。
```

## Related Examples

- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
