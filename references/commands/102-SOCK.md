# SOCK

- Raw heading: `'SOCK'`
- Category: `process-dll-ipc`
- Source lines: `2918-2974` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SOCK`

## Help Text

```text
命令: 'SOCK'
格式: SOCK [*] 名称;[协议族][;协议类型][;协议号]    //可以用逗号，下同
SOCK --file [*] 名称;[we][-rwd];文件名  //打开一个自动释放的文件句柄,给API用,w可写,-重置共享
SOCK --shm [*] 名称;[w];共享名;长度[;源文件;偏移;初值;初填长度] //申请一块共享内存，w为可写
SOCK --event [*] 名称;共享名[;初始有信号(0);手动(0)]               //申请一事件量
SOCK --sem[aphore] [*] 名称;共享名[;初始信号数(1);最大手动信号数(1)] //申请一信号量
SOCK --mutex [*] 名称;共享名[;初始锁住(0)]                         //申请一互斥锁
SOCK --mailslot [*] 名称;共享名[;是服务端(自动);超时ms(无限)]      //邮槽  .read/write收发
SOCK --pipe [*] 名称;共享名[;超时ms;缓冲;连接]  //管道  .read/write收发 .connect连接
连接： 0x1:立即连接  0x2:客户端 0x4:服务端 0:自动（先者服务）
SOCK --gethostbyname[*|#]    IP名称;主机名字   //返回IP地址,*则空格间隔的多个地址,#为整数
SOCK --unknown  名称[,初始值] //自动释放的IUnknown指针
SOCK [--v] --BSTR[vt] 名称[,[*][初值][,复制串]] //自动释放的BSTR vt:variant *:TXT --v:串为名
(空名初始环境)
功能: 定义一个自动回收的网络连接对象。  --exist:检测(PIPE可能返回231）--only:不重复
参数: <按钮名称>前的 * 表示退出代码块或函数时自动回收。
■名称: 字符串，按钮名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■协议族: 一般为默认的 internetwork：AF_INET=2
■协议类型: 常用 有连接:SOCK_STREAM=1（默认） 无连接:SOCK_DGRAM=2
■协议号: 常用TCP:IPPROTO_TCP=6（默认） UDP:IPPROTO_UDP=17   IP:IPPROTO_IP=0
示例: SOCK s1  或   SOCK s2;;%&SOCK_DGRAM%;%&IPPROTO_UDP%
备注: ※"ENVI @名称.connect=[错误名];IP;端口号"，连接服务器。错误名返回错误码，0则无错。
※"ENVI @名称.write=[错误名];[长度名];[数据名];[发送字节数[@偏移]][;发送标志][;IP][;端口号]
"。长度名返回实际发送字节数。发送字节数默认为数据名含有的字节数。已经连接则一般不要
“IP 端口号”；且不用于SOCK_STREAM。
※"ENVI @名称.read=[错误名];[长度名];[数据名];[*][接收字节数[@偏移]][;发送标志][;IP名][;端口
号名]"。长度名返回实际接收字节数。接收字节数默认为数据名内存的字节数。*自动多次读取超长的
数据，以读取全部。“IP名 端口号名”：返回对方IP和端口；IP名前加#则返回地址对象和对象长度
※"ENVI @名称.close=[错误名]"，主动释放连接。错误名返回错误码，0则无错
※"ENVI @名称.sock=[错误名][;协议族][;协议类型][;协议号]"，重新生成一个SOCK。
※"ENVI @名称.shutdown=[错误名][;方式]"，友好通知关闭连接。默认(2)双向关闭。0:接收  1:发送
【.sock】【.close】含有该功能
※"ENVI @名称.bind=[错误名];IP;端口号"，服务器绑定监视IP及端口。
※"ENVI @名称.listen=[错误名][连接池大小]"，同时能缓冲的等待连接数，默认7。
※"ENVI @名称.accept=[错误名];[监视连接fd][;IP名][;端口号名]"，监视连接fd为listen的父连接号.
“IP名 端口号名”；返回对方IP和端口；IP名前加#,则返回地址对象和对象长度。
※"ENVI @名称.fd=fd名"，fd名返回连接的内部连接号，accept、select和WINDOWSAPI用。
※"ENVI @名称.mem=mem名"，mem名返回共享内存地址， 可用于 ENVI-mkfixdummy &&V=%mem名%:%len%
※"ENVI @名称.setsockopt=[错误名];[配置级别];配置项;配置数据名[;配置数据长度]"
配置级别默认为SOL_SOCKET(0xffff).配置数据长度默认为全部数据。
常用 TEAM ENVI#$ &&v=1| ENVI @sv.setsockopt=;;%&SO_REUSEADDR%,&v  //允许重新监视地址
※"ENVI @名称.ioctlsocket=[错误名];;配置项;配置数据名"
※"ENVI @名称.DeviceIoControl=[错误名];操作;地址|*变量名;入长;地址|*变量名;出长;返名[;lpov]
※"ENVI @名称.select=[错误名];微秒超时;[[读返回名:]读fd1:读fd2:...][;[写返回名:]写fd1:写fd2
:...][;[异常返回名:]异常fd1:异常fd2:..]。“.”表示自身。
读返回名起所有参数省略为等待自己有数据可读。微秒超时默认-1,为一直等待；0为检测并立即返回
※"ENVI @名称.getname=[错误名];[0/1];[IP名][;端口号名]".返回本方(0默认)/对方(1)IP和端口.同上
※"ENVI @名称.wait=[错误名][;毫秒数][;[[*]句柄2:句柄3...]]"  //等待信号量,默认一直等 *全等
"ENVI @@wait=(类型)共享名;[错误名][;毫秒数][;[[*]句柄2:句柄3...]]"
※"ENVI @名称.setevent=[错误名][;1][;原来值名]"   //发信号量。 0则完全清除event
"ENVI @@setevent=(类型)共享名;[错误名][;1][;原来值名]"    类型:event/mutex/sem[aphore]
```

## Related Examples

- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\信号量演示.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1
- `示例\共享内存.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=TESTSHM
- `示例\多信号等待.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,MF,SF
- `示例\特殊捕捉.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
- `示例\调用进程传回数据-共享内存.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
