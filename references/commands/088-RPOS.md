# RPOS

- Raw heading: `'RPOS'`
- Category: `gui-controls`
- Source lines: `2646-2663` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `RPOS`

## Help Text

```text
命令: 'RPOS'
格式: RPOS[*] [*] [-case] [[* [*]][~]变量名][,[~]行名]=<字符>,<数值>,字符串   //前缀*返回多个位置
功能: 返回指定"字符"在"字符串"右边起出现的位置。*则后面[字符]是变量名 ~则从右计算位置
参数: ■变量名: 用于保存命令结果的变量名； -case为大小写匹配。
■字符串: 被检测的字符串；可以任意字符，空格
■字  符: 被检测的字符，不区分大小写；可以任意字符，空格。有多个字符作子串模式。为,须紧贴=
■数  值: 指定被检测的字符出现的次数。
■RPOS* : 表示查找的是子串。即“=”和“,”间的部分；可以是任意字符与空格。
示例: RPOS iPos=a,2,123A56|1234A6|abcdef 或 RPOS iPos=a,3,123A56|1234A6|abcdef
备注: ※当"数值"小于1时返回最左边被检测字符的位置，如上例的结果是4；返回结果为0时表示没有找到。
※该命令按 Unicode 字符串处理，示例1的返值为12，示例2的返值为4。子串不可含“,”；可作为字符
※子串第2字符起不能为“,”；但第1字符和字符方式可以。可变量传入。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
