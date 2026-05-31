# TEMP

- Raw heading: `'TEMP'`
- Category: `startup-session`
- Source lines: `3169-3184` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TEMP`

## Help Text

```text
命令: 'TEMP'
格式: TEMP [[@]Delete|[$]Setting]  [初始目录][,变量名]
TEMP @[$]Setting   新临时目录,[变量名]         //静默设置
TEMP [*del] [*tmpl:[前部]*[尾部]] *tmpdir [,]变量名  //生成唯一的临时目录，*del退出时自删除
TEMP [*del] [*tmpl:...]*tmpfile  [,]变量名[,目录变量名] //生成唯一的临时文件
功能: 清理用户临时文件夹或重新设用户置临时文件夹的位置。$则也设置系统变量          尾部不能含目录
TEMP: 参数 ■Delete表示清理临时目录，前导@表示不经用户确认直接清理；Setting表示重新设置临时目录的位置。
■变量名 返回旧的或新设的临时目录。
示例: TEMP Delete   或 TEMP *del *tmpl:d:\A\B\CC*.txt *tmpfile  ,&&FName,&&Dir
备注: ※不要在配置文件使用本命令，必须启动到桌面使用；本命令是从注册表读取临时目录位置。
```

## Related Examples

- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
