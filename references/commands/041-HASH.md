# HASH

- Raw heading: `'HASH'`
- Category: `variables-strings-data`
- Source lines: `1387-1407` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HASH`

## Help Text

```text
命令: 'HASH'
格式: HASH [文件名称|$字符串内容|*PE变量名],[变量名称],[校验类型]
功能: 计算文件或字符串CRC32、MD5、SHA1 或 SHA256 校验码。
参数: ■文件名称: 要计算Hash校验码的文件全名，含路径，支持环境变量解释；
■字符串内容: 字符串，可含中文，区分大小写。"文件名称"和"字符内容"两个参数只取其一；
■前导符$ : 字符串标志；文件名称/字符内容有","时后面的2个","不能省. 字符串按ASCII编码
■变量名称: 用于保存计算结果的变量名，用字符串表示；
■PE变量名: 直接计算其Hash，不用生成一个临时文件，PE变量名有&则*可省；
■校验类型: 字符串 "CRC32" 或 "MD5" 或 "SHA1" 或 "SHA256" ，默认"MD5"。
示例: HASH %SystemRoot%\System32\UserInit.EXE,md5UserInit或HASH $mdyblog.blog.163.com,hPSW,SHA1
备注: ※用HASH命令计算字符串HASH校验码时。大小不限。
※读取文件出错时MD5、SHA1和CRC32均为空值；空字符串的CRC32为"00000000"，MD5
为"d41d8cd98f00b204e9800998ecf8427e"，SHA1为"da39a3ee5e6b4b0d3255bfef95601890afd80709"。
※给出变量名，HASH命令计算结果保存到指定的变量中，示例2可通过环境变量%PSWh%来引用。
※省略变量名，HASH命令的计算结果以消息窗口的形式显示，同时也将结果保存到粘帖板中。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
