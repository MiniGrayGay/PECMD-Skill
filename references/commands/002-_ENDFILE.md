# _ENDFILE

- Raw heading: `'_ENDFILE'`
- Category: `flow-functions`
- Source lines: `97-105` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `_ENDFILE`

## Help Text

```text
命令: '_ENDFILE'
_  F: 格式 _ENDFILE[-IMPORT]
E  I├──┼──────────────────────────────────────────────┨
N  L: 功能 脚本的结尾。
D  E├──┼──────────────────────────────────────────────┨
备注: ※之后可以放点别的东西。代码级。后面根本不调入。
※_ENDFILE-IMPORT只对IMPORT的文件有效,【FIND $1 = %&&__MAIN__%,】也有这个作用。后面丢弃。
```

## Related Examples

- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\测试BROW.wcs` - themes=gui-controls,flow-functions,process-dll,files-registry-shortcuts; subs=WIN5,OnButton1,OnButton2,OnButton3
