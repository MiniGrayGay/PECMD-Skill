# PCIP

- Raw heading: `'PCIP'`
- Category: `disk-device-network`
- Source lines: `2400-2436` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `PCIP`

## Help Text

```text
命令: 'PCIP'
格式: PCIP [IP地址],[子网掩码],[默认网关],[DNS地址],[网卡序号|网卡名称][,网卡状态]      //固定IP
PCIP -,[-],[-],[DNS地址],[网卡序号|网卡名称][,网卡状态]                           //动态IP
PCIP ?[*][IP名],[子网名],[网关名],[DNS名],[网卡序号][?][名称变量名]
[,MAC名][,连接名][,DHCP名][,bDHCP名][,状态名][,媒体名][,描述名][,类型]  //查询  *:实际值
功能: 设置计算机IP地址。格式1为固定IP(全部参数不可省)。 格式2为动态(可以指定DNS)。
※PICP后需紧接参数: *safe为较保守版本; *qk为较NT5.x正常系统快速版本;*qkos为稍快版本(默认)。
3种版本需要配套使用。 *fresh强制刷新(默认)，*nfresh不刷新。*sfsw为NT5.x DHCP到固定IP切换可
靠可能慢。*all 所有网卡，否则以太网和无线网。*cah: &缓冲变量名
参数: ■IP 地址 : IP形式字符串表示网络的IP地址，省略表示不修改IP地址，"-"号表示自动获取IP地址；
■子网掩码: IP形式字符串表示子网掩码，省略为不修改子网掩码，IP为"-"时表示自动获取子网掩码；
支持多IP多掩码。中间";"或":"或"&"分隔。多IP需要和多掩码对应，见示例。
■默认网关: IP形式字符串表示网关地址，省略为不修改网关地址，IP为"-"时表示自动获取网关地址；
■DNS 地址: IP形式字符串，表示DNS地址，首选DNS与备用DNS间用";"或"&"或":"连接，省略表示不修改
PCIP: DNS地址， "-"号表示自动获取DNS服务器地址； ','需变量方式。
IP、子网掩码、默认网关、DNS，如果为0.0.0.0则为清0。第一次设定时用。
■网卡序号: 数字，可省略，默认为0表示第一网卡，1表示第二网卡，2表示第三网卡，依次类推；
■网卡名称: 形如{D8D9826A-332E-4858-9306-374EC20A9F05}
HKLM\SYSTEM\CurrentControlSet\Control\Network\
{4D36E972-E325-11CE-BFC1-08002BE10318},下可查。
也可为网卡描述如Intel 8255x-based PCI Ethernet Adapter (10/100)
也可为MAC地址，如00-00-3D-46-34-D7或00:00:3D:46:34:D7
也可为“=连接名称”，如=本地连接
■网卡状态: 数字，用于操作网卡的启用或禁用状态，0:禁用 1:启用 fresh:刷新，省略则不改变。
示例: PCIP 192.168.1.2,255.255.255.0,192.168.1.1,192.168.1.1 或 PCIP -,-,-,-,,
PCIP ,,,192.168.1.1;10.2.22.1,,1 或 PCIP ,,,,,1 //启用网卡 或 PCIP ,,,,,0 //禁用网卡
PCIP ? IP,MASK,GW,DNS,0?NAME,MAC,LINK   //多IP多DNS空格间隔 或 PCIP *fresh //刷新
PCIP 192.168.1.2;192.168.2.2,255.255.255.0;255.255.255.0,192.168.1.1,192.168.1.1     //多IP
PCIP 192.168.1.2,255.255.255.0,0.0.0.0,0.0.0.0     //不设GW、DNS也要设0.0.0.0
备注: ※如果没有安装网卡驱动或已禁用网卡或系统不支持网络功能，执行该命令可能没有效果；
※该命令的参数较多，通常应用的是示例1(设置第一网卡的IP不操作启用)或示例2(自动获得IP和DNS)。
```

## Related Examples

- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\列出所有网卡.WCS` - themes=flow-functions,variables-strings,device-network-ipc,files-registry-shortcuts
