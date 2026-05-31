# GETF

- Raw heading: `'GETF'`
- Category: `variables-strings-data`
- Source lines: `1335-1368` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `GETF`

## Help Text

```text
命令: 'GETF'
格式: GETF[#] [-err:错误码] [-g=列数[@间隔串]] <文件名称>,<位置长度>,<变量名称>
GETF -find 大文件名称,[大位置[#大长度[#子长度[#子偏移[#块大小[#块内偏移]]]]]],
[*[<次数>]]变量名称,目标文件|*目标变量名   //2进制查找 *则多个
功能: 以 BINARY 形式读取指定文件的数据，并将数据赋值给指定的变量名。   后缀#为读入2进制PE对象。
参数: ■-g=列数:在多少列之后的位置自动插入换行。-fd=[文件句柄|?句柄变量名：加速 -free=句柄：释放
■文件名称: 合法的文件名，支持环境变量解释；可以使物理磁盘如\\.\PhysicalDrive0，逻辑磁盘如
C:,分区设备如\Device\Harddisk0\Partition1;可以#[.]内部资源号[|目录]，.为原始数据。
特殊资源目录可以 #数字   -bin 或&开头则为PE变量
■位置长度: 数值，由要读取的起始位置和要读取的长度(字节)组成，之间用"#"分隔，如 1023#32；
可带TGMKS后缀。K=1024, S=512。长度为*这读到文件尾。
■变量名称: 字符串，用于保存读取结果的的变量名。
■-find: 2进制查找目标在大文件中的起始位置。大位置为开始，大长度为限制。子长度为目标长度限制
大位置/大长度/子长度/子偏移 空缺或<=0忽略；块大小默认512。"大位置%块大小"可作为块内偏移 。
GETF├──┼──────────────────────────────────────────────┨
示例: GETF %CurDir%\Memu.LST,0x400#0x10,FileData 或 GETF %CurDir%\Memu.LST,-1,FileLength
GETF -bin &Src,2#4%,Dst  或 GETF#  %CurDir%\Memu.LST,0x400#0x10,&DataBin
TEAM ENVI$# &DATA=33 33 | GETF -find A.ISO,0#1M#2##512,&POS,*&DATA //512字节对齐查找
TEAM ENVI$# &DATA=33 33 | GETF -find A.ISO,0#1M#2##1,&POS,*&DATA   //1字节对齐查找
备注: ※GETF命令读取文件的起始位置是相对于文件基址的，如要读取文件的第1个字节，则起始位置为 0x00；
※命令的结果以16进制数值表示，数值之间由空格分隔，省略起始位置或省略读取长度均取其默认值1；
※以 BINARY 方式修改文件的对应命令是 PUTF，建议不要用GETF命令和PUTF命令处理超大体积的文件；
※起始位置小于0或超过文件长度时，命令的结果为10进制表示的文件长度，出错结果默认0xFFFFFFFF；
※另外以字符串方式读取文件或修改文件命令为READ命令和WRIT命令。大量(7K)数据需要ＰＥ变量；
※数据格式: 数值之间用空格分隔，如 0x23 0xAD 0x1C 0x80。
※-find 块大小为对齐长度，默认为512。 如设为1，则按字节对齐查找所有内容。次数<0为反向
※资源可以写为："[文件名]""#资源名[|目录名]"   后面1对""可省。此时资源名可为非数字。
※支持UD文件：ud:UD文件名:UD内部文件名
※支持  \\?\Harddisk0Partition2\A.TXT    \\?\HarddiskVolume5\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\getmbr.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\PECMD2012读取整个文件.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\TESTMBR.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\插件TEST.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\文件数据加密.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=JiaMi,JieMi,WIN1,OnJiaMi
- `示例\时间转换.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=UTC2System,UTC2Local
- `示例\磁盘分区信息.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\繁体测试.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1
- `示例\获取文件位置.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys
