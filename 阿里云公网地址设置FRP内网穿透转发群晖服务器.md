首先说说这东西干啥用？内网穿透，顾名思义就是在任何有网的地方可以访问本地的主机地址。

1）你的有一个公网主机，可以买阿里云，腾讯或者觉得便宜的，因为做frp占用的资源很小。
2）下载最新的frp客户端：https://github.com/fatedier/frp。一般下载amd64位版本。（或稍后云服务器直接下载）
frp_0.25.3_linux_amd64.tar.gz
3）云服务器防火墙设置开放你要开放的端口。
4）ssh登录云端服务器（如果不会，我无能为力）
5）下载（或上传刚才下载的）frp文件并解压。
```
$ cd /home
$ mkdir frp
$ cd frp
$ wget https://github.com/fatedier/frp/ ... _linux_amd64.tar.gz
$ tar zxvf frp_0.25.3_linux_amd64.tar.gz
$ cd ../frp_0.25.3_linux_amd64
$ mv * ./
$ cd ..
```
6）配置frps.ini
```
[common]
# 状态监听
bind_addr = 0.0.0.0
bind_port = 7000
# 设置frp验证密码（必须和客户端一直）
token = password

# 监听的http端口：一般填80,（为什么填5000下面会说到）
vhost_http_port = 5000
vhost_https_port = 443

# 输入你的域名（不是必须的）
subdomain_host = domain.com 
# 日志输出（最好配置下）
log_file = ./frps.log
# 面板（可以不设置）
dashboard_addr = 0.0.0.0
dashboard_port = 7500
dashboard_user = jumbycc
dashboard_pwd = jumbycc


# 可以不设置（必须和客户端一直）
tcp_mux = true
```
7）执行 
```
$ ./frps -c ./frps.ini 
//如需服务器后台执行，使用下面的命令（一般选择后台执行）：
$ nohup ./frps -c ./frps.ini 
```
下面开始配置K3客户端

首先是全局设置，这里输入你的服务器地址（就你买的那个），端口填7000
http穿透服务端口填80，（如果想要外网群晖APP访问本地群晖就设置成：5000，类似moments等软件会访问5000端口）
token填写和服务器一致的password

添加一个解析：
域名类型选自定义域名：
自定义域名内容里面填写你购买的服务器IP地址。
内网主机选你要访问的那台主机地址。
端口填要访问的那台主机的端口。
如果做群晖转发就是选群晖机器内网IP，端口填5000

所有填写内容记得保存。

然后，输入http://ip:5000
或者在群晖APP中直接输入ip地址就可以访问相应的群晖服务啦。

