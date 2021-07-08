# Nginx 教程
## nginx 反向代理
> 正向代理：由于我们不能直接访问谷歌，那么我们可以借助VPN来实现，这就是一个简单的正向代理的例子

## Nginx Centos 实践

### 安装依赖
```shell
# 查看插件是否安装 
rpm -qa | grep gcc
```
1. GCC 安装
> gcc 是 linux 下的编译器
```shell
# 查看gcc 版本
gcc -v

# 安装gcc
yum -y install gcc
```

2. pcre、pcre-devel 安装
> pcre 是一个 perl 库，包含 perl 兼容的正则表达式库，nginx 的 http 模块使用 pcre 来接续正则表达式，所以需要安装 pcre 库
```shell
# 安装命令
yum install -y pcre pcre-devel
```

3. zlib 安装
> zlib 库提供了很多压缩和解压缩方式 nginx 使用 zlib 对 http 包进行 gzip，所以需要安装
```shell
# 安装命令
yum install -y zlib zlib-devel
```

4. openssl 安装
> openssl 是 web 安全通信的基石，没有 openssl 可以说我们的信息都是在裸奔
```shell
# 安装命令
yum install -y openssl openssl-devel
```
5. wget 安装
> wget 是 linux 中的一个下载工具
```shell
# 安装命令
yum install -y wget
```

### 安装 nginx

1. 下载 nginx 安装包
```shell
wget http://nginx.org/download/nginx-1.9.9.tar.gz
```

