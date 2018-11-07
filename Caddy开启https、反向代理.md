
# [caddy](https://github.com/mholt/caddy)开启https、反向代理
[参考教程一](https://doub.io/jzzy-2/)

[参考教程二](https://my.oschina.net/diamondfsd/blog/897301)

[caddy官方文档](https://caddyserver.com/docs)

### caddy安装与卸载

- 一键安装caddy脚本
``` bash
wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/caddy_install.sh && chmod +x caddy_install.sh && bash caddy_install.sh install http.filemanager
```
- 一键卸载caddy脚本
``` bash
wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/caddy_install.sh && chmod +x caddy_install.sh && bash caddy_install.sh uninstall
```
### caddy配置本项目反向代理https
**注意: 以下对caddy的操作为覆盖性写入动作，如已经有其他caddy项目，请先备份该配置文件**

示例条件：

> - 域名（请一定要成功解析到你的服务器）为 mydomain.fun, 
> - 邮箱为 mydomain@gmail.com
> - 运行brook-web的主机ip为 123.123.123.123
> - 运行brook-web的端口为 5000

- 默认使用80 端口，443为https端口，即 可通过 http://mydomain.fun 或 https://mydomain.fun 访问
``` bash
echo "mydomain.fun {
 gzip
 tls mydomain@gmail.com
 proxy / http://123.123.123.123:5000
}" > /usr/local/caddy/Caddyfile
```
- 假如使用自定义的https，端口为 5001 ，只能通过 https://mydomain.fun:5001 访问 （不会重定向http到https）
``` bash
echo "mydomain.fun:5001 {
 gzip
 tls mydomain@gmail.com
 proxy / http://123.123.123.123:5000
}" > /usr/local/caddy/Caddyfile
```
**请将以上示例条件，根据你的实际情况进行替换**
### 操作caddy服务
**开启caddy服务**
``` bash
service caddy start
```
**关闭caddy服务**
``` bash
service caddy stop
```
**重启caddy服务**
``` bash
service caddy restart
```
**查看caddy服务状态**
``` bash
service caddy start
```
**查看caddy日志**
``` bash
tail -f /tmp/caddy.log
```
