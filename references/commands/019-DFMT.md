# DFMT

- Raw heading: `'DFMT'`
- Category: `disk-device-network`
- Source lines: `601-620` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DFMT`

## Help Text

```text
命令: 'DFMT'
格式: DFMT <盘符或卷>,<磁盘格式>[,磁盘卷标][,快格磁盘][,单元大小][,压缩]
DFMT* FORMAT程序参数
功能: 调用FORMAT.COM 格式化磁盘
参数: ■盘符字母: 指定将被格式化的磁盘卷；
■磁盘格式: 支持 FAT、FAT32、NTFS、exFAT等，设置时将按参数格式化，省略时不对磁盘作格式化；
■磁盘卷标: 格式化磁盘时设置的卷标；
■快格磁盘: 数值，非0表示快速格式化，0表示默认格式化，省略时该参数时表示快速格式化；
■单元大小: 数值，省略或设置为0表示默认，非0值为512*(2^n)，即512、1024、2048、...、65536。
■压缩:     数值，省略或设置为0表示不压缩，1表示压缩。只是用于NTFS。
示例: DFMT R:,NTFS,RamDisk,1 或  DFMT \\?\Volume{00ae8ebe-4bd2-11ed-845d-206a8a65dfb8},FAT32
备注: ※该命令提供支持格式化硬盘、虚拟硬盘的功能，不支持格式化软盘；
※单元大小建议采用默认值0或省略设置单元大小；
※该命令采用静默方式执行，不提供任何显示信息，操作时要格外小心。格式为完整格式。
```

## Related Examples

- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
