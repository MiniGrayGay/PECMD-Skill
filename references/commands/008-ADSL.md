# ADSL

- Raw heading: `'ADSL'`
- Category: `disk-device-network`
- Source lines: `273-299` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `ADSL`

## Help Text

```text
命令: 'ADSL'
格式: ADSL[] [帐号编码SSID],[宽带密码编码],[拨号次数|stop|start[+]|list[on]],[宽带连接名|*|返名]
ADSL-wlan [-start] SSID|&ProfileVar,密码,加密方式[,序号] //加密方式默认为WPA2PSK AES (1空格)
ADSL-wlan 序号,,[?][^|*|-]list|query[all]|scan,返回名   //query:序号 guiid State Desc
list:SSID SignalQuality Flags BssType NumBssid bConnectabl NotConnecReason bSecurityEned
DefaultAuthAlgorithm DefaultCipherAlgorithm  bMorePhyType NumberOfPhyType PhyTypes[]
网搜：WLAN_AVAILABLE_NETWORK      Flags&1:已连接
功能: 建立ADSL宽带连接，并按指定的用户帐号编码和用户密码编码进行宽带拨号连接。
参数: ■宽带帐号编码: 字符串，由 BASE 命令对"ADSL宽带帐号"计算出的BASE64变异编码。
■宽带密码编码: 字符串，由 BASE 命令对"ADSL宽带密码"计算出的BASE64变异编码。
■拨号重试次数: 数字，支持16进制数值，省略该参数时为默认值1。
■宽带连接名称: 字符串，位于"网上邻居" ==> "属性" 里的ADSL宽带连接名称。
ADSL: 示例 ADSL MhFTxYzM4AUbtR2cuM2btB==,XlmbUV2c0B==,,ADSL宽带连接 或 ADSL ,,,我的宽带连接
备注: ※"宽带帐号编码"和"宽带密码编码"必须由BASE命令产生，以确保用户宽带资料的安全。
※"拨号重试次数"表示拨号不成功时尝试的次数，设置为0或小于0时表示反复拨号至成功为止。
※"宽带连接名称"可以省略，当系统中已存在宽带连接时，ADSL命令将用系统存在的宽带连接进行拨号；
当系统中不存在有效的宽带连接时，ADSL命令会按参数建立指定的宽带连接，并按参数进行拨号；
当系统不存在有效宽带连接且ADSL命令又不指定宽带连接名称时，PECMD命令会建立一个默认的宽带连
接，并按参数进行拨号；宽带帐号编码或宽带密码编码省略时，ADSL只建立宽带连接但不拨号。
※该命令需系统PPPOE组件的支持；命令既可在配置文件中使用，也可在命令行中使用。
※例1将使用"ADSL宽带连接"按指定的参数拨号1次；例2只建立名为"我的宽带连接"的PPPOE拨号连接。
```

## Related Examples

- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