2. 解压并安装
```shell
# 解压nginx源码
tar -zxvf nginx-1.9.9.tar.gz

# 编译源码并安装
​```shell
./config
make
make install
```
3. 安装完成
切换 /var/local/nginx 安装目录



### nginx 目录结构
1. `./conf` 配置文件
2. `./html` 网页文件
3. `./logs` 日志文件
4. `./sbin` 主要二进制文件

### 启动 `nginx`
```shell
cd /usr/local/nginx/sbin
# 启动 nginx
./nginx
# 查看nginx 是否启动
ps -ef | grep nginx
```
如果没有出现错误提示，则启动成功了，
如果有错误提示，则根据错误提示解决，
常见的是端口 80 被占用

## nginx docker 安装
1. 拉取 nginx 镜像
```shell
# 查询nginx镜像
docker search nginx
# 拉取官方nginx镜像
docker pull nginx
```

2. 根据镜像创建容器
```shell
# 创建容器
# -d 容器后台运行
# --name 给容器起个名字
# -p 将宿主机的80端口映射到容器内的80端口
docker run -d --name nginx -p 80:80 nginx
```

3. nginx 容器启动
```shell
# 启动
docker start nginx
# 重启 
docker restart nginx 
# 停止
docker stop nginx
```

4. 进入容器
```shell
# 进入容器
# -i 即使没有附加也保持STDIN 打开
# -t 分配一个伪终端
# --user 以root用户进入容器
# /bin/bash 容器内的交互模式
docker exec -it --user root nginx /sbin/bash
```
5. 文件地址
> 配置文件地址:/etc/nginx/nginx.conf
> 二进制文件地址: /usr/sbin/nginx

## nginx 命令参数
> kill -USR2 （进程号）  
> 优雅停止：当进程彻底结束后关闭  
> 立即停止：立刻切断当前进程  s
```shell
nginx -t  # 测试配置是否正确
nginx -s reload  # 加载新的配置文件
nginx -s stop  # 立即停止
nginx -s quit  # 优雅的停止
nginx -s reopen  # 重新打开日志
neing -v # 显示nginx版本号
nginx -V # 显示nginx版本，编译器版本和配置参数
```

## nginx 配置文件

> 配置文件位置： /usr/loca/nginx/conf  

###  nginx 核心配置

```shell
# main段配置信息
user  nginx;                        # 运行用户，默认即是nginx，可以不进行设置
worker_processes  auto;             # Nginx 进程数，一般设置为和 CPU 核数一样
error_log  /var/log/nginx/error.log warn;   # Nginx 的错误日志存放目录
pid        /var/run/nginx.pid;      # Nginx 服务启动时的 pid 存放位置
# events段配置信息
events {
    use epoll;     # 使用epoll的I/O模型(如果你不知道Nginx该使用哪种轮询方法，会自动选择一个最适合你操作系统的)
    worker_connections 1024;   # 每个进程允许最大并发数
}
```



#### nginx 虚拟主机
> 基于域名的虚拟主机
```shell
#
http {
	sendfile on 				# 高效传输文件的模式， 一定要开启
	keepalive_timeout 65 		# 客户服务端请求超时时间
	log_format main xxx 		# 定义日志格式 代号为main
	access_log /usr/local/access.log main # 日志保存地址 格式代码main
	
	include /etc/nginx/cofnig.d/*.conf;  # 加载子配置项
	
	server {
		listen: 80 						# 监听端口
		server_name: localhost 			# 地址

		location / {  					# 访问首页路径
			root /xxx/xxx/index.html 	# 默认目录
			index index.html index.htm 	# 默认文件
		}

		error_page 500 504 /50x.html 	# 当出现以上作物状态码时从新定义到50x.html
		location = /50x.html {			# 当访问50x.html时
			root /xxx/xxx/html 			# 50x.html 所在位置
		}
	}
}
```

## 路由匹配规则

#### localhost 匹配规则
nginx 中 localhost 对 url 匹配：  
> 语法：localhost [=|~|~*|^~] /uri/ {...} 

当匹配中中符合条件的 localhost，则执行内指令，如果使用正则表达式，必须使用 ~* 表明不区分大小写，或 ~ 区分大小写匹配；
例如:localhost ~* \.(gif|jpg|png)$; 当匹配成功后，将停止往下匹配；如果没有找到，则使用常规字符串处理结果。
如果不是用正则表达式；可以使用 = 严格匹配
如果使用 ^~ 前缀用于一个常规字符串，标识如果路径匹配，则不测试正则表达式

* `=`：精准匹配后边的url
* `~`: 正则匹配 区分大小写
* `~*`: 正则匹配 不区分大小写
* `^~`: 普通字符串匹配，如果该选项匹配，值匹配该选项，不匹配别的选项，一般用来匹配目录
* `/`: 匹配所有，有限匹配其他路由
* `/document/`: 匹配所有 /docueent/ 开头，会匹配更精确的，如果没有则匹配这个
> 匹配优先级： `=` > `完整路径` > `^~` > `~|~*` > `部分起始路径` > `/`

```
location = /world {
	return 600;
}

location = /hello {
	return 600
}

location ~ /hellowo {
	return 602
}

location ^~ /hello {
	return 601
}
- localhost/world 返回600
- localhost/world2 localhost/test/world 返回其他
- localhost/hello 返回600
- localhost/hello/123 返回601
- localhost/hellow 返回601
- localhost/test/hellowo 返回602
- localhost/test/hello 返回其他
```
####  uri 匹配规则
> 这里主要天的就是需要匹配的路径，根据前面的符号，这里可以填写精确的路径，也可以填写正则表达式
```
. : 匹配除了换行符意外的任意字符
? : 重复0次或1次
+ : 重复1次或更多次
* : 重复0次或更多次
\d: 匹配数字
^ : 匹配字符串的开始
$ : 匹配字符串的结束
{n}: 重复n次
{n,}: 重复n次或更多次
[c]: 匹配单个字符c
[a-z]: 匹配a-z小鞋字符的任意一个
小括号()之间匹配的内容，可以在后边通过 $1来引用，$2表示的是前面第二个()里的内容。
```

### 反向代理
通常课件的一种使用姿势就是使用nginx，代理请求，转发到内部的tomcat服务上
```
# 单台服务
location ^~ /webs {
	proxy_pass http://127.0.0.1:8080/webs;
	# 将所有 /webs 开头的请求转发到8080端口的tomcat 服务器上
}

# 多个服务
upstream test.online {
	server 10.4.71.14:8080 weight=1;
	server 10.4.71.11:8080 weight=1;
}

location ^~ /webs {
	proxy_pass http://test.onlie;
	proxy_redirect default;
}
```



### nginx 支持的负载均衡调度算法
* weight（轮询）（常用）：即受到的请求按照比例权重分配到不同的后端服务器，即使在使用过程中。某一台后端服务器宕机，`nginx`会自动将该服务器剔除队列，请求手里情况不会受到任何影响。这种方式下，可以给不同的后端服务器设置一个权重值(`weight`),用于调整不同的服务器上的请求分配率，权重越大，呗分配的请求的几率越大。该权重值，主要是针对实际工作环境中不同的后端服务器硬件进行调整。
	* `ip-hash`(常用):每个请求按照发起客户端的 `ip` 的 `hash` 结果进行匹配，这样的算法下一个固定 `ip` 地址的可短总会访问到同一个后端服务器，这样是一定程度上解决了集群环境下 `session` 共享的问题。
* fair: 只能调整调度算法，动态的根据后端服务器的请求处理响应的时间进行均衡分配，响应时间短处理效率高的服务器分配的请求概率高，响应时间长处理效率低的服务器分配的请求少。结合了前两者的有点的一种调度算法，但是需要注意的是 nginx 默认不支持 fair 算法，如果要使用这种调度算法，请安装`upstream_fair`模块，`url_hash`:按照访问的url的`hash`结果分配请求，每个请求的`url`会指向后端固定的某个服务器，可以在`nginx`作为静态服务器的情况下提高缓存效率，同样要注意`nginx`默认不支持这种调度算法，要使用的话需要安装`nginx`的`hash`软件包.
