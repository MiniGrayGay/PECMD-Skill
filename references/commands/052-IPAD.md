# IPAD

- Raw heading: `'IPAD'`
- Category: `disk-device-network`
- Source lines: `1624-1647` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `IPAD`

## Help Text

```text
命令: 'IPAD'
格式: IPAD  [*] <名称>,<形状>,[初始值],[事件],[类型]
功能: 建立一个IP地址器。
<名称>参数前的 * 表示退出代码块或函数时自动回收。
参数: ■名称: 字串，编辑框名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■形状: 编辑框位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■初始值: 字串，AA.BB.CC.DD
■事件: 通知变化时执行的命令。
■类型: 数字(累加)，默认为0，正常编辑框，负号为灰色禁用，0x10位不可见。
示例: IPAD IPAD1,L32T244W240H24,192.168.1.100,Mess      ENVI @名称.VAL=?.FullIP
备注: ※该命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※"ENVI @名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @名称.VAL=数值1.数值2.数值3.数值4"来设置IP。
※可用"ENVI @名称.VAL=?[.]名字1;名字2;名字3;名字4"来返回IP。有.则名字1返回全部IP，无则控件名
和.均可省。
※可用"ENVI @名称.VAL=#位置"设置光标位置。1～4。
※可用"ENVI @名称.VAL=#位置:起始范围:终止范围"设置数值范围。0～255。
```

## Related Examples

- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\IPAD清空.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1,OnITEM1,OnITEM2
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
