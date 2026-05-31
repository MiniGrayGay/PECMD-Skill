# HIVE

- Raw heading: `'HIVE'`
- Category: `files-registry-shortcuts`
- Source lines: `1437-1451` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HIVE`

## Help Text

```text
命令: 'HIVE'
格式: HIVE [-u] [-super[_r]] [-quick] [*] 子项名,[文件名]
格式: HIVE -f [-r]  文件名,[用户名]     //获得权限 -r:文件树
功能: 加载或卸载注册表配置文件，相当于 REG.EXE 的 LOAD 命令和 UNLOAD 命令的功能。
参数: ■-super_r 强制设置子孙项权限。 -quick不添加权限(默认)。 -u加载到HKEY_UESRS
■子项名  指定加载或卸载注册表配置文件时在 HKEY_LOCAL_MACHINE 下的子项名称。*为导出到文件。
■文件名  被加载的注册表配置文件名，省略该参数时为卸载指定名称的子项。
示例: HIVE PE,F:\BOOT\PE 或 HIVE PE 或 HIVE PE,%CurDrv%\BOOT\PE
备注: ※HIVE命令加载注册表配置单元后，PECMD将设置Everyone获得完全控制权限，以便用户读取修改。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\禁用金山独霸服务.系统根目录下.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FIX
