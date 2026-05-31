# BASE

- Raw heading: `'BASE'`
- Category: `variables-strings-data`
- Source lines: `300-317` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `BASE`

## Help Text

```text
命令: 'BASE'
格式: BASE       <字符串>[,变量名]
BASE* [-u] <字符串>[,变量名]
功能: ADSL命令的辅助命令，计算字符串BASE64变异编码，用于加密用户ADSL宽带的密码等数据。
参数: ■字符串: 要计算BASE64变异编码的字符串，支持中英文混合字符串，区分大小写。
■变量名: 用于保存计算结果的变量名。
BASE├──┼──────────────────────────────────────────────┨
示例: BASE mdyblog@163.com,AdslUserName 或 BASE PassWord,AdslPassWord
备注: ※用BASE命令计算字符串BASE64变异编码时，字符串的字符数限定在256以内(不能含","字符)。
※给出变量名，BASE命令计算结果保存到指定的变量中，示例2可通过环境变量%AdslPassWord%来引用。
※省略变量名，BASE命令的计算结果以消息窗口的形式显示，同时也将结果保存到粘帖板中。
※BASE命令采用BASE64变异算法，计算结果与常规算法不同以确保用户数据安全，也不提供解码命令。
※BASE* 是常规算法，提供解码命令。
```

## Related Examples

- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\DiskOnline磁盘联机.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=IsOnLine
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MemoryCopy测试.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\WM_消息.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\拖动控件.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnMOUSEBegin,OnMOUSEMOVE
- `示例\时间转换.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=UTC2System,UTC2Local
- `示例\监视多个变化.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnTMPDir,OnFileimg
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
