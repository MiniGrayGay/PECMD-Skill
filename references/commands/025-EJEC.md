# EJEC

- Raw heading: `'EJEC'`
- Category: `disk-device-network`
- Source lines: `764-779` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `EJEC`

## Help Text

```text
命令: 'EJEC'
格式: EJEC [C-|U-|X:|磁盘号],[操作标识]
功能: 弹出或关闭指定的CDROM驱动器托盘；移除指定的USB驱动器。
参数: ■参数"C-" 将操作所有可能的CDROM光驱的托盘；
■参数"U-" 将移除所有可能的USB磁盘；
■参数"X:" 将操作指定盘符的CDROM光驱或USB磁盘；
■操作标识 指定弹出或关闭CDROM驱动器托盘，省略默认0，为弹出，1为关闭，R为移除USB光驱。
示例: EJEC C- 或 EJEC U- 或 EJEC H: 或 EJEC H:,1 或 EJEC C-,1
备注: ※本命令为系统托盘没有U盘管理图标的精简PE使用；对于有U盘管理图标的PE，建议使用系统托盘图标。
※本命令不要在配置文件中使用；INIT命令带"I"参数会将本命令的功能安装到托盘图标的菜单中。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
