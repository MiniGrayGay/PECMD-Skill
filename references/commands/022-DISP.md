# DISP

- Raw heading: `'DISP'`
- Category: `disk-device-network`
- Source lines: `684-700` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DISP`

## Help Text

```text
命令: 'DISP'
格式: DISP [-confirm] [-delay] [=显示器号] [@位置矩阵] [S多显方式] [P] [W水平分辨 H垂直分辨]
[B颜色深] [F刷新率] [T等待ms]  [O方向]
DISP <?|?*>  [=显示器号] 变量名       //查询当前或全部可能配置，多行，行内TAB分隔
功能: 设置显示参数。 *delay则只写注册表。多显方式：0x81=1显示 0x82=复制 0x84=扩展 0x88=2显示
DISP: 参数 ■分别指定屏幕参数，如果所有参数都省略则自动设置。显示器号从0开始。P设为主显示器。
位置矩阵:X0:Y0:X1:Y1:X2:Y2:X3:Y3... 各显示器的起点位置坐标  -<r|n>sort:排序 -size:只有大小
-reset  -delay -bright[?]:亮度值/变量  -ori:查询方向  -guis:图形
示例: DISP =1 S0x84 P W1024 H768 B32 F70 T5  或 DISP  ? &CUR DISP ?* =0 &ALL 或 DISP =1 S0x84 P
备注: 前三组参数可单独使用，如要设置刷新率为75，使用 DISP f75 即可。 %&YesNo%=Yes:设置 NO:恢复
TIMEOUT:超时恢复
```

## Related Examples

- `示例\MENU_测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=MyMenu1
- `示例\popmenu_测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMenu1
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\弹出式菜单.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoMenu,MyMenu1
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
