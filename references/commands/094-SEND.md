# SEND

- Raw heading: `'SEND'`
- Category: `process-dll-ipc`
- Source lines: `2744-2765` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SEND`

## Help Text

```text
命令: 'SEND'
格式: SEND [-gui [-m] [-nfocus] [-right|-left|-top]] [--ext] [--s] <按键代码1[_|^]>[;按键代码2]...
SEND -m  flag;dx;dy[;dat;[extdat]]                                 //模拟鼠标事件
功能: 模拟按键/鼠标。 --ext:扩展键   --s:安静      //支持 ,;:/  ' '
SEND: 参数 ■虚拟按键代码，如VK_NUMLOCK，详情可参后面虚拟键列表及相关编程资料。如果按键代码以"_"结束，
则仅模拟按键按下；"^"则仅模拟按键弹起；否则模拟按下并弹起。
■按键: 简单按键("A"～"Z"或"0"～"9")可用字母表示；其它按键要用前导符"#"连虚拟按键代码表示，
如果按键代码以"_"结束，则仅模拟按键按下；"^"则仅模拟按键弹起；否则模拟按下并弹起。
支持0x开头或长度>=2的没有#前导的编码。    支持VK_的名字串
■flag: 0x8000:为绝对坐标而不是相对坐标。1:移动 2/4:左键按下/抬起 8/0x10:右键按下/抬起 0x20/
0x40:中键按下/抬起  0x80/0x100:X键按下/抬起  0x800:滚轮滚动 0x4000:映射到整个虚拟桌面
0x100000:触摸屏
dx/dy:绝对或相对坐标  dat:一般为0，"滚轮滚动"且被点击则为120  extdat目前按只能为0
示例: SEND #0x12_,#0x09_,#0x09^,#0x12^   或 SEND   VK_NUMLOCK
示例: SEND 0x12_,0x09_,0x09^,0x12^         //旧格式
备注: 上面的示例模拟 Alt+Tab。按键代码支持 16 进制和十进制。
```

## Related Examples

- `示例\0体积截图.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\IPAD清空.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1,OnITEM1,OnITEM2
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\richeditmenu.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,MyMenu,OnCOPY,OnPAS
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\悄悄操作鼠标.wcs` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,Demo,戳
- `示例\软键盘\软键盘.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘.旧.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoIt,ReleaseFocus
- `示例\软键盘\软键盘V2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘v3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,UpdateCase,PinPong
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\鼠标模拟.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
