# GROU

- Raw heading: `'GROU'`
- Category: `gui-controls`
- Source lines: `1369-1386` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `GROU`

## Help Text

```text
命令: 'GROU'
格式: GROU [-right] [-center] [*] <名称>,<形状>,[标题],[状态][,前景色#背景色][,字体]
功能: 在_SUB定义的窗口内建立组合面板，用于说明组合面板内控件的功能和作用。
参数: <组合面板名称>前的 * 表示退出代码块或函数时自动回收。
■组合面板名称: 字串，组合面板名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■组合面板形状: 组合面板的位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■组合面板标题: 字串，用以描述组合面板的作用或功能。
■组合面板状态: ±16不可见。  字体见EDIT
示例: GROU Group1,L8T4W336H400,注册WimShExt.DLL
※该命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
备注: ※要设置组合面板标题，可以使用"ENVI @组合面板名称=组合面板标题"来设置 ，参照ENVI命令的说明。
※可用"ENVI @组合面板名称.Visible=数值"来设置编辑框的可见状态；0为不可见，非0为可见。
```

## Related Examples

- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABS_标签切换2.txt` - themes=gui-controls,tables-lists
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\分区演示.说明框2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\文字不透明窗口透明.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\背景进度条-PBAR光滑.wcs` - themes=gui-controls,flow-functions,variables-strings,visual-media; subs=WIN1
