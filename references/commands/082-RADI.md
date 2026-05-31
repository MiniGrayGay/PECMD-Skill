# RADI

- Raw heading: `'RADI'`
- Category: `gui-controls`
- Source lines: `2496-2518` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `RADI`

## Help Text

```text
命令: 'RADI'
格式: RADI [-right -center -scale[:[H大小][[<sW;sH>]:图片]]] [*]  名称,形状[,标题,事件,状态,组ID]
功能: 在_SUB定义的窗口内建立一个单选框控件。
参数: <单选框名称>前的 * 表示退出代码块或函数时自动回收。
■单选框名称: 字符串，单选框的名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■单选框形状: 单选框位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■单选框标题: 单选框上的文字，用于描述单选框的功能或说明。
■单选框事件: 点击该复选框时执行的命令，必须是 PECMD 支持的有效命令。
■单选框状态: 数字，1或-1为钩选状态，0，2或-2为没有钩选，小于0为灰色不可用状态，±16不可见。
■单选框组ID: 数字，默认为0，可以将多个单选框分组，组内的单选框可以多选一，组间互不影响。
示例: RADI RadioButton1,L32T314W100H20,卸载WimShExt.DLL,ENVI @Group1=%RadioButton1%,1,1
备注: ※RADI命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※要设置单选框标题，可使用 "ENVI @单选框名称=单选框标题" 来设置，参照 ENVI 命令的说明。
※可用"ENVI @单选框名称.Check=数值"来设置单选框钩选状态，0：不选，1：选，2：乒乓选。
※可用"ENVI @单选框名称.Enable=数值"来设置单选框可用状态，数值0为禁用状态；非0为可用状态。
※可用"ENVI @单选框名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @控件名称.*del="来删除。  -scale:内部也缩放
```

## Related Examples

- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RADI_CHEK_TRANS_6法.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinTest
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\没有键盘焦点.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnT1
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\设定背景色.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
