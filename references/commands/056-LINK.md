# LINK

- Raw heading: `'LINK'`
- Category: `files-registry-shortcuts`
- Source lines: `1730-1754` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LINK`

## Help Text

```text
命令: 'LINK'
格式: LINK[替代分隔符] [--force] [--f] [-][_|^|!]<快捷方式路径><,目标路径>[,运行参数][,图标路径#图
标索引][,备注][,起始位置][,快捷键]
LINK[替代分隔符] [--force] [--f] [-][_|^|!]<快捷方式路径><,目标路径>[,运行参数][,图标路径][,
图标索引][,备注][,起始位置][,快捷键] <==旧格式
LINK[替代分隔符] ? [--f] 快捷方式路径,[目标路径名][,运行参数名][,图标路径名[#[图标索引名]]][
,备注名][,起始位置名][,快捷键名][,显示标志名]    //查询
功能: 创建快捷方式。  ^#~+-替代分隔符
参数: ■快捷方式路径: 指定要生成的快捷方式的路径，不需要".LNK"扩展名。 --f则不自动加".LNK"。
■目标路径:     指定快捷方式的目标文件或目录。如果目标不存在，将不会创建快捷方式。如果在命令
LINK: 文件中使用此命令，目标路径可以使用相对路径(相对于配置文件所在路径)。
■运行参数:     目标程序运行参数。
■图标路径:     快捷方式图标的路径。
■图标索引:     快捷方式图标在文件资源中序号，0为第1个图标，不填则默认。
■快捷键:       快捷键，此时图标索引前的“#”或“,”不可省。
示例: LINK !%Desktop%\宽带连接,RASPPPOE.CMD,,RASDIAL.DLL#19
LINK ? %DeskTop%\宽带连接,&FN,&ARG,&FICON#&IICON,&COMMENT,&START,&KEY,&fSHOW
备注: ☆“_”前导表示以最小化方式启动程序，前导“!”表示以隐藏方式启动程序，可用于执行批处理文件时
最小化/隐藏命令窗口。前导“^”表示以最大化方式启动程序。“*”为强制。“,”可变量传入
```

## Related Examples

- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\列出所有网卡.WCS` - themes=flow-functions,variables-strings,device-network-ipc,files-registry-shortcuts
