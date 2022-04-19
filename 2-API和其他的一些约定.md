# 调用命令时的一些约定

## 基本命令格式

`<host:port> <cmd_code> {params}`

`host:port`: `string`: 内核所在主机的IP地址以及内核对应开放的端口。主机可以是本机(127.0.0.1)，可以是局域网地址，也可以是公网地址。

`cmd_code`: `int` : 命令代码。用于表示本条命令的目的。命令代码分为2部分{ x | y }。x表示类型码，y表示对用命令id。

`params`: `string` : 不定参数。根据对应的命令需要给定参数。

## 扫描模块API

- 单IP扫描
  
  `host:port 1001 {192.168.31.10}`
  
  扫描主机`192.168.31.10`，返回主机开放端口信息。
  
  返回json字符串。

- IP列表扫描
  
  `host:port 1002 {192.168.31.10 192.168.31.11 ...}`
  
  扫描主机输入的多个IP，返回主机开放端口信息。
  
  返回json字符串。
  
  > {
  > 
  >     {ip:port},
  > 
  >     {ip:port},
  > 
  >     ...
  > 
  > }

- 单域名扫描
  
  `host:port 1003 {baidu.com}`
  
  返回真实IP及其对应的端口开放情况。

- 单域名加端口扫描
  
  `host:port 1004 {baidu.com:443}`

- 域名列表扫描
  
  `host:port 1005 {baidu.com google.com}`

- 域名列表加端口扫描
  
  `host:port 1006 {baidu.com:443 google.com:80}`

- 域名混合扫描
  
  `host:port 1007 {baidu.com google.com:80}`
  
  这种模式下，参数必须全为域名，但是域名的个数可以不定，可以是单个，可以是多个。端口也是可选的，每个域名可以加端口，也不可以不加端口。

- 混合扫描
  
  `host:port 1008 {192.168.12.13 baidu.com google.com:80}`
  
  在这个模式下，参数全部混合。